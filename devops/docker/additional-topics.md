# Additional Topics

## Docker Logging

Docker captures container `stdout` and `stderr` streams through pluggable **logging drivers**.

- **Default driver**: `json-file` (stores logs as JSON on the host; configure log rotation via `max-size` and `max-file` to prevent disk exhaustion).
- **Other common drivers**: `local` (efficient binary format with built-in rotation), `journald`, `syslog`, `fluentd`, `awslogs`, `gcplogs`, and `none`.
- **Configuration**: Set globally in `/etc/docker/daemon.json` (`"log-driver"`, `"log-opts"`) or per container with `--log-driver` and `--log-opt`.
- **Viewing logs**: Use `docker logs <container>` (supported by `local`, `json-file`, and `journald`, or dual-logging-enabled drivers).

Source: [Docker Docs — Configure logging drivers](https://docs.docker.com/engine/logging/)

## Hadolint

**Hadolint** is a Dockerfile linter that validates Dockerfiles against best practices and runs **ShellCheck** on inline shell commands inside `RUN` instructions.

```bash
docker run --rm -i hadolint/hadolint < Dockerfile
```

- Supports ignoring specific rules inline (`# hadolint ignore=DL3008`) or via a `.hadolint.yaml` configuration file.
- Integrates easily into CI/CD pipelines and editors.

Source: [Hadolint — GitHub](https://github.com/hadolint/hadolint?tab=readme-ov-file#how-to-use)

