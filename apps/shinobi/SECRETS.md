# Secrets

## Secret Management with External Secrets Operator

Shinobi uses **External Secrets Operator (ESO)** to sync secrets from HashiCorp Vault into Kubernetes Secrets. This provides centralized secret management without sidecar containers.

### Architecture

#### Shinobi Pod

```
Vault (secret/shinobi/plugin-keys)
  ↓ (ESO syncs every 1h)
Kubernetes Secret (shinobi-secrets)
  ↓ (secretKeyRef)
Shinobi Pod (env: PLUGIN_KEYS)

Vault (secret/shinobi/mariadb-user-password)
  ↓ (ESO syncs every 1h)
Kubernetes Secret (mariadb-secrets)
  ↓ (secretKeyRef)
Shinobi Pod (env: DB_PASSWORD)
```

#### MariaDB Pod

```
Vault (secret/shinobi/mariadb-root-password)
  ↓ (ESO syncs every 1h)
Kubernetes Secret (mariadb-secrets)
  ↓ (secretKeyRef)
MariaDB Pod (env: MARIADB_ROOT_PASSWORD)

Vault (secret/shinobi/mariadb-user-password)
  ↓ (ESO syncs every 1h)
Kubernetes Secret (mariadb-secrets)
  ↓ (secretKeyRef)
MariaDB Pod (env: MARIADB_PASSWORD)
```

### Prerequisites

- HashiCorp Vault installed in Kubernetes cluster
- External Secrets Operator installed
- `vault` and `kubectl` CLI tools

### Vault

#### Install Vault (dev mode for testing)

```bash
helm install vault hashicorp/vault \
  --namespace vault \
  --create-namespace \
  --set "server.dev.enabled=true" \
  --set "server.dev.devRootToken=root"
```

#### Configure Vault Authentication

```bash
# Port forward to Vault
kubectl port-forward -n vault svc/vault 8200:8200 &

# Set environment
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='root'

# Enable Kubernetes auth
vault auth enable kubernetes

# Configure Kubernetes auth
vault write auth/kubernetes/config \
  kubernetes_host="https://kubernetes.default.svc:443"
```

#### Create Vault Policy and Role

```bash
# Create policy for Shinobi secrets
cat <<EOF | vault policy write shinobi -
path "secret/data/shinobi" {
  capabilities = ["read"]
}
EOF

# Create Kubernetes auth role
# In UI bound_service_account_namespaces is defined as JSON
# {"kubernetes.io/metadata.name":"shinobi"}
vault write auth/kubernetes/role/shinobi \
  bound_service_account_names=shinobi \
  bound_service_account_namespaces=shinobi \
  policies=shinobi \
  ttl=24h
```

#### Store Secrets in Vault

```bash
# Enable KV v2 secrets engine (if not already enabled)
vault secrets enable -path=secret kv-v2

# Store Shinobi plugin keys
vault kv put secret/shinobi/plugin-keys \
  keys='{"Motion":"YOUR-ACTUAL-MOTION-PLUGIN-KEY"}'

# Verify secret was stored
vault kv get secret/shinobi/plugin-keys
```

### Rotating Secrets

```bash
# 1. Update secret in Vault
vault kv put secret/shinobi/plugin-keys \
  keys='{"Motion":"NEW-PLUGIN-KEY-HERE"}'

# 2. Force immediate sync (optional - ESO syncs every 1h by default)
kubectl annotate externalsecret -n shinobi shinobi-vault-secret \
  force-sync=$(date +%s) --overwrite

# 3. Wait for sync
kubectl get externalsecret -n shinobi shinobi-vault-secret -w

# 4. Restart deployment to use new secret
kubectl rollout restart deployment/shinobi -n shinobi
```

### Troubleshooting

#### ExternalSecret Not Syncing

```bash
# Check ExternalSecret status
kubectl describe externalsecret -n shinobi shinobi-vault-secret

# Check ESO controller logs
kubectl logs -n external-secrets-system \
  -l app.kubernetes.io/name=external-secrets

# Common issues:
# - SecretStore not ready
# - Vault authentication failed
# - Secret path doesn't exist in Vault
```

#### SecretStore Not Ready

```bash
# Check SecretStore status
kubectl describe secretstore -n shinobi vault-backend

# Verify ServiceAccount exists
kubectl get sa -n shinobi shinobi

# Check Vault role configuration
vault read auth/kubernetes/role/shinobi

# Test Vault connectivity from cluster
kubectl run -it --rm debug --image=alpine --restart=Never -- sh
# Inside pod:
wget -O- http://vault.vault.svc.cluster.local:8200/v1/sys/health
```

#### Secret Not Found in Vault

```bash
# Verify secret exists
vault kv get secret/shinobi/plugin-keys

# Check exact path (KV v2 uses secret/data/<path>)
vault kv get -format=json secret/shinobi/plugin-keys

# Verify field name matches ExternalSecret spec
```

#### Pod Can't Access Secret

```bash
# Verify secret exists
kubectl get secret -n shinobi shinobi-secrets

# Check secret has correct key
kubectl get secret -n shinobi shinobi-secrets \
  -o jsonpath='{.data.plugin-keys}' | base64 -d

# Verify deployment references correct secret/key
kubectl get deployment -n shinobi shinobi -o yaml | grep -A 5 secretKeyRef
```

### Configuration Options

#### Change Sync Interval

Edit `manifests/externalsecret.yaml`:
```yaml
spec:
  refreshInterval: 15m  # Default: 1h
```

#### Add More Secrets

Edit `manifests/externalsecret.yaml`:
```yaml
spec:
  data:
    - secretKey: plugin-keys
      remoteRef:
        key: shinobi
        property: plugin-keys
    - secretKey: db-password
      remoteRef:
        key: shinobi/database
        property: password
```

#### Use Different Vault Instance

Edit `manifests/secretstore.yaml`:
```yaml
spec:
  provider:
    vault:
      server: "https://vault.example.com:8200"
      caBundle: <base64-encoded-ca-cert>
```

## References
