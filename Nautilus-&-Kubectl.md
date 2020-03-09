This is the document for nautilus cluster usage instruction.

### Persistent Volume
1. create persistent volume

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvname
spec:
  storageClassName: rook-ceph-block
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
```

2. list persistent volume.   
`kubectl get pvc -n carl-uci`

3. delete persistent volume.  
`kubectl delete pvc pvname`

