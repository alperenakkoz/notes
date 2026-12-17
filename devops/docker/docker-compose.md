# Docker Compose

Docker Compose defines and runs multi-container applications using a declarative YAML file conforming to the open **Compose Specification**.

> **Note:** Use the modern Compose CLI plugin (`docker compose`, with a space). The legacy Python `docker-compose` v1 binary is end-of-life. The top-level `version:` attribute is **obsolete** and should be omitted.

Source: [Docker Compose Documentation](https://docs.docker.com/compose/)

## File Naming Precedence

Compose automatically looks for files in the following order:

1. `compose.yaml` *(preferred)*
2. `compose.yml`
3. `docker-compose.yaml`
4. `docker-compose.yml`

## Example `compose.yaml`

```yaml
name: myapp

networks:
  frontend:
    driver: bridge

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:80" # Map host port 8080 to container port 80
    networks:
      - frontend
    environment:
      - PMA_ARBITRARY=1
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
        restart: true

  db:
    image: mariadb:11
    networks:
      - frontend
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: root
      MARIADB_DATABASE: mydb
      MARIADB_USER: user
      MARIADB_PASSWORD: pass
    ports:
      - "3306:3306"
    volumes:
      - db-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

## Useful Modern Compose Features

| Feature | Description |
| --- | --- |
| `name:` | Sets an explicit project name instead of defaulting to the directory name. |
| `depends_on` + `condition` | Wait for `service_healthy` or `service_completed_successfully` before starting dependent services. |
| `develop.watch` | Automatically sync files or rebuild services on local file changes via `docker compose watch`. |
| `include` | Split large Compose stacks across multiple modular YAML files. |
| `x-*` extension fields | Define reusable YAML anchors (e.g., shared logging or environment blocks). |
| `profiles` | Group optional services (e.g., `debug`, `tools`) that only start when explicitly enabled (`--profile`). |
