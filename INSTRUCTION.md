# RBAC Configuration – Validation Instructions

## 1. Create the Kind cluster

Create the Kubernetes cluster using `cluster.yml`:

```bash
kind create cluster --config cluster.yml
```

Verify that the cluster is running:

```bash
kubectl get nodes
```

## 2. Apply the RBAC manifest

Apply the RBAC configuration:

```bash
kubectl apply -f security/rbac.yml
```

Verify that all three resources were created:

```bash
kubectl get serviceaccount secrets-reader -n todoapp
kubectl get role secrets-reader -n todoapp
kubectl get rolebinding secrets-reader-binding -n todoapp
```

## 3. Apply the Deployment

Apply the application Deployment:

```bash
kubectl apply -f deployment.yml
```

**Important:** Ensure that the Deployment specifies the `secrets-reader` ServiceAccount:

```yaml
spec:
  template:
    spec:
      serviceAccountName: secrets-reader
```

Wait for the Deployment to become ready:

```bash
kubectl rollout status deployment/<deployment-name> -n todoapp
```

Verify that the pods are running:

```bash
kubectl get pods -n todoapp
```

## 4. Verify the Role permissions

Inspect the Role:

```bash
kubectl describe role secrets-reader -n todoapp
```

Expected permissions:

| Resource | API Group | Verb |
|---|---|---|
| secrets | core (`""`) | list |

The Role should grant permission to list Secrets only.

## 5. Verify the RoleBinding

Inspect the RoleBinding:

```bash
kubectl describe rolebinding secrets-reader-binding -n todoapp
```

Verify that:
- Subject is ServiceAccount `secrets-reader`.
- Subject namespace is `todoapp`.
- Role reference is `secrets-reader`.

## 6. Verify the ServiceAccount assigned to the pod

Get the name of a running application pod:

```bash
kubectl get pods -n todoapp
```

Set the pod name:

```bash
POD=$(kubectl get pods -n todoapp -o jsonpath='{.items[0].metadata.name}')
```

Verify which ServiceAccount the pod uses:

```bash
kubectl get pod $POD -n todoapp \
  -o jsonpath='{.spec.serviceAccountName}'
```

Expected output:

```text
secrets-reader
```

## 7. Validate access to Secrets from inside the pod

Open a shell inside the application pod:

```bash
kubectl exec -it $POD -n todoapp -- sh
```

Kubernetes automatically mounts the ServiceAccount token and CA certificate into the pod (unless automounting has been disabled).

Set the token and CA certificate paths:

```bash
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)

CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
```

Use the internal Kubernetes API service address:

```bash
APISERVER=https://kubernetes.default.svc
```

Send a GET request to list Secrets in the `todoapp` namespace:

```bash
curl --cacert ${CACERT} \
  --header "Authorization: Bearer ${TOKEN}" \
  -X GET ${APISERVER}/api/v1/namespaces/todoapp/secrets
```

**Expected result:** HTTP 200 OK.

The API should return a JSON response containing the Secrets in the `todoapp` namespace.

## 8. Validate restricted access from inside the pod

Try listing Pods in the same namespace:

```bash
curl --cacert ${CACERT} \
  --header "Authorization: Bearer ${TOKEN}" \
  -X GET ${APISERVER}/api/v1/namespaces/todoapp/pods
```

**Expected result:** HTTP 403 Forbidden.

The ServiceAccount should not be allowed to list Pods because the Role grants access only to Secrets.

Exit the pod:

```bash
exit
```