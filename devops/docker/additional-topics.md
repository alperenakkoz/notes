# Additional Topics

Miscellaneous Docker operational topics including container logging drivers and Dockerfile linting.

## Docker Logging

Docker captures container `stdout` and `stderr` streams through pluggable **logging drivers**. Configure them globally in `/etc/docker/daemon.json` (`log-driver`, `log-opts`) or per container with `--log-driver` and `--log-opt`.

| Driver | Description | Supports `docker logs` |
| --- | --- | --- |
| `json-file` | **Default.** Stores logs as JSON files on the host. Always configure `max-size` and `max-file` to prevent disk exhaustion. | Yes |
| `local` | Efficient binary format with built-in log rotation (default 100 MB across 5 files). | Yes |
| `journald` | Sends logs to the host `systemd` journal. | Yes |
| `syslog` | Forwards logs to a `syslog` daemon. | With dual logging |
| `fluentd` | Forwards logs to a Fluentd collector. | With dual logging |
| `awslogs` / `gcplogs` | Ships logs directly to Amazon CloudWatch or Google Cloud Logging. | With dual logging |
| `none` | Disables container logging completely. | No |

### Example Log Rotation (`daemon.json`)

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

> **Tip:** Prefer the `local` logging driver on Linux hosts when you do not need external log forwarding—it uses less disk space and rotates logs automatically.

Source: [Docker Docs — Configure logging drivers](https://docs.docker.com/engine/logging/)

## Dockerfile Linting

### Hadolint

**Hadolint** validates Dockerfiles against best practices and runs **ShellCheck** on inline shell commands inside `RUN` instructions.

```bash
docker run --rm -i hadolint/hadolint < Dockerfile
```

- Ignore specific rules inline (`# hadolint ignore=DL3008`) or via a `.hadolint.yaml` file.
- Integrates cleanly into CI/CD pipelines and editors.

Source: [Hadolint — GitHub](https://github.com/hadolint/hadolint)

### Docker Build Checks (Built-in)

BuildKit includes built-in Dockerfile lint checks that can be run without executing a full build:

```bash
docker buildx build --check .
```
