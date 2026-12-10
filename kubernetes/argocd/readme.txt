$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# 1. Create namespace first
kubectl --context cb-cluster-context apply -f argocd/namespace.yaml

# 2. Apply the full ArgoCD v3.6.6 HA bundle + patches using Server-Side Apply
kubectl --context cb-cluster-context kustomize argocd/ | kubectl --context cb-cluster-context apply --server-side --force-conflicts -f -

# 3. Watch the ArgoCD HA pods roll out (argocd-server, repo-server, application-controller, redis-ha, etc.)
kubectl --context cb-cluster-context get pods -n argocd -w

$b64 = kubectl --context cb-cluster-context get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($b64))

# login with initial admin password
- reset password
- check and manually sync application set