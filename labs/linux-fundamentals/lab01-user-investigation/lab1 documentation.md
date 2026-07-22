# Linux User Investigation Lab

## Objective
Investigate the current Linux user account and identify its UID, GID, group memberships, home directory, and default shell.

## Commands Used

```bash
id
groups
grep yat /etc/passwd
```

## Results

- Username: `yat`
- UID: `1000`
- Primary Group: `yat` (GID 1000)
- Additional Groups: `adm`, `cdrom`, `sudo`, `dip`, `plugdev`, `lxd`
- Home Directory: `/home/yat`
- Default Shell: `/bin/bash`

## Summary

This lab demonstrated how to investigate a Linux user account using built-in commands. The `id` command displayed the user's UID, GID, and group memberships, `groups` listed all groups the user belongs to, and `grep yat /etc/passwd` verified the account information, including the home directory and login shell. These commands are useful for verifying user identities, permissions, and account configuration during Linux system administration and troubleshooting.