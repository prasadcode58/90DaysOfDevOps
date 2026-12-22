
# Day 04/90 – Linux Processes, Services and Troubleshooting

## 1. Check Running Processes

### 1.1 `top`

Monitors running processes and system resource usage in real time.

![top command](image-2.png)

### 1.2 `ps`

Shows a snapshot of the processes currently running on a Unix, Linux, or macOS system.

![ps command](image.png)

### 1.3 `ps -p <pid>`

Displays information for one or more specific PIDs.

![Process information](image-1.png)

---

## 2. Inspect One systemd Service

For this, I inspected **Nginx**.

Nginx is fast, open-source server software that acts as a web server, reverse proxy, load balancer, content cache, and mail/TCP/UDP proxy.

### 2.1 Current Status of Nginx

```bash
sudo systemctl status nginx
```

![Nginx status](image-3.png)

### 2.2 Check Whether It Is Running

```bash
sudo systemctl is-active nginx
```

![Nginx active status](image-4.png)

### 2.3 Service Logs

```bash
sudo journalctl -u nginx
```

![Nginx service logs](image-5.png)

---

## 3. Capture a Small Troubleshooting Flow

For this, I will take an SSH connection between my PC and AWS EC2.

**Problem:** My system is not connecting to my EC2 instance on AWS.

- **Client:** My PC
- **Server:** AWS EC2 instance

### Troubleshooting Steps

1. **Is my EC2 instance running?**
   - No: Start the EC2 instance.
   - Yes: Proceed to the next step.

2. **Am I holding the private key?**
   - No: Obtain the correct private key or configure a new key pair.
   - Yes: Proceed to the next step.

3. **Are my private key and the authorized public key on EC2 from the same pair?**
   - No: Configure a matching key pair using authorized server access.
   - Yes: Proceed to the next step.

4. **Does my private key have secure permissions?**
   - No: Set permission to `400`.

     ```bash
     chmod 400 key.pem
     ```

   - Yes: Proceed to the next step.

5. **Is the DNS or IP address of my EC2 instance correct?**
   - No: Use the correct DNS or IP address.
   - Yes: Proceed to the next step.

6. **Does my EC2 security group allow SSH connections on port 22 from my IP?**
   - No: Configure the inbound SSH rule.
   - Yes: Proceed to the next step.

7. **Does my EC2 server allow public key authentication?**
   - No: Set `PubkeyAuthentication yes` using authorized server access.
   - Yes: Proceed to the next step.

8. **Connect using the SSH command.**

   ```bash
   ssh -i key.pem ubuntu@<EC2-PUBLIC-IP>
   ```

9. **Is the connection successful?**
   - No: Inspect the SSH debug output using `ssh -v`.
   - Yes: Successfully connected to EC2.

### Troubleshooting Flow Diagram

![SSH Troubleshooting Flow](mermaid-diagram.png)

---
