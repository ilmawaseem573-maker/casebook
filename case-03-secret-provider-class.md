# Case 03: Wrong SecretProviderClass Name, Pod Does Not Start (Fault Injection)

| Metadata | Details |
| :--- | :--- |
| **Case ID** | `HUB-SEC-003` |
| **Architecture** | AKS Pod -> Secrets Store CSI Driver -> SecretProviderClass -> Key Vault |
| **Root Cause** | The deployment asks for a SecretProviderClass name that does not exist in the cluster |
| **Environment** | Lab (no Azure subscription), `terraform test` + `mock_provider` |
| **Detected by** | `terraform test` (assert failure) |
| **Impact** | Predicted, not observed |

---

## 1. Scenario
The shopping app pod reads its password from Key Vault through the CSI driver. The pod's
volume only contains one name: `secretProviderClass`. A SecretProviderClass with that name
must exist in the cluster. It says which Key Vault, which secret, and which identity to use.
In this project the name is `shopping-app-keyvault`, and the deployment takes this name from
the manifest, so the two normally stay the same.

This case is a **deliberately injected fault**. The name was hardcoded in the deployment and
made wrong, to check whether a test would catch it.

> Note: There was no Azure subscription or cluster in this lab, so the behavior in
> Section 2 is a **prediction** based on documented Kubernetes behavior. It was not observed.

---

## 2. Predicted Impact
1. The pod is scheduled on a node.
2. The kubelet tries to mount the volume, and the CSI driver looks for a SecretProviderClass
   named `shopping-app-keyvault-missing`.
3. It does not exist, so the mount fails and a `FailedMount` event is raised.
4. The container does not start until the volume is mounted, so the pod stays in `ContainerCreating`.
5. The request never reaches Key Vault, DNS, the firewall, or the identity. It fails at the first step.

```text
[BROKEN FLOW]
Pod --> volume mount --> CSI driver --> SecretProviderClass "shopping-app-keyvault-missing"
                                          NOT FOUND
                         --> FailedMount --> container does not start
                         --> Pod: ContainerCreating (stuck)
```

---

## 3. Misconfiguration (Fault Injected)
In the shopping deployment, `secretProviderClass` was hardcoded instead of read from the manifest:

```hcl
volume {
  name = "shopping-keyvault-secrets"

  csi {
    driver    = "secrets-store.csi.k8s.io"
    read_only = true

    volume_attributes = {
      # BUG: the name is hardcoded and differs from the manifest name
      secretProviderClass = "shopping-app-keyvault-missing"
    }
  }
}
```

Terraform accepts this without any error, because it is just a valid string.

---

## 4. Detection
`terraform test` failed (mock provider, no Azure login):

```text
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
  run "federated_subject_must_match_service_account"... pass
  run "shopping_deployment_must_reference_existing_secret_provider_class"... fail
╷
│ Error: Test assertion failed
│ 
│   on tests\azure_mock.tftest.hcl line 53, in run "shopping_deployment_must_reference_existing_secret_provider_class":
│   53:     condition     = kubernetes_deployment_v1.shopping_app.spec[0].template[0].spec[0].volume[0].csi[0].volume_attributes["secretProviderClass"] == kubernetes_manifest.shopping_app_keyvault.manifest.metadata.name
│     ├────────────────
│     │ Diff:
│     │ --- actual
│     │ +++ expected
│     │ - "shopping-app-keyvault-missing"
│     │ + "shopping-app-keyvault"
│ 
│ 
│ FailedMount: SecretProviderClass not found. The pod references a SecretProviderClass that does not
│ exist, so the CSI driver cannot mount the Key Vault secret and the pod will stay in ContainerCreating.
╵
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... fail

Failure! 2 passed, 1 failed.
```

**How to read this output:** The test compared the name in the deployment with the real name
of the manifest. They were different, so the assert failed. The first two runs (Case 01 and
Case 02) passed, which shows the fault is only in the shopping deployment. The error message
is written by the test itself. It is not a Kubernetes error.

---

## 5. Fix
`secretProviderClass` now reads the name from the manifest again, so the two always stay in sync:

```hcl
secretProviderClass = kubernetes_manifest.shopping_app_keyvault.manifest.metadata.name
```

---

## 6. Validation
After the fix, all three runs passed:

```text
PS C:\Users\DELL\azure-cloud-security> terraform test
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
  run "federated_subject_must_match_service_account"... pass
  run "shopping_deployment_must_reference_existing_secret_provider_class"... pass
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... pass

Success! 3 passed, 0 failed.
```

**How to read this output:** All three runs passed. The third run belongs to Case 03. This is
only a configuration check. The real mount behavior must be confirmed in a real cluster
(Section 9).

---

## 7. Regression Guard
Test file: `tests/azure_mock.tftest.hcl`

```hcl
run "shopping_deployment_must_reference_existing_secret_provider_class" {
  command = plan

  variables {
    subscription_id     = "00000000-0000-0000-0000-000000000000"
    location            = "central india"
    resource_group_name = "cloud-security-rg"
  }

  assert {
    condition     = kubernetes_deployment_v1.shopping_app.spec[0].template[0].spec[0].volume[0].csi[0].volume_attributes["secretProviderClass"] == kubernetes_manifest.shopping_app_keyvault.manifest.metadata.name
    error_message = "FailedMount: SecretProviderClass not found. The pod references a SecretProviderClass that does not exist, so the CSI driver cannot mount the Key Vault secret and the pod will stay in ContainerCreating."
  }
}
```

If anyone hardcodes or changes the name, `terraform test` fails before deployment.

---

## 8. Lessons
- A name is just a string, and Terraform does not catch a wrong one. Take the name from a reference. Do not hardcode it.
- In Case 02 the failure is at the token exchange. In Case 03 the pod never starts. They fail at different places.
- Three cases, three layers: network (Case 01), identity (Case 02), Kubernetes mount (Case 03).
- The same test should be added for the food app (`secure_app`).

---

## 9. Limitations and Production Verification
- The impact is predicted, not observed. To confirm it in a real cluster:
  - Run `kubectl describe pod <pod>` and look for `FailedMount` in the Events
  - Run `kubectl get secretproviderclass -n <namespace>`
- The mock test only compares names in the config. It does not test the real CSI mount.
- A mock test does not confirm the real Azure result of an `apply` (permissions, API validation).