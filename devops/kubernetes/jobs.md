# Jobs

Source: [Kubernetes Docs — Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)

**Jobs** represent one-off tasks that run to completion and then stop.

A Job creates one or more Pods and retries failed executions until the specified number of completions succeed. Deleting a Job cleans up its Pods; suspending a Job deletes active Pods until it is resumed.

To run a Job on a recurring schedule, use a [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/).

## Job Manifest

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
          image: perl:5.34.0
          command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
```

## CronJob Manifest

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello
spec:
  schedule: "* * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: hello
              image: busybox:1.28
              imagePullPolicy: IfNotPresent
              command:
                - /bin/sh
                - -c
                - date; echo Hello from the Kubernetes cluster
          restartPolicy: OnFailure
```

## Inspecting Job Pods

```bash
kubectl get pods --selector=job-name=my-job
```
