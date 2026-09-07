# Model & token selection for debugging

Pick the cheapest tier that can do the *current step*; escalate only on failure or ambiguity. Names are examples: use whatever fast / balanced / strongest models are available.

| Tier | Use for | Delegation |
|---|---|---|
| Fast (e.g. haiku-class) | Running collection commands, grepping/filtering logs, summarising a log slice, listing configs, package versions | `explore` subagent or direct tools |
| Balanced (e.g. sonnet-class) | Layer diagnosis, reading driver/daemon source, writing patches/configs, interpreting btmon/strace traces | main agent |
| Strongest + high reasoning (e.g. opus-class) | Oops/stack decoding, races/locking, lifetime bugs, multi-subsystem causality, contradictory evidence, final sign-off | `general-purpose` with explicit model, or switch main model |
| Reviewer | Challenge a root cause or patch before reporting | `rubber-duck` / `code-review` |

## Escalation triggers
- Two hypotheses disproved with no new lead -> escalate one tier.
- Need to correlate >3 timelines (dmesg + btmon + journal + firmware log) -> strongest.
- Output >500 lines that only needs filtering -> de-escalate to fast, return <=20 lines.

## Saving tokens
- Delegate bulk reading to a subagent with a bounded question ("return only lines mentioning X and a count"); don't re-read it yourself.
- Give subagents full context (platform, kernel, symptom, file paths) so they don't re-discover it.
- Reuse captures in `/tmp/dbg/` instead of re-running long commands.
- Cut before reading: `-p err`, `--since '10 min ago'`, `-u <unit>`, `grep -m`, `tail -n`, `awk`.
- Keep notes as hypothesis / evidence / next, not re-quoted logs.
