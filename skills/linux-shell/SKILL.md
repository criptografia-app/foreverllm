---
name: linux-shell
description: Use the in-browser Linux (unkernel, BusyBox) to answer questions about this machine and run commands. Load for any request about the system, processes, kernel, memory or disk.
---
# Linux shell (unkernel)

The terminal is a real Linux kernel compiled to WebAssembly, running in this browser tab.
- It runs Alpine Linux 3.24 (aarch64). You are `root` in `/root`. Shell is BusyBox `sh` (ash), 1 CPU, ~2 GB RAM.
- No internet, except foreverLLM's package mirror: install tools with `apk add` (see the install-packages skill).
  Out of the box there is no python, node or git; install them first.
- Writable: everything (an overlay). Everything is lost when the tab closes.

Recipes:
- kernel version: `uname -r` · full system: `uname -a`
- memory: `free -m` · disk: `df -h` · uptime: `uptime`
- processes: `ps` · CPU info: `cat /proc/cpuinfo | head`
- what commands exist: `ls /bin | wc -l` or `busybox --list`
- help for a command: `busybox CMD --help 2>&1 | head -20`

Rules: one command per turn; combine steps with `&&` or `;`. Quote the real output in your answer.
