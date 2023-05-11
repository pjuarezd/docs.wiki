Create a kind cluster, will start with a 6 nodes cluster

```yaml
#kind-cluster.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
  - role: worker
  - role: worker
  - role: worker
```

```sh
kind create cluster --config kind-cluster.yaml
```

Install operator version desired

```sh
kubectl apply -k github.com/minio/operator/resources/\?ref\=v4.5.8
```

Create a tenant
```
kubectl create namespace minio-tenant-1
kubectl minio tenant create minio-tenant-1    \
		--servers                 6   \
		--volumes                 24   \
		--capacity                5Gi \
		--storage-class           standard \
		--namespace               minio-tenant-1
```