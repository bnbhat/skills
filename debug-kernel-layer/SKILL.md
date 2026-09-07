---
name: debug-kernel-layer
description: Debug kernel, driver, device-tree and firmware problems on Ubuntu arm64 Qualcomm (Snapdragon X Elite/QCS/RB) - oops, probe failures, deferred probe, remoteproc/firmware load, clocks/regulators/pinctrl, dyndbg, ftrace. Use after triage points at the kernel layer.
---

# Kernel-layer debugging

## 1. Classify the evidence
| Log pattern | Meaning |
|---|---|
| `Oops`, `BUG:`, `Unable to handle kernel`, `WARNING:` | crash -> decode (section 4) |
| `probe of X failed with error -N` | -517 EPROBE_DEFER = missing dependency; -2 ENOENT = firmware/DT node missing; -110 timeout; -5 EIO |
| `Direct firmware load for ... failed` | check `/lib/firmware` path (`qcom/<soc>/<board>/`) and `linux-firmware` version |
| `remoteproc`, `adsp`, `cdsp`, `pdr`, `qmi` | DSP subsystem boot/crash; `/sys/class/remoteproc/*/state` |
| `arm-smmu`, `iommu fault` | DMA/IOMMU mapping |
| `qcom_geni`, i2c/spi/uart timeouts | GENI serial engine, clocks, pinmux |

## 2. Cheap checks first
```
sudo cat /sys/kernel/debug/devices_deferred
cat /sys/class/remoteproc/remoteproc*/{name,state}
sudo grep -i <name> /sys/kernel/debug/clk/clk_summary
sudo grep -i <name> /sys/kernel/debug/regulator/regulator_summary
sudo grep -i <name> /sys/kernel/debug/pinctrl/*/pinmux-pins
grep CONFIG_<X> /boot/config-$(uname -r)
modinfo <mod> | head; lsmod | grep <mod>
dtc -I fs /proc/device-tree 2>/dev/null | grep -n -B2 -A12 '<node>'    # check status = "okay"
```

## 3. More detail (targeted, not global)
```
echo 'module <mod> +p' | sudo tee /sys/kernel/debug/dynamic_debug/control     # dyndbg; undo with -p
echo 'file drivers/bluetooth/hci_qca.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# boot-time: dyndbg="module <mod> +p" ignore_loglevel on cmdline
sudo trace-cmd record -p function_graph -l '<func>*' -- sleep 5; trace-cmd report | head -n 100
echo 1 | sudo tee /sys/kernel/tracing/events/<subsys>/enable
```

## 4. Decode an oops / call trace
- Extract only: `pc`/`lr` lines and first call-trace frames.
- Symbolize: `scripts/decode_stacktrace.sh vmlinux < oops.txt` or `addr2line -e vmlinux -f -i <addr>`; needs `linux-image-$(uname -r)-dbgsym` (ddebs repo).
- Hangs: `echo t | sudo tee /proc/sysrq-trigger`, look for blocked tasks; use pstore (`ls /sys/fs/pstore`) or kdump for crashes.
- Escalate to strongest model for races, refcount/UAF, locking.

## 5. Decide
- Find the *first* error in time; is the code the origin or a propagated errno?
- Confirm regression by trying another kernel and `linux-firmware` version.
- Upstream candidates: `git log -S`/`git bisect` in the kernel tree.
- Finish with `debug-report`.
