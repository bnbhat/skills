---
name: debug-log-collection
description: Cheap, filtered evidence collection on Ubuntu arm64 (Qualcomm) - dmesg, journalctl, coredumps, device tree, modules, firmware, package versions. Use when you need a baseline or logs around a reproduction without flooding context. Suitable for a fast model or explore subagent.
---

# Log collection (low-token)

`mkdir -p /tmp/dbg/$TOPIC`. Write full output to files; read only filtered slices.

## Baseline
```
uname -a; cat /proc/device-tree/model; echo; head -3 /etc/os-release
cat /proc/cmdline
systemctl --failed --no-pager --plain
```

## Kernel side
```
dmesg -T -l err,warn,crit,alert,emerg | tail -n 60
dmesg -T | grep -iE '<keyword>' | tail -n 40
journalctl -k -b -1 -p err --no-pager | tail -n 40     # previous boot (crash/hang)
dmesg -w > /tmp/dbg/$TOPIC/dmesg.live &                # live during repro; kill by PID
```
May need sudo if `kernel.dmesg_restrict=1`.

## Userspace side
```
journalctl -u <unit> -b --no-pager -p warning | tail -n 60
journalctl -u <unit> --since '10 min ago' --no-pager > /tmp/dbg/$TOPIC/unit.log
coredumpctl list --no-pager | tail -n 5
coredumpctl info <PID|exe> | head -n 40
systemctl status <unit> --no-pager -l | head -n 25
```

## Hardware / firmware / versions
```
ls /sys/class/<subsystem>/; lspci -nnk | grep -A3 -i <vendor>; lsusb
ls /lib/firmware/qcom/ | head
dpkg -l | grep -E '<pkg>'; apt-cache policy <pkg> | head -n 6
sudo cat /sys/kernel/debug/devices_deferred
```

## Reproduction window
1. Mark time: `date +%T` (or `logger REPRO-START`).
2. Reproduce once.
3. `journalctl --since <time> --no-pager > file`; `dmesg -T | tail -n 200 > file`.
4. Summarise: first error line, timestamp, component, repeat count.

## Output contract (return to caller)
<=20 lines: platform, first error (with timestamp), emitting layer, paths to full captures.
