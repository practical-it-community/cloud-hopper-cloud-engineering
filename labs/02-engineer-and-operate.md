# Cloud Hopper Engineering lab

Use this guide with the Engineering repository and its Kubernetes manifests. Start in the root of your checkout.

## Architecture walkthrough

Read these views from left to right. Each row traces one interaction. Repeated resource names refer to the same logical resource within the view.

### What you should see in Azure

The map shows the reuse path. With a new registry, ACR sits in the Engineering resource group. The Developer group and its ACA app are optional for the standalone ACI and AKS exercises.

![Azure subscription with Developer and Engineering resource groups plus the AKS-managed node resource group. The map shows public ACA ingress, shared ACR, an isolated ACI container group and identity, AKS control plane, system node pool and Kubernetes workload.](engineering-deployment.png)

Locate the Developer group for the shared registry and public Container Apps baseline. The Engineering group holds the ACI group, its user-assigned pull identity, and the AKS cluster. AKS creates an associated node resource group for infrastructure such as the system pool’s VM scale set. In Kubernetes, examine the workload namespace, Deployment, pods, and the ClusterIP Service in the follow-on manifest. ACI and the AKS kubelet use separate identities to pull the same ACR image. The player reaches ACA over HTTPS. The operator reaches the ACI management surface and uses kubectl for the AKS workload. The lab uses an internal Service rather than public AKS application ingress.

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

## Prerequisites

Use an approved Azure sandbox, Git, Azure CLI, and kubectl. Choose Bash or PowerShell 7.4+ and use one shell session throughout. Sign in and check the active subscription before provisioning.

## 1. Prepare the registry and pin the image

Start here even if you skipped or cleaned up the Developer lab. Use a dedicated engineering resource group. Check your sandbox, naming and tag policy, role-assignment permissions, ACR Tasks permissions and quota, and the cost of the Premium registry tier used during ACI validation.

**Bash or PowerShell**

    az account show --query '{name:name,id:id}' -o table

**Bash**

    ENGINEERING_RG='<new engineering lab group>'
    REGION='eastus'
    ACR='<existing or new globally unique registry name>'
    TAG='0.1.1'

**PowerShell**

    $ENGINEERING_RG = '<new engineering lab group>'
    $REGION = 'eastus'
    $ACR = '<existing or new globally unique registry name>'
    $TAG = '0.1.1'

Confirm that the group name is unused before creating it. Add any tags required by your organization.

**Bash or PowerShell**

    az group exists -n "$ENGINEERING_RG"
    az group create -n "$ENGINEERING_RG" -l "$REGION" --tags project=cloud-hopper purpose=lab

### Option A: Reuse the Developer lab registry

Use this path if you kept the registry and the Cloud Hopper image. Set `ACR` to the registry resource name, without the login-server suffix, and `TAG` to your published version. Confirm this is your dedicated lab registry and uses registry-level RBAC. If it or the image was deleted, use Option B.

**Bash or PowerShell**

    az acr show -n "$ACR" --query '{sku:sku.name,mode:roleAssignmentMode}' -o table
    az acr repository show -n "$ACR" --image "cloud-hopper:$TAG" --query digest -o tsv

### Option B: Create a registry and build the image

Use a globally unique lowercase alphanumeric registry name. Clone the [Developer source repository](https://github.com/practical-it-community/cloud-hopper-developer) or download its ZIP and extract it. Set `SOURCE_DIR` to the directory containing its Dockerfile. Keep your current directory at the Engineering checkout so later manifest commands work. ACR Tasks builds remotely, so you do not need a local Docker engine. The new registry starts on Basic with the admin account disabled and registry-level RBAC selected. The ACI section covers the temporary Premium upgrade.

**Bash or PowerShell**

    git clone https://github.com/practical-it-community/cloud-hopper-developer.git

**Bash**

    SOURCE_DIR='<path to the cloud-hopper-developer checkout>'
    az acr create -g "$ENGINEERING_RG" -n "$ACR" --sku Basic --admin-enabled false --role-assignment-mode rbac &&
    az acr build -r "$ACR" -t "cloud-hopper:$TAG" --platform linux/amd64 "$SOURCE_DIR"

**PowerShell**

    $SOURCE_DIR = '<path to the cloud-hopper-developer checkout>'
    az acr create -g "$ENGINEERING_RG" -n "$ACR" --sku Basic --admin-enabled false --role-assignment-mode rbac
    if ($LASTEXITCODE -ne 0) { throw 'Registry creation failed' }
    az acr build -r "$ACR" -t "cloud-hopper:$TAG" --platform linux/amd64 "$SOURCE_DIR"
    if ($LASTEXITCODE -ne 0) { throw 'ACR build failed' }

### Resolve the image digest for either path

Continue only when you have a complete image reference. When reusing the Developer build, compare the digest with your original record. If the tag has moved, use the original digest after verifying it is still in ACR. When building a fresh image, record the new digest and use it throughout this lab. It may differ from the earlier build.

**Bash**

    if SERVER=$(az acr show -n "$ACR" --query loginServer -o tsv) &&
       ACR_ID=$(az acr show -n "$ACR" --query id -o tsv) &&
       DIGEST=$(az acr repository show -n "$ACR" --image "cloud-hopper:$TAG" --query digest -o tsv) &&
       [[ -n "$SERVER" && -n "$ACR_ID" && "$DIGEST" =~ ^sha256:[a-f0-9]{64}$ ]]; then
      IMAGE="$SERVER/cloud-hopper@$DIGEST"
      printf '%s\n' "$IMAGE"
    else
      unset IMAGE
      printf '%s\n' 'Registry or image missing. Check your subscription, registry name, and tag before continuing.' >&2
    fi

**PowerShell**

    Remove-Variable IMAGE -ErrorAction SilentlyContinue
    $SERVER = az acr show -n "$ACR" --query loginServer -o tsv
    if ($LASTEXITCODE -ne 0 -or !$SERVER) { throw 'Registry not found or inaccessible. Check the subscription and registry name.' }
    $ACR_ID = az acr show -n "$ACR" --query id -o tsv
    if ($LASTEXITCODE -ne 0 -or !$ACR_ID) { throw 'Cannot resolve registry resource ID' }
    $DIGEST = az acr repository show -n "$ACR" --image "cloud-hopper:$TAG" --query digest -o tsv
    if ($LASTEXITCODE -ne 0 -or $DIGEST -notmatch '^sha256:[a-f0-9]{64}
    s,n=re.subn(r']*>1\. Identify the exact image and scope.*?(?=]*>2\. Run the container in ACI)',lambda _:section+'\n',s,flags=re.S)
    assert n==1,'HTML section'
    note='The map shows the reuse path. With a new registry, ACR sits in the Engineering resource group. The Developer group and its ACA app are optional for the standalone ACI and AKS exercises.'
    s=s.replace('What you should see in Azure','What you should see in Azure'+note+'')
    def clean(x):
     x=re.sub(r'Keep the (?:the )?Developer tutorial registry and its exact image digest\..*?companion source repository first\.', 'Reuse the Developer registry and image if available, or build the image in a new registry using the Developer source checkout. Both paths start below.',x)
     return x.replace("You'll reuse an existing image or build a fresh one","You'll reuse an existing image or build a fresh one").replace("You'll reuse an existing image or build a fresh one","You'll reuse an existing image or build a fresh one").replace('the Developer tutorial','the Developer tutorial')
    portable=subprocess.run(['pandoc','-f','html','-t','gfm','--wrap=none'],input=section,text=True,encoding='utf8',stdout=subprocess.PIPE,check=True).stdout
    t,n=re.subn(r'(?m)^## 1[.\\]+.*?\n(?s:.*?)(?=^## 2[.\\]+)',lambda _:portable+'\n',t)
    if n!=1:
     raise ValueError([line for line in t.splitlines() if line.startswith('##')][:20])
    t=t.replace('### What you should see in Azure','### What you should see in Azure\n\n'+note,1)
    p.write_text(clean(s),encoding='utf8')
    m.write_text(clean(t),encoding='utf8')
    with zipfile.ZipFile('Cloud-Hopper-Publication.zip','w',zipfile.ZIP_DEFLATED) as z:
     for f in sorted(r.rglob('*')):
      if f.is_file() and f.suffix in {'.png','.jpg','.html','.md'}: z.write(f,f.relative_to(r))
    with zipfile.ZipFile('Cloud-Hopper-Publication.zip') as z:
     assert z.testzip() is None and len(z.namelist())==20
     assert z.read(p.name)==p.read_bytes()
    print('Verified engineering publication and ZIP')
    ) { throw 'Image not found. Confirm the build succeeded and the tag exists.' }
    $IMAGE = "$SERVER/cloud-hopper@$DIGEST"
    $IMAGE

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

Expect ok. The internal HTTP result remained unverified in the recorded ACI run. If the group stays in Waiting, look at the container-level event messages before retrying. A failed pull points you toward image reference, identity propagation, registry networking, or role scope. When done, stop ACI and verify its state. Restore Basic only for the dedicated registry after confirming the lab needs no Premium features.

**Bash**

    az container stop -g "$ENGINEERING_RG" -n "$ACI"
    az container show -g "$ENGINEERING_RG" -n "$ACI" --query instanceView.state -o tsv
    az acr update -n "$ACR" --sku Basic

**PowerShell**

    az container stop -g "$ENGINEERING_RG" -n "$ACI"
    az container show -g "$ENGINEERING_RG" -n "$ACI" --query instanceView.state -o tsv
    az acr update -n "$ACR" --sku Basic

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

## 4. Reproduce the confirmed AKS smoke test

The one-replica smoke test limits the number of things that can go wrong. A rollout and in-pod HTTP request exercise scheduling, the image pull, startup, and the application listener. If the test fails, start with the pod events and work inward. Service routing comes in the next step.

**Bash**

    NS='cloud-hopper-lab'
    kubectl create namespace "$NS"
    kubectl -n "$NS" create deployment cloud-hopper --image="$IMAGE"
    kubectl -n "$NS" rollout status deployment/cloud-hopper --timeout=180s
    kubectl -n "$NS" exec deployment/cloud-hopper -- wget -qO- http://127.0.0.1/healthz

**PowerShell**

    $NS = 'cloud-hopper-lab'
    kubectl create namespace "$NS"
    kubectl -n "$NS" create deployment cloud-hopper --image="$IMAGE"
    kubectl -n "$NS" rollout status deployment/cloud-hopper --timeout=180s
    kubectl -n "$NS" exec deployment/cloud-hopper -- wget -qO- http://127.0.0.1/healthz

The recorded rollout completed and the in-pod health request returned ok. This check proves that a scheduled pod could pull and start the image and serve a request on its own loopback interface.

## 5. Extend the smoke test into a two-replica service

A Deployment declares the desired replicas and pod template. A Service provides a stable internal address for matching pods. Readiness determines whether a pod is eligible for Service traffic. Liveness can trigger a restart when its configured probe fails. Requests help the scheduler place pods. Limits cap resource usage. These controls help you express operational expectations, and each needs thresholds that fit the workload.

**Predict before you run:** If one replica fails readiness, what happens to that replica’s Service traffic? Check the EndpointSlices and pod conditions. Then compare port-forwarding to the test from inside the cluster. They exercise different paths. Two replicas alone do not establish a recovery target or guarantee placement across failure domains.

The companion manifest defines a Deployment with two replicas, resource requests and limits, readiness and liveness probes, and a ClusterIP service. Use the verified digest in place of the image placeholder. If you already ran the imperative smoke test, the generated Deployment selector is app=cloud-hopper, which matches the supplied manifest.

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

In a second terminal on the same machine, run curl -fsS <http://127.0.0.1:8082/healthz> and open <http://127.0.0.1:8082/> in a browser. Expect two ready replicas, service endpoints, and a playable game. Port-forwarding verifies access through a tunnel to a backing pod. To check the Service DNS and routing from the cluster, also run kubectl -n "\$NS" exec deployment/cloud-hopper -- wget -qO- http://cloud-hopper/healthz. The independent live result for the two-replica manifest remains open. The verified result above was the imperative smoke test.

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

Azure confirmed Succeeded / Stopped for the lab cluster. A stopped cluster can leave disks and networking deployed. Compare both lab groups with Cost Management, including lingering registry, storage, network, and monitoring charges. Review resource ownership before teardown, then verify deletion and check for remaining costs. Final cost and teardown evidence were still open.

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
