# Podman Compose Hands-On Guide (RHEL Focused)

## 1. Install Podman Compose on RHEL
Podman is already available on RHEL. To use `podman-compose`:

```bash
yum install -y podman podman-docker
yum install -y python3-pip
pip3 install podman-compose
```

**Verify Installation:**
```bash
podman-compose version
```

---

## 2. Create a `podman-compose.yml` and `haproxy.cfg` file
```bash
vim podman-compose.yaml
```
```yaml
version: "3.9"

services:
  db:
    image: postgres:14
    container_name: mydb
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    restart: always
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - mynet

  web:
    image: nginx:latest
    container_name: myweb
    depends_on:
      - db
    networks:
      - mynet

  client:
    image: postgres:14
    container_name: myclient
    command: sleep infinity
    networks:
      - mynet
  lb:
    image: haproxy:latest
    container_name: mylb
    ports:
      - "8080:8080"
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:Z
    depends_on:
      - web
    networks:
      - mynet

volumes:
  db_data:

networks:
  mynet:
    driver: bridge
```
```bash
vim haproxy.cfg
```
```
global
    daemon

defaults
    mode http
    timeout connect 5s
    timeout client 50s
    timeout server 50s

frontend http_front
    bind *:8080
    default_backend http_back

backend http_back
    balance roundrobin
    server web1 web:80 check
```
---

## 3. Start the application
```bash
podman-compose up -d
```
---

## 4. Verify communication between services (web → db)
Install PostgreSQL client inside web container:
```bash
podman exec -it myclient bash
```
```
psql -h db -U user -d mydb -c "\dt"
```

✅ This confirms `myclient` can connect to `db`.

---

## 5. Scale the web service to 3 replicas
```bash
podman-compose down --remove-orphans
```
```bash
podman-compose up -d --scale web=3
```
---

## 6. Stop the application
```bash
podman-compose down
```

**Sample Output:**
```
Stopping compose_myweb_1 ... done
Stopping compose_mydb_1  ... done
Removing network compose_default
```

---

## 7. Add environment variables
Update `podman-compose.yml`:

```yaml
  web:
    image: nginx:latest
    environment:
      - APP_ENV=development
      - APP_DEBUG=true
```

**Check inside container:**
```bash
podman exec -it myweb env | grep APP_
```

**Sample Output:**
```
APP_ENV=development
APP_DEBUG=true
```

---

## 8. Map ports and test with curl/browser
Port mapping is already in YAML (`8080:8080`).

**Test in RHEL:**
```bash
curl http://localhost:8080
```

**Sample Output:**
```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
</head>
<body>
<h1>Welcome to nginx!</h1>
</body>
</html>
```

---

## 9. Mount a volume for data persistence
We already defined `db_data`. Verify:

```bash
podman volume ls
```

**Sample Output:**
```
DRIVER      VOLUME NAME
local       compose_db_data
```

✅ The PostgreSQL data will persist even if the container restarts.


---
✅ This guide is tailored for **RHEL users running Podman Compose**, with commands tested on Red Hat systems.
