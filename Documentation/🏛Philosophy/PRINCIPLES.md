# AUDIO.SampleAndPlay principles

AUDIO.SampleAndPlay is not an application. It is a second launcher entry, "Sample And Play", for
the sampler that lives next to it at `PODS/POD.THIN/Softapps/AUDIO/AUDIO.Sampler` (its own
repository, https://github.com/LikeDotAudio/APK.softapp.AUDIO.Sampler). Its page does one thing:
it sends the browser to `../AUDIO.Sampler/index.html`. It exists so that the name people look for
in the launcher still opens the sampler.

## The rules it keeps

1. **An alias holds no copy of what it points at.** The folder carries a nine-line redirect
   (`index.html:4`, a zero-second `meta refresh`) and nothing of the sampler itself, so the alias
   cannot drift from the target.
2. **The target is a sibling path, not an address.** `../AUDIO.Sampler/index.html` resolves the
   same way under `/APK:Softapps/AUDIO/`, under the launcher's `/repo/PODS/POD.THIN/Softapps/AUDIO/`
   and from a checkout. The target exists today
   (`PODS/POD.THIN/Softapps/AUDIO/AUDIO.Sampler/index.html`).
3. **It says what it is.** The manifest description is "Alias launching AUDIO.Sampler"
   (`display.json:4`).

## Where it breaks them

- **It does not use the OS's own pointer convention.** A softapp that only points somewhere is
  meant to say so with a `"route"` in `display.json`, which the Launch Pad follows without loading a
  page (`PODS/POD.THIN/WEB.OsApi/SRC/server.py:3804`,
  `PODS/POD.THIN/OS/Window Manager/launch-app/launch-app.js:16`); HARDWARE.Bluetooth does this.
  This folder instead opens an iframe on a page that immediately navigates away.
- **Its manifest is thin.** `display.json` has no `id`, `group`, `subGroup` or `stage`, so the
  catalogue files it with stage `null`. The `app` key (`display.json:5`) is the portal path
  `APK:Softapps/AUDIO/AUDIO.SampleAndPlay/index.html`, which `place_app` carries a portal-path `app` (`APK:...`) onto the node and the Launch Pad frames it (`OS.projectAppUrl`); it is the
  same page the catalogue finds through its `index.html` marker.
- **It does not work from its own repository.** Cloned on its own, the redirect target
  `../AUDIO.Sampler/index.html` is absent; the alias only resolves inside the APK.audio tree.
- **The sampler is listed twice.** AUDIO.Sampler has its own launcher entry ("Sampler"), so the
  launcher shows two tiles that open the same page under different names. The redirect's title
  (`index.html:5`) says "SAMPLE and PLAY", a third spelling.
