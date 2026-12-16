# Internal lab candidate: cloud engineering and operations

**Not release-approved; Azure runtime tests outstanding.** Begin with the exact developer repository commit and tested image digest. No duplicate game source. Select a dedicated temporary engineering resource group in the approved sandbox, separate from the retained demo and registry. Confirm spending ceiling and permissions. Use PowerShell 7 for examples. Do not execute an entire document as a script. Review all arguments and stop on native command errors. No shared-resource mutations or automatic resource deletion.

## ACR Tasks: compare build paths

From the approved developer checkout, inspect `.dockerignore` and exclude credentials, local config and Git history. Use a new version tag (`$cloudTag`). This operation uploads the build context and creates a registry image; requires authorized task execution and suitable registry permissions.

```powershell
az acr build -r $acr -t "cloud-hopper:$cloudTag" --platform linux/amd64 .
az acr repository show -n $acr --image "cloud-hopper:$cloudTag" --query digest -o tsv
```

Record run ID, source commit, base digest, platform and resulting digest. Compare against local build; same source does not guarantee identical digest. Promote one verified digest; run identical artifact on ACA, ACI and AKS. Capture failure diagnostics if the task is denied; do not grant broad roles to force it through.

## ACI: direct container execution

Check the current Microsoft managed-identity walkthrough; it specifies Premium ACR as a prerequisite. Do not silently upgrade the developer's Basic registry. Establish an approved separate registry/replication or explicit SKU/cost decision, and verify the same image digest is available. ACI image pulls need a user-assigned identity. Grant pull access scoped to the appropriate registry/repository (classic RBAC: AcrPull; ABAC: verify Reader support). Trusted services and network conditions must match the selected setup. Create a separate identity for ACI. `$aciRg`, `$aciName`, `$aciIdentityId`, `$image` and `$dnsLabel` must be scoped and populated; image must be the approved digest. Mutating:

```powershell
az container create -g $aciRg -n $aciName --image $image --os-type Linux --cpu 1 --memory 1 --acr-identity $aciIdentityId --assign-identity $aciIdentityId --ports 80 --dns-name-label $dnsLabel
```

The public HTTP endpoint is temporary, not a production HTTPS service. Explicitly configure a trusted TLS endpoint before sharing with the public; prefer a restricted or private demo if policy prohibits HTTP. Read-only: `az container show -g $aciRg -n $aciName -o table`, `az container logs -g $aciRg -n $aciName`. Capture provisioning state and gameplay. Stop/remove only the isolated container group after validation. Verify deletion.

## AKS: orchestrate the same image

Use a separately authorized, disposable cluster with a supported region/SKU/node size and budget. Validate current Kubernetes version and available quota. Create with managed identity; use the cluster's kubelet identity for ACR pulls. Do not use `--attach-acr` on ABAC-enabled registries: explicitly grant the correct repository reader role. Classic RBAC may use AcrPull. Do not assign push privileges to the kubelet. Record role propagation and test image access. Use a dedicated kubeconfig file and explicit context; do not modify the operator's usual cluster context.

Before applying the candidate YAML, replace its image placeholder with the approved digest, validate it on the test cluster (`kubectl apply --dry-run=server -f ...`), and confirm cluster context and namespace. Create the isolated namespace `cloud-hopper-lab` first. Apply only there. Start with a ClusterIP service and local port-forward, not a public load balancer. A publicly hosted production AKS workload requires intentional ingress/TLS, network/security policy and support plan.

```powershell
kubectl config current-context
kubectl -n cloud-hopper-lab get deploy,pods,svc
kubectl -n cloud-hopper-lab rollout status deployment/cloud-hopper --timeout=180s
kubectl -n cloud-hopper-lab port-forward service/cloud-hopper 8082:80
```

Validate both replicas and probes, test browser at loopback 8082, record `imageID` from pod status and compare against the platform manifest digest. For failures, inspect `kubectl describe pod` and namespace events. Capture evidence for image pull, probe failure and rollback using controlled lab-only faults. A successful port-forward is not public HTTPS proof.

## CI/CD: OIDC and least privilege

Create a GitHub Actions CI workflow in the approved developer repository that runs engine tests and a local container smoke test before publishing. Use reviewed actions pinned to full commit SHAs. Split build/publish permissions from deploy permissions where practical. Use an Entra federated credential tied to the actual repository and protected environment/branch; set token audience `api://AzureADTokenExchange`. For new GitHub repositories created after July 15, 2026, the official GitHub docs describe immutable default subject claims containing owner and repository IDs. Verify the actual claim and configure matching trust rather than copying a legacy example. Grant `id-token: write` only to the job requiring Azure authentication and `contents: read` where needed. Do not echo tokens, expose credentials to pull requests or allow untrusted workflow inputs to select arbitrary deployments. Use a manual protected deployment for a validated digest, smoke test `/healthz` and `/`, verify live game behavior and record workflow logs. A workflow remains a design candidate until these actual runs exist.

## Monitor, release and recover

Use a dedicated ACA engineering deployment for fault injection, not the retained public demo. Capture baseline revision names, traffic, digest, response status and representative logs. Change a visible game element, create a new tag and digest, and deploy a new revision. In multiple-revision mode keep known-good and candidate revisions active. Verify the candidate via its revision-specific endpoint before shifting traffic. Inspect `az containerapp revision list` and `az containerapp ingress traffic show`. If validation fails, use a scoped traffic update to direct 100% to the recorded active known-good revision; then verify traffic, HTTPS and visible version. Never route traffic blindly to `latest`. On AKS, record deployment revisions and known-good digests before testing `kubectl rollout undo` on the isolated namespace; confirm restored pods and image IDs. Keep incident observations factual; do not invent metrics.

## Cleanup and evidence

List and verify every resource in the temporary engineering group. Obtain separate destructive-action authorization before deleting that group and ensure the developer's ACA/ACR are excluded. Check remaining resources and charges, including monitoring and persistent disks. Record sanitized command output, screenshots, versions, test conditions, failures and cleanup receipts. Compare platforms by operational burden, TLS, scaling, identity, recurring cost drivers and suitability—not unmeasured performance.

## Sources reviewed / to reverify
- https://learn.microsoft.com/en-us/azure/container-registry/container-registry-quickstart-task-cli
- https://learn.microsoft.com/en-us/azure/container-instances/using-azure-container-registry-mi
- https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration
- https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure
- https://learn.microsoft.com/en-us/azure/container-apps/revisions
