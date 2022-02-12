# What is this?
One time job. As pods successfully complete, the Job tracks the successful completions.

<br/><br/>

# Resources
* [kubernetes jobs official doc](https://kubernetes.io/docs/concepts/workloads/controllers/job/)

<br/><br/>

# Example
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl
        command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
```