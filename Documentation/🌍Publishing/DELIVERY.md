# Delivery — AUDIO.SampleAndPlay

How it is built, tested and shipped, and where it lands.

| Step | What happens | Automated? |
|---|---|---|
| Build | Nothing to build: `display.json` is read as it is. | n/a |
| Test | Nothing executable. The tile is checked by running the walker (ARCHITECTURE.md, "Check it"); the Sampler's own tests are in `AUDIO.Sampler/test/` (`npm test` there). | by hand |
| Commit / push | Its own git repo (`origin` `https://github.com/LikeDotAudio/APK.softapp.AUDIO.SampleAndPlay.git`), a submodule of APK.audio at `PODS/POD.THIN/Softapps/AUDIO/AUDIO.SampleAndPlay`. `.apk.scripts/deploy_all.py` at the monorepo root pushes every submodule and bumps the pointers. | by hand (operator runs the script) |
| Site | The monorepo's deploy (`.apk.scripts/deploy.py (root)`) uploads the whole `PODS/POD.THIN/Softapps` tree to `APK:Softapps/`. | on push |
| Bench image | `PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile` copies `PODS/POD.THIN/Softapps` into `/srv/www/Softapps`; Storage-Portal (:8080) proxies `/APK:Softapps/` to it (PLAN-3421.01). Rebuild with `up-stack.sh WEB.Frontend-Assets`. | no |
| Menu | `WEB.OsApi` walks the checkout into `OS/system/project-apps.json` (`build_os_manifests.py` writes the static snapshot). | when the OsApi rewalks |

**Part of**: the APK:OS Launch Pad — this tile opens AUDIO.Sampler (`APK:Softapps/AUDIO/AUDIO.Sampler/index.html`).

## Delivered from the 2026-10-30 audit
- **The tile is a pointer into AUDIO.Sampler** — `index.html` removed (it was a meta-refresh to `../AUDIO.Sampler/index.html`; recoverable at `900af83`); `display.json` now says `"app": "APK:Softapps/AUDIO/AUDIO.Sampler/index.html"`, which `place_app()` carries and the Launch Pad frames (`OS.projectAppUrl`) — the AUDIO.reader pointer form; the walker convention for OS windows (`launcher` / `route`) does not apply because the Sampler has no OS window. Part of the APK:OS Launch Pad. Verified by running WEB.OsApi's `project_apps()`: the tile is a `folder` node with that `app`, and `AUDIO.Sampler/index.html` exists.
- **Kept by design: two tiles, one app** — this tile keeps the name "Sample And Play" on the Launch Pad and opens the one Sampler page; nothing is copied (PRINCIPLES).
- **Smoke checks the wrong end — superseded** — there is no redirect page left to check; the tile frames `AUDIO.Sampler/index.html` directly, which the Sampler's own smoke checks for HTTP 200, and the walker check (ARCHITECTURE "Check it") requires the target to exist.

**Outside this repo (handed off to the root repo):** the legacy `PODS/POD.THIN/Softapps/SOFTAPPS.Launcher/index.html` card still links `../AUDIO/AUDIO.SampleAndPlay/index.html`, which no longer exists; it should link `../AUDIO/AUDIO.Sampler/index.html`.

## Delivered 2026-11-12

From this repository's own commits (the commit message is the record):

- wiki: lanes, README and smoke result refreshed (wiki.py + smoke.py) (`eca1e23`)

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.
