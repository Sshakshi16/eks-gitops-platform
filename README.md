# EKS GitOps Platform

A production-style Amazon EKS cluster, provisioned with Terraform and operated through GitOps with Argo CD.

## What it builds

- Runs in the account's default VPC (subnets auto-discovered and tagged for load balancers)
- EKS cluster (Kubernetes 1.35) with a Spot managed node group, EKS access entries, and managed add-ons (CoreDNS, kube-proxy, VPC CNI, Pod Identity agent, metrics-server)
- Argo CD installed by Terraform
- App-of-apps: Argo CD deploys everything else from this repository
  - `kube-prometheus-stack` (Prometheus and Grafana)
  - `demo-app`: hardened Deployment, NLB Service, HPA, PodDisruptionBudget

## Architecture

```mermaid
flowchart LR
  Dev[Developer] -->|git push| GH[GitHub repo]
  TF[Terraform] --> VPC[VPC] --> EKS[EKS cluster]
  TF --> ARGO[Argo CD]
  GH -->|watched by| ARGO
  ARGO -->|syncs| MON[Prometheus + Grafana]
  ARGO -->|syncs| APP[demo-app + HPA + PDB]
  User --> NLB[AWS NLB] --> APP
```

## Prerequisites

AWS CLI (configured), Terraform >= 1.5, kubectl.

## Deploy

1. Using your own fork? Change `repoURL` in `gitops/root-app.yaml` and `gitops/apps/demo-app.yaml` to your repository URL.
2. Push the repository to GitHub (it must be public, or add repo credentials to Argo CD).
3. Build the infrastructure (about 15 minutes):

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # edit your IP
terraform init
terraform apply
```

4. Connect and bootstrap GitOps:

```bash
aws eks update-kubeconfig --name eks-gitops-demo --region us-east-1
kubectl apply -f ../gitops/root-app.yaml
```

5. Check results:

```bash
kubectl get applications -n argocd
kubectl get svc demo-app -n demo          # NLB hostname
kubectl -n argocd port-forward svc/argocd-server 8080:443
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```

Argo CD admin password: `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d`

## Try the autoscaling

```bash
kubectl run load --rm -it --image=busybox -n demo -- /bin/sh -c "while true; do wget -q -O- http://demo-app; done"
kubectl get hpa -n demo -w
```

## Clean up (important, to avoid charges)

```bash
kubectl delete -f gitops/root-app.yaml      # removes the NLB created by the Service
kubectl delete svc demo-app -n demo --ignore-not-found
cd terraform && terraform destroy
```

Approximate cost while running: EKS control plane about $0.10/hour, NAT gateway about $0.045/hour, plus two Spot nodes. Destroy when you finish.

## Security notes

- Restrict `cluster_endpoint_public_access_cidrs` to your IP.
- The Grafana password in `gitops/apps/monitoring.yaml` is for demo only. Use a Kubernetes Secret or External Secrets for real use.
- Pods run as non-root with dropped capabilities and a RuntimeDefault seccomp profile.

## Roadmap

- Karpenter for node autoscaling
- AWS Load Balancer Controller and Ingress with TLS
- Kyverno policies, Pod Identity examples, Velero backups
