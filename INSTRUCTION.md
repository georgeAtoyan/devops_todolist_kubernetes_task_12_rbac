# RBAC Configuration – Validation Instructions

## 1. Apply the RBAC manifest

Apply the `rbac.yml` manifest:

```bash
kubectl apply -f rbac.yml
```

Verify that all three resources were created:

```bash
kubectl get serviceaccount secrets-reader -n todoapp
kubectl get role secrets-reader -n todoapp
kubectl get rolebinding secrets-reader-binding -n todoapp
```

## 2. Verify the Role permissions

Inspect the Role:

```bash
kubectl describe role secrets-reader -n todoapp
```

Expected permissions:

| Resource | API Group | Verb |
|---|---|---|
| secrets | core (`""`) | list |

The Role should grant permission to list Secrets only.

## 3. Verify the RoleBinding

Inspect the RoleBinding:

```bash
kubectl describe rolebinding secrets-reader-binding -n todoapp
```

Verify that:
- Subject is ServiceAccount `secrets-reader`.
- Subject namespace is `todoapp`.
- Role reference is `secrets-reader`.

## 4. Obtain the API server address and CA certificate

Get the API server address:

```bash
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'
```

Set the API server address:

```bash
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
```

Extract the cluster CA certificate:

```bash
kubectl config view --raw --minify \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' \
  | base64 -d > ca.crt
```

Set the certificate path:

```bash
CACERT=ca.crt
```

## 5. Generate a ServiceAccount token

Generate a token for the `secrets-reader` ServiceAccount:

```bash
TOKEN=$(kubectl create token secrets-reader -n todoapp)
```

This token will authenticate requests to the Kubernetes API server as:

```text
system:serviceaccount:todoapp:secrets-reader
```

## 6. Validate access to Secrets

Send a GET request to list Secrets in the `todoapp` namespace:

```bash
curl --cacert ${CACERT} \
  --header "Authorization: Bearer ${TOKEN}" \
  -X GET ${APISERVER}/api/v1/namespaces/todoapp/secrets
```

**Expected result:** HTTP 200 OK.

The API should return a JSON response containing the Secrets in the `todoapp` namespace.

## 7. Validate restricted access

Try listing Pods in the same namespace:

```bash
curl --cacert ${CACERT} \
  --header "Authorization: Bearer ${TOKEN}" \
  -X GET ${APISERVER}/api/v1/namespaces/todoapp/pods
```

**Expected result:** HTTP 403 Forbidden.

The ServiceAccount should not be allowed to list Pods because the Role grants access only to Secrets.
