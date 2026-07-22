# Linux Package Management Lab

## Objective
Learn how to manage software packages in Linux by viewing package information, installing a package, listing its installed files, and removing it using the APT and DPKG package management tools.

## Commands Used

```bash
apt info tree
sudo apt install tree
dpkg -L tree
sudo apt remove tree
```

## Results

- Used `apt info tree` to view package information, including:
  - Package version
  - Description
  - Dependencies
  - Download size
  - Installed size
  - Package source

- Installed the `tree` package using:
  ```bash
  sudo apt install tree
  ```
  The package was successfully downloaded and installed using the APT package manager.

- Used `dpkg -L tree` to list all files installed by the package, including:
  - Executable: `/usr/bin/tree`
  - Documentation files
  - Manual pages (`man`)

- Removed the package using:
  ```bash
  sudo apt remove tree
  ```
  The package was successfully removed from the system while freeing the disk space used by the package.

## Summary

This lab demonstrated the basic package management workflow in Ubuntu. The `apt` command was used to view package information and install or remove software, while `dpkg -L` displayed all files installed by a package. These tools are essential for installing, updating, inspecting, and removing software on Debian-based Linux systems.