# Linux Network Discovery Lab

## Objective
Investigate the Linux network configuration by identifying network interfaces, IP and MAC addresses, default gateway, DNS configuration, and listening network ports using standard Linux networking commands.

## Commands Used

```bash
ip a
ip route
cat /etc/resolv.conf
resolvectl status
sudo ss -tulpn
```

## Results

- Used `ip a` to display network interface information, including:
  - Interface name: `ens33`
  - IPv4 address: `192.168.11.132/24`
  - MAC address: `00:0c:29:da:1f:6a`
  - Loopback interface: `lo (127.0.0.1)`

- Used `ip route` to identify the routing table:
  - Default gateway: `192.168.11.2`
  - Local network: `192.168.11.0/24`

- Used `cat /etc/resolv.conf` and `resolvectl status` to examine DNS configuration:
  - DNS server: `192.168.11.2`
  - Resolver mode: `systemd-resolved (stub resolver)`
  - Local stub resolver address: `127.0.0.53`

- Used `sudo ss -tulpn` to display listening TCP and UDP ports and the processes using them.

- Identified several active network services, including:
  - SSH (`0.0.0.0:22` and `[::]:22`)
  - DNS Stub Resolver (`127.0.0.53:53`)
  - DHCP Client (`UDP 68`)
  - Chrony NTP (`UDP 323`)

## Summary

This lab demonstrated how to discover and verify Linux network configuration using built-in networking tools. The `ip` commands were used to identify the system's IP address, MAC address, and default gateway, while `resolvectl` and `/etc/resolv.conf` verified the DNS configuration. Finally, `ss -tulpn` was used to inspect listening TCP and UDP ports and identify the services currently accepting network connections. These commands are essential for network troubleshooting, connectivity verification, and Linux system administration.