# Linux Server Health Check Lab

## Objective
Perform a basic Linux server health check by collecting system information, reviewing running services, monitoring CPU, memory, and disk usage, and identifying active network ports.

## Commands Used

```bash
hostname
cat /etc/os-release
uname -r

systemctl list-units --type=service --state=running

htop

free -h
df -h

sudo ss -tulpn
```

## Results

- Collected basic system information:
  - Hostname
  - Ubuntu operating system version
  - Linux kernel version

- Listed all currently running system services using `systemctl`, including services such as:
  - `chronyd`
  - `cron`
  - `dbus`
  - `systemd-networkd`
  - `systemd-resolved`
  - `rsyslog`
  - `open-vm-tools`

- Used `htop` to monitor the system in real time and review:
  - CPU utilization
  - Memory utilization
  - Running processes
  - System load

- Used `free -h` to check memory and swap usage.

- Used `df -h` to verify filesystem usage and available disk space.

- Used `sudo ss -tulpn` to identify active listening network ports and the services associated with them, including:
  - SSH (TCP 22)
  - DNS Stub Resolver (TCP/UDP 53)
  - DHCP Client (UDP 68)
  - Chrony NTP (UDP 323)

## Summary

This lab demonstrated how to perform a basic Linux server health check using standard administrative tools. System information was collected, running services were verified, CPU and memory utilization were monitored, disk usage was reviewed, and active network ports were identified. These commands provide a quick overview of a Linux server's health and are commonly used for troubleshooting, performance monitoring, and routine system administration.