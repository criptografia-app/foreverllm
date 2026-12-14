---
name: linux-shell
description: Use the in-browser Linux (unkernel, BusyBox) to answer questions about this machine and run commands. Load for any request about the system, processes, kernel, memory or disk.
---
# Linux shell (unkernel)

The terminal is a real Linux kernel compiled to WebAssembly, running in this browser tab.
- You are `root` in `/root`. Shell is BusyBox `sh` (ash): ~300 commands, 1 CPU, ~2 GB RAM.
- There is NO internet. `wget`, `apk`, `node`, `npm` will fail. There is no python, perl, git or gcc.
- Writable: `/root`, `/tmp`. Everything is lost when the tab closes.

Recipes:
- kernel version: `uname -r` · full system: `uname -a`
- memory: `free -m` · disk: `df -h` · uptime: `uptime`
- processes: `ps` · CPU info: `cat /proc/cpuinfo | head`
- what commands exist: `ls /bin | wc -l` or `busybox --list`
- help for a command: `busybox CMD --help 2>&1 | head -20`

Rules: one command per turn; combine steps with `&&` or `;`. Quote the real output in your answer.
