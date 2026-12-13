# Docker Compose

Docker Compose defines and runs multi-container Docker applications using a YAML file (`compose.yaml` or `docker-compose.yml`).

Source: [Docker Compose Documentation](https://docs.docker.com/compose/)

```yaml
networks:
  dockercompose-frontend: # Define a custom bridge network
    driver: bridge

services:
  frontend:
    build:
      dockerfile: Dockerfile
      context: .
    ports:
      - "8080:80" # Map host port 8080 to container port 80
    networks:
      - dockercompose-frontend
    environment:
      - PMA_ARBITRARY=1
    restart: always
    depends_on:
      mydb:
        condition: service_healthy
        restart: true

  mydb:
    build:
      dockerfile: Dockerfile2
      context: .
    networks:
      - dockercompose-frontend
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
      MYSQL_USER: user
      MYSQL_PASSWORD: pass
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mariadb-admin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 15s
      retries: 5

volumes:
  mysql-data:
```
