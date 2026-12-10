# Force UTF-8 piping
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# 1. Create the garage namespace
kubectl --context cb-cluster-context apply -f garage/namespace.yaml

# 2. Generate random hex tokens for RPC, Admin API, and Metrics
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
function New-HexSecret($bytes) {
    $buf = New-Object byte[] $bytes
    $rng.GetBytes($buf)
    return ($buf | ForEach-Object { $_.ToString("x2") }) -join ""
}

$rpcSecret = New-HexSecret 32
$adminToken = New-HexSecret 32
$metricsToken = New-HexSecret 32

# 3. Store the secrets in Kubernetes
kubectl --context cb-cluster-context create secret generic garage-secrets `
  --namespace garage `
  --from-literal=rpc-secret=$rpcSecret `
  --from-literal=admin-token=$adminToken `
  --from-literal=metrics-token=$metricsToken

# 4. Deploy the remaining Garage manifests
kubectl --context cb-cluster-context apply -k garage/

# 5. Watch all 3 pods spin up and attach their 20Gi + 350Gi Longhorn volumes
kubectl --context cb-cluster-context get pods -n garage -w
