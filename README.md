# AUDIO.SampleAndPlay

> 🔗 **Sample And Play** — a Launch Pad pointer. This folder holds a `display.json` and its wiki: no page and no code.
> Its tile opens **AUDIO.Sampler**, which is the sampler itself.

---

## 🧩 Architectural Role
* **Family**: AUDIO — `PODS/POD.THIN/Softapps/AUDIO/`
* **Launch Pad**: no group or stage: the walker files it with stage `null`, as before (`display.json`).
* **The tile**: `display.json` says `"app": "APK:Softapps/AUDIO/AUDIO.Sampler/index.html"`, a portal address. `place_app()` in
  `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py` carries a portal-path `app` onto the tile, and the Launch Pad frames it
  (`OS.projectAppUrl`, `OS/Apps/Project/mount-project-app/`). It is the same pointer form `AUDIO.reader` uses; a folder that
  points at an OS **window** says `"route"` instead (`HARDWARE.Bluetooth`), or has no manifest and is named by the OS
  display's `"launcher"` (`CAPTURE.Extractor`, `HARDWARE.BareMetal`). The Sampler has no OS window, so the page address is the stable
  name for it.

Until 2026-10-30 this folder carried an `index.html`: a zero-second meta-refresh to `../AUDIO.Sampler/index.html`.
The 2026-10-30 architecture audit replaced it with this pointer. The page is at commit `900af83` (`git show 900af83:index.html`);
restoring it, or building a real page here, is a matter of adding `index.html` and pointing `app` at it.

---

## Change it
* **The tile**: edit `display.json`. The walker reads `name`, `icon`, `description`, `group`, `subGroup`, `stage` and `app`;
  nothing else is written there. Then regenerate the Launch Pad snapshot
  (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`; `--check` reports drift without writing).
* **The sampler**: edit `AUDIO.Sampler` and run that repo's `./build.sh`.
* **Bus, ports, config**: none. Nothing here publishes, subscribes, listens or reads a config file.

---

## 🏛 Philosophy
* **One source, no copies.** The sampler is kept once, in AUDIO.Sampler. This folder carries no copy of code and no copy of
  the palette, so there is nothing here to drift.
* **A pointer, not a placeholder.** A tile that opens a notice is a dead end; this one opens the app that does the work.
* **Kept by design: two tiles, one app.** The Launch Pad shows this tile where people look for the name "Sample And Play" and
  the Sampler's own tile beside it. Both open the one Sampler page, so the duplicate is a name, not a copy.

Detail: [`Documentation/🏛Philosophy/PRINCIPLES.md`](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md).

**Remote repository**: https://github.com/LikeDotAudio/APK.softapp.AUDIO.SampleAndPlay.git — a submodule of the monorepo.

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

## Manual and references
* [User manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md)
* [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md)
* [Character of the code](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md)
* [Development ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-11-12 00:15 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
