# kubectl apply/delete
## How to start
```
kubectl apply -f k8s/
kubectl get pods
kubectl get deployments
```
## How to stop
```
kubectl delete -f k8s
```

<br/><br/>

# k8s persistent volume
```
kubectl get pv  # persistent volume
kubectl get pvc
```

<br/><br/>

# kubectl exec
```
kubectl exec -it ipengine-net-benchmark-488656591-gjrpc /bin/bash
```

* specify container
```
kubectl exec -it ipengine-net-benchmark-488656591-gjrpc -c ipengine-net-benchmark-iperf-server /bin/bash
```

<br/><br/>