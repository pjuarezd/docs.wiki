## Create a kind cluster

In this case will create a `one` master, `12` nodes cluster

First, we will create a dir in the host machine for each drive to simulate, those be mounted in a kind cluster

```sh
mkdir -p -m777 /tmp/mounts/{1..12}-pv-{1..8}
```

Then we create the kind cluster, please notice how 8 dirs are mounted as a drive on each worker node, pointing to a dir in the host machine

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

## Install operator version desired

```sh
kubectl apply -k github.com/minio/operator/resources/\?ref\=v4.5.8
```

## Install directpv

```sh
kubectl krew install directpv
kubectl directpv install
```

## Create the persistent volumes

There is a file prepared for 12 nodes with 8 persistent volumes each in this example file
https://github.com/pjuarezd/docs/blob/main/test-pool-expansion/pv.yaml

```sh
kubectl apply -f pv.yaml
```

## Install krew pluaing for minio

If using a version of operator other than `latest` is recommended to download the corresponding kubectl-minio command line tool.

For example, using v4.5.8 download from the releases page
https://github.com/minio/operator/releases/tag/v4.5.8

Otherwise, if using latest Operator version, just install it with krew

```sh
kubectl krew install minio
```

## Create a tenant

```
# Create the namespace
kubectl create namespace minio-tenant-1

# Create the tenant
kubectl minio tenant create minio-tenant-1  \
  --servers                 6               \
  --volumes                 24              \
  --capacity                120Gi             \
  --storage-class           directpv-min-io \
  --namespace               minio-tenant-1  \
  --image minio:RELEASE.2023-01-20T02-05-44Z
```

## Update tenant minio image to desired

Apply the patch for example for version `minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.e85254918`

```sh
kubectl patch tenant minio-tenant-1 -n minio-tenant-1 --type=json \
-p='[{"op": "replace", "path": "/spec/image", "value": "minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.e85254918"}]'
```