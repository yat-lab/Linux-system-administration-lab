# Linux Security Investigation Lab

## Objective
Investigate a security-related system service by identifying the process responsible for an open network port, verifying its process information, and determining the systemd service that manages it.

## Commands Used

```bash
sudo ss -tulpn | grep resolve

ps -p 994 -o user,pid,ppid,lstart,comm

cat /proc/994/cgroup
```

## Results

- Used `sudo ss -tulpn | grep resolve` to identify the process listening on DNS port `53`.
  - Confirmed that `systemd-resolved` was listening on both TCP and UDP port 53 using the local loopback addresses (`127.0.0.53` and `127.0.0.54`).

- Used `ps -p 994 -o user,pid,ppid,lstart,comm` to examine the process details:
  - Process owner
  - PID
  - Parent PID (PPID)
  - Start time
  - Command name (`systemd-resolved`)

- Used `cat /proc/994/cgroup` to determine which systemd service owned the process.
  - Verified that the process belonged to `systemd-resolved.service`.

## Summary

This lab demonstrated how to investigate a network-facing service by tracing an open port to its running process and associated systemd service. The `ss` command identified the process listening on DNS port 53, `ps` provided detailed process information, and the `/proc/<PID>/cgroup` file confirmed that the process was managed by `systemd-resolved.service`. These techniques are commonly used during Linux security investigations to identify services exposing network ports and verify their ownership.