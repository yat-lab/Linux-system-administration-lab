# Linux Port Investigation Lab

## Objective
Investigate active network ports and determine which Linux services own them by examining listening sockets and mapping running processes to their corresponding systemd cgroups.

## Commands Used

```bash
sudo ss -tulpn

cat /proc/994/cgroup
cat /proc/6017/cgroup
cat /proc/1509/cgroup
cat /proc/1/cgroup
```

## Results

- Used `sudo ss -tulpn` to list all listening TCP and UDP ports along with the owning processes.
- Identified several active network services, including:
  - `systemd-resolved` (DNS Stub Resolver, TCP/UDP 53)
  - `systemd-networkd` (DHCP Client, UDP 68)
  - `chronyd` (NTP, UDP 323)
  - `systemd` (SSH, TCP 22)

- Examined the cgroup information for selected process IDs using `/proc/<PID>/cgroup` to determine which systemd service each process belonged to.

- Verified the following mappings:
  - PID `994` → `systemd-resolved.service`
  - PID `6017` → `systemd-networkd.service`
  - PID `1509` → `chrony.service`
  - PID `1` → `init.scope` (systemd init process)

## Summary

This lab demonstrated how to investigate active network ports and identify the services responsible for them. The `ss -tulpn` command was used to view listening sockets and associated processes, while the `/proc/<PID>/cgroup` files were used to determine the systemd service that owned each process. These techniques are useful for troubleshooting network services, auditing open ports, and understanding how Linux manages processes through cgroups and systemd.