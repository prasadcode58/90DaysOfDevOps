# Day 07/90 – Linux File System Hierarchy & Scenario-Based Practice

---

## Part 1: Linux File System Hierarchy

### Handwritten Notes

![Linux File System Hierarchy Tree and Core Commands](1.jpg)

![Core Directories: /home, /root, and /etc](2.jpg)

![Core Directories: /var/log and /tmp](3.jpg)

---

### Core Directories

#### `/` (Root)
The starting point of everything in Linux. All other folders branch from here.

#### `/home`
- Shows folders with usernames (`Prasad`, `Pratik`, etc.).
- I would use it when I want to store my personal files, or see other user's directories as admin or root.

#### `/root`
- Shows admin-only files & configs (`.ssh`, `.bashrc`, etc.).
- I would use it when I need to store admin-only ssh keys or when I want to recover any user's account, password, etc., or when I want to get or change permissions of other users.

#### `/etc`
- It shows configuration files such as (`passwd`, `group`, `fonts`, `hostname`, etc.).
- I would use it when I want to change any configuration or want to see any users or groups the system has.

#### `/var/log`
- It shows logs of system or services (`syslog`, `journal`, `dpkg`, etc.).
- I would use it when I want to troubleshoot a service or system.

#### `/tmp`
- It shows temporary files (`snap-private-tmp`, `systemd-private-*`, etc.).
- I would use it when I need a disposable workspace for running a script, etc., so that after reboot, `/tmp` will get cleared automatically.

---

### Quick Notes & Commands

- **`/bin`** — Stores essential user commands/binaries (like `ls`, `cp`, `cat`).
- **`/sbin`** — Stores essential system/admin commands/binaries (like `fdisk`, `iptables`, `reboot`), typically for `root`.
- **`free -h`** — Shows RAM stats in human readable format.
- **`df -h`** — Shows storage stats in human readable format.
- **`top`** — Shows processes running.
- **`root`** — A superuser who has permission to do anything.
- **`sudo`** — The command that lets an authorized user run commands with `root` permissions.

---

### Hands-on Tasks

#### 1. Find the largest log file in `/var/log`
```bash
du -sh /var/log/* 2>/dev/null | sort -h | tail -5
```
![Largest log files in /var/log](4.png)

My largest log folder here is `/var/log/journal` at **25M**, followed by `syslog` (768K), `dpkg.log` (468K), `kern.log` (256K), and `dmesg.0` (168K).

#### 2. Look at a config file in `/etc`
```bash
cat /etc/hostname
```
![Output of cat /etc/hostname](5.png)

Shows my system hostname as **`Mitsune`**.

#### 3. Check your home directory
```bash
ls -la ~
```
![Output of ls -la ~](6.png)

Shows hidden config files and folders inside my home directory (`.bash_history`, `.bash_logout`, `.bashrc`, `.cache`, `.config`, `.motd_shown`, `.profile`, `.viminfo`).

---

## Part 2: Scenario-Based Practice

### Scenario 1: Service Not Starting
> A web application service called `myapp` failed to start after a server reboot. What commands would you run to diagnose the issue?

**Step 1:** `sudo systemctl status myapp`
**Why:** First I would check its status to see if it is running, stopped, or failed.

**Step 2:** `systemctl is-enabled myapp`
**Why:** To check if it is set up to start on boot or not.

**Step 3:** `systemctl cat myapp`
**Why:** If it is not started on boot, I would check its configuration to see if it's configured properly for on-boot run.

**Step 4:** `sudo systemctl enable myapp`
**Why:** If it's not configured properly for boot, then I would enable it.

**Step 5:** `sudo systemctl start myapp`
**Why:** If it's already enabled, then I would run it manually.

**Step 6:** `sudo journalctl -u myapp -n 50`
**Why:** If it fails to run, then I will check its logs (last 50 lines) to see what went wrong.

---

### Scenario 2: High CPU Usage
> Your manager reports that the application server is slow. You SSH into the server. What commands would you run to identify which process is using high CPU?

**Step 1:** `htop` (or `top` if `htop` is not installed)
**Why:** I would run `htop` to check live CPU usage, find the high resource consuming process, and note down its PID.

**Step 2:** `ps aux --sort=-%cpu | head -10`
**Why:** Gives a quick sorted list of the top 10 processes using CPU.

**Step 3:** `ps -fp <PID>` and `systemctl status <PID>`
**Why:** To get detailed info about that specific process and check if it belongs to a systemd service before stopping it.

**Step 4:** `sudo systemctl stop <service-name>` or `kill <PID>`
**Why:** If the high resource consuming process is not necessary, I will stop it with `systemctl` (if it's a service) or kill it gracefully with `kill` (`kill -9 <PID>` only if it doesn't stop).

---

### Scenario 3: Finding Service Logs
> A developer asks: "Where are the logs for the `docker` service?" The service is managed by systemd. What commands would you use?

**Step 1:** `sudo systemctl status docker`
**Why:** I would check the status of the docker service first.

**Step 2:** `sudo journalctl -u docker -n 50`
**Why:** To get the last 50 lines of logs for docker from journald.

**Step 3:** `sudo journalctl -u docker -f`
**Why:** To follow the logs in real-time.

**Step 4:** `sudo journalctl -u docker -p err` (or `sudo journalctl -u docker | grep -i "error"`)
**Why:** If I need specific logs like errors, I can filter by priority with `-p` or search with `grep`.

---

### Scenario 4: File Permissions Issue
> A script at `/home/user/backup.sh` is not executing. When you run it: `./backup.sh`, you get: `"Permission denied"`. What commands would you use to fix this?

**Step 1:** `ls -la /home/user/backup.sh`
**Why:** To see the detailed list which also shows permissions, owner, and group of the file (missing `x` means not executable).

**Step 2:** Change execute permission based on who needs it:
```bash
# If he is the owner (owner only)
chmod 700 /home/user/backup.sh

# If it belongs to a group (owner + group)
chmod 750 /home/user/backup.sh

# If want to make it executable to all (as owner of file)
chmod 755 /home/user/backup.sh

# Quick shorthand
chmod +x /home/user/backup.sh
```
**Why:** Give execute permission properly depending on whether only the owner, the group, or everyone should run it.

**Step 3:** `ls -la /home/user/backup.sh`
**Why:** To verify the permissions updated properly.

**Step 4:** `./backup.sh`
**Why:** Try running the script again to confirm it works.

---
