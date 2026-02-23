# LINUX Interview Questions & Answers - Junior DevOps Engineer
## (Ubuntu, RHEL, CentOS - System Administration & Automation)

---

## SECTION 1: BASIC LINUX CONCEPTS

### Q1: What is Linux? Why is it preferred in DevOps?
**Answer:**
Linux is an open-source, Unix-like operating system kernel created by Linus Torvalds in 1991. It's preferred in DevOps because:
- **Open-source & Free** — No licensing costs for servers
- **Stability & Security** — Runs for months/years without rebooting
- **CLI-first** — Everything can be automated via command line
- **Package Management** — Easy software installation (apt, yum, dnf)
- **Widely used in Cloud** — 90%+ of cloud servers run Linux
- **Container Native** — Docker/Kubernetes are built on Linux kernel features (cgroups, namespaces)
- **Community Support** — Massive community and documentation

---

### Q2: What is the difference between Ubuntu, RHEL, and CentOS?
**Answer:**

| Feature | Ubuntu | RHEL | CentOS |
|---------|--------|------|--------|
| **Based on** | Debian | Independent (RPM) | RHEL (clone) |
| **Package Manager** | apt / dpkg | yum / dnf / rpm | yum / dnf / rpm |
| **Cost** | Free | Paid (subscription) | Free (CentOS Stream now) |
| **Support** | Community + Canonical | Red Hat Enterprise | Community |
| **Release Cycle** | Every 6 months (LTS: 2 years) | Every 3-4 years | Follows RHEL |
| **Use Case** | Dev environments, Cloud | Enterprise production | Enterprise (budget) |
| **Config Files** | /etc/apt/ | /etc/yum.repos.d/ | /etc/yum.repos.d/ |

**Note:** CentOS 8 reached EOL and was replaced by CentOS Stream (rolling release upstream of RHEL). AlmaLinux and Rocky Linux are the new RHEL clones.

---

### Q3: What is the Linux boot process?
**Answer:**
1. **BIOS/UEFI** — Hardware initialization, POST (Power-On Self-Test)
2. **Bootloader (GRUB2)** — Loads the kernel into memory
3. **Kernel** — Initializes hardware drivers, mounts root filesystem
4. **init/systemd (PID 1)** — First userspace process, starts services
5. **Runlevel/Target** — Reaches desired state (multi-user, graphical, etc.)
6. **Login Prompt** — User can log in

---

### Q4: What is the difference between a process and a thread?
**Answer:**
- **Process:** An independent program in execution with its own memory space, PID, and resources
- **Thread:** A lightweight unit of execution within a process; threads share the same memory space

| Aspect | Process | Thread |
|--------|---------|--------|
| Memory | Separate | Shared |
| Creation | Heavier (fork) | Lighter (pthread_create) |
| Communication | IPC (pipes, sockets) | Direct memory access |
| Crash Impact | Isolated | Can crash entire process |

---

### Q5: Explain Linux file system hierarchy.
**Answer:**
```
/           → Root of entire filesystem
/bin        → Essential user binaries (ls, cp, mv)
/sbin       → System binaries (iptables, fdisk)
/etc        → Configuration files
/home       → User home directories
/root       → Root user's home directory
/var        → Variable data (logs, spool, cache)
/var/log    → System logs
/tmp        → Temporary files (cleared on reboot)
/usr        → User programs and data
/usr/bin    → Non-essential user binaries
/usr/local  → Locally installed software
/opt        → Optional/third-party software
/dev        → Device files
/proc       → Virtual filesystem for process info
/sys        → Virtual filesystem for kernel info
/boot       → Boot loader files, kernel
/lib        → Shared libraries
/mnt        → Temporary mount points
/media      → Removable media mount points
```

---

## SECTION 2: ESSENTIAL COMMANDS

### Q6: What are the most important Linux commands a DevOps engineer should know?
**Answer:**

**File Operations:**
```bash
ls -la          # List files with permissions, hidden files
cd /path        # Change directory
pwd             # Print working directory
cp -r src dst   # Copy recursively
mv old new      # Move/rename
rm -rf dir      # Remove recursively (CAREFUL!)
mkdir -p a/b/c  # Create nested directories
find / -name "*.log" -mtime +7    # Find files older than 7 days
```

**File Content:**
```bash
cat file        # Display entire file
less file       # Page through file
head -n 20 file # First 20 lines
tail -f file    # Follow file (live logs!)
grep -r "error" /var/log/   # Search recursively
awk '{print $1}' file       # Extract first column
sed 's/old/new/g' file      # Find and replace
wc -l file      # Count lines
```

**Process Management:**
```bash
ps aux          # List all processes
top / htop      # Real-time process monitor
kill PID        # Graceful kill (SIGTERM)
kill -9 PID     # Force kill (SIGKILL)
systemctl status nginx  # Check service status
journalctl -u nginx -f  # Follow service logs
nohup command &         # Run in background, survive logout
```

**Disk & Memory:**
```bash
df -h           # Disk usage (human-readable)
du -sh /var/*   # Directory sizes
free -h         # Memory usage
lsblk           # List block devices
mount /dev/sdb1 /mnt   # Mount filesystem
```

**Network:**
```bash
ip addr show    # Show IP addresses
ss -tulnp       # Show listening ports
curl -v URL     # HTTP request with details
wget URL        # Download file
ping host       # Test connectivity
traceroute host # Trace network path
dig domain      # DNS lookup
netstat -tulnp  # Network connections (legacy)
```

---

### Q7: What is the difference between `>` and `>>` in Linux?
**Answer:**
- `>` — Redirects output and **overwrites** the file
- `>>` — Redirects output and **appends** to the file

```bash
echo "first" > file.txt    # file contains: first
echo "second" > file.txt   # file contains: second (overwritten)
echo "third" >> file.txt   # file contains: second\nthird (appended)
```

Also:
- `2>` — Redirects stderr
- `2>&1` — Redirects stderr to stdout
- `&>` — Redirects both stdout and stderr

---

### Q8: What is a pipe (`|`) in Linux?
**Answer:**
A pipe takes the **stdout of one command** and passes it as **stdin to the next command**.

```bash
# Count number of running processes
ps aux | wc -l

# Find top 5 memory-consuming processes
ps aux --sort=-%mem | head -6

# Search for a specific process
ps aux | grep nginx

# Find large files
du -ah / | sort -rh | head -10

# Chain multiple pipes
cat /var/log/syslog | grep "error" | awk '{print $1, $2, $3}' | sort | uniq -c | sort -rn
```

---

## SECTION 3: FILE PERMISSIONS & OWNERSHIP

### Q9: Explain Linux file permissions.
**Answer:**
```
-rwxr-xr-- 1 owner group size date filename
│├─┤├─┤├─┤
│ │   │  │
│ │   │  └── Others: r-- (read only = 4)
│ │   └───── Group: r-x (read + execute = 5)
│ └───────── Owner: rwx (read + write + execute = 7)
└──────────── File type (- = file, d = directory, l = link)
```

**Permission Values:**
- r (read) = 4
- w (write) = 2
- x (execute) = 1

**Common chmod examples:**
```bash
chmod 755 file    # rwxr-xr-x (owner: full, others: read+execute)
chmod 644 file    # rw-r--r-- (owner: read+write, others: read)
chmod 700 file    # rwx------ (owner only)
chmod 600 file    # rw------- (sensitive files like SSH keys)
chmod +x script.sh  # Add execute permission
chmod -R 755 dir    # Recursive
```

**Ownership:**
```bash
chown user:group file      # Change owner and group
chown -R www-data:www-data /var/www/  # Recursive ownership
```

---

### Q10: What is the difference between hard link and soft link (symbolic link)?
**Answer:**

| Feature | Hard Link | Soft Link (Symlink) |
|---------|-----------|-------------------|
| Command | `ln file hardlink` | `ln -s file symlink` |
| Inode | Same inode as original | Different inode |
| Cross filesystem | No | Yes |
| Link to directory | No | Yes |
| Original deleted | Still works | Broken link |
| Size | Same as original | Small (stores path) |

```bash
ln original.txt hardlink.txt       # Hard link
ln -s original.txt symlink.txt     # Soft link
ls -li                              # Show inodes to verify
```

---

## SECTION 4: USER & GROUP MANAGEMENT

### Q11: How do you manage users and groups in Linux?
**Answer:**
```bash
# User Management
useradd -m -s /bin/bash username    # Create user with home dir
passwd username                      # Set password
usermod -aG sudo username           # Add user to sudo group
usermod -aG docker username         # Add user to docker group
userdel -r username                 # Delete user + home dir
id username                          # Show user's UID, GID, groups

# Group Management
groupadd devops                     # Create group
groupdel devops                     # Delete group
gpasswd -a user devops              # Add user to group
gpasswd -d user devops              # Remove user from group
groups username                     # List user's groups

# Important Files
/etc/passwd     # User accounts
/etc/shadow     # Encrypted passwords
/etc/group      # Group definitions
/etc/sudoers    # Sudo permissions (edit with visudo!)
```

---

### Q12: What is sudo and how does it differ from su?
**Answer:**
- **sudo** — Execute a single command as root (or another user). Logs all commands. Requires the user's own password.
- **su** — Switch to another user's shell entirely. Requires the target user's password.

```bash
sudo apt update           # Run one command as root
sudo -u postgres psql     # Run as postgres user
su -                      # Switch to root (need root password)
su - username             # Switch to another user
```

**Best Practice:** Always use `sudo` instead of logging in as root. Configure `/etc/sudoers` with `visudo`.

---

## SECTION 5: PACKAGE MANAGEMENT

### Q13: How do you manage packages in Ubuntu vs RHEL/CentOS?
**Answer:**

**Ubuntu/Debian (APT):**
```bash
apt update                    # Update package index
apt upgrade                   # Upgrade all packages
apt install nginx             # Install package
apt remove nginx              # Remove package
apt purge nginx               # Remove package + config
apt autoremove                # Remove unused dependencies
apt search keyword            # Search packages
dpkg -l                       # List installed packages
dpkg -i package.deb           # Install .deb file
```

**RHEL/CentOS (YUM/DNF):**
```bash
yum update                    # Update all packages
yum install httpd             # Install package
yum remove httpd              # Remove package
yum search keyword            # Search packages
yum list installed            # List installed packages
rpm -ivh package.rpm          # Install .rpm file
dnf install nginx             # DNF (newer, replaces yum)
```

---

## SECTION 6: SYSTEMD & SERVICES

### Q14: What is systemd and how do you manage services?
**Answer:**
**systemd** is the init system (PID 1) in modern Linux. It manages services, mounts, timers, and the boot process.

```bash
# Service Management
systemctl start nginx         # Start service
systemctl stop nginx          # Stop service
systemctl restart nginx       # Restart service
systemctl reload nginx        # Reload config without restart
systemctl status nginx        # Check status
systemctl enable nginx        # Start on boot
systemctl disable nginx       # Don't start on boot
systemctl is-active nginx     # Check if running
systemctl is-enabled nginx    # Check if enabled

# View Logs
journalctl -u nginx           # All logs for nginx
journalctl -u nginx -f        # Follow/tail logs
journalctl -u nginx --since "1 hour ago"
journalctl -b                 # Logs since last boot

# List Services
systemctl list-units --type=service
systemctl list-units --type=service --state=running

# Create Custom Service
# /etc/systemd/system/myapp.service
```

**Example custom service file:**
```ini
[Unit]
Description=My Application
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload       # Reload after creating/editing service files
systemctl enable --now myapp  # Enable and start immediately
```

---

## SECTION 7: NETWORKING IN LINUX

### Q15: How do you troubleshoot network issues in Linux?
**Answer:**
```bash
# Step 1: Check interface and IP
ip addr show
ip link show

# Step 2: Check connectivity
ping 8.8.8.8                # Test internet (IP)
ping google.com             # Test DNS resolution

# Step 3: Check DNS
cat /etc/resolv.conf        # DNS configuration
dig google.com              # DNS lookup
nslookup google.com         # DNS lookup (legacy)

# Step 4: Check routes
ip route show               # Routing table
traceroute google.com       # Trace packet path

# Step 5: Check ports
ss -tulnp                   # Show listening ports
netstat -tulnp              # Legacy alternative
lsof -i :80                 # What's using port 80

# Step 6: Check firewall
iptables -L -n              # List firewall rules
ufw status                  # Ubuntu firewall
firewall-cmd --list-all     # RHEL/CentOS firewall

# Step 7: Test specific connection
curl -v http://localhost:80   # Test HTTP
telnet host port              # Test TCP connection
nc -zv host port              # Netcat test
```

---

### Q16: What are important networking configuration files in Linux?
**Answer:**
```bash
/etc/hostname              # System hostname
/etc/hosts                 # Local DNS (IP-to-hostname mapping)
/etc/resolv.conf           # DNS server configuration
/etc/network/interfaces    # Network config (Debian/Ubuntu old)
/etc/netplan/*.yaml        # Network config (Ubuntu 18.04+)
/etc/sysconfig/network-scripts/  # Network config (RHEL/CentOS)
/etc/nsswitch.conf         # Name service switch configuration
```

---

## SECTION 8: SSH & SECURITY

### Q17: Explain SSH and how to set it up securely.
**Answer:**
SSH (Secure Shell) provides encrypted remote access to Linux systems.

```bash
# Generate SSH Key Pair
ssh-keygen -t ed25519 -C "your@email.com"
# Keys stored in: ~/.ssh/id_ed25519 (private) and ~/.ssh/id_ed25519.pub (public)

# Copy public key to remote server
ssh-copy-id user@remote-server

# Connect
ssh user@remote-server
ssh -i ~/.ssh/mykey.pem user@server      # Specific key
ssh -p 2222 user@server                   # Custom port

# SSH Config (~/.ssh/config)
Host myserver
    HostName 192.168.1.100
    User ubuntu
    Port 2222
    IdentityFile ~/.ssh/mykey.pem
```

**SSH Hardening (/etc/ssh/sshd_config):**
```bash
PermitRootLogin no              # Disable root login
PasswordAuthentication no       # Only key-based auth
Port 2222                       # Change default port
MaxAuthTries 3                  # Limit login attempts
AllowUsers deploy ubuntu        # Whitelist users
```

---

## SECTION 9: CRON JOBS & AUTOMATION

### Q18: How do you schedule tasks in Linux?
**Answer:**
```bash
# Edit crontab
crontab -e                    # Edit current user's cron
crontab -l                    # List cron jobs
sudo crontab -u root -e      # Edit root's cron

# Cron Format:
# ┌───────────── minute (0-59)
# │ ┌───────────── hour (0-23)
# │ │ ┌───────────── day of month (1-31)
# │ │ │ ┌───────────── month (1-12)
# │ │ │ │ ┌───────────── day of week (0-7, 0&7=Sunday)
# │ │ │ │ │
# * * * * * command

# Examples:
*/5 * * * * /scripts/check_health.sh         # Every 5 minutes
0 2 * * * /scripts/backup.sh                  # Daily at 2 AM
0 0 * * 0 /scripts/weekly_cleanup.sh          # Weekly on Sunday
0 9 1 * * /scripts/monthly_report.sh          # Monthly on 1st at 9 AM
```

**Systemd Timers (Modern Alternative):**
```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Daily Backup Timer

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

---

## SECTION 10: LOG MANAGEMENT

### Q19: Where are important logs in Linux and how do you analyze them?
**Answer:**
```bash
# Important Log Files
/var/log/syslog           # System log (Ubuntu/Debian)
/var/log/messages         # System log (RHEL/CentOS)
/var/log/auth.log         # Authentication log (Ubuntu)
/var/log/secure           # Authentication log (RHEL)
/var/log/kern.log         # Kernel log
/var/log/nginx/           # Nginx logs
/var/log/apache2/         # Apache logs
/var/log/mysql/           # MySQL logs
/var/log/cloud-init.log   # Cloud-init log (EC2)
/var/log/dmesg            # Boot messages

# Log Analysis Commands
tail -f /var/log/syslog              # Live monitoring
grep "ERROR" /var/log/syslog         # Search for errors
grep -c "Failed password" /var/log/auth.log  # Count failed logins
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head  # Top IPs
journalctl --since "2 hours ago"     # Recent systemd logs
journalctl -p err                    # Only error-level logs

# Log Rotation
/etc/logrotate.conf       # Global config
/etc/logrotate.d/         # Per-service configs
```

---

## SECTION 11: DISK MANAGEMENT

### Q20: How do you manage disks and filesystems in Linux?
**Answer:**
```bash
# View disks and partitions
lsblk                          # List block devices
fdisk -l                       # List partitions (detailed)
df -h                           # Filesystem disk usage
du -sh /var/*                   # Directory sizes

# Partition a disk
fdisk /dev/sdb                  # Interactive partitioning
# Or: parted /dev/sdb

# Create filesystem
mkfs.ext4 /dev/sdb1             # Format as ext4
mkfs.xfs /dev/sdb1              # Format as xfs

# Mount
mount /dev/sdb1 /mnt/data       # Temporary mount
# Permanent mount in /etc/fstab:
/dev/sdb1  /mnt/data  ext4  defaults  0  2

# LVM (Logical Volume Manager)
pvcreate /dev/sdb               # Create physical volume
vgcreate myvg /dev/sdb          # Create volume group
lvcreate -L 10G -n mylv myvg   # Create logical volume
lvextend -L +5G /dev/myvg/mylv # Extend volume
resize2fs /dev/myvg/mylv        # Resize filesystem
```

---

## SECTION 12: PERFORMANCE TROUBLESHOOTING

### Q21: How do you troubleshoot a slow Linux server?
**Answer:**
```bash
# Step 1: Check CPU
top                         # Real-time view
htop                        # Better interactive view
uptime                      # Load averages (1, 5, 15 min)
# Load average > number of CPUs = overloaded
nproc                       # Number of CPUs

# Step 2: Check Memory
free -h                     # Memory usage
vmstat 1 5                  # Virtual memory stats (5 readings, 1 sec apart)
# If swap is heavily used → memory pressure

# Step 3: Check Disk I/O
iostat -x 1                 # Disk I/O stats
iotop                       # Top for disk I/O
# %util close to 100% → disk bottleneck

# Step 4: Check Disk Space
df -h                       # Filesystem usage
df -i                       # Inode usage (can run out!)
du -sh /var/log/*           # What's taking space?

# Step 5: Check Network
iftop                       # Network bandwidth by connection
nethogs                     # Bandwidth by process
ss -s                       # Socket statistics

# Step 6: Check Processes
ps aux --sort=-%cpu | head  # Top CPU consumers
ps aux --sort=-%mem | head  # Top memory consumers
strace -p PID               # Trace system calls

# Step 7: Check Logs
dmesg | tail                # Kernel messages
journalctl -p err --since "1 hour ago"
```

---

## SECTION 13: IMPORTANT INTERVIEW SCENARIOS

### Q22: The disk is full. How do you handle it?
**Answer:**
```bash
# 1. Check what's using space
df -h                                           # Which filesystem is full?
du -sh /* | sort -rh | head -10                # Biggest directories
du -sh /var/log/* | sort -rh | head            # Often logs are the culprit

# 2. Quick wins
journalctl --vacuum-size=100M                   # Trim systemd logs
apt clean / yum clean all                       # Clean package cache
rm -rf /tmp/*                                   # Clear temp files
find /var/log -name "*.gz" -delete             # Delete old compressed logs
docker system prune -a                          # Clean Docker

# 3. Find large files
find / -type f -size +100M -exec ls -lh {} \;

# 4. Check for deleted but open files (space not freed)
lsof | grep deleted

# 5. Long-term: Set up log rotation and monitoring alerts
```

### Q23: A service won't start. How do you troubleshoot?
**Answer:**
```bash
# 1. Check status
systemctl status myservice

# 2. Check logs
journalctl -u myservice -n 50 --no-pager

# 3. Common issues:
# - Port already in use
ss -tulnp | grep :80

# - Permission issues
ls -la /path/to/config
namei -l /path/to/binary

# - Config syntax error
nginx -t                    # Nginx config test
apachectl configtest        # Apache config test

# - Missing dependencies
ldd /usr/bin/mybinary       # Check shared libraries

# 4. Try starting manually
/usr/bin/mybinary --config /etc/myservice.conf
# This often gives better error messages
```

### Q24: How do you check if a specific port is open?
**Answer:**
```bash
# On the local machine
ss -tulnp | grep :443
netstat -tulnp | grep :443
lsof -i :443

# Test from remote
nc -zv hostname 443
telnet hostname 443
curl -v https://hostname:443
nmap -p 443 hostname
```

---

## SECTION 14: SHELL SCRIPTING BASICS

### Q25: Write a script to check if a service is running and restart it if it's not.
**Answer:**
```bash
#!/bin/bash
# health_check.sh - Monitor and restart a service

SERVICE="nginx"
LOG="/var/log/health_check.log"
DATE=$(date '+%Y-%m-%d %H:%M:%S')

if systemctl is-active --quiet "$SERVICE"; then
    echo "$DATE - $SERVICE is running" >> "$LOG"
else
    echo "$DATE - $SERVICE is DOWN! Attempting restart..." >> "$LOG"
    systemctl restart "$SERVICE"
    
    sleep 5
    
    if systemctl is-active --quiet "$SERVICE"; then
        echo "$DATE - $SERVICE restarted successfully" >> "$LOG"
    else
        echo "$DATE - CRITICAL: $SERVICE failed to restart!" >> "$LOG"
        # Could add: send alert via email/slack
    fi
fi
```

---

## QUICK REVISION CHEAT SHEET

| Task | Command |
|------|---------|
| Check OS version | `cat /etc/os-release` |
| Check kernel | `uname -r` |
| Check uptime | `uptime` |
| Check disk | `df -h` |
| Check memory | `free -h` |
| Check CPU | `nproc && lscpu` |
| Find a file | `find / -name filename` |
| Search in files | `grep -r "text" /path/` |
| Check open ports | `ss -tulnp` |
| Check running processes | `ps aux` |
| View system logs | `journalctl -xe` |
| Restart service | `systemctl restart name` |
| Check connectivity | `ping -c 4 host` |
| DNS lookup | `dig domain` |
| Edit cron | `crontab -e` |

---
