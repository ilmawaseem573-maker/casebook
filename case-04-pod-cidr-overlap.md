# Case 04: Pod CIDR Overlaps the Private Endpoint Subnet, Key Vault Timeout (Fault Injection)

| Metadata | Details |
| :--- | :--- |
| **Case ID** | `HUB-SEC-004` |
| **Architecture** | AKS Pod (Azure CNI Overlay) -> Key Vault Private Endpoint (Data Spoke) |
| **Root Cause** | The AKS pod CIDR overlaps with the Key Vault private endpoint subnet |
| **Environment** | Lab (no Azure subscription), `terraform test` + `mock_provider` |
| **Detected by** | `terraform test` (assert failure) |
| **Impact** | Predicted, not observed |

---

## 1. Scenario
In this project, AKS uses Azure CNI Overlay. In overlay mode, pods do not get VNet IPs.
They get IPs from a separate range called the **pod CIDR** (`var.aks_pod_cidr`, real value
`10.244.0.0/16`). The Key Vault private endpoint sits in its own subnet
(`var.private_endpoint_subnet_prefix`, real value `192.168.12.0/26`).

The pod CIDR must not overlap with any network the pods need to reach. Terraform treats a
CIDR as just a string, so it gives no error when there is an overlap.

This case is a **deliberately injected fault**. In the test variables, the pod CIDR was set
equal to the private endpoint subnet, to check whether a test would catch it. Nothing was
changed in `main.tf` or `variable.tf`.

> Note: There was no Azure subscription or cluster in this lab, so the behavior in
> Section 2 is a **prediction**. It was not observed.

---

## 2. Predicted Impact
If the pod CIDR and the private endpoint subnet overlap, one IP address can mean two
things: a pod inside the cluster, or the Key Vault private endpoint outside it.

1. A pod needs a secret from Key Vault. It asks private DNS for the Key Vault name.
2. DNS returns the private endpoint IP. This IP is inside the private endpoint subnet.
3. The pod sends a packet. The destination is the private endpoint IP.
4. The packet reaches the pod's node. The node checks only the destination. The IP now
   falls inside the pod CIDR, so the node may treat it as a pod inside the cluster.
5. The traffic may stay inside the cluster. It never leaves the node, so it never reaches
   the UDR, the firewall, or Key Vault.
6. No pod has that IP, so there is no reply. The request times out.

```text
[BROKEN FLOW]
AKS Pod --> destination: Key Vault private endpoint IP (in 192.168.12.0/26)
              |
              v
        Node: "this IP is in my pod CIDR (overlap)"  (predicted)
              |
              v
        Traffic stays inside the cluster --> never reaches UDR / Firewall / Key Vault
              |
              v
        Key Vault request: TIMEOUT
```

> This is a simplified explanation. How routing works exactly on an AKS overlay node
> (CNI, iptables) may differ. This casebook describes the concept of "routing ambiguity".
> It does not claim exact internals.

---

## 3. Misconfiguration (Fault Injected)
The pod CIDR was set equal to the private endpoint subnet in the test variables:

```hcl
variables {
  subscription_id     = "00000000-0000-0000-0000-000000000000"
  location            = "central india"
  resource_group_name = "cloud-security-rg"
  aks_pod_cidr        = "192.168.12.0/26"   # BUG: same as the private endpoint subnet
}
```

In the real project, `aks_pod_cidr` is `10.244.0.0/16` and the private endpoint subnet is
`192.168.12.0/26`, so they are different. Terraform accepts the overlapping value without
any error.

---

## 4. Detection
`terraform test` failed (mock provider, no Azure login):

```text
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
  run "federated_subject_must_match_service_account"... pass
  run "shopping_deployment_must_reference_existing_secret_provider_class"... pass
  run "pod_cidr_must_not_overlap_private_endpoint_subnet"... fail
╷
│ Error: Test assertion failed
│ 
│   on tests\azure_mock.tftest.hcl line 68, in run "pod_cidr_must_not_overlap_private_endpoint_subnet":
│   68:     condition     = var.aks_pod_cidr != var.private_endpoint_subnet_prefix
│     ├────────────────
│ 
│ 
│ AKS pod CIDR 192.168.12.0/26 overlaps with the Key Vault private endpoint subnet 192.168.12.0/26. The
│ private endpoint IP falls inside the pod range, so the node keeps the traffic inside the cluster and
│ requests to Key Vault will time out.
╵
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... fail

Failure! 3 passed, 1 failed.
```

**How to read this output:** The test compared the pod CIDR with the private endpoint
subnet. They were the same, so the assert failed. The first three runs (Cases 01, 02, 03)
passed, so only the new run failed. The error message is written by the test itself. It is
not an Azure or Kubernetes error.

---

## 5. Fix
After removing the fault, the pod CIDR went back to its real value, which is different
from the private endpoint subnet. Design rule: keep the pod CIDR separate from every
network the pods talk to, and keep one IP plan table during design.

| Network | Range |
| :-- | :-- |
| Pod CIDR | `10.244.0.0/16` |
| Private endpoint subnet | `192.168.12.0/26` |

---

## 6. Validation
After removing the fault, all four runs passed:

```text
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
  run "federated_subject_must_match_service_account"... pass
  run "shopping_deployment_must_reference_existing_secret_provider_class"... pass
  run "pod_cidr_must_not_overlap_private_endpoint_subnet"... pass
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... pass

Success! 4 passed, 0 failed.
```

**How to read this output:** The fourth run belongs to Case 04. This is only a
configuration check. The real routing behavior must be confirmed in a real cluster
(Section 9).

---

## 7. Regression Guard
Test file: `tests/azure_mock.tftest.hcl`

```hcl
run "pod_cidr_must_not_overlap_private_endpoint_subnet" {
  command = plan

  variables {
    subscription_id     = "00000000-0000-0000-0000-000000000000"
    location            = "central india"
    resource_group_name = "cloud-security-rg"
  }

  assert {
    condition     = var.aks_pod_cidr != var.private_endpoint_subnet_prefix
    error_message = "AKS pod CIDR ${var.aks_pod_cidr} overlaps with the Key Vault private endpoint subnet ${var.private_endpoint_subnet_prefix}. The private endpoint IP falls inside the pod range, so the node keeps the traffic inside the cluster and requests to Key Vault will time out."
  }
}
```

If anyone sets the pod CIDR equal to the private endpoint subnet, `terraform test` fails
before deployment.

---

## 8. Lessons
- A CIDR is just a string. Terraform does not catch an overlap, so add a test or a validation.
- An overlap creates "routing ambiguity": one IP can belong to two places.
- The packet destination is the Key Vault private endpoint IP. The firewall IP is only the
  next hop in the UDR, so it does not decide this node-level choice.
- Keep one IP plan for the pod CIDR, VNets, subnets, and service CIDR.
- Cases 01 to 04 fail at different layers: DNS, identity, Kubernetes mount, and IP planning.

---

## 9. Limitations and Production Verification
- **This test only catches an identical range.** If the pod CIDR is a bigger range that
  contains the subnet (for example pod `192.168.0.0/16` and subnet `192.168.12.0/26`), it
  will not be caught. Partial overlaps need a proper CIDR overlap check (for example
  `cidrcontains`, Terraform 1.8+).
- The test only checks the private endpoint subnet. It does not check the hub, app spoke,
  or data spoke address ranges.
- The impact is predicted, not observed. To confirm it in a real cluster:
  - Check the pod CIDR with `az aks show`
  - From a pod, run `nslookup <kv-name>.vault.azure.net` and test a connection to the
    private endpoint IP
- Azure may reject some overlaps when the cluster is created, but it does not always block
  overlaps with peered networks. This is why the test is useful.
- A mock test does not confirm the real Azure result of an `apply`.