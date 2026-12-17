# Multi-Stage Builds

Multi-stage builds use multiple `FROM` statements in a single `Dockerfile`. Each `FROM` begins a new stage (optionally with a different base image), allowing you to copy only the compiled artifacts into the final runtime image—keeping it minimal, fast to pull, and free of build-time tools.

Source: [Docker Docs — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)

## Minimal Final Image (`FROM scratch`)

```dockerfile
# syntax=docker/dockerfile:1

# Stage 1: Build a statically linked binary
FROM golang:1.24 AS builder
WORKDIR /src
COPY <<EOF ./main.go
package main

import "fmt"

func main() {
  fmt.Println("hello, world")
}
EOF
RUN CGO_ENABLED=0 go build -o /bin/hello ./main.go

# Stage 2: Minimal runtime image containing only the binary
FROM scratch
COPY --from=builder /bin/hello /bin/hello
ENTRYPOINT ["/bin/hello"]
```

> **Tip:** Always name your build stages (`AS builder`) and reference them by name (`--from=builder`) rather than numeric index (`--from=0`) so inserting new stages does not break `COPY` instructions.

## Shared Base Stage & Targeted Builds

BuildKit evaluates independent stages in parallel and skips stages that are not needed for the requested target:

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine:latest AS base
RUN apk --no-cache add build-base

FROM base AS build1
COPY source1.cpp source.cpp
RUN g++ -o /binary source.cpp

FROM base AS build2
COPY source2.cpp source.cpp
RUN g++ -o /binary source.cpp
```

Build a specific stage with `--target`:

```bash
docker buildx build --target build1 -t myapp:build1 .
```
