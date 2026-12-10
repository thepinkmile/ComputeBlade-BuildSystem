# 1. Recreate the nexus namespace
kubectl --context cb-cluster-context apply -f nexus/namespace.yaml

# 2. Create the PostgreSQL secret (replace <STRONG_POSTGRES_PASSWORD>)
kubectl --context cb-cluster-context create secret generic nexus-secrets `
  --namespace nexus `
  --from-literal=postgres-password="<STRONG_POSTGRES_PASSWORD>"

# 2.1. Generate a random 32-character encryption key
$encKey = -join ((48..57) + (65..90) + (97..122) | Get-Random -Count 32 | ForEach-Object {[char]$_})

# 2.2. Create the nexus-secrets.json payload expected by Nexus 3.98+
$secretsJson = @{
    active = "cb-nexus-key-1"
    keys   = @(
        @{
            id  = "cb-nexus-key-1"
            key = $encKey
        }
    )
} | ConvertTo-Json -Depth 3 -Compress

# 2.3. Patch your existing nexus-secrets Secret with the new key
$b64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($secretsJson))
$patchFile = "$env:TEMP\nexus-secret-patch.json"
@{ data = @{ "nexus-secrets.json" = $b64 } } | ConvertTo-Json -Compress | Set-Content -Path $patchFile -NoNewline

# 2.4. Apply the patch cleanly and delete the temp file
kubectl --context cb-cluster-context patch secret nexus-secrets -n nexus --type=merge --patch-file $patchFile
Remove-Item $patchFile -Force

# 3. Deploy PostgreSQL + Nexus + IngressRoutes
kubectl --context cb-cluster-context apply -k nexus/

# 4. Watch PostgreSQL and Nexus initialize
kubectl --context cb-cluster-context get pods -n nexus -w

# wait 2 minutes ish

kubectl --context cb-cluster-context exec nexus-0 -n nexus -- cat /nexus-data/admin.password

# MANUAL

- Log in at nexus.home.gbt.org.uk, complete the setup wizard
- ```
$cred = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("admin:<YOUR_NEXUS_ADMIN_PASSWORD>"))
$body = @{
    enabled        = $true
    allowedIPs     = @("127.0.0.1", "<POD_IP_ADDRESS>")
    allowedDomains = @("localhost", "garage-api.garage", "s3-api.home.gbt.org.uk")
} | ConvertTo-Json

Invoke-RestMethod -Uri "https://nexus.home.gbt.org.uk" `
  -Method PUT `
  -Headers @{ Authorization = "Basic $cred"; "Content-Type" = "application/json" } `
  -Body $body

```

- under Repository -> Blob Stores -> Create Blob Store, select S3 and enter:
	- Name: garage-s3
	- Region: us-east-1
	- Bucket: nexus
	- Access Key ID / Secret Access Key: your nexus-s3 keys from Garage
	- Endpoint URL: http://127.0.0.1:9000
	- Force Path Style Access: Checked (true)
- When creating your Docker hosted/proxy repositories, enable the HTTP connector on port 8082 so docker.home.gbt.org.uk routes straight into them.