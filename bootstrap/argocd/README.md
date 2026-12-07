# Self-managed Argo CD bootstrap (k8s-poc)

This directory bootstraps Argo CD on a `k8s-foundation` cluster and then lets
that cluster manage itself from this repository. It is intended to replace the
temporary hub registration in `k8s-shared`.

## Prerequisites

The target cluster must already have:

- Cilium with the Gateway API controller
- cert-manager and the `letsencrypt-etsmtl` ClusterIssuer
- external-dns watching `gateway-httproute` (for `argocd.k8s-poc.etsmtl.club`)

## Bootstrap

Run from the root of this repository against the target cluster:

```bash
kubectl apply -k bootstrap/argocd

helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd \
  --version 9.7.1 \
  --namespace argocd \
  --create-namespace \
  -f bootstrap/argocd/values.yaml

kubectl -n argocd rollout status deploy/argocd-server
kubectl -n argocd get certificate argocd-server
```

The Helm install is only the bootstrap. Once it is healthy:

```bash
kubectl apply -k bootstrap/argocd
kubectl apply -f common.yaml
```

The `argocd` Application adopts the existing Helm-installed resources and
manages the installation from this repository afterwards. The remaining
`kf-*` ApplicationSets from `common.yaml` generate the cluster's Applications
locally because `cluster-secret.yaml` registers the in-cluster server with
`stack: k8s-foundation`.

## Access

- URL: `https://argocd.k8s-poc.etsmtl.club`
- Initial admin password:

> The Certificate uses the `letsencrypt-etsmtl` ClusterIssuer (Cloudflare
> DNS-01). If the zone has hit its Cloudflare record quota, issuance stays
> pending and the Gateway reports `Invalid CertificateRef`. external-dns also
> rejects the k8s-poc Gateway addresses (`10.0.130.x`) as Cloudflare proxied
> records; internal-only DNS or a non-proxied record is required.

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
```

## Cut over from the k8s-shared hub

Only after the local Argo CD is healthy and all `kf-*` Applications are synced:

```bash
# In the k8s-shared hub:
kubectl -n argocd delete secret cluster-omni-etsmtl-club-k8s-poc
kubectl -n argocd delete appproject k8s-poc
kubectl -n argocd delete application common-k8s-foundation
```

Deleting `common-k8s-foundation` removes the hub-side ApplicationSets and the
`k8s-poc-*` / `gitops-k8s-poc` Applications they generated. The generated
Applications do not carry a resources finalizer, so their workloads on
k8s-poc are not pruned; the local Argo CD adopts them.

Also delete the local hub-only snapshot if it exists:

```bash
rm -f k8s-shared/system/argocd/cluster-k8s-poc-secret.yaml
```
