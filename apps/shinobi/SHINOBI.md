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

## Vault Secret Management

Shinobi uses HashiCorp Vault to securely manage API keys and credentials.

### Prerequisites

- Vault installed in Kubernetes cluster
- Vault Agent Injector enabled
- `vault` CLI tool installed

### Quick Setup

#### 1. Install Vault (if needed)

```bash
# Add HashiCorp Helm repo
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update

# Install Vault with Agent Injector
helm install vault hashicorp/vault \
  --namespace vault \
  --create-namespace \
  --set "server.dev.enabled=true" \
  --set "injector.enabled=true"
```

#### 2. Configure Vault Authentication

```bash
# Port forward to Vault
kubectl port-forward -n vault svc/vault 8200:8200 &

# Set environment
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='root'

# Enable Kubernetes auth
vault auth enable kubernetes

# Configure auth
vault write auth/kubernetes/config \
  kubernetes_host="https://kubernetes.default.svc:443"
```

#### 3. Create Policy and Role

```bash
# Create policy
cat <<EOF | vault policy write shinobi -
path "secret/data/shinobi/*" {
  capabilities = ["read"]
}
EOF

# Create role
vault write auth/kubernetes/role/shinobi \
  bound_service_account_names=shinobi \
  bound_service_account_namespaces=shinobi \
  policies=shinobi \
  ttl=24h
```

#### 4. Store Shinobi Secrets

```bash
# Enable KV v2 secrets engine
vault secrets enable -path=secret kv-v2

# Store plugin keys
vault kv put secret/shinobi/plugin-keys \
  keys='{"Motion":"YOUR-ACTUAL-MOTION-PLUGIN-KEY"}'

# Verify
vault kv get secret/shinobi/plugin-keys
```

#### 5. Deploy Shinobi

```bash
kubectl apply -k .
```

### Verify Vault Integration

```bash
# Check pod has vault containers
kubectl get pods -n shinobi

# Verify secret injection
kubectl exec -n shinobi deployment/shinobi -- cat /vault/secrets/plugin-keys
```

### Rotating Secrets

```bash
# Update secret in Vault
vault kv put secret/shinobi/plugin-keys \
  keys='{"Motion":"NEW-KEY-HERE"}'

# Restart deployment to pick up new secret
kubectl rollout restart deployment/shinobi -n shinobi
```

### Troubleshooting

```bash
# Check vault-agent logs
kubectl logs -n shinobi <pod-name> -c vault-agent-init
kubectl logs -n shinobi <pod-name> -c vault-agent

# Verify secret exists
vault kv get secret/shinobi/plugin-keys

# Check ServiceAccount
kubectl get sa -n shinobi shinobi
```

### Fallback to Kubernetes Secrets

If not using Vault:

1. Rename `manifests/secret.yaml.example` to `manifests/secret.yaml`
2. Update with your actual keys
3. Uncomment in `kustomization.yaml`
4. Remove Vault annotations from `deployment.yaml`
5. Update env var to use `secretKeyRef`

## References
[How to Access Shinobi outside your Network (LAN)](https://hub.shinobi.video/articles/view/pYUnteHIep5wUS0)<br>
[Link 2](docs.shinobi.video/remote/vpn)<br>