---
name: debug-audio
description: Debug audio on Ubuntu arm64 Qualcomm (Snapdragon) - no sound, missing devices, crackling, wrong routing, Bluetooth audio, across ALSA/ASoC kernel drivers, UCM/topology, PipeWire and WirePlumber. Decides which layer fails.
---

# Audio: kernel/ASoC vs ALSA userspace vs PipeWire/WirePlumber

Stack (top-down): app -> PipeWire (+pipewire-pulse) -> WirePlumber (policy/routing) -> ALSA lib + UCM (`alsa-ucm-conf`) -> kernel ALSA/ASoC (machine driver `sc8280xp`/`x1e80100`, q6apm/q6asm DSP, codecs WSA/WCD/DMIC, topology `.bin`) -> ADSP firmware.

## Step 1 - Find the lowest layer that is broken (bottom-up, fast model OK)
```
cat /proc/asound/cards; aplay -l; arecord -l
dmesg -T | grep -iE 'snd|asoc|q6|apm|adsp|wcd|wsa|topology|lpass|soundwire|audioreach' | tail -n 40
cat /sys/class/remoteproc/remoteproc*/{name,state}
ls /usr/share/alsa/ucm2/Qualcomm/ 2>/dev/null; ls /lib/firmware/qcom/*/ 2>/dev/null | grep -iE 'tplg|adsp' | head
```
| Result | Layer |
|---|---|
| No card in `/proc/asound/cards`, dmesg ASoC/topology/probe error, adsp not `running` | kernel/firmware/DT -> `debug-kernel-layer` |
| Card exists, `speaker-test` silent but mixer muted | ALSA mixer/UCM (Step 2) |
| ALSA works (Step 2), apps silent or wrong device | PipeWire/WirePlumber (Step 3) |
| Only Bluetooth audio fails | `debug-bluetooth` then Step 3 |

## Step 2 - ALSA direct (bypasses the sound server)
```
systemctl --user stop pipewire pipewire-pulse wireplumber pipewire.socket pipewire-pulse.socket   # frees the device; restart after
speaker-test -D hw:0,0 -c 2 -t sine -l 1      # or plughw / the UCM-named device
amixer -c 0 scontents | head -n 60; alsamixer -c 0   # unmute, check "Speaker"/"Headphone"/"Master" and DAC/Switch controls
alsaucm -c <card> listdevices; alsaucm -c <card> set _verb HiFi set _enadev Speaker
cat /proc/asound/card0/pcm0p/sub0/{hw_params,status}   # while playing
```
- Fails here -> kernel/UCM/mixer. `Device or resource busy` -> something else holds it (`fuser -v /dev/snd/*`).
- UCM issues: check `alsa-ucm-conf` version and Qualcomm board file (`ucm2/Qualcomm/<soc>/<board>`); a too-old package is a common root cause on new SoCs.
- Kernel verbose: `echo 'module snd_soc_core +p' | sudo tee /sys/kernel/debug/dynamic_debug/control`; DAPM paths: `sudo cat /sys/kernel/debug/asoc/*/dapm/*` (and `/sys/kernel/debug/asoc/` component list).
- Xruns / crackle: `cat /proc/asound/card0/pcm0p/sub0/status`, dmesg underrun, increase period/buffer, check CPU governor.

## Step 3 - PipeWire / WirePlumber
```
systemctl --user status pipewire wireplumber pipewire-pulse --no-pager | head -n 30
wpctl status                      # sinks/sources, default (*), volume/mute
pactl info | head -n 12; pactl list short cards sinks sources
pw-cli ls Device | head; pw-dump | jq '.[]|select(.type=="PipeWire:Interface:Device")|.info.props["device.name"]'
pw-top                            # xruns (ERR), quantum, rate
pw-cat -p --target <id> /usr/share/sounds/alsa/Front_Center.wav
journalctl --user -u wireplumber -u pipewire -b -p warning --no-pager | tail -n 40
```
Debug levels (temporary): `PIPEWIRE_DEBUG=3 pipewire` / `WIREPLUMBER_DEBUG=3 wireplumber` in a terminal after stopping the units; `wpctl set-default <id>`, `wpctl set-volume <id> 1.0`, `wpctl set-mute <id> 0`.
- Device missing in PipeWire but present in `aplay -l` -> ACP/UCM probe fail: look for `ucm`/`acp` errors in the wireplumber journal; try `pactl set-card-profile <card> HiFi` or `wpctl set-profile`.
- Wrong routing / auto-switching -> WirePlumber rules in `/usr/share/wireplumber/` and overrides in `~/.config/wireplumber/` (`wireplumber.conf.d/*.conf`); remove overrides to test.
- Snap/Flatpak app silent -> `snap connections <snap> | grep audio`, portal/permissions.
- Sample rate / quantum issues: `pw-metadata -n settings`, `pw-top`.
- Reset user state: `rm -r ~/.local/state/wireplumber` then restart `wireplumber`.

## Step 4 - Confirm
Same symptom with ALSA direct = kernel/UCM/firmware. Fine with ALSA direct but bad via PipeWire = PipeWire/WirePlumber config. Compare package versions (`pipewire`, `wireplumber`, `alsa-ucm-conf`, `linux-firmware`) and another kernel.

Remember to restart the user services after Step 2: `systemctl --user start pipewire wireplumber pipewire-pulse`. Report with `debug-report`.
