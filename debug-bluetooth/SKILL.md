---
name: debug-bluetooth
description: Decide whether a Bluetooth failure (adapter missing, pairing/connect fail, audio drop, HCI timeouts) is in kernel/firmware/controller or userspace BlueZ/PipeWire on Ubuntu arm64 Qualcomm (e.g. WCN6855/WCN7850 via hci_qca). Also a template for layer-split debugging of any subsystem.
---

# Bluetooth: kernel vs BlueZ

Stack: app -> PipeWire/WirePlumber -> `bluetoothd` (BlueZ, D-Bus) -> mgmt socket -> kernel `bluetooth` + `btusb`/`hci_uart`/`hci_qca` -> controller firmware (`/lib/firmware/qca/`).

## Step 1 - Does the controller exist and is it up? (fast model OK)
```
rfkill list bluetooth
bluetoothctl list; sudo btmgmt info | head -n 20
systemctl status bluetooth --no-pager | head -n 15
dmesg -T | grep -iE 'bluetooth|hci[0-9]|qca|btusb|firmware' | tail -n 40
ls /lib/firmware/qca/ | head
```
| Result | Layer |
|---|---|
| No hci0; dmesg firmware load fail / `hci_qca` timeout / UART errors | kernel/firmware/DT -> `debug-kernel-layer` |
| hci0 present, `bluetoothd` not running/crashing | userspace -> `debug-userspace-layer` |
| hci0 UP, operations fail | Step 2 |

## Step 2 - Capture both sides in one repro
```
mkdir -p /tmp/dbg/bt
sudo btmon -w /tmp/dbg/bt/hci.btsnoop &
sudo journalctl -u bluetooth -f > /tmp/dbg/bt/bluez.log &
dmesg -w > /tmp/dbg/bt/dmesg.log &
# reproduce once; kill the three by PID
btmon -r /tmp/dbg/bt/hci.btsnoop | grep -iE 'status|error|timeout|disconnect|reason' | head -n 40
```
BlueZ debug: `sudo systemctl edit bluetooth` -> `ExecStart=` then `ExecStart=/usr/libexec/bluetooth/bluetoothd -d`; restart.

## Step 3 - Read the verdict
- HCI command **Status** non-zero (0x0c disallowed, 0x12 invalid params, 0x08 timeout) -> controller/firmware/kernel; match timestamp in dmesg.
- HCI commands never sent / mgmt error -> BlueZ policy/config (`/etc/bluetooth/main.conf`).
- ACL connected, profile fails -> BlueZ profile or PipeWire (`wpctl status`, `journalctl --user -u wireplumber`).
- Disconnect reason 0x08 / 0x3e -> RF/controller/Wi-Fi coexistence; check firmware version.
- `Opcode 0x.... failed: -110` -> kernel/firmware; try reloading `btusb`/`hci_uart`, compare `linux-firmware` versions.

## Step 4 - Confirm
Reproduce with another userspace client and, if possible, another kernel/firmware. Same HCI failure regardless of userspace = kernel/firmware. Works on other kernel = kernel regression.

Report with `debug-report`.
