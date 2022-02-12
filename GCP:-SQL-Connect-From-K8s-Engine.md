# Resources
* [Connect from Google Kubernetes Engine](https://cloud.google.com/sql/docs/mysql/connect-kubernetes-engine)

<br/><br/>

# [Use Workload Identity](https://cloud.google.com/sql/docs/mysql/connect-kubernetes-engine#workload-identity)
![image](https://user-images.githubusercontent.com/5511042/153694525-d1ec4831-99d4-423d-bb9e-de9a27699227.png)

1. [Enable Workload Identity](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity): Must go through every step on this page.
2. Go back to [Use Workload Identity](https://cloud.google.com/sql/docs/mysql/connect-kubernetes-engine#workload-identity) and complete the rest with `Workload Identity` steps and `Cloud SQL Proxy` as a sidecar steps.
3. Use `127.0.0.1` as the host in your k8s server container that connects to the `Cloud SQL Proxy`.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <YOUR-DEPLOYMENT-NAME>
spec:
  selector:
    matchLabels:
      app: <YOUR-APPLICATION-NAME>
  template:
    metadata:
      labels:
        app: <YOUR-APPLICATION-NAME>
    spec:
      serviceAccountName: <YOUR-KSA-NAME>    # <---- workload identity here
      containers:
      - name: <YOUR-APPLICATION-NAME>
        # ... other container configuration
        env:
        - name: DB_HOST
          value: 127.0.0.1   # <----- use 127.0.0.1 as host
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: <YOUR-DB-SECRET>
              key: username
        - name: DB_PASS
          valueFrom:
            secretKeyRef:
              name: <YOUR-DB-SECRET>
              key: password
```