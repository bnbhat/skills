---
name: debug-userspace-layer
description: Debug userspace daemons, services, D-Bus, configs, permissions, packaging and crashes on Ubuntu (systemd, snap, AppArmor) with strace, gdb/coredumps, busctl, journalctl. Use after triage points at userspace or when the kernel shows no error.
---

# Userspace-layer debugging

## 1. Service state & config
```
systemctl status <unit> --no-pager -l | head -n 30
systemctl show <unit> -p ExecStart,Restart,NRestarts,Result
journalctl -u <unit> -b -p warning --no-pager | tail -n 60
dpkg -S $(which <bin>); apt-cache policy <pkg> | head -n 6; dpkg -V <pkg>
```
Raise verbosity: `systemctl edit <unit>` override `ExecStart=` with `-d`/`--debug`, or env (e.g. `G_MESSAGES_DEBUG=all`), then restart.

## 2. Permissions / confinement
```
journalctl -k | grep 'apparmor="DENIED"' | tail -n 20
snap connections <snap>; snap logs <snap> -n 50
ls -l /dev/<node>; udevadm info -q all -n /dev/<node> | head -n 30
```

## 3. Trace behavior
```
strace -f -tt -s 128 -o /tmp/dbg/t.strace -p <PID>
grep -E '= -1 E' /tmp/dbg/t.strace | head -n 30        # failing syscalls only
busctl --system monitor <bus-name>
busctl --system introspect <name> <path>
```
- `EACCES/EPERM` -> permissions/AppArmor. `ENOENT` -> path/config/firmware.
- Failing `ioctl/read/write` on a `/dev` node or socket with a kernel errno -> also check `debug-kernel-layer`.

## 4. Crashes
```
coredumpctl list --no-pager | tail
coredumpctl gdb <exe>     # bt full ; thread apply all bt 5
export DEBUGINFOD_URLS=https://debuginfod.ubuntu.com
```
Return only the top ~10 frames and the faulting source line.

## 5. Compare versions
`apt list -a <pkg>`; install the previous version and retest; search Launchpad/upstream for the error string.

Conclude with `debug-report`. Escalate to a stronger model for threading races or memory corruption.
