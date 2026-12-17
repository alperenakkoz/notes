# Dockerizing Example

A complete GitHub Actions workflow that builds container images, verifies them with Docker Compose and Minikube, and pushes them to Docker Hub.

See [My Docker and Kubernetes Experience with MSSQL and .NET](../../my-dockerize-and-k8s-experience-with-mssql-and-.net.md) for the `Dockerfile` and Docker Compose setup behind this workflow.

Source: [Library-Website — `.github/workflows/dockerize.yaml`](https://github.com/alperenakkoz/Library-Website/blob/master/.github/workflows/dockerize.yaml)

> **Note:** The workflow below updates the action major versions from the original repository (`actions/checkout@v4`, `docker/setup-buildx-action@v3`, `docker/login-action@v3`) to current major versions (`@v7` and `@v4`).

## Workflow (`.github/workflows/dockerize.yaml`)

```yaml
name: Dockerize and Test with Kubernetes

on: [push]

jobs:
  Build_Test_Deploy:
    runs-on: ubuntu-latest
    name: Build, Test, and Deploy using Docker & Kubernetes
    env:
      MSSQL_SA_PASSWORD: ${{ secrets.MSSQL_PASSWORD }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      # Set up Minikube
      - name: Start Minikube
        id: minikube
        uses: medyagh/setup-minikube@latest

      - name: Load images into Minikube # minikube image load works too, but it's slower
        run: |
          eval $(minikube docker-env)

      # Build and test with Docker Compose
      - name: Build and run with Docker Compose
        run: |
          docker compose -f compose.yaml up -d --build

      - name: Wait for local Docker app
        run: |
          echo "Waiting for server to be ready on localhost:40000..."
          timeout 30s bash -c ' \
            until curl -sS -f http://localhost:40000; do \
              echo "Server not up yet. Retrying in 2 seconds..."; \
              sleep 2; \
            done'
          echo "Server is up and responding!"

      # Tag images locally (for Kubernetes to use later)
      - name: Tag local images
        run: |
          docker tag library-website-db alperenakkoz/library-website-db:latest
          docker tag library-website-server alperenakkoz/library-website-server:latest
          docker images

      # Deploy to Kubernetes
      - name: Create Kubernetes secret
        run: |
          kubectl create secret generic mssql-secret \
            --from-literal=MSSQL_SA_PASSWORD="${{ secrets.MSSQL_PASSWORD }}"

      - name: Apply Kubernetes manifests
        run: |
          kubectl apply -f k8s/

      - name: Wait for deployments
        run: |
          echo "Waiting for SQL Server deployment..."
          kubectl wait --for=condition=available --timeout=300s deployment/mssql-deployment

          echo "Waiting for App deployment..."
          kubectl wait --for=condition=available --timeout=300s deployment/library-app-deployment

      # port-forward writes output that can interfere with other commands (can redirect with > /dev/null 2>&1)
      - name: Test Kubernetes deployment
        run: |
          kubectl port-forward service/library-app-service 8080:80 &
          echo "Testing Kubernetes deployment..."
          timeout 30s bash -c ' \
            until curl -sS -f http://localhost:8080; do \
              echo "K8s app not ready yet. Retrying in 2 seconds..."; \
              sleep 2; \
            done'
          echo "Kubernetes test successful!"

      # Push images to Docker Hub
      - name: Login to Docker Hub
        uses: docker/login-action@v4
        with:
          username: alperenakkoz
          password: ${{ secrets.DOCKER_LOGIN_PASSWORD }}

      - name: Push images to Docker Hub
        run: |
          docker push alperenakkoz/library-website-db:latest
          docker push alperenakkoz/library-website-server:latest
```

## Notes & Modernization Tips

> **Tip:**
> * **Step-scoped environment variables**: `eval $(minikube docker-env)` only affects the shell of that single `run:` step. To share Minikube's Docker daemon across subsequent steps, append the exported variables to `$GITHUB_ENV` or run `minikube image load <image>` after building.
> * **Multi-platform builds & caching**: For production pipelines, consider `docker/build-push-action` with registry caching (`cache-from` / `cache-to`) and pushing immutable tags (such as `${{ github.sha }}`) alongside `latest`.
