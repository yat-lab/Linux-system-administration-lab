# Linux Process Investigation Lab

## Objective
Investigate running processes in Linux by identifying CPU and memory usage, viewing process information, locating a process by name, and terminating a running process using standard Linux commands.

## Commands Used

```bash
htop
ps aux
ps aux | grep sleep
sleep 300
kill <PID>
```

## Results

- Used `htop` to monitor running processes and identify the processes using the most CPU and memory.
- Identified process information including:
  - Process ID (PID)
  - Process owner (USER)
  - CPU usage (%CPU)
  - Memory usage (%MEM)
  - Process state
  - Running command
- Used `ps aux` to list all running processes and verify the PID and owner of system and user processes.
- Created a test process with `sleep 300`.
- Located the process using:
  ```bash
  ps aux | grep sleep
  ```
- Identified the `sleep` process PID.
- Terminated the process using:
  ```bash
  kill <PID>
  ```
- Verified that the process was successfully terminated by searching for it again with `ps aux | grep sleep`.

## Summary

This lab demonstrated how to investigate Linux processes using both `htop` and `ps`. `htop` provided a real-time view of CPU and memory utilization, while `ps aux` displayed detailed process information such as PID, owner, and command. A test process was created using `sleep 300`, located with `grep`, and successfully terminated using the `kill` command. These commands are essential for monitoring system performance, troubleshooting applications, and managing running processes in Linux.