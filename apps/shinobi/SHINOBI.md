# Shinobi

## microk8s

```BASH
microk8s enable dns hostpath-storage ingress
```

## Expose to the Internet

### Cloudflare Tunnels

A Cloudflare Tunnel establishes a secure, encrypted link between your local Ubuntu machine and the Cloudflare edge network, bypassing port forwarding altogether

1. Create a free account at Cloudflare and register a custom domain name
2. In your Cloudflare Dashboard, go to `Zero Trust > Networks > Tunnels`
3. Select `Create a Tunnel`, name it, and follow the instructions to install the cloudflared utility natively on your Ubuntu server or deploy it as a pod inside MicroK8s
4. Route your custom domain (e.g., ://yourdomain.com) in the Cloudflare settings to point directly to http://localhost:8080 or your cluster's local ingress IP address


### Tailscale VPN (Private Remote Access)

If you do not want your dashboard indexed by public search engines, install [Tailscale](https://tailscale.com/) on your Ubuntu server

1. Install Tailscale on Ubuntu and authenticate your machine
2. Install Tailscale on your mobile phone or laptop
3. Access your Shinobi instance from anywhere in the world using the private Tailscale IP address assigned to your Ubuntu machine (e.g., http://100.x.y.z:8080)

## Hardware Acceleration

```bash
sudo snap install ffmpeg
```

## Secret Management with External Secrets Operator

Shinobi uses **External Secrets Operator (ESO)** to sync secrets from HashiCorp Vault into Kubernetes Secrets. This provides centralized secret management without sidecar containers.

### Architecture

```
Vault (secret/shinobi/plugin-keys)
  ↓ (ESO syncs every 1h)
Kubernetes Secret (shinobi-secrets)
  ↓ (secretKeyRef)
Shinobi Pod (env: PLUGIN_KEYS)
```

### Prerequisites

- HashiCorp Vault installed in Kubernetes cluster
- External Secrets Operator installed
- `vault` and `kubectl` CLI tools

### Quick Setup

#### 1. Install External Secrets Operator

```bash
# Add External Secrets Helm repo
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

# Install ESO
helm install external-secrets \
  external-secrets/external-secrets \
  -n external-secrets-system \
  --create-namespace
```

#### 2. Install Vault (if needed)

```bash
# Add HashiCorp Helm repo
helm repo add hashicorp https://helm.releases.hashicorp.com

# Install Vault (dev mode for testing)
helm install vault hashicorp/vault \
  --namespace vault \
  --create-namespace \
  --set "server.dev.enabled=true" \
  --set "server.dev.devRootToken=root"

# For production, use HA mode without dev settings
```

#### 3. Configure Vault Authentication

```bash
# Port forward to Vault
kubectl port-forward -n vault svc/vault 8200:8200 &

# Set environment
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='root'  # Use actual token in production

# Enable Kubernetes auth
vault auth enable kubernetes

# Configure Kubernetes auth
vault write auth/kubernetes/config \
  kubernetes_host="https://kubernetes.default.svc:443"
```

#### 4. Create Vault Policy and Role

```bash
# Create policy for Shinobi secrets
cat <<EOF | vault policy write shinobi -
path "secret/data/shinobi/*" {
  capabilities = ["read"]
}
EOF

# Create Kubernetes auth role
vault write auth/kubernetes/role/shinobi \
  bound_service_account_names=shinobi \
  bound_service_account_namespaces=shinobi \
  policies=shinobi \
  ttl=24h
```

#### 5. Store Secrets in Vault

```bash
# Enable KV v2 secrets engine (if not already enabled)
vault secrets enable -path=secret kv-v2

# Store Shinobi plugin keys
vault kv put secret/shinobi/plugin-keys \
  keys='{"Motion":"YOUR-ACTUAL-MOTION-PLUGIN-KEY"}'

# Verify secret was stored
vault kv get secret/shinobi/plugin-keys
```

#### 6. Deploy Shinobi

```bash
# Deploy all resources including SecretStore and ExternalSecret
kubectl apply -k .

# Wait for ExternalSecret to sync
kubectl get externalsecret -n shinobi -w
```

### Verify ESO Integration

#### Check ESO is Running

```bash
kubectl get pods -n external-secrets-system
```

#### Check SecretStore

```bash
# View SecretStore
kubectl get secretstore -n shinobi vault-backend -o yaml

# Should show status.conditions with type: Ready, status: "True"
kubectl get secretstore -n shinobi vault-backend
```

#### Check ExternalSecret

```bash
# View ExternalSecret status
kubectl get externalsecret -n shinobi shinobi-vault-secret

# Should show:
# NAME                   STORE           REFRESH INTERVAL   STATUS         READY
# shinobi-vault-secret   vault-backend   1h                 SecretSynced   True
```

#### Verify Kubernetes Secret Created

```bash
# ESO automatically creates shinobi-secrets
kubectl get secret -n shinobi shinobi-secrets

# View secret (careful in production!)
kubectl get secret -n shinobi shinobi-secrets -o yaml
```

#### Check Shinobi Pod

```bash
# Pod should be running (no init containers needed)
kubectl get pods -n shinobi

# Verify environment variable
kubectl exec -n shinobi deployment/shinobi -- env | grep PLUGIN_KEYS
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
        key: shinobi/plugin-keys
        property: keys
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

### Fallback to Kubernetes Secrets

If not using Vault + ESO:

1. Remove from `kustomization.yaml`:
   - `manifests/secretstore.yaml`
   - `manifests/externalsecret.yaml`
   - `manifests/serviceaccount.yaml`

2. Rename and edit:
   ```bash
   mv manifests/secret.yaml.example manifests/secret.yaml
   # Edit and add your actual keys
   ```

3. Uncomment in `kustomization.yaml`:
   ```yaml
   - manifests/secret.yaml
   ```

4. Apply:
   ```bash
   kubectl apply -k .
   ```

## References
[How to Access Shinobi outside your Network (LAN)](https://hub.shinobi.video/articles/view/pYUnteHIep5wUS0)<br>
[Link 2](docs.shinobi.video/remote/vpn)<br>