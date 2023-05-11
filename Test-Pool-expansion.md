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