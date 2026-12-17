# My Docker and Kubernetes Experience with MSSQL and .NET

A hands-on walkthrough of containerizing an ASP.NET Core web application alongside a SQL Server database restored from a `.bak` file, running them locally with Docker Compose, and deploying/testing them on Kubernetes with GitHub Actions.

Repository: [alperenakkoz/Library-Website](https://github.com/alperenakkoz/Library-Website/tree/master)

> **Note:** This project was originally built with **.NET 8 (LTS)**, **SQL Server 2022** (`mcr.microsoft.com/mssql/server:2022-latest`), and GitHub Actions (`checkout@v4`, `setup-buildx-action@v3`, `login-action@v3`). For new projects, consider targeting **.NET 10 (LTS, supported through Nov 2028)**, **SQL Server 2025** (`mcr.microsoft.com/mssql/server:2025-latest`), and current action major versions (`actions/checkout@v7`, `docker/setup-buildx-action@v4`, `docker/login-action@v4`).

## 1. Dockerizing the .NET App

Run `docker init` in the project directory to generate a `Dockerfile` for the application. Review the generated file—for most projects it is enough, though in my case I also needed to install `icu-libs` for globalization/culture support on Alpine.

```dockerfile
# Created with docker init except for RUN apk add --no-cache icu-libs

# Create a stage for building the application.
# https://docs.docker.com/build/building/multi-platform/#cross-compilation
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build

COPY . /source

WORKDIR /source/Library

# This is the architecture you're building for, which is passed in by the builder.
# Placing it here allows the previous steps to be cached across architectures.
ARG TARGETARCH

# Build the application.
# Leverage a cache mount to /root/.nuget/packages so that subsequent builds don't have to re-download packages.
# If TARGETARCH is "amd64", replace it with "x64" - "x64" is .NET's canonical name for this and "amd64" doesn't
#   work in .NET 6.0.
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet publish -a ${TARGETARCH/amd64/x64} --use-current-runtime --self-contained false -o /app


FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS final
WORKDIR /app

RUN apk add --no-cache icu-libs

# Copy everything needed to run the app from the "build" stage.
COPY --from=build /app .

# Switch to a non-privileged user (defined in the base image) that the app will run under.
# See https://docs.docker.com/go/dockerfile-user-best-practices/
# and https://github.com/dotnet/dotnet-docker/discussions/4764
USER $APP_UID

ENTRYPOINT ["dotnet", "Library.dll"]
```

## 2. Dockerizing SQL Server with a `.bak` Backup

For the database, I wanted to initialize it from a backup file because I didn't seed the database in code, which introduced a few extra steps.

First, I took a backup of the database. You cannot just drop a `.bak` file into the container and expect it to load—you have to restore it with `sqlcmd`.

References:
* [Microsoft Learn — Restore a SQL Server database in a Linux container](https://learn.microsoft.com/en-us/sql/linux/tutorial-restore-backup-in-sql-server-container?view=sql-server-ver17&tabs=cli)
* [Microsoft Learn — Migrate a SQL Server database from Windows to Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-migrate-restore-database?view=sql-server-ver17)

```sql
-- Inside SSMS or using sqlcmd
RESTORE FILELISTONLY FROM DISK = 'C:\PATHHERE\BACKUPNAME.bak';
-- Shows logical file names and other metadata
```

```bash
sudo docker exec -it sql1 /opt/mssql-tools18/bin/sqlcmd \
   -S localhost -U sa -P '<new-password>' \
   -Q 'UPDATE WideWorldImporters.Warehouse.StockItems SET StockItemName="USB missile launcher (Dark Green)" WHERE StockItemID=1; SELECT StockItemID, StockItemName FROM WideWorldImporters.Warehouse.StockItems WHERE StockItemID=1'
```

Based on these docs, I created a `Dockerfile` for MSSQL using the logical names returned by `RESTORE FILELISTONLY`:

> **Warning:** The `Dockerfile` and initial `compose.yaml` below hardcode `MSSQL_SA_PASSWORD` for early local testing. Never commit real credentials—see [Section 6](#6-moving-the-password-to-an-environment-variable) for moving the password to an environment variable and Kubernetes Secret.

```dockerfile
FROM mcr.microsoft.com/mssql/server:2022-latest

ENV MSSQL_SA_PASSWORD="YourStrong!Passw0rd" \
    ACCEPT_EULA="Y"

# Create backup directory
RUN mkdir -p /var/opt/mssql/backup

# Copy backup file
COPY backup/Library.bak /var/opt/mssql/backup/

# The tricky part: SQL Server must be running before sqlcmd can restore the backup.
# Start it in the background so subsequent commands can run, wait until it accepts
# connections, restore the database, and keep the container alive.
CMD /bin/bash -c " \
    /opt/mssql/bin/sqlservr & \
    echo 'Waiting for SQL Server to be ready...' && \
    until /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P '$MSSQL_SA_PASSWORD' -Q 'SELECT 1' &> /dev/null; do \
        echo 'SQL Server is starting up...' && sleep 1; \
    done && \
    echo 'SQL Server is ready! Restoring database...' && \
    /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P '$MSSQL_SA_PASSWORD' -Q \"RESTORE DATABASE Library FROM DISK = '/var/opt/mssql/backup/Library.bak' WITH MOVE 'Library' TO '/var/opt/mssql/data/Library.mdf', MOVE 'Library_log' TO '/var/opt/mssql/data/Library_log.ldf', REPLACE\" && \
    echo 'Database restored successfully!' && \
    tail -f /dev/null"
```

## 3. Combining Services with Docker Compose

Next, I combined both services in a `compose.yaml` file. I initially tried using a volume to persist data, but WSL and Docker ran into permission/mount issues, so I removed the volume.

Because my code uses .NET culture/globalization settings, I installed `icu-libs` in the `Dockerfile` and set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=0`.

```yaml
services:
  # App container
  server:
    build:
      context: .
      target: final # latest build stage
    ports:
      - 40000:8080 # http://localhost:40000/
    depends_on:
      db: # wait until the database is healthy
        condition: service_healthy
    environment:
      # Required for culture/globalization used in the app
      - DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=0

  # SQL Server container
  db:
    build:
      context: .
      dockerfile: DockerfileMSSQL
    container_name: sql_server_container
    ports:
      - 1433:1433
    healthcheck:
      # Verify that one of our restored tables actually exists in the database
      test: ["CMD", "/opt/mssql-tools18/bin/sqlcmd", "-C", "-U", "sa", "-P", "YourStrong!Passw0rd", "-Q", "IF EXISTS (SELECT 1 FROM Library.sys.tables WHERE name = 'Hold') SELECT 1 ELSE RAISERROR('Database not ready', 16, 1)"]
      interval: 10s
      retries: 10
      start_period: 60s
      timeout: 5s
```

## 4. Updating the Connection String

I updated the connection string in `appsettings.json` to match the service name (`db`) and port (`1433`) defined in `compose.yaml`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "LibraryDB": "Data Source=db,1433;Initial Catalog=Library;User ID=sa;Password=YourStrong!Passw0rd;Encrypt=True;Trust Server Certificate=True;Application Intent=ReadWrite;Multi Subnet Failover=False"
  }
}
```

## 5. Checking Multiple Backups Inside a `.bak` File

My `.bak` file accidentally contained two backups, causing SQL Server to restore the older one by default. I deleted it and created a fresh backup. You can inspect how many backups are stored inside a `.bak` file with:

```sql
RESTORE HEADERONLY
FROM DISK = 'C:\Users\alper\OneDrive\Desktop\Library-Website\backup\Library.bak';
```

## 6. Moving the Password to an Environment Variable

Once everything worked, I removed the hardcoded password and passed the connection string via an environment variable in `compose.yaml`:

```yaml
    environment:
      # Required for culture/globalization used in the app
      - DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=0
      - ConnectionStrings__LibraryDB=Data Source=db,1433;Initial Catalog=Library;User ID=sa;Password=${MSSQL_SA_PASSWORD};Encrypt=True;Trust Server Certificate=True;Application Intent=ReadWrite;Multi Subnet Failover=False
```

## 7. Integrating Kubernetes

Next, I set up Kubernetes with 2 Deployments, 2 Services, 1 ConfigMap, and 1 Secret (created via CLI rather than committed as a YAML manifest).

Manifests folder: [alperenakkoz/Library-Website/k8s](https://github.com/alperenakkoz/Library-Website/tree/master/k8s)

## 8. Testing with Minikube and GitHub Actions

After testing locally with Minikube, I automated the build, test, and push workflow in GitHub Actions:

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
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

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
        uses: docker/login-action@v3
        with:
          username: alperenakkoz
          password: ${{ secrets.DOCKER_LOGIN_PASSWORD }}

      - name: Push images to Docker Hub
        run: |
          docker push alperenakkoz/library-website-db:latest
          docker push alperenakkoz/library-website-server:latest
```
