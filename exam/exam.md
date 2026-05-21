# Docker & Docker Swarm Practical Examination
---

# Instructions

* Perform all tasks on the **AWS EC2 Machine**.
* Use Docker commands only.
* Internet usage is not allowed during the examination.
* Verify each task properly before proceeding.
* Use meaningful names wherever required.
* Do not delete any files.
* Attempt the Swarm section only after completing Docker tasks.

---

# Section A — Docker Practical Tasks

## Task 1 — Docker Installation (5 Marks)

Install Docker on the system and ensure the Docker service is running.

---

## Task 2 — Run Nginx Container (5 Marks)

Perform the following:

* Pull the `nginx` image
* Run a container named `webserver`
* Expose the container on port `8080`

---

## Task 3 — Custom Web Page (5 Marks)

Create a custom HTML page containing the following text:

```html
Welcome to Kubearc Academy
```

Mount the page inside the running nginx container.

---

## Task 4 — Create Custom Docker Image (10 Marks)

Create a Dockerfile using the `httpd` base image.

### Requirements

* Copy a custom `index.html`
* Build the image with the following tag:

```bash
kubearc-httpd:v1
```

---

## Task 5 — Run Custom Apache Container (5 Marks)

Run a container using your custom image with:

* Container Name: `apache-web`
* Port Mapping: `9090:80`

---

## Task 6 — Container Operations (5 Marks)

Perform the following operations on a container:

* Stop
* Start
* Restart
* Remove

---

## Task 7 — Docker Volume (5 Marks)

Create a Docker volume named:

```bash
webdata
```

Attach the volume to a container.

---

## Task 8 — Logs and Container Access (5 Marks)

Perform the following:

* View container logs
* Access the container terminal interactively

---

# Section B — Docker Swarm Practical Tasks

## Task 9 — Initialize Docker Swarm (5 Marks)

Initialize Docker Swarm mode on the manager node.

---

## Task 10 — Join Worker Node (5 Marks)

Add a worker node to the Docker Swarm cluster using the generated join token.

---

## Task 11 — Deploy Swarm Service (5 Marks)

Create a service using the nginx image with:

* Service Name: `nginx-service`
* Replicas: `3`

---

## Task 12 — Scale Swarm Service (5 Marks)

Scale the existing service to `5` replicas.

---

## Task 13 — Inspect Swarm Services (5 Marks)

Display the following:

* Running services
* Running nodes
* Service replicas/tasks

---

# Bonus Task — Docker Compose (Optional 5 Marks)

Create a Docker Compose configuration file to deploy an nginx container with custom port mapping.

---

# Total: 70 Marks
