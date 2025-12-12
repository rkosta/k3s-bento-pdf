# BentoPDF on k3s

Kubernetes manifests for deploying [BentoPDF](https://github.com/alam00000/bentopdf/) to a k3s cluster.

BentoPDF is a powerful, privacy-first, client-side PDF toolkit that allows you to manipulate, edit, merge, and process PDF files directly in your browser with 60+ tools.

## Quick Start

Deploy BentoPDF to your k3s cluster:

```bash
# Create namespace and apply all manifests
kubectl apply -f bentopdf-namespace.yaml
kubectl apply -f bentopdf-deployment.yaml
kubectl apply -f bentopdf-service.yaml
kubectl apply -f bentopdf-ingress.yaml

# Or apply everything at once
kubectl apply -f .
```

All resources are deployed in the `bentopdf` namespace for better organization and isolation.

## Accessing BentoPDF

### Option 1: Via Ingress (Recommended)

1. Update the host in [bentopdf-ingress.yaml](bentopdf-ingress.yaml) to match your domain:
   ```yaml
   spec:
     rules:
     - host: bentopdf.yourdomain.com  # Change this
   ```

2. Apply the updated ingress:
   ```bash
   kubectl apply -f bentopdf-ingress.yaml
   ```

3. Access BentoPDF at `http://bentopdf.yourdomain.com`

### Option 2: Port Forwarding (Testing)

Forward port 3000 to the BentoPDF service:

```bash
kubectl port-forward -n bentopdf service/bentopdf 3000:80
```

Access at `http://localhost:3000`

### Option 3: NodePort Service

Modify [bentopdf-service.yaml](bentopdf-service.yaml) to use NodePort:

```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30000  # Choose a port between 30000-32767
```

Access at `http://<node-ip>:30000`

## Configuration

### Enable Simple Mode

To enable the minimal interface without marketing elements, uncomment the environment variable in [bentopdf-deployment.yaml](bentopdf-deployment.yaml):

```yaml
env:
- name: SIMPLE_MODE
  value: "true"
```

Then reapply:
```bash
kubectl apply -f bentopdf-deployment.yaml
```

### Resource Limits

The deployment includes default resource requests and limits:
- Memory: 128Mi-512Mi
- CPU: 100m-500m

Adjust these in [bentopdf-deployment.yaml](bentopdf-deployment.yaml) based on your needs.

### Scaling

Increase replicas for high availability:

```bash
kubectl scale deployment bentopdf -n bentopdf --replicas=3
```

Or edit [bentopdf-deployment.yaml](bentopdf-deployment.yaml):
```yaml
spec:
  replicas: 3
```

## HTTPS/TLS Setup with Traefik

k3s comes with Traefik pre-installed. To enable HTTPS:

### Option 1: Using cert-manager (Recommended for Production)

1. Install cert-manager:
   ```bash
   kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml
   ```

2. Create a ClusterIssuer for Let's Encrypt:
   ```bash
   cat <<EOF | kubectl apply -f -
   apiVersion: cert-manager.io/v1
   kind: ClusterIssuer
   metadata:
     name: letsencrypt-prod
   spec:
     acme:
       server: https://acme-v02.api.letsencrypt.org/directory
       email: your-email@example.com  # Change this
       privateKeySecretRef:
         name: letsencrypt-prod
       solvers:
       - http01:
           ingress:
             class: traefik
   EOF
   ```

3. Update [bentopdf-ingress.yaml](bentopdf-ingress.yaml) - uncomment the annotations and TLS section:
   ```yaml
   annotations:
     cert-manager.io/cluster-issuer: letsencrypt-prod
     traefik.ingress.kubernetes.io/redirect-entry-point: https
     traefik.ingress.kubernetes.io/redirect-permanent: "true"
   spec:
     tls:
     - hosts:
       - bentopdf.yourdomain.com
       secretName: bentopdf-tls
   ```

### Option 2: Using Self-Signed Certificate (Testing)

```bash
# Generate self-signed certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=bentopdf.teamnub.lan"

# Create TLS secret
kubectl create secret tls bentopdf-tls -n bentopdf \
  --key=tls.key --cert=tls.crt

# Update ingress to use the TLS secret (uncomment tls section in bentopdf-ingress.yaml)
```

## Monitoring

Check deployment status:

```bash
# View all resources in the namespace
kubectl get all -n bentopdf

# View pods
kubectl get pods -n bentopdf -l app.kubernetes.io/name=bentopdf

# View service
kubectl get svc -n bentopdf bentopdf

# View ingress
kubectl get ingress -n bentopdf bentopdf

# View logs
kubectl logs -n bentopdf -l app.kubernetes.io/name=bentopdf --tail=100 -f
```

## Troubleshooting

### Pod not starting

```bash
kubectl describe pod -n bentopdf -l app.kubernetes.io/name=bentopdf
kubectl logs -n bentopdf -l app.kubernetes.io/name=bentopdf
```

### Ingress not working

Verify Traefik is running (k3s default):
```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik
```

### Check service endpoints

```bash
kubectl get endpoints -n bentopdf bentopdf
```

### Traefik Dashboard (Optional)

To access the Traefik dashboard for debugging:

```bash
# Port forward to Traefik dashboard
kubectl port-forward -n kube-system $(kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik -o name | head -1) 9000:9000

# Access at http://localhost:9000/dashboard/
```

### Check Traefik Ingress Routes

```bash
# View all ingresses managed by Traefik
kubectl get ingress -A

# Check Traefik CRDs (if using IngressRoute)
kubectl get ingressroute -A
```

## Updating

Update to the latest version:

```bash
kubectl rollout restart deployment/bentopdf -n bentopdf
```

Or update the image tag in [bentopdf-deployment.yaml](bentopdf-deployment.yaml) and reapply.

## Uninstalling

Remove all resources:

```bash
kubectl delete -f .
```

Or delete the entire namespace (removes all resources at once):

```bash
kubectl delete namespace bentopdf
```

## About BentoPDF

- **GitHub**: https://github.com/alam00000/bentopdf/
- **Features**: 60+ PDF tools including merge, split, rotate, convert, compress, encrypt, and more
- **Privacy**: 100% client-side processing - files never leave the user's device
- **License**: AGPL-3.0 (open-source) / Commercial license available

