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
kubectl get pods
kubectl exec -it ipengine-net-benchmark-488656591-gjrpc /bin/bash
```

* specify container
```
kubectl exec -it ipengine-net-benchmark-488656591-gjrpc -c ipengine-net-benchmark-iperf-server /bin/bash
```

<br/><br/>

# kubectl port-forward
* If you have permission to your pod which is running a server on port 8000, run the following
```
kubectl get pods
kubectl port-forward ipengine-net-benchmark-488656591-gjrpc 8000:8000
```

* And open browser at http://localhost:8000

<br/><br/>

# kubectl logs
```
kubectl logs ipengine-net-benchmark-488656591-gjrpc
```

* if you have multiple containers in a pod, use `-c` to specify
```
kubectl logs ipengine-net-benchmark-488656591-gjrpc -c ipengine-net-benchmark
```