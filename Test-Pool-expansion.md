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

Second is to delete one of the PVC's and recreate it, but pointing to a non existing PersistentVolume, lets take for example `0-minio-tenant-1-ss-0-0`

Here is the PVC yaml with an edited `spec.volumeName` field to whatever that doesn't exist.

```yaml
# pvc-0-0.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    v1.min.io/console: minio-tenant-1-console
    v1.min.io/pool: ss-0
    v1.min.io/tenant: minio-tenant-1
  name: 0-minio-tenant-1-ss-0-0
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
kubectl delete pvc -n minio-tenant-1 0-minio-tenant-1-ss-0-0
```

```sh
kubectk apply -f pvc-0-0.yaml
```

And then we verify that the PVC is in `pending` state and haven't been bound

```sh
kubectl get pvc -n minio-tenant-1                           
NAME                                                    STATUS    VOLUME                                     CAPACITY     ACCESS MODES   STORAGECLASS   AGE
0-minio-tenant-1-ss-0-0                                 Pending   nonexisting-volume                         0                           drive          20s
0-minio-tenant-1-ss-0-1                                 Bound     pvc-0fe33991-fa5a-4c52-a4d1-209a232c2154   5Gi          RWO            drive          65m
0-minio-tenant-1-ss-0-2                                 Bound     pvc-de981283-0aec-4b6d-8e1c-f685c9459832   5Gi          RWO            drive          65m
0-minio-tenant-1-ss-0-3                                 Bound     pvc-646d38f6-3eb9-4ac3-b155-b8e16ef98d0a   5Gi          RWO            drive          65m
0-minio-tenant-1-ss-0-4                                 Bound     pvc-ae6123e8-7284-4b49-865d-9cdb7461588d   5Gi          RWO            drive          65m
0-minio-tenant-1-ss-0-5                                 Bound     pvc-82a19316-d706-44b7-8c6e-4eb2216389fd   5Gi          RWO            drive          65m
1-minio-tenant-1-ss-0-0                                 Bound     pvc-0d73bd55-ba71-490e-a5c5-cff1d745c23c   5Gi          RWO            drive          65m
1-minio-tenant-1-ss-0-1                                 Bound     pvc-16d0a775-65ad-4e7a-a62e-d0f7ebe725db   5Gi          RWO            drive          65m
1-minio-tenant-1-ss-0-2                                 Bound     pvc-5219912b-fb8e-42f9-8450-f21a7385f6b1   5Gi          RWO            drive          65m
1-minio-tenant-1-ss-0-3                                 Bound     pvc-573f8b15-63d0-4b13-b8e5-b8eba37b98fc   5Gi          RWO            drive          65m
1-minio-tenant-1-ss-0-4                                 Bound     pvc-4ddc0df2-9f52-4676-8244-17141c4a8b02   5Gi          RWO            drive          65m
1-minio-tenant-1-ss-0-5                                 Bound     pvc-7ccd2599-85b1-48ee-b520-7b6203610350   5Gi          RWO            drive          65m
2-minio-tenant-1-ss-0-0                                 Bound     pvc-21bd093b-ef66-4ae7-99f9-58baebb2c3b4   5Gi          RWO            drive          65m
2-minio-tenant-1-ss-0-1                                 Bound     pvc-a637d7c1-83ea-468d-8633-f7553eaee4dd   5Gi          RWO            drive          65m
2-minio-tenant-1-ss-0-2                                 Bound     pvc-ec429c63-8e40-4c77-a817-9a96a5b7ca6f   5Gi          RWO            drive          65m
2-minio-tenant-1-ss-0-3                                 Bound     pvc-6ef5e53a-ad51-4cd5-816e-90fb09449463   5Gi          RWO            drive          65m
2-minio-tenant-1-ss-0-4                                 Bound     pvc-9f1a7edf-dea0-4fdc-86b1-66640519f314   5Gi          RWO            drive          65m
2-minio-tenant-1-ss-0-5                                 Bound     pvc-0321d813-7bb3-4703-b937-98d23ea16c66   5Gi          RWO            drive          65m
3-minio-tenant-1-ss-0-0                                 Bound     pvc-e4eab57f-95f5-4c50-aaeb-0011b9065739   5Gi          RWO            drive          65m
3-minio-tenant-1-ss-0-1                                 Bound     pvc-ddbc8260-1694-4add-a820-da3bd0994a90   5Gi          RWO            drive          65m
3-minio-tenant-1-ss-0-2                                 Bound     pvc-7afd4f85-e814-441e-9e09-f10524edf6f0   5Gi          RWO            drive          65m
3-minio-tenant-1-ss-0-3                                 Bound     pvc-731c8946-4cd1-4127-86ae-4e9f72d6cf9d   5Gi          RWO            drive          65m
3-minio-tenant-1-ss-0-4                                 Bound     pvc-f740bfbf-6487-4560-b94c-3a688522252b   5Gi          RWO            drive          65m
3-minio-tenant-1-ss-0-5                                 Bound     pvc-6dd9b5c1-4ee1-4f8d-8ec1-81a1d0c557fb   5Gi          RWO            drive          65m
minio-tenant-1-log-minio-tenant-1-log-0                 Bound     pvc-0d9eca1a-b76b-43c9-9b47-9e05f7aa30ad   5368709120   RWO            standard       65m
minio-tenant-1-prometheus-minio-tenant-1-prometheus-0   Bound     pvc-74482188-b603-4ea0-bd30-319587d12f7b   5Gi          RWO            standard       62m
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

Give it a couple minutes to provision, and verify that the node `minio-tenant-1-ss-0-0` have't came up and is still in `Pending` state

```sh
kubectl get pods -n minio-tenant-1
NAME                                             READY   STATUS             RESTARTS      AGE
minio-tenant-1-log-0                             1/1     Running            0             2m6s
minio-tenant-1-log-search-api-7d7599f747-kmsn9   0/1     CrashLoopBackOff   4 (35s ago)   2m3s
minio-tenant-1-prometheus-0                      2/2     Running            0             66s
minio-tenant-1-ss-0-0                            0/1     Pending            0             2m7s
minio-tenant-1-ss-0-1                            1/1     Running            0             2m7s
minio-tenant-1-ss-0-2                            1/1     Running            0             2m7s
minio-tenant-1-ss-0-3                            1/1     Running            0             2m7s
minio-tenant-1-ss-0-4                            1/1     Running            0             2m7s
minio-tenant-1-ss-0-5                            1/1     Running            0             2m7s
```

If you "describe" the pod, it will not be scheduled because the PV doesn't exists, message will say somenthing like this:

```sh
kubectl describe pod minio-tenant-1-ss-0-0 -n minio-tenant-1
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  3m3s  default-scheduler  0/13 nodes are available: pod has unbound immediate PersistentVolumeClaims. preemption: 0/13 nodes are available: 13 No preemption victims found for incoming pod..
```

and node `0` is offline

```sh
mc admin info kks --insecure
●  minio-tenant-1-ss-0-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000
   Uptime: offline
   Drives: 0/4 OK 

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
   Uptime: 1 minute 
   Version: 2023-01-20T02:05:44Z
   Network: 5/6 OK 
   Drives: 4/4 OK 
   Pool: 1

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
# Test expansion failed

Try to run an pool expansion

```sh
kubectl minio tenant expand minio-tenant-1 -n minio-tenant-1 --servers 6 --storage-class standard --volumes 24 --capacity 120Gi
```

On some of the pods of the new pool will see the error message indicating that the node `minio-tenant-1-ss-0-0` is not available

```
kubectl logs -n minio-tenant-1 minio-tenant-1-ss-1-5 

API: SYSTEM()
Time: 00:39:38 UTC 05/12/2023
Error: lookup minio-tenant-1-ss-0-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local on 10.96.0.10:53: no such host (*net.DNSError)
       host="minio-tenant-1-ss-0-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local"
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
mc: <ERROR> Unable to get service status. Get "https://localhost:9000/minio/admin/v3/info": dial tcp [::1]:9000: connect: connection refused.
```

# Update tenant minio image to patched

Apply the patch for version `minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.e85254918` to the tenant.

```sh
kubectl patch tenant minio-tenant-1 -n minio-tenant-1 --type=json \
-p='[{"op": "replace", "path": "/spec/image", "value": "minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.cca349fb9"}]'
```

Althoug the tenant was updated with the right image, I had to go and edit the statefulsets manually.

```sh
kubectl patch sts minio-tenant-1-ss-0 -n minio-tenant-1 --type=json \
-p='[{"op": "replace", "path": "/spec/template/spec/containers/0/image", "value": "minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.cca349fb9"}]'

kubectl patch sts minio-tenant-1-ss-1 -n minio-tenant-1 --type=json \
-p='[{"op": "replace", "path": "/spec/template/spec/containers/0/image", "value": "minio/minio:RELEASE.2023-01-20T02-05-44Z.hotfix.cca349fb9"}]'
```

The reason is: because of the failed state of the pools, the Operator is not doing further modifications to the Satefulset.

# Verify expansion still fails

After the Statefulset updates and the tenant pods restart with the new image the first pool pods are going to keep waiting for the node 0 to come up for a few minutes

```
kubectl logs minio-tenant-1-ss-0-1 -n minio-tenant-1 | tail
Time: 02:19:41 UTC 05/12/2023
Error: Read failed. Insufficient number of drives online (*errors.errorString)
       6: internal/logger/logger.go:258:logger.LogIf()
       5: cmd/prepare-storage.go:251:cmd.connectLoadInitFormats()
       4: cmd/prepare-storage.go:311:cmd.waitForFormatErasure()
       3: cmd/erasure-server-pool.go:107:cmd.newErasureServerPools()
       2: cmd/server-main.go:771:cmd.newObjectLayer()
       1: cmd/server-main.go:604:cmd.serverMain()
Waiting for a minimum of 12 drives to come online (elapsed 2m16s)
```

And second pool nodes are going to stay the same, not being able to reach the node `0-0`

```
Error: lookup minio-tenant-1-ss-0-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local on 10.96.0.10:53: no such host (*net.DNSError)
```

## After about 10 minutes 

nodes in first pool will start admiting second pool

```
k logs -n minio-tenant-1 minio-tenant-1-ss-0-1 | tail
Client 'https://minio-tenant-1-ss-1-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export2/v49' re-connected in 9m23.838391206s
Client 'https://minio-tenant-1-ss-1-3.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export2/v49' re-connected in 7m8.339836713s
Client 'https://minio-tenant-1-ss-1-5.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export3/v49' re-connected in 9m59.140653749s
Client 'https://minio-tenant-1-ss-1-4.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export1/v49' re-connected in 9m22.973682663s
Client 'https://minio-tenant-1-ss-1-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export2/v49' re-connected in 9m47.357015577s
Client 'https://minio-tenant-1-ss-1-5.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export2/v49' re-connected in 9m54.344705122s
Client 'https://minio-tenant-1-ss-1-3.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export3/v49' re-connected in 9m29.292418291s
Client 'https://minio-tenant-1-ss-1-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export3/v49' re-connected in 5m32.370157834s
Client 'https://minio-tenant-1-ss-1-0.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export2/v49' re-connected in 6m44.136124882s
Client 'https://minio-tenant-1-ss-1-1.minio-tenant-1-hl.minio-tenant-1.svc.cluster.local:9000/minio/storage/export2/v49' re-connected in 2m58.445137249s

```

nodes in second pool will initiate to join the pool

```
Waiting for the first server to format the drives (elapsed 3m1s)

Waiting for the first server to format the drives (elapsed 3m1s)

Waiting for the first server to format the drives (elapsed 3m2s)
```

But pools doesn't come up, they stay in that state