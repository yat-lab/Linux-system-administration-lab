# Linux SSH Audit Lab

## Objective
Investigate the Secure Shell (SSH) service by checking its status, examining socket activation, and verifying that SSH is listening on the expected network port.

## Commands Used

```bash
systemctl status ssh
systemctl status ssh.socket
sudo ss -tulpn | grep :22
```

## Results

- Used `systemctl status ssh` to inspect the SSH service:
  - Service: `ssh.service`
  - Status: `inactive (dead)`
  - Startup state: `disabled`
  - Verified that the service is triggered by `ssh.socket`.

- Used `systemctl status ssh.socket` to inspect the SSH socket:
  - Socket status: `active (listening)`
  - Startup state: `enabled`
  - Listening on:
    - `0.0.0.0:22` (IPv4)
    - `[::]:22` (IPv6)
  - Confirmed that incoming SSH connections will activate the `ssh.service`.

- Used `sudo ss -tulpn | grep :22` to verify that port 22 was listening.
  - Confirmed that TCP port `22` was open on both IPv4 and IPv6 interfaces.

## Summary

This lab demonstrated how to audit the SSH service on a Linux system. The `systemctl` command was used to verify the status of both `ssh.service` and `ssh.socket`, showing that the system uses socket activation instead of keeping the SSH service running continuously. The `ss -tulpn` command confirmed that TCP port 22 was actively listening for incoming SSH connections. These commands are useful for verifying remote access services and troubleshooting SSH connectivity.