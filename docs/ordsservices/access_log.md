# ORDS HTTP Access Log Persistence

`OrdsSrvs` can persist ORDS HTTP access logs by creating a PersistentVolumeClaim and mounting it at the ORDS access-log directory.

Use access-log persistence when access logs must survive pod restarts or when logs must be retained on external storage for operational review.

## Enable Access Logs

Enable ORDS HTTP access logging with `spec.globalSettings."enable.standalone.access.log"`:

```yaml
apiVersion: database.oracle.com/v4
kind: OrdsSrvs
metadata:
  name: ordssrvs-logging
  namespace: ordsnamespace
spec:
  image: container-registry.oracle.com/database/ords:25.1.0
  accessLogPersistence:
    size: 20Gi
    accessMode: ReadWriteMany
    storageClass: ""
    volumeName: acclog-pv
  globalSettings:
    enable.standalone.access.log: true
    standalone.access.log.retainDays: 90
  poolSettings:
    - poolName: default
      db.connectionType: customurl
      db.customURL: jdbc:oracle:thin:@//dbhost:1521/FREEPDB1
      db.username: ORDS_PUBLIC_USER
      db.secret:
        secretName: db-auth
  serviceAccountName: ordssrvs-sa
```

When access-log persistence is enabled, the controller creates a PVC named:

```text
<ordssrvs-name>-access-log-pvc
```

The PVC is mounted in the ORDS init and runtime containers at:

```text
/opt/oracle/sa/log/global
```

ORDS writes daily access-log files such as:

```text
ords_YYYY_MM_DD.log
```

## Persistence Attributes

`spec.accessLogPersistence` controls the PVC used for access logs.

| Attribute | Description |
| --- | --- |
| `size` | Requested PVC size. Defaults to `2Gi` when omitted. |
| `accessMode` | PVC access mode. Defaults to `ReadWriteOnce` when omitted. Use `ReadWriteMany` for more than one pod. |
| `storageClass` | StorageClass name. If omitted or empty, the PVC is created with `storageClassName: ""` and does not use the cluster default StorageClass. |
| `volumeName` | Existing PersistentVolume name for static binding. |

These fields are applied when the PVC is created. Updating them later does not resize, replace, or rebind the existing PVC.

## Static PersistentVolume

For simple testing, you can create a static `hostPath` PersistentVolume and reference it with `volumeName`. This is useful for local or lab environments where you can inspect the host path directly.

For production, use a storage backend that matches your cluster and availability requirements, such as an RWX-capable CSI driver when running multiple replicas or a DaemonSet.

Example `hostPath` PersistentVolume for local testing:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: acclog-local-pv
spec:
  capacity:
    storage: 20Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /mnt/acclog
```

Then reference it from the `OrdsSrvs` resource:

```yaml
spec:
  accessLogPersistence:
    volumeName: acclog-local-pv
    storageClass: ""
    size: 20Gi
    accessMode: ReadWriteMany
```

## Retention

The controller enables the ORDS standalone-mode setting `standalone.access.log` for HTTP access logs.

Use `spec.globalSettings."standalone.access.log.retainDays"` to set access-log retention:

```yaml
spec:
  globalSettings:
    enable.standalone.access.log: true
    standalone.access.log.retainDays: 90
```

The controller writes this value to ORDS global settings:

```xml
<entry key="standalone.access.log.retainDays">90</entry>
```

## Multiple Replicas and DaemonSet

When access-log persistence is enabled, the controller mounts the shared PVC with a pod-specific subpath. ORDS keeps writing to the same path inside each container:

```text
/opt/oracle/sa/log/global/ords_YYYY_MM_DD.log
```

On the PersistentVolume, each pod writes into its own directory:

```text
/mnt/acclog/<pod-name>/ords_YYYY_MM_DD.log
```

This prevents multiple ORDS pods from writing to the same access-log file on a shared volume.

For `spec.replicas` greater than `1`, or when `spec.workloadType` is `DaemonSet`, access-log persistence requires:

```yaml
accessMode: ReadWriteMany
```

If another access mode is used, the controller reports an `InvalidSpec` warning and does not continue with the deployment.

## Verify the PVC and Logs

Check the generated PVC:

```bash
kubectl get pvc -n ordsnamespace <ordssrvs-name>-access-log-pvc -o wide
```

Check the access-log mount inside a pod:

```bash
kubectl exec -n ordsnamespace deploy/<ordssrvs-name> -c <ordssrvs-name> -- \
  ls -la /opt/oracle/sa/log/global
```

For a static hostPath PV, check the host path:

```bash
ls -l /mnt/acclog
ls -l /mnt/acclog/<pod-name>
```

For multiple replicas, expect one directory per pod on the PV.
