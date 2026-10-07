# debug-skills

Generic Linux debugging skills for Ubuntu on Qualcomm arm64, built for low token use and right-sized models.

| Skill | Purpose | Model tier |
|---|---|---|
| `debug-triage` | Entry point: layer selection, token rules, model selection | balanced |
| `debug-log-collection` | Filtered evidence capture | fast |
| `debug-kernel-layer` | Kernel / driver / DT / firmware | balanced -> strongest |
| `debug-userspace-layer` | Daemons, D-Bus, strace, coredumps | balanced |
| `debug-bluetooth` | Example kernel-vs-BlueZ split | balanced |
| `debug-audio` | ALSA/ASoC, UCM, PipeWire, WirePlumber layer split | balanced |
| `debug-report` | Root-cause write-up | fast/balanced |

## Install
```
mkdir -p ~/.copilot/skills
for d in debug-*/; do ln -sfn "$PWD/$d" ~/.copilot/skills/"${d%/}"; done
```
(Or copy into `.github/skills/` of a repo.) Restart/reload the CLI, then ask e.g. "bluetooth won't connect, find out if it's kernel or bluez".

Add new domains (wifi, audio, suspend, usb) by copying `debug-bluetooth` as a template.
