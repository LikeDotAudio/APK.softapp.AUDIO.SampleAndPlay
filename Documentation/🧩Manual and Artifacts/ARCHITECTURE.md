# AUDIO.SampleAndPlay architecture

## Using it

The OS launcher finds the folder through WEB.OsApi's `project_apps()`. The folder's `display.json`
gives the name, icon and description; the folder has no `entry` or `tech`, so the catalogue finds
`index.html` by its marker list (`PODS/POD.THIN/WEB.OsApi/SRC/server.py:3815`) and files it as a
`web` project app at `/repo/PODS/POD.THIN/Softapps/AUDIO/AUDIO.SampleAndPlay/index.html`. Opening
it mounts that URL in an iframe
(`PODS/POD.THIN/OS/Apps/Project/mount-project-app/mount-project-app.js:15`), and the page redirects
the iframe to the sampler.

On its own: browse to `/APK:Softapps/AUDIO/AUDIO.SampleAndPlay/index.html` on web-static or on the
Storage-Portal at :8080. The browser lands on `/APK:Softapps/AUDIO/AUDIO.Sampler/index.html`.

## Parts

| Part | File | What it holds |
| :-- | :-- | :-- |
| Manifest | `display.json` | Name "Sample And Play", a link icon, the description, and `app`, the portal path to its `index.html`. |
| Redirect | `index.html` | A `meta refresh` to `../AUDIO.Sampler/index.html` and a "Redirecting to application..." line. |

## Data flow

1. **Read.** The launcher reads `display.json` for name, icon and description.
2. **Open.** The iframe loads `index.html`.
3. **Redirect.** The `meta refresh` with a delay of 0 navigates the same frame to
   `../AUDIO.Sampler/index.html`.
4. **Everything else** — samples, pads, sequencer, bus traffic on `APK.audio/Gui/DrumKit/<pad>/sample`
   — belongs to AUDIO.Sampler. This folder reads, computes and publishes nothing.
