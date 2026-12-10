kubectl --context cb-cluster-context apply -f gitea/namespace.yaml

kubectl --context cb-cluster-context create secret generic gitea-secrets `
  --namespace gitea `
  --from-literal=postgres-password="<STRONG_POSTGRES_PASSWORD>" `
  --from-literal=admin-user="admin" `
  --from-literal=admin-password="<STRONG_GITEA_ADMIN_PASSWORD>" `
  --from-literal=admin-email="admin@gbt.org.uk" `
  --from-literal=s3-access-key="<GARAGE_GITEA_ACCESS_KEY>" `
  --from-literal=s3-secret-key="<GARAGE_GITEA_SECRET_KEY>"

kubectl --context cb-cluster-context apply -k gitea/
kubectl --context cb-cluster-context get pods -n gitea -w
