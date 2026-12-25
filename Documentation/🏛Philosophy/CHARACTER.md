# Character — AUDIO.SampleAndPlay

This repository is a signpost. Its personality is in one manifest, one README and its history.

## What it cares about
* It opens the real app. It does not show a promise.
* It keeps one copy of the code. The copy is in `AUDIO.Sampler`.

## Its voice
The manifest description says what it is: `ALIAS — a second Launch Pad name for AUDIO.Sampler.` (`display.json:4`).

## Odd choices, and their scars
The first version of this tile was a page that redirected after zero seconds. It is at commit `900af83`. The 2026-10-30 audit replaced it with a manifest pointer.

The tile has no `group` or `stage`, so the walker files it without a stage.
