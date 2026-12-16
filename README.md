# Cloud Hopper cloud engineering lab

Use the same Cloud Hopper application from the [developer repository](https://github.com/practical-it-community/cloud-hopper-developer). The cloud deployments use the verified v0.1.1 image by digest.

- [Engineering lab guide](labs/02-engineer-and-operate.md) covers registry identity, ACR Tasks, ACI, AKS, and subsequent automation exercises.
- [Kubernetes deployment template](k8s/deployment.yaml) provides a reproducible starting point. Set the image to your own registry and verified digest before applying it.
- [AKS validation evidence](AKS-LAB-VALIDATION.md) records the tagging fix, digest-pinned rollout, successful in-pod health probe, and finalized AKS stop.

The ACI lab verified a managed-identity pull and NGINX startup. The in-container ACI HTTP probe remains unverified. The AKS smoke test used an imperative deployment. The checked-in Kubernetes template still needs a separate apply and validation run. GitHub Actions OIDC deployment and the broader observability and rollback exercises remain pending.

Use an approved sandbox, budget, and resource tags. Verify which resources remain after stopping temporary compute. This repository is private pending a release and licensing decision.
