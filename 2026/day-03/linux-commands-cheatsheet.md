# Day 03 – Linux Commands Practice

# Linux Commands Cheat Sheet

## **1. Process Management**

| Command | Purpose |
| --- | --- |
| `ps` | Display processes in the current shell |
| `ps aux` | Display all running processes |
| `top` | Monitor processes in real time |
| `htop` | Interactive process monitoring |
| `pgrep nginx` | Find process IDs by name |
| `pidof nginx` | Get PID of a running program |
| `kill PID` | Gracefully terminate a process |
| `kill -9 PID` | Forcefully terminate a process |
| `pkill nginx` | Terminate processes by name |
| `jobs` | List jobs in the current shell |
| `bg` | Resume a job in the background |
| `fg` | Bring a job to the foreground |
| `nohup` | Run a command independently of terminal hangups |
| `nice` | Start a process with a specified niceness |
| `renice` | Change the niceness of a running process |
| `systemctl` | Manage system services |

**Examples:**
```bash
ps aux | grep nginx
kill 1234
systemctl status nginx
sudo systemctl restart nginx
```

---

## **2. File System**

| Command | Purpose |
| --- | --- |
| `pwd` | Display current directory |
| `ls -la` | List all files with details |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `rmdir` | Remove an empty directory |
| `touch` | Create an empty file or update timestamps |
| `cp` | Copy files and directories |
| `mv` | Move or rename files |
| `rm` | Remove files or directories |
| `find` | Search for files and directories |
| `locate` | Search files using an indexed database |
| `stat` | Display detailed file information |
| `file` | Identify file type |
| `ln` | Create hard or symbolic links |
| `chmod` | Change permissions |
| `chown` | Change ownership |
| `chgrp` | Change group ownership |
| `getfacl` | View access control lists |
| `setfacl` | Modify access control lists |
| `df -h` | Check filesystem disk space |
| `du -sh` | Check file or directory size |
| `lsblk` | List storage devices and partitions |
| `mount` | Mount a filesystem |
| `umount` | Unmount a filesystem |
| `tree` | Display directory hierarchy |

**Examples:**
```bash
find /home -name "*.txt"
df -h
du -sh /var/log
chmod 755 script.sh
sudo chown ubuntu:linux-experts devops
```

---

## **3. Networking and Troubleshooting**

| Command | Purpose |
| --- | --- |
| `ip addr` | Display IP addresses |
| `ip link` | Display network interfaces |
| `ip route` | Display routing table |
| `ip neigh` | Display neighbour/ARP table |
| `hostname -I` | Display host IP addresses |
| `ping` | Test network reachability |
| `traceroute` | Trace the network path to a destination |
| `mtr` | Monitor network path and packet loss |
| `ss -tulnp` | Display listening ports and processes |
| `netstat` | Display network connections (legacy) |
| `nslookup` | Perform DNS lookups |
| `dig` | Perform detailed DNS queries |
| `host` | Resolve domain names and IP addresses |
| `curl` | Send HTTP requests and test APIs |
| `wget` | Download files |
| `nc` | Test port connectivity |
| `tcpdump` | Capture and analyse network packets |
| `ethtool` | Display network interface information |
| `ufw` | Manage Ubuntu firewall |
| `ssh` | Remotely connect to a server |
| `scp` | Securely transfer files |
