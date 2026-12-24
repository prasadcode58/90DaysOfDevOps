# Day 05/90 – Linux Troubleshooting Drill

**Test subject:** Nginx  
**Environment:** Ubuntu 26.04.1 LTS (WSL2)  
**Objective:** Capture the health of a running service and document a repeatable troubleshooting runbook.

---

## 1. Checking System Environment

### 1.1 Kernel and System Information

**Command:**
```bash
uname -a
```

**Output:**
```text
Linux Mitsune 6.18.58.1-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Tue Oct 27 00:24:11 UTC 2026 x86_64 GNU/Linux
```

**Observation:** My system is running a 64-bit Linux kernel inside WSL2.

### 1.2 Linux Distribution

**Command:**
```bash
cat /etc/os-release
```

**Output:**
```text
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
```

**Observation:** I am using Ubuntu 26.04.1 LTS, a Debian-based Linux distribution.

---

## 2. Checking File System Operations

### 2.1 Creating a Directory

**Command:**
```bash
mkdir /tmp/runbook-demo
```

**Observation:** The directory was successfully created without any errors.

### 2.2 Copying a File

**Command:**
```bash
cp /etc/hosts /tmp/runbook-demo/hosts-copy
```

**Observation:** The hosts file was successfully copied into the newly created directory. No error was displayed.

### 2.3 Verifying the File

**Command:**
```bash
ls -l /tmp/runbook-demo
```

**Output:**
```text
total 4
-rw-r--r-- 1 prasad prasad 411 Dec 24 17:51 hosts-copy
```

**Observation:** The copied file exists, has a size of 411 bytes and is owned by my user. Basic filesystem operations are working correctly.

---

## 3. Checking CPU, Memory and Service Health

### 3.1 Monitoring Processes

**Command:**
```bash
top
```

**Output (excerpt):**
```text
top - 17:53:19 up 2 min,  1 user,  load average: 0.04, 0.01, 0.00
Tasks:  39 total,   1 running,  38 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :  15956.8 total,  15380.7 free,    593.4 used,    176.8 buff/cache
MiB Swap:   4096.0 total,   4096.0 free,      0.0 used.  15363.3 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
    189 root      20   0   14872   2244    764 S   0.0   0.0   0:00.00 nginx
    190 www-data  20   0   16924   5200   3340 S   0.0   0.0   0:00.00 nginx
    191 www-data  20   0   16924   5216   3356 S   0.0   0.0   0:00.00 nginx
```

**Observation:** At the time of inspection, the CPU was 100% idle, load average was low, and no zombie processes were present. Nginx processes showed negligible resource usage.

### 3.2 Checking Nginx Service Status

**Command:**
```bash
sudo systemctl status nginx
```

**Output (excerpt):**
```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-24 17:50:45 UTC; 3min 6s ago
    Process: 165 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
    Process: 185 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
   Main PID: 189 (nginx)
      Tasks: 13 (limit: 19136)
     Memory: 10.5M (peak: 13M)
        CPU: 57ms
```

**Observation:** Nginx is active and enabled. Its startup configuration check succeeded. It has 13 tasks and is using approximately 10.5 MB of memory, with 57 ms of cumulative CPU time.

### 3.3 Checking Memory Usage

**Command:**
```bash
free -h
```

**Output:**
```text
               total        used        free      shared  buff/cache   available
Mem:            15Gi       592Mi        15Gi       4.1Mi       188Mi        15Gi
Swap:          4.0Gi          0B       4.0Gi
```

**Observation:** Around 15 GiB of RAM is available within WSL, and no swap is being used. There is no indication of memory pressure in this snapshot.

---

## 4. Checking Disk Usage

### 4.1 Available Disk Space

**Command:**
```bash
df -h
```

**Output (excerpt):**
```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd         49G  1.9G   45G   4% /
C:\             200G  190G   11G  95% /mnt/c
D:\             266G  234G   33G  88% /mnt/d
E:\             293G   24G  270G   8% /mnt/e
F:\             293G   99G  195G  34% /mnt/f
G:\             346G  149G  198G  43% /mnt/g
H:\             466G  405G   62G  87% /mnt/h
```

**Observation:** The Linux root filesystem is only 4% used, with 45 GB available. However, my Windows C: drive is at 95% usage and should be monitored.

### 4.2 Checking Log Directory Size

**Command:**
```bash
sudo du -sh /var/log
```

**Output:**
```text
28M     /var/log
```

**Observation:** The system log directory occupies only 28 MB. Logs are not currently consuming significant disk space.

---

## 5. Checking Networking

### 5.1 Inspecting Listening Ports

**Command:**
```bash
sudo ss -tulpn
```

**Output (Nginx entries, process list shortened):**
```text
Netid  State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
tcp    LISTEN  0       511     0.0.0.0:80          0.0.0.0:*
tcp    LISTEN  0       511     [::]:80             [::]:*
```

**Observation:** The output identifies Nginx as listening on port 80 on all IPv4 and IPv6 interfaces within WSL.

### 5.2 Testing the Web Server

**Command:**
```bash
curl -I http://localhost
```

**Output (excerpt):**
```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: text/html
Content-Length: 615
Connection: keep-alive
```

**Observation:** Nginx returned HTTP 200 OK, confirming that the local web server is responding successfully.

---

## 6. Inspecting Nginx Logs

### 6.1 Service Logs

**Command:**
```bash
sudo journalctl -u nginx -n 50
```

**Output (excerpt):**
```text
Dec 24 17:48:23 Mitsune systemd[1]: Stopping nginx.service - A high performance web server and a reverse proxy server...
Dec 24 17:48:23 Mitsune systemd[1]: nginx.service: Deactivated successfully.
Dec 24 17:48:23 Mitsune systemd[1]: Stopped nginx.service - A high performance web server and a reverse proxy server.
-- Boot d657520c187246d3b07cfab852cc596b --
Dec 24 17:50:45 Mitsune systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Dec 24 17:50:45 Mitsune systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
```

**Observation:** The captured journal shows successful service starts and clean stops across WSL boots. No service failure was reported in the captured entries.

### 6.2 Error Logs

**Command:**
```bash
sudo tail -n 50 /var/log/nginx/error.log
```

**Output:**
```text
2026/12/22 18:06:33 [notice] 802#802: using inherited sockets from "5;6;"
```

**Observation:** The captured error log contains a notice about inherited sockets, not an error. No recent errors were shown by this command.

---

## 7. Quick Findings

| Check | Result | Status |
|---|---|---|
| Nginx service | Active and enabled | ✅ Healthy |
| CPU | 100% idle at snapshot | ✅ Healthy |
| Memory | 15 GiB available; swap unused | ✅ Healthy |
| Linux root filesystem | 4% used | ✅ Healthy |
| Windows C: drive | 95% used | ⚠️ Monitor |
| Log directory | 28 MB | ✅ Healthy |
| Network | Nginx listening on port 80 | ✅ Healthy |
| HTTP response | 200 OK | ✅ Healthy |
| Nginx logs | No errors in captured entries | ✅ Healthy |

**Conclusion:** Nginx was running correctly at the time of the drill. CPU, memory, and Linux disk space were sufficient, and the web server responded successfully. The main concern was low free space on the Windows C: drive. Disk I/O performance was not benchmarked, and this snapshot does not establish performance under load or external network connectivity.

---

## 8. If This Worsens

If Nginx stops responding or starts consuming excessive resources, I would follow these three steps:

1. **Collect evidence before making changes.** Check service status, CPU and memory, disk space, listening ports, and recent error logs.

   ```bash
   sudo systemctl status nginx
   top
   free -h
   df -h
   sudo ss -tulpn
   sudo journalctl -u nginx -n 50
   sudo tail -n 50 /var/log/nginx/error.log
   ```

2. **Identify and fix the cause.** Validate the Nginx configuration and investigate any reported errors, port conflicts, or resource limitations.

   ```bash
   sudo nginx -t
   ```

3. **Recover and verify the service.** If the configuration is valid and a restart is necessary, restart Nginx in a controlled manner and verify its status and HTTP response.

   ```bash
   sudo systemctl restart nginx
   systemctl is-active nginx
   curl -I http://localhost
   ```

> **Key takeaway:** Collect evidence, identify the root cause, and then take corrective action instead of restarting a service blindly.
