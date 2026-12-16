# Cloud Hopper AKS lab validation

## Verified results

| Check | Observed result |
| --- | --- |
| Cluster | AKS Free tier in East US, two Standard_D4s_v5 system nodes |
| Policy | The initial configuration was denied at VM scale set creation. Applying the required CreatedBy tag to both the cluster and its system node pool allowed provisioning. No exemption was created. |
| Image | Cloud Hopper v0.1.1, pinned to `sha256:dd97ef021effca65c73fc17335d05d7d39f5b9eea2c7272b2310b44b33753260` |
| Registry access | AKS kubelet identity granted AcrPull at the shared Basic registry scope |
| Kubernetes rollout | Deployment reported successfully rolled out |
| HTTP smoke test | An in-pod request to `http://127.0.0.1/healthz` returned `ok` |
| Final Azure state | Provisioning Succeeded, power Stopped |

## Reproduction notes

- Set any required organizational tags on both the AKS cluster and its system node pool. The CLI options are `--tags` and `--nodepool-tags`. Use your own approved tag values.
- Scope the kubelet identity’s registry role to the registry. AcrPull was used because this lab registry uses registry-level RBAC.
- Deploy the verified image by digest. Use `kubectl rollout status deployment/cloud-hopper` and `kubectl exec deployment/cloud-hopper -- wget -qO- http://127.0.0.1/healthz` to reproduce the workload checks.
- Stop temporary compute after validation and verify the cluster power state. A stopped cluster remains deployed and associated network or storage resources can still incur charges.

This evidence covers an internal AKS workload rollout and health check. The public HTTPS and browser gameplay checks were performed separately on Azure Container Apps.
