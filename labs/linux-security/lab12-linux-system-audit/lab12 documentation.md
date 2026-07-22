# Linux System Audit Lab

## Objective
Perform a basic Linux system audit by reviewing user accounts, privileged users, installed software, running services and processes, and active network ports to evaluate the overall system configuration and security posture.

## Commands Used

```bash
getent passwd

getent group sudo

dpkg -l

systemctl list-units --type=service --state=running

htop

sudo ss -tulpn
```

## Results

- Used `getent passwd` to list all local user accounts.
  - Identified both system accounts and regular user accounts.
  - Verified user accounts including `yat`, `Bob`, `Alice`, and `Charlie`.

- Used `getent group sudo` to identify users with administrative privileges.
  - Confirmed that the user `yat` was a member of the `sudo` group.

- Used `dpkg -l` to review installed software packages.
  - Verified installed packages, package versions, architectures, and installation status.

- Used `systemctl list-units --type=service --state=running` to identify active system services.
  - Verified running services including:
    - `chronyd`
    - `cron`
    - `dbus`
    - `systemd-networkd`
    - `systemd-resolved`
    - `rsyslog`
    - `open-vm-tools`

- Used `htop` to review running processes and monitor system resource usage in real time.

- Used `sudo ss -tulpn` to identify listening TCP and UDP ports and the services associated with them.
  - Verified active services including:
    - DNS Stub Resolver (TCP/UDP 53)
    - SSH (TCP 22)
    - DHCP Client (UDP 68)
    - Chrony NTP (UDP 323)

## Summary

This lab demonstrated how to perform a Linux system audit using standard administrative tools. User accounts, privileged users, installed software, running services, active processes, and listening network ports were reviewed to assess the overall state of the system. These commands provide a quick overview of system configuration and are commonly used for security audits, compliance checks, and routine Linux administration.