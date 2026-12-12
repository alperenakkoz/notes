# My Dockerize and k8s experience with MSSQL and .NET

[https://github.com/alperenakkoz/Library-Website/tree/master](https://github.com/alperenakkoz/Library-Website/tree/master)

1-  Run docker init in the project. It will create a Dockerfile for the application. You can check it's details but it's probably going to be enough. For my case it wasn't. I needed to download icu-libs .

```docker
# Created with docker init expect for RUN apk add --no-cache icu-libs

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

2- For database I want to start it with backup file because i didn't populate the database in the code and that created some problems.

First, I took the backup of the DB. The key problem here is that you cannot put and make it work. You need a few steps.

[https://learn.microsoft.com/en-us/sql/linux/tutorial-restore-backup-in-sql-server-container?view=sql-server-ver17&tabs=cli](https://learn.microsoft.com/en-us/sql/linux/tutorial-restore-backup-in-sql-server-container?view=sql-server-ver17&tabs=cli)

[https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-migrate-restore-database?view=sql-server-ver17](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-migrate-restore-database?view=sql-server-ver17)

```sql
--inside mssql or using sqlcmd
RESTORE FILELISTONLY FROM DISK = 'C:\PATHHERE\BACKUPNAME.bak'
#you can see logicalnames and other info
```

```bash
sudo docker exec -it sql1 /opt/mssql-tools18/bin/sqlcmd \
   -S localhost -U sa -P '<new-password>' \
   -Q 'UPDATE WideWorldImporters.Warehouse.StockItems SET StockItemName="USB missile launcher (Dark Green)" WHERE StockItemID=1; SELECT StockItemID, StockItemName FROM WideWorldImporters.Warehouse.StockItems WHERE StockItemID=1'
```

Based on these commands in the documents, I created a dockerfile for mssql too. You get the names from RESTORE FILELISTONLY.

```docker
FROM mcr.microsoft.com/mssql/server:2022-latest

ENV MSSQL_SA_PASSWORD="YourStrong!Passw0rd" \
    ACCEPT_EULA="Y"

# Create backup directory
RUN mkdir -p /var/opt/mssql/backup 

# Copy backup file
COPY backup/Library.bak /var/opt/mssql/backup/

# Now is the tricky part. The server needs to be started for running sqlcmd commands
# It needs to run in background because if it's in the foreground other commands won't run
# Because it's in bg, I need to add an until loop to know when it'll actually starts to run
# Finally run the backup command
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

3- Now, we need to combine them in  a compose file. I used volume for not to lose the data but WSL and Docker created some problems so i just deleted the volume.

I used culture in the code, because of that i needed to install an extra package.  Also, needed to specify a environment variable.

```yaml
services:
  # App container
  server:
    build:
      context: .
      target: final #latest build
    ports:
      - 40000:8080 #http://localhost:40000/
    depends_on:
      db: #now it's depend on the db.
        condition: service_healthy 
    environment:
    #because of the culture that i used in the code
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
    #now the tricky part. We need to ensure that one of our tables is running in the database.
      test: ["CMD", "/opt/mssql-tools18/bin/sqlcmd", "-C", "-U", "sa", "-P", "YourStrong!Passw0rd", "-Q", "IF EXISTS (SELECT 1 FROM Library.sys.tables WHERE name = 'Hold') SELECT 1 ELSE RAISERROR('Database not ready', 16, 1)"]
      interval: 10s
      retries: 10
      start_period: 60s
      timeout: 5s
```

4- The connection string was changed for docker container. That is the appsettings.json from .NET project. The name and port comes from compose.yaml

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

5- There was two backups in .bak file. I needed to delete and create a new fresh one because it was using the old values. Below code shows how many backups inside the .bak file.

```sql
RESTORE HEADERONLY 
FROM DISK = 'C:\Users\alper\OneDrive\Desktop\Library-Website\backup\Library.bak';
```

6- Now, I know it's working so I removed the password and put secret variable. Now connection string is here as an environment variable.

```yaml
 environment:
    #because of the culture that i used in the code
      - DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=0 
      - ConnectionStrings__LibraryDB=Data Source=db,1433;Initial Catalog=Library;User ID=sa;Password=${MSSQL_SA_PASSWORD};Encrypt=True;Trust Server Certificate=True;Application Intent=ReadWrite;Multi Subnet Failover=False
```

7- It's time to integrate k8s. I created 2 deployments, 2 services, 1 configmap and 1 secret. The folder is below. I created secret without yaml file.

[https://github.com/alperenakkoz/Library-Website/tree/master/k8s](https://github.com/alperenakkoz/Library-Website/tree/master/k8s)

8- I tested it in local with minikube now it's time to put in Actions.

{% raw %}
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

      - name: To Load images into Minikube #minikube image load could also be used but it's slow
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

      #port-forward creates some output than can hinder other commands > /dev/null 2>&1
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
{% endraw %}
