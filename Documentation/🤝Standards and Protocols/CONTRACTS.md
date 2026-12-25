# Contracts — AUDIO.SampleAndPlay

This repository keeps one file contract and one address contract. It has no bus topic, port, route handler, environment variable or command.

## Manifest: `display.json`
The Launch Pad walker reads this file. It is the only registration of the tile.

| Key | Value here | Kept by |
|---|---|---|
| `name` | `Sample And Play` | `display.json:2` |
| `icon` | `🔗` | `display.json:3` |
| `description` | text of the tile | `display.json:4` |
| `app` | the Sampler page | `display.json:5` |

The walker is `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`. The manifest name is fixed at `WEB.OsApi/SRC/osapi/apps.py:80`.
The function that accepts a portal `app` address is `WEB.OsApi/SRC/osapi/apps.py:113`.
The function that builds the tile is `WEB.OsApi/SRC/osapi/apps.py:118`; it copies `app` at `:156`.

## Address
* Address: `APK:Softapps/AUDIO/AUDIO.Sampler/index.html`. It has no deep link.
* The Sampler opens on its default view, the pads.
* The manifest has no `group`, `subGroup` or `stage`.

## What the panel stores
The Sampler owns the panel contracts. Read them in [the Sampler contracts](https://github.com/LikeDotAudio/APK.softapp.AUDIO.Sampler/tree/main/Documentation).

## Audit coverage
Read: `README.md`, `display.json`. This repository holds no other first-party file outside `Documentation/`.
