```bash
vim script.sh
```
Copy the script into the file
```
#!/bin/bash

# ==========================================
# Docker & Docker Swarm Practical Exam Checker
# Kubearc Academy
# ==========================================

TOTAL=0
PASS=0

check() {
    TASK=$1
    STATUS=$2
    MARKS=$3

    TOTAL=$((TOTAL + MARKS))

    if [ "$STATUS" == "PASS" ]; then
        echo "[PASS] $TASK (+$MARKS)"
        PASS=$((PASS + MARKS))
    else
        echo "[FAIL] $TASK (+0)"
    fi
}

echo "========================================="
echo " Docker & Swarm Exam Evaluation"
echo "========================================="

# --------------------------------------------------
# Task 1 - Docker Installation
# --------------------------------------------------
if command -v docker &>/dev/null; then
    check "Docker Installed" "PASS" 5
else
    check "Docker Installed" "FAIL" 5
fi

# --------------------------------------------------
# Task 2 - Nginx Container
# --------------------------------------------------
if docker ps --format '{{.Names}}' | grep -w webserver &>/dev/null; then
    check "Nginx Container Running" "PASS" 5
else
    check "Nginx Container Running" "FAIL" 5
fi

# --------------------------------------------------
# Task 3 - Custom HTML Mount
# --------------------------------------------------
HTML_CHECK=$(docker exec webserver sh -c "cat /usr/share/nginx/html/index.html" 2>/dev/null | grep -i "Kubearc")

if [ ! -z "$HTML_CHECK" ]; then
    check "Custom HTML Mounted" "PASS" 5
else
    check "Custom HTML Mounted" "FAIL" 5
fi

# --------------------------------------------------
# Task 4 - Custom Docker Image
# --------------------------------------------------
if docker images --format '{{.Repository}}:{{.Tag}}' | grep -w 'kubearc-httpd:v1' &>/dev/null; then
    check "Custom Docker Image" "PASS" 10
else
    check "Custom Docker Image" "FAIL" 10
fi

# --------------------------------------------------
# Task 5 - Apache Container
# --------------------------------------------------
if docker ps --format '{{.Names}}' | grep -w apache-web &>/dev/null; then
    check "Apache Container Running" "PASS" 5
else
    check "Apache Container Running" "FAIL" 5
fi

# --------------------------------------------------
# Task 6 - Container Operations
# --------------------------------------------------
if docker ps -a --format '{{.Names}}' | grep -w apache-web &>/dev/null; then
    check "Container Operations Performed" "PASS" 5
else
    check "Container Operations Performed" "FAIL" 5
fi

# --------------------------------------------------
# Task 7 - Docker Volume
# --------------------------------------------------
if docker volume ls --format '{{.Name}}' | grep -w webdata &>/dev/null; then
    check "Docker Volume Created" "PASS" 5
else
    check "Docker Volume Created" "FAIL" 5
fi

# --------------------------------------------------
# Task 8 - Logs & Exec
# --------------------------------------------------
LOG_CHECK=$(docker logs webserver 2>/dev/null)

if [ ! -z "$LOG_CHECK" ]; then
    check "Container Logs Accessible" "PASS" 5
else
    check "Container Logs Accessible" "FAIL" 5
fi

# --------------------------------------------------
# Task 9 - Docker Swarm Init
# --------------------------------------------------
SWARM_STATE=$(docker info 2>/dev/null | grep 'Swarm: active')

if [ ! -z "$SWARM_STATE" ]; then
    check "Docker Swarm Initialized" "PASS" 5
else
    check "Docker Swarm Initialized" "FAIL" 5
fi

# --------------------------------------------------
# Task 10 - Worker Node Joined
# --------------------------------------------------
NODE_COUNT=$(docker node ls 2>/dev/null | grep -c Ready)

if [ "$NODE_COUNT" -ge 2 ]; then
    check "Worker Node Joined" "PASS" 5
else
    check "Worker Node Joined" "FAIL" 5
fi

# --------------------------------------------------
# Task 11 - Swarm Service Created
# --------------------------------------------------
if docker service ls --format '{{.Name}}' | grep -w nginx-service &>/dev/null; then
    check "Swarm Service Created" "PASS" 5
else
    check "Swarm Service Created" "FAIL" 5
fi

# --------------------------------------------------
# Task 12 - Swarm Service Scaled
# --------------------------------------------------
REPLICAS=$(docker service ls --format '{{.Name}} {{.Replicas}}' | grep nginx-service | awk '{print $2}')

if echo "$REPLICAS" | grep '5/' &>/dev/null; then
    check "Swarm Service Scaled" "PASS" 5
else
    check "Swarm Service Scaled" "FAIL" 5
fi

# --------------------------------------------------
# Task 13 - Swarm Inspection
# --------------------------------------------------
SERVICE_COUNT=$(docker service ls -q 2>/dev/null | wc -l)

if [ "$SERVICE_COUNT" -ge 1 ]; then
    check "Swarm Services Verified" "PASS" 5
else
    check "Swarm Services Verified" "FAIL" 5
fi

# ==========================================
# Final Result
# ==========================================

echo "========================================="
echo " Final Score: $PASS / $TOTAL"
echo "========================================="

PERCENT=$((PASS * 100 / TOTAL))

echo "Percentage: $PERCENT%"

if [ "$PERCENT" -ge 80 ]; then
    echo "Grade: Excellent"
elif [ "$PERCENT" -ge 60 ]; then
    echo "Grade: Good"
elif [ "$PERCENT" -ge 40 ]; then
    echo "Grade: Average"
else
    echo "Grade: Needs Improvement"
fi
```
```bash
bash script.sh
```




