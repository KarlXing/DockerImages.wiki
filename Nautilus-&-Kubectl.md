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

### GPU/CPU Usage Alert
When the overall GPU/CPU Usage is under a threshold like 50%, there will be warning emails from nautilus system. However, for some reinforcement learning tasks, it's sort of an unsolvable problem cause the training data is generated on the fly. One solution is using weaker GPUs. Another solution is creating a GPU hungry job even doing nothing.