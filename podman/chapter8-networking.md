# Docker & Podman Networking – Practical Lab Manual
---

## Lab 1: List and Inspect Networks

### Task
- List all available container networks
- Inspect the default bridge network

### Docker
```bash
docker network ls
docker network inspect bridge
```

### Podman
```bash
podman network ls
podman network inspect podman
```

---

## Lab 2: Create a Custom Bridge Network

### Task
Create a custom bridge network named `lab_net`.

### Docker
```bash
docker network create lab_net
```

### Podman
```bash
podman network create lab_net
```

---

## Lab 3: Run Containers on a Custom Network

### Task
Run two containers on `lab_net`.

### Docker
```bash
docker run -dit --name c1 --network lab_net nginx
docker run -dit --name c2 --network lab_net nginx
```

### Podman
```bash
podman run -dit --name c1 --network lab_net nginx
podman run -dit --name c2 --network lab_net nginx
```

---

## Lab 4: Test Container-to-Container Communication

### Task
Ping container `c2` from container `c1`.

### Docker
```bash
docker exec -it c1 ping c2
```

### Podman
```bash
podman exec -it c1 ping c2
```

---

## Lab 5: Host to Container Port Mapping

### Task
Expose container port 80 to host port 8080.

### Docker
```bash
docker run -dit -p 8080:80 nginx
```

### Podman
```bash
podman run -dit -p 8080:80 nginx
```

### Verification
```bash
curl http://localhost:8080
```

---

## Lab 6: Host Network Mode

### Task
Run a container using host network mode.

### Docker
```bash
docker run -dit --network host nginx
```

### Podman
```bash
podman run -dit --network host nginx
```

---

## Lab 7: Disable Networking Completely

### Task
Run a container with no network access.

### Docker
```bash
docker run -it --network none busybox
```

### Podman
```bash
podman run -it --network none busybox
```

### Test
```bash
ping 8.8.8.8
```

---

## Lab 8: Attach a Running Container to Another Network

### Task
Attach container `c1` to the default network.

### Docker
```bash
docker network connect bridge c1
```

### Podman
```bash
podman network connect podman c1
```

---

## Lab 9: Inspect Container Network Details

### Task
Check container IP address.

### Docker
```bash
docker inspect c1 | grep IPAddress
```

### Podman
```bash
podman inspect c1 | grep IPAddress
```

---

## Lab 10: Rootless Podman Networking

### Task
Verify rootless Podman networking.

```bash
podman info | grep slirp
podman run -it busybox ip a
```

---

## Lab 11: Remove Networks Safely

### Task
Stop containers and remove network.

### Docker
```bash
docker stop c1 c2
docker rm c1 c2
docker network rm lab_net
```

### Podman
```bash
podman stop c1 c2
podman rm c1 c2
podman network rm lab_net
```

---

## Lab 12: Real-World Practice Scenario

### Task
1. Create a network `web_net`
2. Run an nginx container on `web_net`
3. Expose port 80 on host port 9090
4. Verify using curl

### Expected Commands
```bash
docker network create web_net
docker run -dit --name web --network web_net -p 9090:80 nginx
curl http://localhost:9090
```

---

## Key Notes
- Containers on the same network can communicate by name
- Host network mode skips port mapping
- `--network none` provides full isolation
- Rootless Podman uses `slirp4netns`

---

End of Practical Lab Manual
