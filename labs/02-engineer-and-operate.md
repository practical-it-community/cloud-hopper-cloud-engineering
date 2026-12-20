# Cloud Hopper Engineering lab

## Start here: choose your route

This intermediate lab assumes you can use a shell and read a Kubernetes manifest. You'll take one pinned container image through ACI and AKS, then choose how to give players a public hostname. You'll learn to trace a failed image pull, tell Kubernetes readiness apart from public reachability, and identify which Azure resource owns each part of the request path.

| Your starting point | What to download | Registry and image |
| --- | --- | --- |
| **A — Continue from the Developer lab.** You can still access its dedicated ACR and recorded Cloud Hopper digest. | Clone **Engineering** once. | Read the existing image from the **Developer** resource group. |
| **B — Start here.** You skipped the Developer lab, deleted its resources, or no longer have the image digest. | Clone **Engineering** and **Developer source** as sibling folders. | Build a fresh image in a new registry in the **Engineering** resource group. |

Keep your working directory in the Engineering checkout. It contains the Kubernetes manifests. The Developer checkout, when needed, supplies the game and Dockerfile to ACR Tasks. It is only a build input. Standalone readers can complete the ACI and AKS exercises without deploying Azure Container Apps.

## Prepare your workstation and Azure scope

Install Git, Azure CLI, and kubectl. Use Bash or PowerShell 7.4+ and keep one shell session open. Run the clone from a parent folder you use for labs. If you prefer ZIPs, use **Code → Download ZIP** on the relevant GitHub repositories, extract into sibling folders, and open your shell in the Engineering folder. For Route B, use the extracted Developer path when setting SOURCE_DIR.

**Either shell**

```text
git clone https://github.com/practical-it-community/cloud-hopper-cloud-engineering.git
cd cloud-hopper-cloud-engineering
az version
kubectl version --client
az account show --query '{name:name,id:id}' -o table
```

If Azure CLI has no active session, sign in with az login. If the listed subscription is wrong, select the approved lab subscription with az account set --subscription and verify it again. Use a disposable group, check regional compute quota and policy tags, and confirm you can create resources and assign scoped pull roles. For Route B, also check that your account can run ACR Tasks. Review the cost of AKS node compute and the optional public endpoint resources.

These first variables describe **only the Engineering resource group**. Set the registry variables inside your chosen route.

**Bash**

```bash
ENGINEERING_RG='<new engineering resource group>'
REGION='eastus'
```

**PowerShell**

```powershell
$ENGINEERING_RG = '<new engineering resource group>'
$REGION = 'eastus'
```

Run the first command and confirm it returns false before creating the group. Apply the tags required in your sandbox.

```text
az group exists -n "$ENGINEERING_RG"
az group create -n "$ENGINEERING_RG" -l "$REGION" --tags project=cloud-hopper purpose=lab
```

## 1. Select or build the image

### Route A — Reuse the Developer registry and digest

**What and why.** Use the exact artifact you validated in the Developer lab. A tag such as 0.1.1 can be moved to another image. Using the recorded digest lets you compare ACI and AKS without introducing a rebuild. Enter the existing registry's short resource name and the full recorded digest. Verify it exists before proceeding. If it is unavailable, switch to Route B.

**Bash**

```bash
ACR='<existing Developer ACR resource name>'
DIGEST='<recorded sha256 digest>'
```

**PowerShell**

```powershell
$ACR = '<existing Developer ACR resource name>'
$DIGEST = '<recorded sha256 digest>'
```

**Either shell**

```text
az acr show -n "$ACR" --query '{group:resourceGroup,sku:sku.name,mode:roleAssignmentMode}' -o table
az acr repository show -n "$ACR" --image "cloud-hopper@$DIGEST" --query digest -o tsv
```

Expect the Developer resource group, registry-level RBAC, and the same digest you supplied. The ACI exercise changes the registry tier for its managed-identity pull. Reuse only a dedicated lab registry whose owner approves that change, or use Route B.

### Route B — Build from source in a new Engineering registry

**What and why.** Create a dedicated ACR in the Engineering group and use ACR Tasks to build remotely. This route needs the Developer source checkout, no previous Azure resources, and no local Docker engine. The registry starts on Basic with its admin account disabled. Registry-level RBAC lets the ACI and AKS exercises grant AcrPull to their separate runtime identities.

From the Engineering checkout, clone the Developer source beside it. If you already extracted the ZIP, skip the clone and set SOURCE_DIR to the folder containing the Dockerfile. Review the build context and .dockerignore before submitting it.

```text
git clone https://github.com/practical-it-community/cloud-hopper-developer.git ../cloud-hopper-developer
```

**Bash**

```bash
ACR='<new globally unique lowercase alphanumeric name>'
SOURCE_DIR='../cloud-hopper-developer'
az acr create -g "$ENGINEERING_RG" -n "$ACR" --sku Basic --admin-enabled false --role-assignment-mode rbac &&
az acr build -r "$ACR" -t cloud-hopper:engineering-lab --platform linux/amd64 "$SOURCE_DIR" &&
DIGEST=$(az acr repository show -n "$ACR" --image cloud-hopper:engineering-lab --query digest -o tsv)
```

**PowerShell**

```powershell
$ACR = '<new globally unique lowercase alphanumeric name>'
$SOURCE_DIR = '../cloud-hopper-developer'
az acr create -g "$ENGINEERING_RG" -n "$ACR" --sku Basic --admin-enabled false --role-assignment-mode rbac
if ($LASTEXITCODE -ne 0) { throw 'Registry creation failed' }
az acr build -r "$ACR" -t cloud-hopper:engineering-lab --platform linux/amd64 "$SOURCE_DIR"
if ($LASTEXITCODE -ne 0) { throw 'ACR build failed' }
$DIGEST = az acr repository show -n "$ACR" --image cloud-hopper:engineering-lab --query digest -o tsv
if ($LASTEXITCODE -ne 0 -or !$DIGEST) { throw 'Could not resolve the built image digest' }
```

Check the build completed and record its digest. The new digest may differ from the Developer lab's image. Use the same new digest for the rest of this lab.

### Checkpoint — both routes rejoin here

**What and why.** Resolve the registry resource ID for Azure role assignments and the registry login server for the immutable image reference. These are different identifiers. A successful lookup proves the image exists and that your operator identity can inspect it. The next steps will grant pull access to the runtime identities.

**Bash**

```bash
unset IMAGE
if [[ "$DIGEST" =~ ^sha256:[a-f0-9]{64}$ ]] &&
   SERVER=$(az acr show -n "$ACR" --query loginServer -o tsv) &&
   ACR_ID=$(az acr show -n "$ACR" --query id -o tsv) &&
   az acr repository show -n "$ACR" --image "cloud-hopper@$DIGEST" --query digest -o tsv &&
   [[ -n "$SERVER" && -n "$ACR_ID" ]]; then
  IMAGE="$SERVER/cloud-hopper@$DIGEST"
  printf '%s\n' "$IMAGE"
else
  printf '%s\n' 'Stop: verify the registry and image digest before continuing.' >&2
fi
```

**PowerShell**

```powershell
Remove-Variable IMAGE -ErrorAction SilentlyContinue
if ($DIGEST -notmatch '^sha256:[a-f0-9]{64}$') { throw 'Expected a full sha256 digest' }
$SERVER = az acr show -n "$ACR" --query loginServer -o tsv
if ($LASTEXITCODE -ne 0 -or !$SERVER) { throw 'Could not resolve the registry login server' }
$ACR_ID = az acr show -n "$ACR" --query id -o tsv
if ($LASTEXITCODE -ne 0 -or !$ACR_ID) { throw 'Could not resolve the registry resource ID' }
az acr repository show -n "$ACR" --image "cloud-hopper@$DIGEST" --query digest -o tsv
if ($LASTEXITCODE -ne 0) { throw 'This digest was not found in the registry' }
$IMAGE = "$SERVER/cloud-hopper@$DIGEST"
$IMAGE
```

Continue when IMAGE prints as a registry hostname followed by /cloud-hopper@sha256: and the full digest. Keep ENGINEERING_RG, REGION, ACR, ACR_ID, and IMAGE available in this session.

## Architecture walkthrough

Use the first two maps to locate resources for your chosen route. The remaining views explain the shared traffic and identity patterns. Repeated resource names refer to the same logical resource within the view.

### Route A topology — reuse the Developer registry

The map shows the reuse path. With a new registry, ACR sits in the Engineering resource group. The Developer group and its ACA app are optional for the standalone ACI and AKS exercises.

![Azure subscription with Developer and Engineering resource groups plus the AKS-managed node resource group. The map shows public ACA ingress, shared ACR, an isolated ACI container group and identity, AKS control plane, system node pool and Kubernetes workload.](engineering-deployment.png)

Locate the Developer group for the shared registry and public Container Apps baseline. The Engineering group holds the ACI group, its user-assigned pull identity, and the AKS cluster. AKS creates an associated node resource group for infrastructure such as the system pool’s VM scale set. In Kubernetes, examine the workload namespace, Deployment, pods, and the ClusterIP Service in the follow-on manifest. ACI and the AKS kubelet use separate identities to pull the same ACR image. The player reaches ACA over HTTPS. The operator reaches the ACI management surface and uses kubectl for the AKS workload. The lab uses an internal Service rather than public AKS application ingress.

### Route B topology — build in the Engineering group

![Standalone Engineering deployment and registry pull paths](engineering-standalone.png)

On this route, the Engineering group owns ACR, ACI, the ACI pull identity, and the AKS cluster resource. Azure places the AKS node infrastructure in the associated managed node resource group. The Developer group and ACA remain optional.

### System context

![Public web: ACR image digest → Deploy to → Container Apps → Public HTTPS → Player browser; Isolated execution: ACR image digest → Deploy to → Container Instances → Check startup → NGINX container; Orchestration: ACR image digest → Deploy to → AKS → Schedule workload → Cloud Hopper pods](engineering-context.png)

Keep the digest fixed so the comparison isolates the hosting choices.

Container Apps remains the public web baseline. ACI answers whether an isolated container group can pull and launch the artifact. AKS adds Kubernetes scheduling, readiness, and service routing. Reusing one content digest lets you explain the result in terms of platform configuration, identity, and how you tested it.

### Resource topology

![Shared baseline: Developer resource group → Contains → ACR registry + image → Pulled by → ACA revision; Engineering: Engineering resource group → Contains → ACI container group → Runs → NGINX container; Engineering: Engineering resource group → Contains → AKS cluster → Manages → System node pool; Workload: AKS namespace → Contains → Deployment + Service → Deployment manages → Cloud Hopper pods](engineering-resources.png)

The registry is shared. ACI and AKS are deployed in the engineering resource group.

ACR and the ACA baseline carry over from the Developer lab. The engineering group adds an ACI container group and an AKS cluster. Azure places AKS-managed node infrastructure in its associated node resource group. Kubernetes objects live inside the cluster: the Deployment manages replicas in the lab namespace, and the ClusterIP Service selects ready pod endpoints. That Service and the two-replica deployment are the follow-on manifest exercise. The observed smoke test proved a smaller rollout and in-pod health response.

### Network paths

![Public: Player browser → HTTPS :443 → ACA external ingress → Target :80 → NGINX; Isolated: az container exec → Open shell → ACI container → Loopback HTTP :80 → NGINX; Port-forward: Local browser → HTTP 127.0.0.1:8082 → kubectl tunnel → Forward to :80 → Selected pod; In-cluster: Test pod → Service DNS + HTTP :80 → ClusterIP Service → Route to ready endpoint → Cloud Hopper pod; Registry: ACI or AKS node → HTTPS image pull → ACR registry endpoint](engineering-network.png)

Each lane shows a different reachability test.

ACA has the public HTTPS endpoint. The ACI lab requested no public IP. Its shell opens through the Azure exec operation, and the loopback HTTP probe is a proposed check whose result was unverified. For AKS, kubectl port-forward uses an authenticated connection through the Kubernetes API and forwards to a selected pod. It does not test ClusterIP load balancing. A request from inside the cluster to the Service DNS name exercises DNS and Service routing separately. No AKS public ingress is used by the lab workload. The registry pulls are outbound HTTPS operations, separate from application traffic.

### Identity and access

![ACI pull: ACI runtime → Uses attached identity → User-assigned principal → Registry AcrPull → Azure Container Registry; AKS pull: AKS node kubelet → Uses node identity → Kubelet principal → Registry AcrPull → Azure Container Registry; Verified probe: GitHub Actions → Request OIDC token → GitHub token issuer; Follow-on design: GitHub Actions → Federate via OIDC → Microsoft Entra ID → Scoped Azure access → Deployment operation](engineering-identity.png)

Build and deployment authority are separate from registry pull access.

ACI uses its attached user-assigned identity for the registry pull. AKS uses its kubelet identity, separate from the AKS control-plane identity and from any identity used by code inside a pod. Each pull principal gets registry-scoped AcrPull in the lab's RBAC mode. GitHub OIDC is a different path: the verified run obtained and inspected a GitHub-issued token. Entra token exchange, the scoped deployment action, and rollback remain follow-on exercises. Keep the federated deployment principal separate from the runtime pull principals.

- [ACI registry authentication](https://learn.microsoft.com/azure/container-instances/using-azure-container-registry-mi)

- [AKS and ACR integration](https://learn.microsoft.com/azure/aks/cluster-container-registry-integration)

- [Kubernetes port forwarding](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)


## 2. Run the container in ACI

Azure Container Instances (ACI) starts a container group without a cluster to manage. For this lab it answers a narrower question than the ACA demo: can Azure pull and start the private image in a short-lived workload with no public endpoint? A managed identity is the workload’s Entra identity. ACI uses the identity you select for its registry pull, and registry-scoped RBAC grants pull access in the mode used here. A dedicated identity makes ownership and revocation specific to this workload.

**Consider:** The lab temporarily moved ACR to Premium for this setup. Include registry and networking requirements when comparing costs. A Running group and an NGINX startup log are separate observations from an HTTP response. Which result would you require before relying on ACI for a task?

The lab used an approved temporary upgrade of its dedicated registry from Basic to Premium for the managed-identity ACI pull. Review the Microsoft walkthrough for your registry networking mode and trusted-service requirements before making that change. The lab group had no public IP or DNS label. The role assignment below assumes the same registry-level RBAC setup as the Developer tutorial.

**Bash**

    ACI='cloud-hopper-aci'
    ACI_IDENTITY='cloud-hopper-aci-pull'

    az acr update -n "$ACR" --sku Premium
    az identity create -g "$ENGINEERING_RG" -n "$ACI_IDENTITY"
    ACI_ID=$(az identity show -g "$ENGINEERING_RG" -n "$ACI_IDENTITY" --query id -o tsv)
    ACI_PRINCIPAL=$(az identity show -g "$ENGINEERING_RG" -n "$ACI_IDENTITY" --query principalId -o tsv)
    az role assignment create --assignee-object-id "$ACI_PRINCIPAL" \
      --assignee-principal-type ServicePrincipal --role AcrPull --scope "$ACR_ID"

**PowerShell**

    $ACI = 'cloud-hopper-aci'
    $ACI_IDENTITY = 'cloud-hopper-aci-pull'

    az acr update -n "$ACR" --sku Premium
    az identity create -g "$ENGINEERING_RG" -n "$ACI_IDENTITY"
    $ACI_ID = (az identity show -g "$ENGINEERING_RG" -n "$ACI_IDENTITY" --query id -o tsv)
    $ACI_PRINCIPAL = (az identity show -g "$ENGINEERING_RG" -n "$ACI_IDENTITY" --query principalId -o tsv)
    az role assignment create --assignee-object-id "$ACI_PRINCIPAL" --assignee-principal-type ServicePrincipal --role AcrPull --scope "$ACR_ID"

Allow the role assignment to propagate. Create the container group without requesting an address or public ports.

**Bash**

    az container create -g "$ENGINEERING_RG" -n "$ACI" --image "$IMAGE" \
      --os-type Linux --cpu 1 --memory 1 \
      --assign-identity "$ACI_ID" --acr-identity "$ACI_ID"
    az container show -g "$ENGINEERING_RG" -n "$ACI" \
      --query '{provisioning:provisioningState,state:instanceView.state,ip:ipAddress.ip}' -o table
    az container logs -g "$ENGINEERING_RG" -n "$ACI"

**PowerShell**

    az container create -g "$ENGINEERING_RG" -n "$ACI" --image "$IMAGE" --os-type Linux --cpu 1 --memory 1 --assign-identity "$ACI_ID" --acr-identity "$ACI_ID"
    az container show -g "$ENGINEERING_RG" -n "$ACI" --query '{provisioning:provisioningState,state:instanceView.state,ip:ipAddress.ip}' -o table
    az container logs -g "$ENGINEERING_RG" -n "$ACI"

The lab reached Succeeded / Running, and NGINX logged its startup. Check an internal request separately. Start an interactive shell, run the check inside it, and exit when done.

**Bash**

    az container exec -g "$ENGINEERING_RG" -n "$ACI" --exec-command /bin/sh

**PowerShell**

    az container exec -g "$ENGINEERING_RG" -n "$ACI" --exec-command /bin/sh

**Inside the Linux container**

    wget -qO- http://127.0.0.1/healthz
    exit

Expect ok. The internal HTTP result remained unverified in the recorded ACI run. If the group stays in Waiting, look at the container-level event messages before retrying. A failed pull points you toward image reference, identity propagation, registry networking, or role scope. When done, stop ACI and verify its state. Restore the original registry tier only if you changed it for the lab and confirmed that dependent workloads need no Premium features.

**Bash**

    az container stop -g "$ENGINEERING_RG" -n "$ACI"
    az container show -g "$ENGINEERING_RG" -n "$ACI" --query instanceView.state -o tsv
    az acr update -n "$ACR" --sku Basic

**PowerShell**

    az container stop -g "$ENGINEERING_RG" -n "$ACI"
    az container show -g "$ENGINEERING_RG" -n "$ACI" --query instanceView.state -o tsv
    az acr update -n "$ACR" --sku Basic

If your dedicated registry started on Basic and no dependent workloads need Premium, restore Basic separately.

```text
az acr update -n "$ACR" --sku Basic
```

## 3. Provision AKS and fix the node-pool policy failure

Azure Kubernetes Service (AKS) manages the Kubernetes control plane. In this lab, you still provision a node pool and own Kubernetes workload configuration, access, and operations. Kubernetes is worth considering when you need its APIs and controls and have a team equipped to support them. The *kubelet identity* is the node-side identity used here to pull the image. It needs registry pull access before the container can start. It is separate from both the cluster’s control-plane identity and any identity the app may use after startup.

**Consider:** A policy can evaluate Azure resources created on your behalf, such as the VM scale set behind the node pool. Putting a required tag on the cluster resource alone did not satisfy the policy in this lab. When provisioning fails, identify which resource was denied before changing its configuration.

The verified run used East US, the Free tier, and two Standard_D4s_v5 system nodes. Check regional availability and quota before choosing those values. In our first attempt, an inherited policy denied the underlying VM scale set because the node pool lacked the required CreatedBy tag. Apply your approved tag values to both the cluster and the system pool.

**Bash**

    AKS='cloud-hopper-aks'
    CREATED_BY='<approved CreatedBy value>'
    az aks create -g "$ENGINEERING_RG" -n "$AKS" -l "$REGION" \
      --tier free --node-count 2 --node-vm-size Standard_D4s_v5 \
      --enable-managed-identity --generate-ssh-keys \
      --tags "CreatedBy=$CREATED_BY" --nodepool-tags "CreatedBy=$CREATED_BY"
    az aks show -g "$ENGINEERING_RG" -n "$AKS" --query provisioningState -o tsv

    KUBELET=$(az aks show -g "$ENGINEERING_RG" -n "$AKS" \
      --query identityProfile.kubeletidentity.objectId -o tsv)
    az role assignment create --assignee-object-id "$KUBELET" \
      --assignee-principal-type ServicePrincipal --role AcrPull --scope "$ACR_ID"

    KUBECONFIG_LAB="$(mktemp -d)/config"
    az aks get-credentials -g "$ENGINEERING_RG" -n "$AKS" --file "$KUBECONFIG_LAB"
    export KUBECONFIG="$KUBECONFIG_LAB"
    kubectl config current-context
    kubectl get nodes

**PowerShell**

    $AKS = 'cloud-hopper-aks'
    $CREATED_BY = '<approved CreatedBy value>'
    az aks create -g "$ENGINEERING_RG" -n "$AKS" -l "$REGION" --tier free --node-count 2 --node-vm-size Standard_D4s_v5 --enable-managed-identity --generate-ssh-keys --tags "CreatedBy=$CREATED_BY" --nodepool-tags "CreatedBy=$CREATED_BY"
    az aks show -g "$ENGINEERING_RG" -n "$AKS" --query provisioningState -o tsv

    $KUBELET = (az aks show -g "$ENGINEERING_RG" -n "$AKS" --query identityProfile.kubeletidentity.objectId -o tsv)
    az role assignment create --assignee-object-id "$KUBELET" --assignee-principal-type ServicePrincipal --role AcrPull --scope "$ACR_ID"

    $KUBECONFIG_LAB = Join-Path ([IO.Path]::GetTempPath()) ("cloud-hopper-" + [guid]::NewGuid() + ".kubeconfig")
    az aks get-credentials -g "$ENGINEERING_RG" -n "$AKS" --file "$KUBECONFIG_LAB"
    $env:KUBECONFIG = $KUBECONFIG_LAB
    kubectl config current-context
    kubectl get nodes

Expect Succeeded and two Ready nodes. Verify the context before touching a workload. If the cluster creation is denied, inspect the policy assignment and evaluated resource, especially the managed node resource group. If pods later show ImagePullBackOff, inspect the pod events and verify the pull role is assigned to the kubelet identity at the registry scope.

## 4. Run an isolated AKS smoke test

Start a single Pod named **cloud-hopper-smoke**. This verifies that AKS can pull the image and start NGINX before you create the Deployment and Services. The smoke Pod has its own label, so it stays out of the game Services in Step 5.

**Bash**

```bash
NS='cloud-hopper-lab'
```

**PowerShell**

```powershell
$NS = 'cloud-hopper-lab'
```

**Either shell**

```text
kubectl create namespace "$NS"
kubectl -n "$NS" run cloud-hopper-smoke --image="$IMAGE" --restart=Never --labels=app=cloud-hopper-smoke
kubectl -n "$NS" wait --for=condition=Ready pod/cloud-hopper-smoke --timeout=180s
kubectl -n "$NS" exec pod/cloud-hopper-smoke -- wget -qO- http://127.0.0.1/healthz
```

If the lab namespace already exists, skip its creation. Expect **ok** before continuing. If the Pod is Ready but NGINX is still starting, retry the health request. If it keeps failing, inspect the Pod events and container logs. Once the check succeeds, remove the temporary Pod.

```text
kubectl -n "$NS" delete pod cloud-hopper-smoke
```

## 5. Extend the smoke test into a two-replica service

A Deployment declares the desired replicas and pod template. A Service provides a stable internal address for matching pods. Readiness determines whether a pod is eligible for Service traffic. Liveness can trigger a restart when its configured probe fails. Requests help the scheduler place pods. Limits cap resource usage. These controls help you express operational expectations, and each needs thresholds that fit the workload.

**Predict before you run:** If one replica fails readiness, what happens to that replica’s Service traffic? Check the EndpointSlices and pod conditions. Then compare port-forwarding to the test from inside the cluster. They exercise different paths. Two replicas alone do not establish a recovery target or guarantee placement across failure domains.

The companion manifest creates a Deployment with two replicas, one container named **web** per pod, readiness and liveness probes, and a ClusterIP Service. Substitute the verified image digest before applying it.

**If you ran an earlier version of this lab**, check whether a Deployment named cloud-hopper already exists and which containers it defines.

```text
kubectl -n "$NS" get deployment cloud-hopper -o jsonpath='{.spec.template.spec.containers[*].name}'
```

A fresh run should report NotFound before applying the manifest. An existing **web** container by itself is compatible with the manifest. If the dedicated lab Deployment has only the legacy **cloud-hopper** container, remove that smoke-test Deployment before applying the manifest. This briefly interrupts any traffic to that Deployment. If both names appear, the old imperative Deployment and the new manifest were merged by container name. Both NGINX containers then try to bind port 80 in the same pod, leaving the Service with no ready endpoints.

To repair an already merged Deployment in place, run **kubectl -n "$NS" edit deployment cloud-hopper**, remove only the container entry named **cloud-hopper** under spec.template.spec.containers, retain **web** and its probes, then save and close the editor. Check the rollout and confirm each game pod shows **1/1 Ready**. If an existing Service is still unreachable, check that its EndpointSlice has ready endpoints before investigating Azure networking.


**Bash**

    MANIFEST=$(mktemp)
    sed "s|REPLACE_WITH_APPROVED_ACR_IMAGE_DIGEST|$IMAGE|" k8s/deployment.yaml > "$MANIFEST"
    kubectl -n "$NS" apply --dry-run=server -f "$MANIFEST"
    kubectl -n "$NS" apply -f "$MANIFEST"
    kubectl -n "$NS" rollout status deployment/cloud-hopper --timeout=180s
    kubectl -n "$NS" get deployment,pods,svc
    kubectl -n "$NS" get endpointslices -l kubernetes.io/service-name=cloud-hopper
    kubectl -n "$NS" port-forward svc/cloud-hopper 8082:80

**PowerShell**

    $MANIFEST = (New-TemporaryFile).FullName
    (Get-Content -Raw -LiteralPath k8s/deployment.yaml).Replace("REPLACE_WITH_APPROVED_ACR_IMAGE_DIGEST", $IMAGE) |
        Set-Content -LiteralPath $MANIFEST -Encoding utf8NoBOM
    kubectl -n "$NS" apply --dry-run=server -f "$MANIFEST"
    kubectl -n "$NS" apply -f "$MANIFEST"
    kubectl -n "$NS" rollout status deployment/cloud-hopper --timeout=180s
    kubectl -n "$NS" get deployment,pods,svc
    kubectl -n "$NS" get endpointslices -l kubernetes.io/service-name=cloud-hopper
    kubectl -n "$NS" port-forward svc/cloud-hopper 8082:80

### Play through a temporary tunnel to one AKS pod

**What we are doing and why.** The game runs on an AKS pod in Azure. The ClusterIP Service is reachable inside the cluster. To check from your laptop that a pod can serve the game before you add public ingress, run a temporary port-forward. The local kubectl process listens on your laptop at 127.0.0.1:8082. It uses your authenticated Kubernetes API connection to forward traffic to port 80 on one pod selected by the Service.

1. **Terminal 1 on your laptop.** The last command in the block above starts the tunnel. Wait for **Forwarding from 127.0.0.1:8082 -> 80** and leave that terminal running. If you deployed from Azure Cloud Shell or a remote terminal, open a local terminal on the machine running your browser. Set up kubectl for the same AKS cluster and verify its context, then start the tunnel there. Cloud Shell's loopback address belongs to Cloud Shell.

   ```text
   kubectl config current-context
   kubectl -n cloud-hopper-lab port-forward svc/cloud-hopper 8082:80
   ```

2. **Terminal 2 on the same laptop.** Check the health endpoint while Terminal 1 is still running. Expect **ok**.

   Bash:

   ```bash
   curl -fsS http://127.0.0.1:8082/healthz
   ```

   PowerShell on Windows:

   ```powershell
   curl.exe -fsS http://127.0.0.1:8082/healthz
   ```

3. **Browser on the same laptop.** Open [http://127.0.0.1:8082/](http://127.0.0.1:8082/) and play a round of Cloud Hopper. Press Ctrl+C in Terminal 1 when finished. If the selected pod restarts and the tunnel ends, run the port-forward again.

**What this proves.** A health response and a playable game confirm that the selected pod serves both the health endpoint and the browser assets through the tunnel. Check the Deployment separately for two ready replicas and use EndpointSlices to inspect which pods are eligible for Service traffic. To check in-cluster DNS and the ClusterIP request path, run the following from either shell. One request exercises the Service path to a backing pod. The next section adds a public hostname for other players.

```text
kubectl -n cloud-hopper-lab exec deployment/cloud-hopper -- wget -qO- http://cloud-hopper/healthz
```

The repaired two-replica deployment rolled out successfully. Both public Service endpoints became Ready, and the lab public IP and DNS name returned HTTP 200 on the health route.

[Kubernetes port-forward reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)

## Publish the AKS game on a public hostname

After the AKS rollout, use port-forwarding as a diagnostic, then choose **one** public path below. Each path ends with a browser-playable address that resolves on the public internet. The lab deploys an anonymous static game. Keep credentials and private data out of the image and use a disposable subscription or sandbox.

| Path | Public URL | Choose it when | Design boundary |
| --- | --- | --- | --- |
| Good — AKS Standard Load Balancer | Azure Public IP DNS name over HTTP | You need the simplest public endpoint for a short demo | Layer 4 forwarding. The Service and load balancer do not terminate TLS or route by HTTP path. |
| Better — Application Gateway v2 | Azure Public IP DNS name over HTTP in this lab | You need a regional Layer 7 entry point, centralized routing and an internal AKS backend | Standard_v2 for the lab. Use an owned domain and certificate for HTTPS. Evaluate WAF_v2 if you need inspection. |
| Best fit for global delivery — Azure Front Door | Azure-generated endpoint over HTTPS | You need a global edge, managed public TLS, or a path to multi-region delivery | Standard in this lab. The origin remains publicly reachable over HTTP. Use HTTPS to the origin and restrict origin access before using this pattern for production. |

“Best” depends on the requirement. Front Door adds cost and global edge features. An Application Gateway is often the better fit when the workload and audience are regional, and a public load balancer is the quickest test for a disposable demo. Azure Front Door and Application Gateway can be layered when both global edge and regional ingress are needed.

### Before exposing the workload

Finish the AKS deployment and check that the cloud-hopper pods are Ready. These commands assume the namespace and labels from the Engineering lab. Keep the existing ClusterIP Service for internal access. Commands labeled **Either shell** work in Bash or PowerShell 7.4+. Run the matching variable block and use the same shell session throughout.

**Either shell**

```text
kubectl config current-context
kubectl -n cloud-hopper-lab get pods -l app=cloud-hopper
kubectl -n cloud-hopper-lab get svc cloud-hopper
az account show --query '{name:name,id:id}' -o table
```

The operator needs permission to create the Azure networking resources for the selected path and apply Services in the lab namespace. The AKS cluster identity reconciles load balancer resources. The kubelet identity still pulls the pinned image from ACR. These responsibilities are separate from public HTTP access.

### Good — public AKS load balancer

**Use HTTP on port 80.** Paste the full URL, including http://, directly into the browser address bar. A bare hostname may be tried as HTTPS. This lab Service has no HTTPS listener on port 443, so an https:// URL may time out even when the pods are ready. Verify the address bar still shows http://, then open the game and /healthz. If the browser requires HTTPS, use the Front Door exercise.

![Public load balancer data path](engineering-public-load-balancer.png)

**Trace the request.** Azure Public IP provides DNS, and the load balancer provides Layer 4 forwarding. Kubernetes needs ready endpoints behind the Service. If DNS resolves but the game fails, check the Service endpoints and load balancer health. The operator applies the Service, the AKS cluster identity reconciles Azure networking, and the kubelet identity pulls from ACR. Browser access is anonymous HTTP.

**Create the manifest in your Engineering checkout.** From the terminal you have been using for the lab, open the folder that contains both the k8s and labs directories. That is the Engineering repository root, typically named cloud-hopper-cloud-engineering. In VS Code, use **File → Open Folder** to open that folder. In Explorer, select **New File** at the root, enter **cloud-hopper-public.yaml**, and paste the YAML below. This is a new lab file you create. Leave k8s/deployment.yaml in place so the existing ClusterIP Service remains available.

Before saving, replace REPLACE-WITH-UNIQUE-LABEL with a lowercase DNS label unique in your Azure region, such as cloud-hopper-mk-4827 if available. Leave the indentation, namespace, selector, and port settings as shown. The new LoadBalancer Service selects the existing game pods and gives them a separate public frontend.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cloud-hopper-public
  namespace: cloud-hopper-lab
  annotations:
    service.beta.kubernetes.io/azure-dns-label-name: REPLACE-WITH-UNIQUE-LABEL
spec:
  type: LoadBalancer
  selector:
    app: cloud-hopper
  ports:
    - name: http
      port: 80
      targetPort: 80
```

Save the file, then return to the terminal at the Engineering repository root. If kubectl says the file does not exist, confirm the editor saved it as cloud-hopper-public.yaml and that you are running the command from the same folder. The dry run validates the manifest against the cluster before creating the public Service.

**Either shell**

```text
kubectl apply -f cloud-hopper-public.yaml --dry-run=server
kubectl apply -f cloud-hopper-public.yaml
kubectl -n cloud-hopper-lab get svc cloud-hopper-public -w
```

Press Ctrl+C when an external IP appears. In Azure Portal, open the AKS cluster's managed node resource group. Find the Public IP resource with that address and copy its DNS name. Alternatively, run the first command below, then replace the placeholder in the assignment with its output and list the Public IP resources. Match the IP explicitly.

```text
az aks show -g "$ENGINEERING_RG" -n "$AKS" --query nodeResourceGroup -o tsv
```

**Bash**

```bash
NODE_RG='<AKS node resource group>'
```

**PowerShell**

```powershell
$NODE_RG = '<AKS node resource group>'
```

**Either shell**

```text
az network public-ip list -g "$NODE_RG" --query '[].{ip:ipAddress,fqdn:dnsSettings.fqdn}' -o table
```

Open **http://YOUR-PUBLIC-IP-FQDN/** from a browser outside the cluster, then check **/healthz** and play a round. The HTTP-only endpoint is for the demo. The allocated IP and its DNS label are tied to the Public IP resource. Use a separately managed static IP and DNS record if you need endpoint stability across Service recreation.

### Better — regional Application Gateway with an internal AKS Service

**Use HTTP for the gateway lab.** Paste the full http:// URL into the browser. This gateway has an HTTP listener on port 80. An https:// URL may time out until you configure an HTTPS listener with a certificate that matches your domain.

![Regional Application Gateway data path](engineering-public-app-gateway.png)

**Trace the request.** The public IP leads to a gateway listener in its dedicated subnet. The gateway probes and forwards to the private frontend of the internal AKS Service. Check backend health to tell an operational public listener apart from a reachable backend. The operator needs gateway deployment and subnet-join permission. The AKS cluster identity reconciles the internal load balancer. Browser and backend traffic use HTTP in the lab. Configure TLS at the listener and HTTPS backend settings with certificate validation when both hops require encryption.

Use a public Application Gateway Standard_v2 frontend and an internal AKS load balancer as the gateway backend. This is an Azure-managed Layer 7 proxy with an explicitly configured backend pool. It works without installing a Kubernetes ingress controller. For a larger Kubernetes estate, evaluate Application Gateway for Containers with Gateway API, or an ingress controller appropriate to your platform. Those use Kubernetes resources for routing and have their own prerequisites. The steps here use classic Application Gateway v2.

**Create a second manifest.** In the same Engineering repository root, create **cloud-hopper-internal.yaml** in VS Code and paste the complete YAML below. Save the file. This is a separate Service for Application Gateway's private backend. You can create it even if you skipped the public load balancer exercise. The internal annotation asks AKS to allocate a private frontend rather than a public IP.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cloud-hopper-internal
  namespace: cloud-hopper-lab
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-internal: "true"
spec:
  type: LoadBalancer
  selector:
    app: cloud-hopper
  ports:
    - name: http
      port: 80
      targetPort: 80
```

Return to the terminal at the repository root. The dry run validates the manifest against the cluster before you create the Service.

**Either shell**

```text
kubectl apply -f cloud-hopper-internal.yaml --dry-run=server
kubectl apply -f cloud-hopper-internal.yaml
kubectl -n cloud-hopper-lab get svc cloud-hopper-internal -w
```

#### 1. Identify the private backend IP

When the **cloud-hopper-internal** Service gets an address, press Ctrl+C to exit the watch. Kubernetes calls this column **EXTERNAL-IP** even for an internal load balancer. Because the Service has the internal load balancer annotation, this address is private. AKS allocates it when you apply the manifest. Use it as the Application Gateway backend. Leave it assigned to the Service.

```text
kubectl -n cloud-hopper-lab get svc cloud-hopper-internal -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

If the output is empty, wait for the IP or inspect kubectl describe svc -n cloud-hopper-lab cloud-hopper-internal before proceeding.

#### 2. Reuse the AKS VNet and create a dedicated gateway subnet

The lab **reuses the VNet that contains the AKS internal load balancer**. It **creates a new subnet in that VNet** for Application Gateway. If your network team already reserved an empty dedicated Application Gateway subnet in that VNet, reuse it and skip subnet creation. The existing AKS node subnet stays in use by AKS.

Use the cluster's node pool subnet to identify the VNet and the resource group that owns it. With this lab's default AKS-created networking, start in the managed node resource group shown below. With a bring-your-own VNet, use the group that owns the VNet.

```text
az aks show -g "$ENGINEERING_RG" -n "$AKS" --query nodeResourceGroup -o tsv
az aks nodepool list -g "$ENGINEERING_RG" --cluster-name "$AKS" --query '[].{pool:name,subnet:vnetSubnetId}' -o table
```

If the subnet column is empty on an AKS-managed network, open the managed node resource group in Azure Portal and inspect the AKS VNet. Confirm the AKS node subnet there. In the usual single-subnet lab layout, the internal Service is placed on the cluster's default subnet. The Application Gateway goes in a separate subnet in the same VNet. Request an approved, unused CIDR inside the VNet address space, with no overlap with any existing subnet. Microsoft recommends a /24 for Application Gateway v2 to allow room for scaling. If the VNet lacks sufficient space or Azure Policy blocks adding a subnet, stop here and use the public load balancer path until your lab network is approved.

**Bash**

```bash
VNET_RG='<resource group that owns the AKS VNet>'
VNET_NAME='<existing AKS VNet name>'
GW_SUBNET_NAME='appgw-lab-subnet'
GW_SUBNET_PREFIX='<approved unused CIDR in the AKS VNet>'
GW_DNS_LABEL='<unique regional public DNS label>'
```

**PowerShell**

```powershell
$VNET_RG = '<resource group that owns the AKS VNet>'
$VNET_NAME = '<existing AKS VNet name>'
$GW_SUBNET_NAME = 'appgw-lab-subnet'
$GW_SUBNET_PREFIX = '<approved unused CIDR in the AKS VNet>'
$GW_DNS_LABEL = '<unique regional public DNS label>'
```

If reusing a precreated gateway subnet, set GW_SUBNET_NAME to its actual name. GW_SUBNET_PREFIX is only needed when creating the subnet. Verify that any reused subnet is dedicated to classic Application Gateway, has no conflicting delegation, and has enough free addresses. A subnet named `aks-appgateway` may already be delegated to a different service.

**Either shell — inspect the address space and existing subnets**

```text
az network vnet show -g "$VNET_RG" -n "$VNET_NAME" --query '{location:location,addressSpace:addressSpace.addressPrefixes}' -o json
az network vnet subnet list -g "$VNET_RG" --vnet-name "$VNET_NAME" --query '[].{name:name,prefix:addressPrefix,prefixes:addressPrefixes,delegations:delegations[].serviceName}' -o json
```

**Either shell — create the dedicated subnet if needed**

```text
az network vnet subnet create -g "$VNET_RG" --vnet-name "$VNET_NAME" -n "$GW_SUBNET_NAME" --address-prefixes "$GW_SUBNET_PREFIX"
```

#### 3. Resolve the inputs and create the gateway frontend

Resolve GW_SUBNET_ID from the subnet you just created or selected. Resolve ILB_IP from the Kubernetes Service. Both are outputs of existing resources by this point. The next Azure commands create a **new** Standard public IP named **hopper-gw-ip** and a **new** Application Gateway named **hopper-gateway** in the Engineering resource group. Azure assigns the public IP address and publishes its DNS name. The gateway uses that public IP for the listener and the separate ILB_IP for its backend. Keep REGION aligned with the VNet's Azure region.

**Bash**

```bash
GW_SUBNET_ID=$(az network vnet subnet show -g "$VNET_RG" --vnet-name "$VNET_NAME" -n "$GW_SUBNET_NAME" --query id -o tsv)
ILB_IP=$(kubectl -n cloud-hopper-lab get svc cloud-hopper-internal -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
printf 'Gateway subnet: %s\nPrivate backend: %s\n' "$GW_SUBNET_ID" "$ILB_IP"
```

**PowerShell**

```powershell
$GW_SUBNET_ID = az network vnet subnet show -g "$VNET_RG" --vnet-name "$VNET_NAME" -n "$GW_SUBNET_NAME" --query id -o tsv
$ILB_IP = kubectl -n cloud-hopper-lab get svc cloud-hopper-internal -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
"Gateway subnet: $GW_SUBNET_ID"
"Private backend: $ILB_IP"
```

Continue only after the first value is the full resource ID of the dedicated gateway subnet and the second is the private frontend IP of cloud-hopper-internal. Confirm your lab identity can create the gateway and public IP and attach the selected subnet.

**Either shell**

```text
az network public-ip create -g "$ENGINEERING_RG" -n hopper-gw-ip -l "$REGION" --sku Standard --allocation-method Static --dns-name "$GW_DNS_LABEL"
az network application-gateway create -g "$ENGINEERING_RG" -n hopper-gateway -l "$REGION" --sku Standard_v2 --capacity 1 --subnet "$GW_SUBNET_ID" --public-ip-address hopper-gw-ip --frontend-port 80 --http-settings-port 80 --http-settings-protocol Http --servers "$ILB_IP" --priority 100
az network application-gateway show-backend-health -g "$ENGINEERING_RG" -n hopper-gateway -o json
az network public-ip show -g "$ENGINEERING_RG" -n hopper-gw-ip --query dnsSettings.fqdn -o tsv
```

Priority `100` gives the v2 routing rule an explicit evaluation order. If the CLI reports `The content for this response was already consumed`, check the Azure Activity Log for the gateway create operation to see the underlying error.

Wait until provisioning reports `Succeeded` and backend health reports `Healthy`. Then use `curl --fail` in Bash or `curl.exe --fail` in PowerShell to request `/healthz` (expect `ok`) and `/` (expect HTTP 200). Open **http://GATEWAY-FQDN/** and **/healthz** in your browser. If the backend is unhealthy, check Service endpoints and subnet-to-backend reachability. The gateway's default probe checks the application at the backend over HTTP. If the internal Service is recreated and its IP changes, update the gateway backend pool or reserve an approved static private IP for the Service design. For public production traffic, bind a certificate for your own DNS name and add an HTTPS listener. The default Azure DNS name does not provision that certificate.

### Best fit for global delivery — Azure Front Door

**Use HTTPS for the Front Door hostname.** Open https:// followed by the Front Door endpoint hostname. Use http:// for direct verification of the AKS origin only. TLS terminates at Front Door in this exercise, and the edge forwards to the origin over HTTP.

![Azure Front Door data path](engineering-public-front-door.png)

**Trace the request.** Front Door terminates browser TLS, selects the route and origin group, and forwards over HTTP to the AKS public load balancer. Compare origin and edge results to isolate routing, health-probe, and propagation problems. The operator configures the global profile, and AKS manages the origin load balancer. The lab origin is still publicly reachable. Production needs HTTPS plus origin access controls or a supported private origin design.

Use the public LoadBalancer Service from the Good path as the origin for this exercise. Deploy an Azure Front Door Standard profile, origin group, and route. Front Door provides the internet-resolvable HTTPS endpoint. The route redirects browser HTTP to HTTPS and forwards from the edge to the lab origin over HTTP. The HTTP-only hop and directly accessible origin make this a lab configuration. Use HTTPS to a certificate-valid origin and limit access to your Front Door instance for a production design. Where supported, Front Door Premium with Private Link to an internal load balancer via a Private Link Service removes the public origin requirement.

Run `az afd endpoint list -h` before creating resources. If the command is unavailable on Azure CLI 2.85.0 or newer, install the CDN extension with `az extension add --name cdn` and retry. If the shell cannot install it, switch to a workstation with the command available. Verify `http://ORIGIN_FQDN/healthz` returns `ok` before creating the profile.

**Bash**

```bash
AFD_ENDPOINT='<globally unique endpoint name>'
ORIGIN_FQDN='<public AKS load balancer DNS name without scheme>'
```

**PowerShell**

```powershell
$AFD_ENDPOINT = '<globally unique endpoint name>'
$ORIGIN_FQDN = '<public AKS load balancer DNS name without scheme>'
```

**Either shell**

```text
az afd profile create -g "$ENGINEERING_RG" --profile-name hopper-edge --sku Standard_AzureFrontDoor
az afd endpoint create -g "$ENGINEERING_RG" --profile-name hopper-edge --endpoint-name "$AFD_ENDPOINT" --enabled-state Enabled
az afd origin-group create -g "$ENGINEERING_RG" --profile-name hopper-edge --origin-group-name hopper-origins --probe-request-type GET --probe-protocol Http --probe-path /healthz --probe-interval-in-seconds 30 --sample-size 4 --successful-samples-required 3 --additional-latency-in-milliseconds 50
az afd origin create -g "$ENGINEERING_RG" --profile-name hopper-edge --origin-group-name hopper-origins --origin-name aks-origin --host-name "$ORIGIN_FQDN" --origin-host-header "$ORIGIN_FQDN" --http-port 80 --https-port 443 --priority 1 --weight 1000 --enabled-state Enabled
az afd route create -g "$ENGINEERING_RG" --profile-name hopper-edge --endpoint-name "$AFD_ENDPOINT" --route-name hopper-route --origin-group hopper-origins --patterns-to-match '/*' --supported-protocols Http Https --forwarding-protocol HttpOnly --https-redirect Enabled --link-to-default-domain Enabled
az afd endpoint show -g "$ENGINEERING_RG" --profile-name hopper-edge --endpoint-name "$AFD_ENDPOINT" --query hostName -o tsv
```

Check that `hopper-route` is enabled, matches `/*`, and links to the default endpoint domain. ARM provisioning and edge rollout are separate milestones. If the origin returns `ok` while the edge serves a Front Door 404, first check the endpoint hostname, route association, and deployment status. Allow time for global propagation and retry before recreating resources. Microsoft documents up to 15 minutes for one configuration change and about 30 minutes for back-to-back changes. Use actual HTTP responses as the pass criteria. Check HTTPS `/healthz` and `/` for HTTP 200, then check the HTTP response for a redirect to the HTTPS hostname. If the branded edge 404 persists, record the UTC request time and the `x-azure-ref` response header for Azure troubleshooting. [Microsoft Learn · Front Door FAQ](https://learn.microsoft.com/azure/frontdoor/front-door-faq). A 502 or 503 warrants checking origin health, host header, and forwarding protocol. Visit **https://FRONT-DOOR-FQDN/** and **/healthz**. Verify that HTTP redirects to HTTPS, the game plays, and the page and assets load from the Front Door hostname. With a single origin, Front Door gives you an edge endpoint. Regional failover requires additional healthy origins and a test of the routing policy. For production with public origins, use origin-side network controls and validate the Front Door instance ID at a Layer 7 component that can inspect the header.

### Verify and clean up

Test from a browser that has no active kubectl port-forward. Record the hostname, protocol, status of /healthz and game assets, and a successful game round. For HTTPS, verify the browser trusts the certificate. For regional or edge routing, also check backend health and consider what happens when the pods stop responding.

Remove the public entry point when done. For Front Door, delete the dedicated profile before deleting its origin Service. For Application Gateway, delete the dedicated gateway before its Public IP and the internal backend Service. Remove a dedicated subnet only after confirming no other resources use it. For the native load balancer, delete the public Service and verify Azure removed the associated frontend. Check your lab resource groups and cost after cleanup.

- [AKS public load balancer and DNS label](https://learn.microsoft.com/azure/aks/static-ip)
- [Application Gateway Azure CLI quickstart](https://learn.microsoft.com/azure/application-gateway/quick-create-cli)
- [Azure Front Door Azure CLI quickstart](https://learn.microsoft.com/azure/frontdoor/create-front-door-cli)
- [Secure Azure Front Door origins](https://learn.microsoft.com/azure/frontdoor/origin-security)

## 6. Verify CI and plan passwordless deployment

GitHub Actions OIDC and managed identity solve two different authentication problems. OIDC lets a GitHub job present a short-lived token to Azure under a federated trust whose issuer, audience, and subject match the workflow. The runtime’s managed identity pulls the image from ACR after deployment. Keeping those principals separate limits what each can do and helps you identify which trust to inspect when a deployment fails. A GitHub-issued token is one checkpoint. Successful exchange, authorization, deployment, and rollback each require separate evidence.

In the Developer repository, open Actions, select the verification run, and expand the engine tests, container build, and HTTP smoke steps. Run 3 passed all three. In the Engineering repository, open the OIDC probe run. It requested the Azure token-exchange audience, observed a subject bound to repository and owner IDs, and omitted those IDs and the token from output.

To extend this into Azure deployment, configure a federated credential against the workflow's actual issuer, audience, and subject. Use a protected environment and give the deployment job id-token: write. Limit the deployment identity's Azure permissions to the lab app and leave image pull rights with the runtime identity. Validate token exchange before adding deployment commands. GitHub-to-Azure token exchange and deployment were outside the verified evidence.

For an ACA recovery drill, record the known-good revision and its digest, stage a candidate in an isolated deployment using multiple revisions, and check the candidate endpoint before switching traffic. A failed candidate should send you back to the recorded known-good revision. Recheck traffic allocation, the game route, health, assets and digest after restoring it. The recovery drill is a follow-on exercise.

## 7. Stop compute and reconcile the evidence

Make the hosting decision based on the work you can support. For the public game, ACA supplies managed HTTPS and scaling. ACI fits the short-lived execution exercise. AKS supplies Kubernetes deployment and networking controls and brings node capacity, workload policy, and cluster operations into the support plan. ACI and ACA abstract infrastructure at different levels. AKS in this lab uses provisioned nodes.

**Decision exercise:** Choose a runtime for a public game with occasional traffic, then choose one for a short internal batch task. For each, write down the owner, the verification signal, the cost driver that changes with usage, and the recovery action. Revisit the recommendation if the team already operates a shared Kubernetes platform or needs a specific Kubernetes capability.

**Bash**

    az aks stop -g "$ENGINEERING_RG" -n "$AKS"
    az aks show -g "$ENGINEERING_RG" -n "$AKS" \
      --query '{provisioning:provisioningState,power:powerState.code}' -o table
    az resource list -g "$ENGINEERING_RG" -o table

**PowerShell**

    az aks stop -g "$ENGINEERING_RG" -n "$AKS"
    az aks show -g "$ENGINEERING_RG" -n "$AKS" --query '{provisioning:provisioningState,power:powerState.code}' -o table
    az resource list -g "$ENGINEERING_RG" -o table

Azure confirmed Succeeded / Stopped for the lab cluster. A stopped cluster can leave disks and networking deployed. Review the resource groups used by your route in Cost Management, including lingering registry, storage, network, and monitoring charges. Review resource ownership before teardown, then verify deletion and check for remaining costs. Final cost and teardown evidence were still open.

| Checkpoint | Recorded result |
|----|----|
| ACR image | ACR Tasks built and published the version used in the lab |
| Container Apps | Digest-pinned image served the game and assets over HTTPS |
| ACI | Group reached Succeeded / Running and NGINX started |
| AKS smoke | Rollout completed and in-pod health returned ok |
| AKS shutdown | Azure reported Succeeded / Stopped |
| OIDC | GitHub issued the expected class of subject for the Azure audience |

- [Microsoft Learn · Managed-identity pulls in ACI](https://learn.microsoft.com/azure/container-instances/using-azure-container-registry-mi)
- [Microsoft Learn · AKS and ACR integration](https://learn.microsoft.com/azure/aks/cluster-container-registry-integration)
- [Microsoft Learn · Azure CLI AKS reference](https://learn.microsoft.com/cli/azure/aks)
- [GitHub Docs · OIDC with Azure](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure)
