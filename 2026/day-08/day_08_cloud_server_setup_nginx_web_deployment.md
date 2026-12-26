# Day 08/90 – Cloud Server Setup: Docker, Nginx & Web Deployment

Today I launched an Ubuntu EC2 instance on AWS, connected to it over SSH from WSL, installed and started Nginx, checked the webpage in my browser, and pulled the service logs back to my local machine using `scp`.

---

## Part 1: Launch Cloud Instance & SSH Access

Launched a `t3.micro` Ubuntu Server instance named **DevOps Practice** in `ap-south-1b`.

![AWS EC2 instance DevOps Practice running](1.png)

Copied the `.pem` key from my Windows `E:` drive into WSL (`Mitsune`), locked down its permissions with `chmod 400`, and connected over SSH.

![SSH connection to EC2 instance from Mitsune](2.png)

---

## Part 2: Install & Start Nginx

Installed `nginx` on the EC2 server using `apt`.

![Installing Nginx on Ubuntu EC2](3.png)

Started the service and checked its status with `systemctl` to confirm `nginx.service` is `active (running)`.

![Nginx service active and running](4.png)

---

## Part 3: Verify Web Access

After allowing HTTP (port 80) traffic in the Security Group, opened the instance's public IP in my browser and confirmed the **Welcome to nginx!** page loads.

![Welcome to nginx webpage in browser](5.png)

---

## Part 4: Extract & Download Nginx Logs

Viewed the last 50 Nginx log lines with `journalctl` and saved them into `~/nginx-logs.txt` on the EC2 server.

![Viewing and saving Nginx logs with journalctl](6.png)

From my local `Mitsune` terminal, used `scp` to download `nginx-logs.txt` (810 bytes) and checked the contents with `cat`.

![Downloading nginx-logs.txt with scp and viewing contents](7.png)

---

## Commands Used

```bash
# Copy key from Windows E: drive to WSL home directory
cp /mnt/e/DevOps/linux-online-key.pem ~/

# Set required permissions on the SSH key
chmod 400 "linux-online-key.pem"

# Connect to the EC2 instance over SSH
ssh -i "linux-online-key.pem" ubuntu@<ec2-public-dns>

# Update packages and install Nginx
sudo apt update
sudo apt install nginx

# Start and verify Nginx service
sudo systemctl start nginx
sudo systemctl status nginx

# View and export Nginx logs
sudo journalctl -u nginx -n 50
sudo journalctl -u nginx -n 50 > ~/nginx-logs.txt

# Download the log file to my local machine (from local terminal)
scp -i ~/linux-online-key.pem ubuntu@<ec2-public-dns>:~/nginx-logs.txt .

# Verify downloaded log file
cat nginx-logs.txt
```

---

## Challenges Faced

* **Missing leading `/` when copying the key:** I ran `cp mnt/e/DevOps/linux-online-key.pem ~/` and it didn't work because I missed the `/` before `mnt`. Adding the leading slash (`/mnt/e/DevOps/linux-online-key.pem`) fixed it.
* **Missing destination in `scp`:** My `scp` command failed at first because I forgot to add the destination path at the end. Adding `.` at the end saved `nginx-logs.txt` right into my current WSL home directory.

---

## What I Learned

* How to launch an AWS EC2 instance (`t3.micro`, Ubuntu) and connect to it securely with a `.pem` key and `chmod 400`.
* How to install, start, and verify a web server (`nginx`) using `apt` and `systemctl`, and make it reachable over HTTP (port 80) using AWS Security Groups.
* How to export `systemd` service logs with `journalctl -u nginx -n 50 > ~/nginx-logs.txt`—you can even see the exact stop, reboot, and start timestamps.
* How to copy files between a remote EC2 server and my local WSL machine using `scp` (and always remember the destination `.` at the end).