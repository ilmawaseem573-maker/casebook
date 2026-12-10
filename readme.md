# Azure Hub-and-Spoke Security Casebook

Five fault-injection cases built on the [Azure Hub-and-Spoke Cloud Security](../azure-cloud-security) Terraform project (private AKS, Azure Firewall, Key Vault private endpoint, Workload Identity).

Each case follows the same steps: inject a fault, detect it with `terraform test`, fix it, and keep the test as a regression guard.

> **Read this first:** This is a lab. There was no Azure subscription, so nothing was deployed. Tests run with mock providers and check configuration only. In every case the runtime impact is **predicted, not observed**.

## Cases

| # | Case | Layer | What goes wrong (predicted) | Detected by |
|---|---|---|---|---|
| 01 | [Missing hub VNet link on Key Vault private DNS](case-01-hub-dns-link.md) | DNS | Azure Firewall resolves the Key Vault name to the public IP, so the request fails | Reference error (link not in config) |
| 02 | [Wrong subject in federated credential](case-02-federated-subject.md) | Identity | Entra ID finds no matching credential, so the pod gets no token | Assert failure |
| 03 | [Wrong SecretProviderClass name](case-03-secretprovider-class.md) | Kubernetes mount | The secret volume cannot mount and the pod stays in `ContainerCreating` | Assert failure |
| 04 | [Pod CIDR overlaps the private endpoint subnet](case-04-pod-cidr-overlap.md) | IP planning | The node keeps Key Vault traffic inside the cluster, so it times out | Assert failure |
| 05 | [Service selectors swapped between two apps](case-05-service-selector-swap.md) | Service routing | Services have no endpoints, so requests fail while pods look healthy | Assert failure (two asserts) |

## Case format

Every case file has the same sections: Scenario, Predicted Impact, Misconfiguration, Detection, Fix, Validation, Regression Guard, Lessons, Limitations and Production Verification.

## Why these cases

Terraform and `terraform validate` accept all five faults. Each mistake hides in the relationship between two or three resources (names, VNets, ranges, labels), not in a single line. That is why they are easy to miss in review and why a test is useful.

## How to run the tests

In the project folder:

```powershell
terraform init
terraform test
```

Expected result: `Success! 5 passed, 0 failed.` No Azure subscription is needed.

## Limitations

- Mock tests check configuration, not real Azure behavior.
- Case 04 only catches an identical range, not a partial overlap.
- Production verification steps (`kubectl`, `nslookup`, firewall logs) are listed in each case but were not run.

## Author

ilma | Cloud Security Engineer | Azure, Terraform, AKS