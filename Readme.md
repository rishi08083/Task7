# 🔍 Task 7: Monitor System Resources Using Netdata

## 📋 Overview

This task demonstrates real-time system monitoring using **Netdata** — a powerful, open-source performance monitoring tool deployed via Docker. Track CPU, memory, disk I/O, network traffic, and Docker container metrics through an intuitive web dashboard.

---

## 🎯 Objective

Install and configure **Netdata** using Docker to visualize system and container performance metrics in real time.

---

## 🛠️ Prerequisites

- Docker installed and running
- Basic knowledge of Docker commands
- Port 19999 available on your system

---

## 🚀 Implementation Steps

### 1️⃣ Pull the Netdata Docker Image

```bash
docker pull netdata/netdata
```

Downloads the official Netdata image from Docker Hub.

---

### 2️⃣ Run the Netdata Container

**For Linux/macOS:**

```bash
docker run -d \
  --name netdata \
  -p 19999:19999 \
  --cap-add=SYS_PTRACE \
  --security-opt apparmor=unconfined \
  netdata/netdata
```

**For Windows PowerShell (single line):**

```powershell
docker run -d --name netdata -p 19999:19999 --cap-add=SYS_PTRACE --security-opt apparmor=unconfined netdata/netdata
```

#### 🔧 Command Breakdown

| Flag                                 | Purpose                                                  |
| ------------------------------------ | -------------------------------------------------------- |
| `-d`                                 | Run container in detached mode (background)              |
| `--name netdata`                     | Assign container name as "netdata"                       |
| `-p 19999:19999`                     | Map host port 19999 to container port 19999              |
| `--cap-add=SYS_PTRACE`               | Grant access to low-level system metrics                 |
| `--security-opt apparmor=unconfined` | Disable AppArmor restrictions for full monitoring access |

---

### 3️⃣ Verify Container Status

```bash
docker ps
```

**Expected Output:**

```
CONTAINER ID   IMAGE              COMMAND                CREATED        STATUS        PORTS                     NAMES
abcd1234       netdata/netdata    "/usr/sbin/run.sh"     2 minutes ago  Up 2 minutes  0.0.0.0:19999->19999/tcp  netdata
```

✅ Confirm that Netdata is running and listening on port `19999`.

---

### 4️⃣ Access the Netdata Dashboard

Open your browser and navigate to:

🌐 **http://localhost:19999**

#### 📊 Available Metrics

- **CPU Usage** — Real-time processor utilization
- **Memory** — RAM usage and swap statistics
- **Disk I/O** — Read/write operations and throughput
- **Network Traffic** — Bandwidth usage per interface
- **Docker Containers** — Per-container resource consumption

---

### 5️⃣ Explore Advanced Features

#### Monitor Docker Containers

Navigate to the **Docker** section in the dashboard to view:

- Container CPU and memory usage
- Network I/O per container
- Container lifecycle events

#### Configure Alerts

Netdata provides built-in alerts for:

- High CPU usage
- Memory exhaustion
- Disk space warnings
- Service availability

---

### 6️⃣ View Logs (Optional)

Inspect Netdata logs for troubleshooting:

```bash
docker exec -it netdata cat /var/log/netdata/error.log
```

---

### 7️⃣ Stop and Remove Container

When you're done monitoring:

```bash
docker stop netdata
docker rm netdata
```

To also remove the image:

```bash
docker rmi netdata/netdata
```

---

## ✅ Learning Outcomes

By completing this task, you have:

- ✔️ Deployed a production-grade monitoring solution using Docker
- ✔️ Configured system-level permissions for container monitoring
- ✔️ Analyzed real-time performance metrics across multiple dimensions
- ✔️ Gained hands-on experience with containerized observability tools

---

## 🔗 Quick Reference

| Resource      | Link                                     |
| ------------- | ---------------------------------------- |
| Dashboard     | http://localhost:19999                   |
| Log Directory | `/var/log/netdata`                       |
| Official Docs | https://learn.netdata.cloud              |
| Docker Hub    | https://hub.docker.com/r/netdata/netdata |

## 👤 Author

**Rishi Shori**
