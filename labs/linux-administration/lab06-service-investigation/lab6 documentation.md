# Linux Service Investigation Lab

## Objective
Investigate a Linux system service by identifying its process information, verifying its status, examining the ports it listens on, and confirming how the service is managed by systemd.

## Commands Used

```bash
ps -p 1509 -o user,pid,ppid,lstart,comm
systemctl status chronyd
sudo ss -tulpn | grep chronyd
```

## Results

- Used `ps` to display detailed information about the `chronyd` process, including:
  - Process owner
  - PID
  - Parent PID (PPID)
  - Start time
  - Command name

- Used `systemctl status chronyd` to verify the service:
  - Service name: `chronyd`
  - Status: `active (running)`
  - Startup state: `enabled`
  - Main process ID
  - Service logs and runtime information
  - Systemd service unit location

- Used `sudo ss -tulpn | grep chronyd` to identify the network ports used by the service.

- Verified that `chronyd` was listening on:
  - UDP port `323` (IPv4)
  - UDP port `323` (IPv6)

## Summary

This lab demonstrated how to investigate a Linux system service using standard administration tools. The `ps` command identified the running process, `systemctl status` confirmed that the `chronyd` service was active and managed by systemd, and `ss -tulpn` verified the network ports associated with the service. These commands are commonly used to troubleshoot services, verify their status, and inspect the network resources they use.