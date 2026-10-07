---
name: debug-triage
description: Entry point for any Linux debugging task on Ubuntu/arm64 (Qualcomm). Use first when a user reports an error, crash, hang, or misbehaving device/service and the faulty layer (kernel, firmware, driver, userspace daemon, config) is not yet known. Decides the layer, the cheapest next step, and which model/subagent to use.
---

# Debug triage

Goal: find the faulty **layer** with the fewest tokens, then hand off to a layer skill.

## Rules (token discipline)
1. Never paste raw logs into context. Filter at the source (`grep`, `--since`, `-p err`, `tail -n 200`, `| head`), and save big captures to `/tmp/dbg/<topic>/` then read only slices.
2. State a hypothesis before each command; run the command that best splits the hypothesis space.
3. Prefer one-line summaries of output over quoting it. Quote only the 3-10 decisive lines.
4. Stop when root cause is proven by evidence, not when a plausible story exists.

## Step 1 - Baseline (one command block, ~1 screen)
Follow `debug-log-collection`. Minimum:
`uname -r; cat /proc/device-tree/model 2>/dev/null; systemctl --failed --no-pager; journalctl -p err -b --no-pager | tail -n 40; dmesg -l err,warn | tail -n 40`

## Step 2 - Pick the layer
| Symptom evidence | Likely layer | Next skill |
|---|---|---|
| `dmesg` oops/BUG/WARN, driver probe fail, `-EIO/-ETIMEDOUT/-ENODEV` | kernel / driver / DT | `debug-kernel-layer` |
| firmware load failure, `qcom`, `remoteproc`, `hci_qca`, `ath1xk`, `adsp` | firmware / board support | `debug-kernel-layer` |
| daemon crash, coredump, D-Bus error, bad config, AppArmor/snap denial | userspace | `debug-userspace-layer` |
| Bluetooth | split kernel vs bluez | `debug-bluetooth` |
| No sound, missing audio device, ALSA/PipeWire/WirePlumber | split kernel/ALSA/PipeWire | `debug-audio` |
| Works on one kernel/package version, not another | regression | bisect versions (`apt list -a`, prior kernel in GRUB) |
| Unknown | capture both sides at once | `debug-log-collection`, then re-triage |

Quick discriminator: reproduce while capturing kernel side AND userspace side. Kernel logs the error first -> kernel/driver/firmware. Kernel silent but a syscall/ioctl fails in userspace -> userspace or config.

## Step 3 - Model / effort selection
See [model-selection.md](model-selection.md). Short version:
- Log filtering, running commands, summarising -> fast model or `explore` subagent.
- Normal diagnosis across 1-3 components -> balanced default model.
- Oops decoding, races, multi-component causality, contradictory evidence -> strongest model, high reasoning effort.
- Review of a root cause/fix -> `rubber-duck` / `code-review` agent.

## Step 4 - Finish
Use `debug-report` for a short, reproducible conclusion.
