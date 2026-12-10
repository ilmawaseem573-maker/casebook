# Case 02: Wrong Subject in Federated Identity Credential (Fault Injection)

| Metadata | Details |
| :--- | :--- |
| **Case ID** | `HUB-SEC-002` |
| **Architecture** | AKS Pod (Workload Identity) -> Microsoft Entra ID -> Key Vault |
| **Root Cause** | The federated credential `subject` does not match the Kubernetes service account used by the pod |
| **Environment** | Lab (no Azure subscription), `terraform test` + `mock_provider` |
| **Detected by** | `terraform test` (assert failure) |
| **Impact** | Predicted, not observed |

---

## 1. Scenario
In this project, pods read Key Vault secrets using Azure Workload Identity. Each app has
its own managed identity, its own Kubernetes service account, and a federated identity
credential that links the two.

The federated credential only accepts tokens from one exact subject:
`system:serviceaccount:<namespace>:<service-account-name>`.
If the subject is even slightly different from the real service account, Entra ID will
not trust the pod.

This case is a **deliberately injected fault**. The subject was pointed at a service
account that does not exist, to check whether a test would catch it.

> Note: There was no Azure subscription in this lab, so the runtime behavior in
> Section 2 is a **prediction** based on documented Azure behavior. It was not observed.

---

## 2. Predicted Impact
1. The pod runs with its service account and receives a Kubernetes token.
2. The pod sends this token to Entra ID to exchange it for an Azure token.
3. Entra ID looks for a federated credential whose issuer and subject match the token.
   The credential's subject is wrong, so no match is found.
4. The exchange fails (typically error `AADSTS70021`: no matching federated identity
   record). The pod gets no Azure token and cannot read secrets from Key Vault.

```text
[BROKEN FLOW]
AKS Pod (service account: secure-app-sa)
   --> token subject: system:serviceaccount:secure-app-ns:secure-app-sa
   --> Entra ID checks the federated credential
         credential subject: system:serviceaccount:secure-app-ns:wrong-sa
         NO MATCH --> token exchange fails --> no access to Key Vault
```

---

## 3. Misconfiguration (Fault Injected)
The subject in `azurerm_federated_identity_credential.app` was changed:

```hcl
resource "azurerm_federated_identity_credential" "app" {
  name                      = var.app_federated_credential_name
  user_assigned_identity_id = azurerm_user_assigned_identity.app.id
  issuer                    = azurerm_kubernetes_cluster.aks.oidc_issuer_url

  # BUG: the service account name does not match the real one
  subject = "system:serviceaccount:${var.app_namespace_name}:wrong-sa"

  audience = ["api://AzureADTokenExchange"]
}
```

Terraform accepts this config without any error, because the subject is just a valid string.

---

## 4. Detection
`terraform test` failed (mock provider, no Azure login):

```text
│   29:     condition     = azurerm_federated_identity_credential.app.subject == "system:serviceaccount:${kubernetes_service_account_v1.secure_app.metadata[0].namespace}:${kubernetes_service_account_v1.secure_app.metadata[0].name}"
│     ├────────────────
│     │ Diff:
│     │ --- actual
│     │ +++ expected
│     │ - "system:serviceaccount:secure-app-ns:wrong-sa"
│     │ + "system:serviceaccount:secure-app-ns:secure-app-sa"
│ 
│ 
│ AADSTS70021: No matching federated identity record found. The federated credential subject does not
│ match the Kubernetes service account used by the pod, so the token exchange will fail and the pod
│ cannot read Key Vault secrets.
```

**How to read this output:** The test compared the credential subject with the real
service account (namespace and name). The namespace matched, but the name did not
(`wrong-sa` vs `secure-app-sa`), so the assert failed. The error message is written by
the test itself. It is not an Azure error.

---

## 5. Fix
The subject now uses the same variables as the Kubernetes service account:

```hcl
subject = "system:serviceaccount:${var.app_namespace_name}:${var.app_service_account_name}"
```

---

## 6. Validation
After the fix, both runs passed (mock provider, no Azure login):

```text
PS C:\Users\DELL\azure-cloud-security> terraform test
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
  run "federated_subject_must_match_service_account"... pass
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... pass
```

**How to read this output:** The test file has two runs. The first is from Case 01 and
the second is from Case 02. The second run confirmed that the credential subject matches
the service account. This is only a configuration check. The real token exchange must be
confirmed in a real environment (Section 9).

---

## 7. Regression Guard
Test file: `tests/azure_mock.tftest.hcl`

```hcl
run "federated_subject_must_match_service_account" {
  command = plan

  variables {
    subscription_id     = "00000000-0000-0000-0000-000000000000"
    location            = "central india"
    resource_group_name = "cloud-security-rg"
  }

  assert {
    condition     = azurerm_federated_identity_credential.app.subject == "system:serviceaccount:${kubernetes_service_account_v1.secure_app.metadata[0].namespace}:${kubernetes_service_account_v1.secure_app.metadata[0].name}"
    error_message = "AADSTS70021: No matching federated identity record found. The federated credential subject does not match the Kubernetes service account used by the pod, so the token exchange will fail and the pod cannot read Key Vault secrets."
  }
}
```

If anyone changes the subject, the namespace, or the service account name so that they no
longer match, `terraform test` will fail before deployment.

---

## 8. Lessons
- Terraform and `terraform validate` cannot catch a wrong subject. It is just a string.
- Build the subject from the same variables as the service account, so they cannot drift apart.
- Add a test that compares the two. Do the same for the shopping app's credential.
- Check three things together: the issuer, the subject, and the service account's `client-id` annotation.

---

## 9. Limitations and Production Verification
- The failure is predicted, not observed. To confirm it in real Azure:
  - Run `kubectl describe pod <pod>` and look for `AADSTS70021` in the pod logs
  - Run `az identity federated-credential show` and compare the issuer and subject
  - Check the Entra sign-in logs for the failed token exchange
- The mock test does not check the issuer URL, because it is only known after the cluster exists.
- A mock test does not confirm the real Azure result of an `apply`.