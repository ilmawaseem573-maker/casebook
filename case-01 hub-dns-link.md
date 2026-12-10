# Case 01: Missing Hub VNet Link on Key Vault Private DNS Zone (Fault Injection)

| Metadata | Details |
| :--- | :--- |
| **Case ID** | `HUB-SEC-001` |
| **Architecture** | App Spoke (AKS) -> Hub Azure Firewall -> Data Spoke (Key Vault Private Endpoint) |
| **Root Cause** | The Key Vault Private DNS Zone (`privatelink.vaultcore.azure.net`) is not linked to the Hub VNet |
| **Environment** | Lab (no Azure subscription), `terraform test` + `mock_provider` |
| **Detected by** | `terraform test` (reference error: link resource not found in config) |
| **Impact** | Predicted, not observed |

---

## 1. Scenario
In this project, all AKS egress traffic goes through the Hub Azure Firewall using a
UDR. Key Vault has `public_network_access_enabled = false`, so it can only be reached
through its Private Endpoint. The firewall policy already allows the Key Vault FQDN with
an application rule (`allow-aks-to-keyvault`, in collection `allow-aks-required-egress`).

This case is a **deliberately injected fault**. The Hub VNet link on the Key Vault
Private DNS Zone was removed, to check whether a test would catch it.

> Note: There was no Azure subscription in this lab, so the network behavior in
> Section 2 is a **prediction** based on documented Azure DNS behavior. It was not observed.

---

## 2. Predicted Impact
1. An AKS pod sends a request to `<kv-name>.vault.azure.net`. Because of the UDR, the
   traffic goes to the Hub Azure Firewall.
2. For application rules, Azure Firewall matches the FQDN and resolves it itself,
   using the Hub VNet's DNS.
3. If the Hub VNet is not linked to the Private DNS Zone, the firewall does not get the
   Private Endpoint's private IP. It gets the public IP instead.
4. Key Vault public access is disabled, so the request fails (403 Forbidden or a
   connection failure) and the pod cannot read the secret.

```text
[BROKEN FLOW]
AKS Pod --> UDR --> [Hub Azure Firewall]
                      |-- App rule: Key Vault FQDN (ALLOW)
                      |-- Resolves FQDN via Hub VNet DNS
                      '-- Hub VNet NOT linked to Private DNS Zone
                              |
                              v
                    Public IP resolved --> public access disabled --> FAIL
```

---

## 3. Misconfiguration (Fault Injected)
To inject the fault, the `key_vault_hub` link block was removed from `main.tf`.
Only the App Spoke link was left:

```hcl
resource "azurerm_private_dns_zone_virtual_network_link" "key_vault_app_spoke" {
  name                  = var.key_vault_private_dns_link_name
  resource_group_name   = azurerm_resource_group.main.name
  private_dns_zone_name = azurerm_private_dns_zone.key_vault.name
  virtual_network_id    = azurerm_virtual_network.app_spoke.id
  registration_enabled  = false
}

# key_vault_hub link removed (fault injected)
```

---

## 4. Detection
After removing the Hub link, `terraform test` failed (mock provider, no Azure login):

```text
│ Error: Reference to undeclared resource
│
│   on tests\azure_mock.tftest.hcl line 23, in run "keyvault_hub_link_must_exist":
│   23:     condition     = azurerm_private_dns_zone_virtual_network_link.key_vault_hub.virtual_network_id == azurerm_virtual_network.hub.id
│
│ A managed resource "azurerm_private_dns_zone_virtual_network_link" "key_vault_hub" has not been
│ declared in the root module.
```

**How to read this output:** The link resource had been removed from the config, so
Terraform raised a reference error before the test condition could even run. This means
the test caught that the Hub VNet link for the Key Vault DNS zone is missing from the
config. It is a reference error, not an assert failure. It is not an Azure error, and
the network impact (Section 2) is predicted.

---

## 5. Fix
The Key Vault Private DNS Zone was linked to the Hub VNet, so the Hub Firewall can
resolve the FQDN to the private IP:

```hcl
resource "azurerm_private_dns_zone_virtual_network_link" "key_vault_hub" {
  name                  = "link-keyvault-hub"
  resource_group_name   = azurerm_resource_group.main.name
  private_dns_zone_name = azurerm_private_dns_zone.key_vault.name
  virtual_network_id    = azurerm_virtual_network.hub.id
  registration_enabled  = false
}
```

The firewall application rule (`allow-aks-to-keyvault`) already existed and was not changed.

---

## 6. Validation
After adding the Hub link block back, the same test passed (mock provider, no Azure login):

```text
PS C:\Users\DELL\azure-cloud-security> terraform test
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... pass

Success! 1 passed, 0 failed.
```

**How to read this output:** The test confirmed that the `key_vault_hub` link exists in
the config and that its `virtual_network_id` matches the Hub VNet ID. This is only a
configuration check. Private IP resolution and the firewall's real behavior must be
confirmed in a real environment using `nslookup` and firewall logs (Section 9).

---

## 7. Regression Guard
Test file: `tests/azure_mock.tftest.hcl`

```hcl
run "keyvault_hub_link_must_exist" {
  command = plan

  variables {
    location            = "central india"
    resource_group_name = "cloud-security-rg"
  }

  assert {
    condition     = azurerm_private_dns_zone_virtual_network_link.key_vault_hub.virtual_network_id == azurerm_virtual_network.hub.id
    error_message = "VirtualNetworkLinkNotFound: Virtual network 'vnet-hub' is not linked to Private DNS Zone 'privatelink.vaultcore.azure.net'. Azure Firewall resolves the Key Vault FQDN through the Hub VNet, so it receives the public IP instead of the private endpoint IP. Application rule traffic from AKS to Key Vault will be dropped (public network access is disabled)."
  }
}
```

The test file sets separate mock IDs for the Hub and App Spoke VNets using
`override_resource`, so the comparison is meaningful. If someone removes the Hub link or
points it at the wrong VNet, `terraform test` will fail. This should run as a CI or
pre-merge check. The `error_message` is written by the test itself. It is not an Azure error.

---

## 8. Lessons
- If you use a Private Endpoint with a firewall FQDN rule, also check the Hub VNet's Private DNS link.
- An allowed firewall rule does not mean DNS will resolve correctly.
- The mock provider checks config values, not real Azure network behavior.
- Turn faults like this into regression tests with `terraform test`.

---

## 9. Limitations and Production Verification
- The network impact is predicted, not observed. To confirm it in real Azure:
  - Run `nslookup <kv-name>.vault.azure.net` from a pod (it should return a private IP)
  - Check firewall logs (KQL):

```kusto
AZFWApplicationRule
| where Fqdn endswith "vault.azure.net"
| project TimeGenerated, SourceIp, Fqdn, Action, Rule, RuleCollection
| order by TimeGenerated desc
```

- **Alternative hardening:** Enable Azure Firewall DNS Proxy and set the spoke VNets'
  DNS to the firewall IP, so the client and the firewall see the same DNS answer.
- A mock test does not confirm the real Azure result of an `apply` (permissions, API validation).