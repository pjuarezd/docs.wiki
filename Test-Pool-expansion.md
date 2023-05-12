# Pool expansion with one node down in pool 1

## Create a kind cluster

In this case will create a `one` master, `12` nodes cluster

Then we create the kind cluster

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

## Install krew plugin for minio

If using a version of operator other than `latest` is highly recommended to download the corresponding kubectl-minio command line tool version

For example, using v4.5.8 download from the releases page https://github.com/minio/operator/releases/tag/v4.5.8

Otherwise, if using latest Operator version, just install it with krew

```sh
kubectl krew install minio
```

I will be using v4.5.8, it is installed by copying the binary to `/Users/pedro/.krew/bin/kubectl-minio`


## Install operator version desired

```sh
kubectl apply -k github.com/minio/operator/resources/\?ref\=v4.5.8
```

Or with krew plugin

```sh
krew minio init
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
  --storage-class           standard \
  --namespace               minio-tenant-1  \
  --image minio/minio:RELEASE.2023-01-20T02-05-44Z
```

Now a tenant with 6 pods and each pod will have 4 drives assigned, we give it a moment to initialize.

```sh
kubectl port-forward service/minio -n minio-tenant-1 9000:443
mc alias set kks https://localhost:9000 key secret --insecure
mc admin info kks --insecure
●  minio-tenant-1-ss-0-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 10 minutes
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK
   Pool: 1

●  minio-tenant-1-ss-0-1.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 10 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-2.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 10 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-3.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 10 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 10 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-5.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 10 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1
```

# Simulate drive not available

Now we do the trick, first we eliminate the tenant, this will remote the statefulset and the nodes, but will not remove the PersistenVolumeClaims

```sh

kubectl minio tenant delete -n minio-tenant-1 minio-tenant-1
```

Second is to delete one of the PVC's and recreate it, but pointing to a non existing PersistentVolume, lets take for example `3-minio-tenant-1-ss-0-4`

Here is the PVC yaml with an edited `spec.volumeName` field to whatever that doesn't exist.

```yaml
# pvc-0-4.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    v1.min.io/console: minio-tenant-1-console
    v1.min.io/pool: ss-0
    v1.min.io/tenant: minio-tenant-1
  name: 3-minio-tenant-1-ss-0-4
  namespace: minio-tenant-1
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard
  volumeMode: Filesystem
  volumeName: nonexisting-volume
```

```sh
kubectl delete pvc -n minio-tenant-1 3-minio-tenant-1-ss-0-4
```

```sh
kubectk apply -f pvc-0-4.yaml
```

And then we verify that the PVC is in `pending` state and haven't been bound

```sh
kubectl get pvc -n minio-tenant-1     
NAME                                                    STATUS    VOLUME                                     CAPACITY     ACCESS MODES   STORAGECLASS   AGE
0-minio-tenant-1-ss-0-0                                 Bound     pvc-e85f3596-b9e5-4a5c-99db-50618f16c1f7   5Gi          RWO            standard       7m30s
0-minio-tenant-1-ss-0-1                                 Bound     pvc-e345906f-8c92-408e-87d5-5b1f86bb93f7   5Gi          RWO            standard       7m30s
0-minio-tenant-1-ss-0-2                                 Bound     pvc-3b1ff8b5-b93f-4f6b-b5aa-1371359d84fc   5Gi          RWO            standard       7m30s
0-minio-tenant-1-ss-0-3                                 Bound     pvc-3dd7856e-67cc-4e5c-ad3c-d4da2321e628   5Gi          RWO            standard       7m30s
0-minio-tenant-1-ss-0-4                                 Bound     pvc-55021830-e8cc-49b6-84b6-e997aa9d0232   5Gi          RWO            standard       7m29s
0-minio-tenant-1-ss-0-5                                 Bound     pvc-8f946a7b-cb67-4958-93bf-20fe24359831   5Gi          RWO            standard       7m29s
1-minio-tenant-1-ss-0-0                                 Bound     pvc-38a06d3f-fd0a-4a06-9a20-0ceb3f7530af   5Gi          RWO            standard       7m30s
1-minio-tenant-1-ss-0-1                                 Bound     pvc-74e7e4b4-08a4-4253-9d9a-df04704dac62   5Gi          RWO            standard       7m30s
1-minio-tenant-1-ss-0-2                                 Bound     pvc-fb2235a7-fe97-4b2d-9814-31b1e8709df3   5Gi          RWO            standard       7m30s
1-minio-tenant-1-ss-0-3                                 Bound     pvc-9976682b-b88e-4bb3-a1da-da0ef6b09326   5Gi          RWO            standard       7m30s
1-minio-tenant-1-ss-0-4                                 Bound     pvc-eca1de00-ad91-4116-bf31-0a31a01a8d4e   5Gi          RWO            standard       7m29s
1-minio-tenant-1-ss-0-5                                 Bound     pvc-78a39a74-dd0f-4fa1-aa6e-ede95bd132a0   5Gi          RWO            standard       7m28s
2-minio-tenant-1-ss-0-0                                 Bound     pvc-599dc759-ec23-4871-9791-0c3b66fbd17e   5Gi          RWO            standard       7m30s
2-minio-tenant-1-ss-0-1                                 Bound     pvc-20c12992-ccd3-47d9-b39b-4c66392653e9   5Gi          RWO            standard       7m30s
2-minio-tenant-1-ss-0-2                                 Bound     pvc-e74c7568-afcb-451d-acf9-0275002fdaed   5Gi          RWO            standard       7m30s
2-minio-tenant-1-ss-0-3                                 Bound     pvc-fecde072-f547-44ee-8981-1c7217aa217a   5Gi          RWO            standard       7m30s
2-minio-tenant-1-ss-0-4                                 Bound     pvc-9e7293ed-ed88-40aa-9145-08042d7a82ab   5Gi          RWO            standard       7m29s
2-minio-tenant-1-ss-0-5                                 Bound     pvc-f555fa42-78d8-4469-b105-3a14d64e2f56   5Gi          RWO            standard       7m29s
3-minio-tenant-1-ss-0-0                                 Bound     pvc-f694c4f5-cdc1-4c08-afce-889c484a54ef   5Gi          RWO            standard       7m30s
3-minio-tenant-1-ss-0-1                                 Bound     pvc-116b65d5-62ee-4bc6-b589-02fad0991853   5Gi          RWO            standard       7m30s
3-minio-tenant-1-ss-0-2                                 Bound     pvc-ba75d1c9-cfd1-4ec6-914e-08b7a81c6b77   5Gi          RWO            standard       7m30s
3-minio-tenant-1-ss-0-3                                 Bound     pvc-20075b57-95ac-43f9-ad0a-f2f67302128c   5Gi          RWO            standard       7m29s
3-minio-tenant-1-ss-0-4                                 Pending   nonexisting-volume                         0                           drive          25s
3-minio-tenant-1-ss-0-5                                 Bound     pvc-4770fa73-6002-4079-b3ef-a8fc8d3cefb2   5Gi          RWO            standard       7m29s
minio-tenant-1-log-minio-tenant-1-log-0                 Bound     pvc-e083b078-967f-4783-9d8e-f08cea6541f6   5368709120   RWO            standard       7m28s
minio-tenant-1-prometheus-minio-tenant-1-prometheus-0   Bound     pvc-093c8e3c-6bbb-4351-b1c8-5d2d78400534   5Gi          RWO            standard       5m29s
```

Then we re-create the tenant, now with the patched image `minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.cca349fb9`

```sh
kubectl minio tenant create minio-tenant-1  \
  --servers                 6               \
  --volumes                 24              \
  --capacity                120Gi             \
  --storage-class           standard \
  --namespace               minio-tenant-1  \
  --image minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.cca349fb9
```

Give it a couple minutes to provision, and verify that the node `3-minio-tenant-1-ss-0-4` have't came up and is still in `Pending` state

```sh
kubectl get pods -n minio-tenant-1
NAME                                             READY   STATUS             RESTARTS      AGE
minio-tenant-1-log-0                             1/1     Running            0             31s
minio-tenant-1-log-search-api-7d7599f747-m98zm   0/1     CrashLoopBackOff   2 (14s ago)   29s
minio-tenant-1-ss-0-0                            1/1     Running            0             33s
minio-tenant-1-ss-0-1                            1/1     Running            0             33s
minio-tenant-1-ss-0-2                            1/1     Running            0             33s
minio-tenant-1-ss-0-3                            1/1     Running            0             33s
minio-tenant-1-ss-0-4                            0/1     Pending            0             33s
minio-tenant-1-ss-0-5                            1/1     Running            0             33s
```

If you "describe" the pod, it will not be scheduled because the PV doesn't exists, message will say somenthing like this:

```sh
kubectl describe pod minio-tenant-1-ss-0-4 -n minio-tenant-1
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  3m3s  default-scheduler  0/13 nodes are available: pod has unbound immediate PersistentVolumeClaims. preemption: 0/13 nodes are available: 13 No preemption victims found for incoming pod..
```

and node `minio-tenant-1-ss-0-4` is offline

```sh
mc admin info kks --insecure
●  minio-tenant-1-ss-0-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-1.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-2.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-3.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: offline
   Drives: 0/4 OK 

●  minio-tenant-1-ss-0-5.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

Pools:
   1st, Erasure sets: 2, Drives per erasure set: 12

1 node offline, 20 drives online, 4 drives offline
```

# Test create expansion pool

Try to run an pool expansion

```sh
kubectl minio tenant expand minio-tenant-1 -n minio-tenant-1 --servers 6 --storage-class standard --volumes 24 --capacity 120Gi
```

On some of the pods of the new pool will see the error message indicating that the node `minio-tenant-1-ss-0-4` is not available

```
kubectl logs -n minio-tenant-1 minio-tenant-1-ss-1-5 

API: SYSTEM()
Time: 00:39:38 UTC 05/12/2023
Error: lookup minio-tenant-1-ss-0-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local on 10.96.0.10:53: no such host (*net.DNSError)
       host="minio-tenant-1-ss-0-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local"
       9: internal/logger/logger.go:258:logger.LogIf()
       8: internal/logger/logonce.go:104:logger.(*logOnceType).logOnceIf()
       7: internal/logger/logonce.go:135:logger.LogOnceIf()
       6: cmd/endpoint.go:429:cmd.hostResolveToLocalhost()
       5: cmd/endpoint.go:476:cmd.Endpoints.UpdateIsLocal()
       4: cmd/endpoint.go:674:cmd.CreateEndpoints()
       3: cmd/endpoint-ellipses.go:383:cmd.createServerEndpoints()
       2: cmd/server-main.go:220:cmd.serverHandleCmdArgs()
       1: cmd/server-main.go:524:cmd.serverMain()
```

On any of the pods of the first pool will see that minio complain on non enougj drives available

```
kubectl logs -n minio-tenant-1 minio-tenant-1-ss-0-1 | tail   
Time: 00:48:30 UTC 05/12/2023
Error: Read failed. Insufficient number of drives online (*errors.errorString)
       6: internal/logger/logger.go:258:logger.LogIf()
       5: cmd/prepare-storage.go:251:cmd.connectLoadInitFormats()
       4: cmd/prepare-storage.go:311:cmd.waitForFormatErasure()
       3: cmd/erasure-server-pool.go:107:cmd.newErasureServerPools()
       2: cmd/server-main.go:771:cmd.newObjectLayer()
       1: cmd/server-main.go:604:cmd.serverMain()
Waiting for a minimum of 12 drives to come online (elapsed 8m0s)
```

And minio service will be down

```sh
mc admin info kks --insecure                      
mc: <ERROR> Unable to get service status. Server not initialized, please try again.
```

# Verify expansion status

After the Statefulset updates and the tenant pods restart with the new image get again the cluster state

```
mc admin info kks --insecure
●  minio-tenant-1-ss-0-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 2 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-1.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 2 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-2.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 2 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-3.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 2 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-0-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: offline
   Drives: 0/4 OK 

●  minio-tenant-1-ss-0-5.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 2 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 1

●  minio-tenant-1-ss-1-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 2 minutes 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 2

●  minio-tenant-1-ss-1-1.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 2

●  minio-tenant-1-ss-1-2.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 2

●  minio-tenant-1-ss-1-3.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 2

●  minio-tenant-1-ss-1-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 2

●  minio-tenant-1-ss-1-5.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 11/12 OK 
   Drives: 4/4 OK 
   Pool: 2

Pools:
   1st, Erasure sets: 2, Drives per erasure set: 12
   2nd, Erasure sets: 2, Drives per erasure set: 12
```
