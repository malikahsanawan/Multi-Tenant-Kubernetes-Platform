# Multi-Tenant Kubernetes Platform

Reference architecture and manifests for a shared Kubernetes cluster that onboards multiple tenants via namespaces, RBAC, network policies, and resource governance. Includes example Kyverno policies and Calico networking defaults.

## Prerequisites
- kubectl v1.28+ with access to the target cluster
- kustomize v5+ (or `kubectl kustomize`)
- Cluster CNI: Calico
- Optional: kind/minikube for local testing

## Layout
- `k8s/base` — reusable building blocks (namespaces, RBAC, quotas, netpols, Kyverno)
- `k8s/cluster` — cluster-wide setup (Calico extras, base aggregation)
- `k8s/tenants/*` — per-tenant overlays with concrete values

## Quickstart (local with kind)
1) Create a cluster (example):
   ```bash
   kind create cluster --name multi-tenant --config - <<'EOF'
   kind: Cluster
   apiVersion: kind.x-k8s.io/v1alpha4
   networking:
     disableDefaultCNI: false
   nodes:
     - role: control-plane
   EOF
   ```
2) Deploy base and Calico adjustments:
   ```bash
   kustomize build k8s/cluster | kubectl apply -f -
   ```
3) Onboard a tenant (example: `tenant-a`):
   ```bash
   kustomize build k8s/tenants/tenant-a | kubectl apply -f -
   ```
4) Verify:
   ```bash
   kubectl get ns --show-labels
   kubectl get resourcequota -A
   kubectl get networkpolicy -A
   kubectl get clusterpolicy.kyverno.io
   ```

## Customizing
- Create a new tenant: copy `k8s/tenants/tenant-a` → `tenant-yourname`, update namespace, RBAC subjects, quotas, and network policies.
- Adjust defaults: edit files under `k8s/base` to change baseline quotas, limits, and security policies.
- Add Kyverno/OPA policies: place new policies under `k8s/base/admission/kyverno/policies` and reference them in the local `kustomization.yaml`.

## Removal
```bash
kubectl delete -k k8s/tenants/tenant-a
kubectl delete -k k8s/cluster
```

## Notes
- Network security: default-deny per-namespace with explicit DNS egress; add tenant-specific allows as needed.
- Governance: Kyverno enforces namespace labels and requires quotas/limit ranges to prevent noisy neighbors.
- Calico: manifests include a placeholder global policy and can be expanded for BGP, IP pools, and host endpoints.

