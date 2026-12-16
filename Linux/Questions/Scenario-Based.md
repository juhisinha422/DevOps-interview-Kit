# Linux Interview Questions – Scenario-Based 

**Level:** 4+ Years Experience  
**Focus:** Linux Administration, Production Troubleshooting, Server Operations

These questions test practical Linux troubleshooting skills. The answers explain how I would investigate and resolve each issue in a production environment.

---

## 1. Server is slow and load average is high, but CPU usage looks low. What do you check?

If the server load average is high but CPU utilization is low, I would first check whether processes are waiting for disk I/O. High I/O wait can increase the load average even when the CPU is not heavily utilized. I would use `top` to check the `%wa` value and `iostat` to analyze disk performance. I would also check process states and memory utilization to identify the bottleneck.

**Commands:**

```bash
top
iostat -xz 1
vmstat 1
uptime
ps aux
```

If I find high disk utilization or I/O latency, I would investigate storage performance, application logs, and disk-related bottlenecks.

## 2. `df -h` shows free space, but you still get "No space left on device". Why?

This can happen when the filesystem has run out of inodes instead of disk capacity. Inodes store file metadata, and every file or directory consumes an inode. I would check inode utilization using `df -i`. If inode usage is 100%, I would identify directories containing a large number of unnecessary files, such as temporary files, application-generated files, or old cache files, and clean them up safely.

**Commands:**

```bash
df -h
df -i
find /path -xdev -type f | wc -l
du -sh /var/log/*
```

## 3. You set `chmod 777` and still get "Permission denied". What could be wrong?

Even after setting `chmod 777`, permission issues can occur because of parent directory permissions, incorrect ownership, SELinux policies, or filesystem mount restrictions. I would check permissions on the complete directory path using `namei -l`, verify ownership using `ls -l`, and check the current user using `id`. I would also check SELinux status and audit logs if SELinux is enabled. I would fix the actual permission or security policy issue instead of blindly changing permissions to `777`.

**Commands:**

```bash
ls -ld /path
ls -l /path/file
namei -l /path/file
id
getenforce
ausearch -m AVC -ts recent
```

## 4. A service shows active (running), but the website does not open. Where do you look?

If a service is active but the website is inaccessible, I would verify whether the application is listening on the expected port. Then I would check application logs, local connectivity, firewall rules, AWS Security Groups, and load balancer target health. I would also verify whether the application is bound to the correct IP address, such as `0.0.0.0`, instead of only `127.0.0.1`.

**Commands:**

```bash
systemctl status nginx
ss -tulnp
curl -I http://localhost
curl -v http://localhost:80
journalctl -u nginx -n 100
```

For firewall checks:

```bash
sudo firewall-cmd --list-all
sudo iptables -L -n
```

In AWS, I would additionally verify the Security Group, Network ACL, ALB listener, and target group health checks.

## 5. You deleted a huge log file, but disk space did not free up. Why?

This happens when a running process still holds the deleted file open. Linux removes the directory entry, but the actual disk blocks are not released until the process closes the file descriptor. I would use `lsof` to identify which process is holding the deleted file. After identifying the process, I would perform a controlled service restart or make the application reopen its log file, depending on the application and operational impact.

**Commands:**

```bash
lsof | grep deleted
lsof +L1
df -h
```

If the process is identified:

```bash
systemctl status <service-name>
sudo systemctl restart <service-name>
df -h
```

I would avoid killing production processes without understanding their impact.

## 6. A user cannot SSH into the server. What do you check, in order?

I would troubleshoot SSH connectivity layer by layer. First, I would verify network connectivity and confirm that the server is reachable. Then I would check whether port 22 is accessible, whether the SSH service is running, and whether the firewall or AWS Security Group allows inbound SSH traffic. Finally, I would verify the username, SSH key, file permissions, and authentication logs.

**Commands:**

```bash
ping <server-ip>
nc -zv <server-ip> 22
systemctl status sshd
ss -tulnp | grep :22
```

Check SSH key permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 400 key.pem
```

Check authentication logs:

```bash
sudo tail -f /var/log/secure
```

On Ubuntu:

```bash
sudo tail -f /var/log/auth.log
```

For AWS EC2, I would also verify the instance state, public/private IP, route table, Security Group, NACL, and whether the correct key pair and username are being used.

## 7. How do you find which process is using port 80?

I would use `ss -tulnp` or `lsof -i :80` to identify the process listening on port 80. These commands help identify the process ID and application name. Once identified, I would check the service status and configuration before making any changes.

**Commands:**

```bash
sudo ss -tulnp | grep :80
sudo lsof -i :80
sudo netstat -tulnp | grep :80
```

To check the process:

```bash
ps -fp <PID>
systemctl status nginx
```

If another service is occupying port 80, I would determine whether to stop it or change the application port based on the architecture.

## 8. A script works manually but fails in cron. Why?

A script may work manually but fail in cron because cron runs with a limited environment. It may have a different PATH, working directory, environment variables, and permissions. I would use absolute paths for commands, define the required environment variables, verify execution permissions, and redirect output to a log file for troubleshooting.

**Example cron entry:**

```bash
*/5 * * * * /bin/bash /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```

Inside the script:

```bash
#!/bin/bash

PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

/usr/bin/date
/usr/bin/df -h
```

Check cron service and logs:

```bash
systemctl status crond
crontab -l
grep CRON /var/log/cron
```

On Ubuntu, the service is commonly named `cron`, and logs may be available through `journalctl`.

## 9. How do you find the 5 largest files in a directory?

I would use `du` to calculate file sizes, `sort` to arrange the output in descending order, and `head` to display the five largest entries. This helps identify large files consuming disk space.

**Command:**

```bash
du -ah /path | sort -rh | head -5
```

To find only files:

```bash
find /path -type f -exec du -h {} + | sort -rh | head -5
```

To check filesystem utilization:

```bash
df -h
```

Before deleting any large file, I would verify whether it is required by the application or system.

## 10. The server rebooted and your service did not start. How do you fix it?

I would first check the service status and identify why it failed during boot. If the service is not configured to start automatically, I would enable it using `systemctl enable`. I would also inspect service dependencies, configuration errors, and startup logs to ensure it starts successfully after a reboot.

**Commands:**

```bash
systemctl status <service-name>
systemctl is-enabled <service-name>
sudo systemctl enable <service-name>
sudo systemctl start <service-name>
```

To check startup logs:

```bash
journalctl -u <service-name> -b
systemctl list-unit-files --type=service
```

I would verify that the service is enabled and test its startup behavior during an approved maintenance window.

## 11. You edited a config file, but the change is not showing. Why?

The service may still be using its previously loaded configuration because many services do not automatically reload configuration changes. I would first validate the configuration syntax, then reload the service if supported. If a reload is not supported or the change requires a restart, I would perform a controlled restart and verify the updated behavior.

**Commands:**

For Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

For Apache:

```bash
sudo apachectl configtest
sudo systemctl reload httpd
```

For checking service logs:

```bash
journalctl -u <service-name> -n 100
systemctl status <service-name>
```

I would always validate the configuration before reloading or restarting a production service.

## 12. How do you check what a file's permissions and owner are?

I would use `ls -l` to check file permissions, owner, group, file size, and modification time. The first field represents the file type and permissions, while the owner and group are displayed in the following columns. I can also use `stat` to get detailed information about the file.

**Commands:**

```bash
ls -l filename
stat filename
```

Example output:

```bash
-rwxr-xr-- 1 juhi devops 1024 Dec 16 10:30 deploy.sh
```

Here, the owner is `juhi`, the group is `devops`, and the permissions are `rwxr-xr--`. The owner has read, write, and execute permissions; the group has read and execute permissions; and others have read-only permissions.

To change ownership:

```bash
sudo chown user:group filename
```

To change permissions:

```bash
chmod 755 filename
```

---

## Important Linux Troubleshooting Commands – Quick Revision

| Requirement | Command |
|---|---|
| Check CPU and memory | `top`, `free -h` |
| Check load average | `uptime` |
| Check disk space | `df -h` |
| Check inode usage | `df -i` |
| Check disk I/O | `iostat -xz 1` |
| Find large files | `du -ah /path \| sort -rh \| head -5` |
| Find process using port | `ss -tulnp` |
| Find deleted open files | `lsof +L1` |
| Check service status | `systemctl status service` |
| Check service logs | `journalctl -u service` |
| Check file permissions | `ls -l` |
| Check file ownership details | `stat filename` |
| Check SSH port | `nc -zv server-ip 22` |
| Check cron jobs | `crontab -l` |
| Check running processes | `ps aux` |

## Interview Tip

In production troubleshooting, I follow a systematic approach: identify the issue, check system resources, inspect processes and logs, validate network connectivity and permissions, identify the root cause, and apply the safest corrective action. I avoid restarting services or deleting files before understanding the impact.
