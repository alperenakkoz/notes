# Jobs & CronJobs

Source: [Kubernetes Docs — Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) | [Kubernetes Docs — CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

**Jobs** (`batch/v1`) represent one-off or parallel batch tasks that run to completion and then stop.

A Job creates one or more Pods and retries failed executions until the specified number of completions succeed. Deleting a Job cleans up its Pods; setting `suspend: true` deletes active Pods until the Job is resumed. To run a Job on a recurring schedule, use a **`CronJob`** (`batch/v1`).

## Key Configuration Fields

| Resource | Field | Purpose |
| --- | --- | --- |
| **Job** | `completions` / `parallelism` | Total successful Pod completions required, and how many Pods can run concurrently. |
| **Job** | `completionMode` | `NonIndexed` *(default)* or **`Indexed`** (assigns each Pod a unique `JOB_COMPLETION_INDEX` `0..completions-1`, ideal for partitioned batch work). |
| **Job** | `backoffLimit` / `backoffLimitPerIndex` | Maximum retries before marking the Job (or an individual index in `Indexed` mode) as failed. |
| **Job** | `podFailurePolicy` | Rules distinguishing retriable failures (e.g., node eviction) from non-retriable container exit codes (`FailJob`, `Ignore`, `Count`). |
| **Job** | `ttlSecondsAfterFinished` | Automatically deletes the finished Job and its Pods after the specified number of seconds. |
| **Job** | `activeDeadlineSeconds` | Hard timeout for the entire Job before it is terminated as `DeadlineExceeded`. |
| **CronJob** | `schedule` / `timeZone` | Standard 5-field cron expression and optional IANA time zone (e.g., `UTC`, `America/New_York`). |
| **CronJob** | `concurrencyPolicy` | How to handle overlapping runs: `Allow` *(default)*, `Forbid`, or `Replace`. |

## Job Manifest (Indexed with TTL & Failure Policy)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-worker
spec:
  completions: 4
  parallelism: 2
  completionMode: Indexed
  backoffLimitPerIndex: 2
  ttlSecondsAfterFinished: 3600
  podFailurePolicy:
    rules:
      - action: FailJob
        onExitCodes:
          containerName: worker
          operator: In
          values: [42]
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: worker
          image: busybox:1.36
          command: ["sh", "-c", "echo Processing partition $JOB_COMPLETION_INDEX"]
```

> **Note:** Pods created by a Job must set `restartPolicy` to `Never` or `OnFailure` (never `Always`).

## CronJob Manifest

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello
spec:
  schedule: "*/5 * * * *"
  timeZone: "UTC"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      ttlSecondsAfterFinished: 600
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: hello
              image: busybox:1.36
              imagePullPolicy: IfNotPresent
              command:
                - /bin/sh
                - -c
                - date; echo Hello from the Kubernetes cluster
```

## Common Commands

```bash
# List Jobs and CronJobs
kubectl get jobs
kubectl get cronjobs

# Trigger an immediate one-off Job from an existing CronJob
kubectl create job --from=cronjob/hello hello-manual-run

# Inspect Pods created by a Job
kubectl get pods --selector=job-name=batch-worker
kubectl logs job/batch-worker
```
