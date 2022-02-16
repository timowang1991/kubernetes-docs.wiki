# k8s dashboard

### Screenshot
![image](https://user-images.githubusercontent.com/5511042/153694936-5de5df1f-8b4e-4aeb-9cb2-e87c55fd7ae5.png)

<br/><br/>

### How to start
follow the steps here from [k8s docs](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/#deploying-the-dashboard-ui)

* start dashboard

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.4.0/aio/deploy/recommended.yaml
kubectl apply -f k8s/dash-admin-user.yaml
kubectl apply -f k8s/dash-clusterrole.yaml
kubectl proxy
```

* open browser: http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
  * if you see empty dashboard, log out then log in again with the token in the next step

* get token if you need to login
![image](https://user-images.githubusercontent.com/5511042/153694900-5f7af0ca-bff6-431a-a6d0-4f4052e71da2.png)
```
kubectl -n kubernetes-dashboard get secret $(kubectl -n kubernetes-dashboard get sa/admin-user -o jsonpath="{.secrets[0].name}") -o go-template="{{.data.token | base64decode}}"
```

<br/><br/>

### How to stop

```
kubectl delete -f k8s/dash-admin-user.yaml
kubectl delete -f k8s/dash-clusterrole.yaml
kubectl proxy
```

<br/><br/>

# [k8s lens](https://k8slens.dev/)


<br/><br/>