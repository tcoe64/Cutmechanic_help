# CutMechanic — Known Issues

> **Live page — check back before reporting.** Updated from the road when
> needed. If your problem isn’t here, use Send-feedback or email from the
> install guide with doctor output and the newest log in
> `~/.cutmechanic/logs/`.

Last updated: 2026-07-16

## Current issues

| # | Symptom | Status | Workaround |
|---|---|---|---|
| 1 | *(none yet — you might be the first)* | — | — |

## Things that look like bugs but aren’t

- **First run on a project takes a couple of minutes** — it’s analyzing every
  clip’s audio once. A progress page may open in your browser. Later runs on
  that project are near-instant.
- **A talking clip was cut on the beat** — the speech detector missed it (it
  errs cautious on noisy audio). Rename the clip to start with `A_` and
  re-run; the prefix always wins. Please report which clip — that’s useful
  tuning data.
- **“Ambiguous” clips in the Console summary** — some speech but not clearly
  interview (background chatter, distant voices). Treated as B-roll on
  purpose. `A_` prefix overrides.
- **Scripts menu does nothing** — Preferences → System → General → *External
  scripting using* must be **Local**, then restart Resolve.
- **No settings window in Resolve** — the in-Resolve panel needs Resolve
  Studio; on free Resolve the browser UI / `project.json` covers the same
  controls.

## Fixed

| Version | Was |
|---|---|
| — | — |

## Coming in a later build

- A-roll/B-roll from timeline markers (no renaming).
- Settings / knobs page improvements if trimmed from this tester build.
- Better speech detection with loud background music.
