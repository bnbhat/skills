---
name: debug-report
description: Write a concise, reproducible root-cause report or bug handoff (Launchpad/upstream/colleague) at the end of a debugging session, and keep running notes compact. Use when a cause is found or when pausing/handing off an investigation.
---

# Debug report

Keep under ~40 lines. Link capture files instead of pasting logs.

```
## Summary
<one sentence: what fails, on what, root layer>

## Environment
Platform/SoC, kernel (uname -r), Ubuntu release, relevant pkg versions (bluez, linux-firmware, ...)

## Repro
1. ...  (expected vs actual; frequency)

## Evidence (decisive lines only, with timestamps)
- dmesg: ...
- userspace: ...
- trace: file path + offsets

## Root cause / confidence
<layer, component, mechanism>. Confidence: high/med/low. What would disprove it.

## Ruled out
- <hypothesis> - because <evidence>

## Fix / workaround / next step
```

## Before sending
- Verify with one more discriminating test (other version / other userspace / revert).
- For kernel root causes or non-trivial fixes, get a `rubber-duck` review: give it summary + evidence, not raw logs.
- Ubuntu bugs: `ubuntu-bug <pkg>` / `apport-collect <LP#>`; attach filtered logs only.

## Mid-session notes (when context grows)
`Hypothesis: ... | Evidence for/against: ... | Next command: ...`
