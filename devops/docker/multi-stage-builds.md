# Multi-Stage Builds

With multi-stage builds, you use multiple `FROM` statements in a single Dockerfile. Each `FROM` starts a new build stage (optionally with a different base image), and you can selectively copy only the required build artifacts into the final image—keeping it small and free of build-time dependencies.

Source: [Docker Docs — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)

## Shared Base Stage

```docker
# syntax=docker/dockerfile:1

FROM alpine:latest AS builder
RUN apk --no-cache add build-base

FROM builder AS build1
COPY source1.cpp source.cpp
RUN g++ -o /binary source.cpp

FROM builder AS build2
COPY source2.cpp source.cpp
RUN g++ -o /binary source.cpp
```

## Minimal Final Image (`FROM scratch`)

```docker
# syntax=docker/dockerfile:1
FROM golang:1.24
WORKDIR /src
COPY <<EOF ./main.go
package main

import "fmt"

func main() {
  fmt.Println("hello, world")
}
EOF
RUN go build -o /bin/hello ./main.go

FROM scratch
COPY --from=0 /bin/hello /bin/hello
CMD ["/bin/hello"]
```
