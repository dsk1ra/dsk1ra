# lorg

A terminal system monitor for Linux that records 30 days of per-program history,
so a load spike can be traced to its cause after the fact.

Rust · ratatui · SQLite · procfs/sysfs · NVML\
[Source and screenshots](https://github.com/dsk1ra/lorg)

## Overview

lorg is a single binary with two modes. The terminal UI shows live CPU, GPU,
memory, disk and network usage, resource consumption per process, open sockets,
and the processes holding a given file. A background recorder runs as a systemd
service and persists samples to SQLite, which the UI queries to show past
activity.

The layout is responsive down to 30×10, so lorg fits in a corner of the screen or
one pane of a split terminal. btop's default layout requires 80×24.

## Architecture

![The terminal UI reads /proc, /sys and NVML live. A recorder service samples the same sources every 15 seconds into SQLite, which the UI opens read-only.](../assets/lorg.svg)

The UI and the recorder share the sampling code but run as separate processes.
The recorder runs as root. The UI runs as the current user, opens the database
read-only, and requests elevation through `pkexec` for individual actions that
need it.

Some sensors are slow to read. An NVMe temperature query blocks for 10 to 60 ms,
so sensors are polled on a dedicated thread and the UI renders the latest
snapshot.

## Design decisions

### Bounded history

Persisting every process at every interval would make the database grow with the
number of processes. The recorder stores system-wide metrics plus the top
consumers of CPU, memory, disk I/O and GPU, at most 30 processes per sample, and
expires rows after 30 days. This holds the database at about 150 MB and the
recorder under 1% of one core. With a full 30 days of data, the history view
opens in 27 ms.

The trade-off is completeness. A program that never ranks among the top consumers
does not appear in the history.

### Process identity

Linux recycles process IDs, so a PID alone does not identify a process. lorg
identifies each one by PID and start time, and compares both again immediately
before sending a signal. If the original process has exited, the action is
refused.

### File holder resolution

A file can be kept busy by an open descriptor, a memory mapping, a lock or a
working directory. lorg checks all four for each process and resolves paths
against the mount table, so a file reached through a bind mount or a second btrfs
subvolume mount is still matched. It also reports nested mounts, loop devices and
swap files, which block an unmount without any owning process.

## Testing

Development happened on one laptop, so other hardware is covered by simulation.
The release build was run against 34 simulated machines, made from synthetic
`/proc` and `/sys` trees, and in containers of five distributions. Two of the
defects this exposed:

- An Intel CPU at 82 °C was reported as 49 °C, because sensor files were sorted
  as text and `temp10` came before `temp1`.
- A clock running ahead at boot made all history look expired, and the retention
  job deleted it. The first clean-up now runs five minutes after start.

## Limitations

- When an action needs `pkexec`, the PID could still be reused while the password
  prompt is open. Closing that race needs a privileged helper that holds a pidfd.
- Without `sudo`, open files and sockets are visible only for the current user's
  processes.
- Sockets in containers with their own network namespace are not listed.
