# Case 05: Service Selectors Swapped Between Two Apps (Fault Injection)

| Metadata | Details |
| :--- | :--- |
| **Case ID** | `HUB-SEC-005` |
| **Architecture** | Ingress (AppGW) -> Kubernetes Service -> Pods (food app, shopping app) |
| **Root Cause** | Each Service selector points to the other app's pod label |
| **Environment** | Lab (no Azure subscription), `terraform test` + `mock_provider` |
| **Detected by** | `terraform test` (two assert failures) |
| **Impact** | Predicted, not observed |

---

## 1. Scenario
This project has two apps: food (`food-app`) and shopping (`shopping-app`). Each app has
a Deployment, a ClusterIP Service, and an ingress rule. A Service finds pods by **label**,
not by name: the Service `selector` and the pod label `app` must match. If they match, the
pod becomes an endpoint of the Service.

This case is a **deliberately injected fault**. The selectors of both Services were
swapped: the food Service asked for the shopping label, and the shopping Service asked
for the food label.

This fault is silent. Terraform `validate` and `plan` pass, the Deployments are healthy,
the pods are Running, and the Services exist. The mistake is only in the **match between
the Service and the pod label**.

> Note: There was no Azure subscription or cluster in this lab, so the behavior in
> Section 2 is a **prediction** based on documented Kubernetes behavior. It was not observed.

---

## 2. Predicted Impact
1. The food Service selector is `app = shopping-app`, but the food pods have the label `food-app`.
2. No pod matches the selector, so the Service has no endpoints.
3. The same happens to the shopping Service, in reverse.
4. The pods show as Running, but ingress traffic reaches the Service and goes no further.
   Requests fail (for example 502 or an unhealthy backend).

```text
[BROKEN FLOW]
Ingress --> food Service (selector: shopping-app) --> no pod matches --> empty endpoints
Ingress --> shopping Service (selector: food-app) --> no pod matches --> empty endpoints
Pods: Running (look healthy)  |  Requests: FAIL (predicted)
```

---

## 3. Misconfiguration (Fault Injected)
Each Service `selector` was given the other app's variable:

```hcl
# kubernetes_service_v1.food_app
selector = {
  app = var.shopping_deployment_name   # BUG: food asked for the shopping label
}

# kubernetes_service_v1.shopping_app
selector = {
  app = var.app_deployment_name        # BUG: shopping asked for the food label
}
```

Terraform accepts this without any error, because both values are valid strings.

---

## 4. Detection
`terraform test` failed (mock provider, no Azure login):

```text
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
  run "federated_subject_must_match_service_account"... pass
  run "shopping_deployment_must_reference_existing_secret_provider_class"... pass
  run "pod_cidr_must_not_overlap_private_endpoint_subnet"... pass
  run "service_selectors_must_match_their_pod_labels"... fail
╷
│ Error: Test assertion failed
│ 
│   on tests\azure_mock.tftest.hcl line 82, in run "service_selectors_must_match_their_pod_labels":
│   82:     condition     = kubernetes_service_v1.food_app.spec[0].selector["app"] == kubernetes_deployment_v1.secure_app.spec[0].template[0].metadata[0].labels["app"]
│     ├────────────────
│     │ Diff:
│     │ --- actual
│     │ +++ expected
│     │ - "shopping-app"
│     │ + "food-app"
│ 
│ 
│ The food Service selector does not match the food deployment pod labels. The Service has no endpoints,
│ so ingress traffic cannot reach any food pod.
╵
╷
│ Error: Test assertion failed
│ 
│   on tests\azure_mock.tftest.hcl line 87, in run "service_selectors_must_match_their_pod_labels":
│   87:     condition     = kubernetes_service_v1.shopping_app.spec[0].selector["app"] == kubernetes_deployment_v1.shopping_app.spec[0].template[0].metadata[0].labels["app"]
│     ├────────────────
│     │ Diff:
│     │ --- actual
│     │ +++ expected
│     │ - "food-app"
│     │ + "shopping-app"
│ 
│ 
│ The shopping Service selector does not match the shopping deployment pod labels. The Service has no
│ endpoints, so ingress traffic cannot reach any shopping pod.
╵
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... fail

Failure! 4 passed, 1 failed.
```

**How to read this output:** The test compared each Service selector with the pod label of
its own Deployment. Both had a mismatch, so both asserts failed. The Diff clearly shows the
swap. The error messages are written by the test itself. They are not Kubernetes errors.

---

## 5. Fix
Each Service selector was set back to its own Deployment's variable:

```hcl
# kubernetes_service_v1.food_app
selector = {
  app = var.app_deployment_name
}

# kubernetes_service_v1.shopping_app
selector = {
  app = var.shopping_deployment_name
}
```

---

## 6. Validation
After the fix, all runs passed:

```text
tests\azure_mock.tftest.hcl... in progress
  run "keyvault_hub_link_must_exist"... pass
  run "federated_subject_must_match_service_account"... pass
  run "shopping_deployment_must_reference_existing_secret_provider_class"... pass
  run "pod_cidr_must_not_overlap_private_endpoint_subnet"... pass
  run "service_selectors_must_match_their_pod_labels"... pass
tests\azure_mock.tftest.hcl... tearing down
tests\azure_mock.tftest.hcl... pass

Success! 5 passed, 0 failed.
```

**How to read this output:** The fifth run belongs to Case 05 and it passed. This is only a
configuration check. The real endpoints and traffic must be confirmed in a real cluster
(Section 9).

---

## 7. Regression Guard
Test file: `tests/azure_mock.tftest.hcl`

```hcl
run "service_selectors_must_match_their_pod_labels" {
  command = plan

  variables {
    subscription_id     = "00000000-0000-0000-0000-000000000000"
    location            = "central india"
    resource_group_name = "cloud-security-rg"
  }

  assert {
    condition     = kubernetes_service_v1.food_app.spec[0].selector["app"] == kubernetes_deployment_v1.secure_app.spec[0].template[0].metadata[0].labels["app"]
    error_message = "The food Service selector does not match the food deployment pod labels. The Service has no endpoints, so ingress traffic cannot reach any food pod."
  }

  assert {
    condition     = kubernetes_service_v1.shopping_app.spec[0].selector["app"] == kubernetes_deployment_v1.shopping_app.spec[0].template[0].metadata[0].labels["app"]
    error_message = "The shopping Service selector does not match the shopping deployment pod labels. The Service has no endpoints, so ingress traffic cannot reach any shopping pod."
  }
}
```

If anyone changes or swaps a selector or a pod label, `terraform test` fails before deployment.

---

## 8. Lessons
- A Service finds pods by label. If the labels do not match, the Service has no pods behind it, even when the pods are Running.
- This fault is silent: the Deployment is healthy, the pods are Running, and the Service exists. The mistake is in the match between them.
- Build the selector and the pod label from the same variable, and add a test that compares them.
- Cases 01 to 05 fail at different layers: DNS, identity, Kubernetes mount, IP planning, and Service routing.

---

## 9. Limitations and Production Verification
- The impact is predicted, not observed. To confirm it in a real cluster:
  - Run `kubectl get endpoints -n <namespace>` (empty endpoints will show)
  - Run `kubectl describe svc <service> -n <namespace>`
  - Check the AppGW backend health
- The test only checks that the labels match. It does not check real endpoints or traffic.
- The test only checks the `app` label, not other labels.
- A mock test does not confirm the real Azure result of an `apply`.