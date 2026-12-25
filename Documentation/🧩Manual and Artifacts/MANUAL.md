# Manual — Sample And Play

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
You sample sounds and play them. This is a second name for the Sampler. The tile `Sample And Play` opens the Sampler on this view. The code is in `AUDIO.Sampler`.

![Sixteen velocity pads](../%F0%9F%93%B8Shots/pads.png)

*The tile opens the Sampler. It shows the pads view first.*

## Before you start
* Use a current Chrome or Edge browser. 
* Open the portal that serves `APK:Softapps`. A plain `file://` page does not work.

## Start
1. Open the Launch Pad.
2. Select the tile `Sample And Play`.
3. Wait for the Sampler to show the view.

You can also open this address directly: `APK:Softapps/AUDIO/AUDIO.Sampler/index.html`.

## Screen
The Sampler opens with the pad grid and the tab bar: PADS, SEQ, SONG, EDITOR, MIXER, LENSES. The bottom bar has REC, PLAY, TAP, Save Pattern and Config.

## Operation

1. Open the tile.
2. Select the EDITOR tab.
3. Select **Choose folder…** and pick a sound folder.
4. Select a sound, then select **Load to pad**.
5. Open the PADS tab.
6. Select the pad to play the sound.
7. Select **REC**, then hit pads while the sequence plays.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| The browser blocks the folder picker | The browser has no File System Access API | Use Chrome or Edge. |
| No sound | Audio starts only after a click | Select any pad one time. |
| The tile is not on the Launch Pad | The portal serves an old image copy | Rebuild `WEB.OsApi` and `WEB.Frontend-Assets` with `up-stack.sh`, then reload. |
| The tile opens a folder, not the panel | `display.json` has no `app` value | Restore the `app` line and run `build_os_manifests.py`. |

## Limits
* This tile has no page of its own.
* This repository holds no code. Changes to the panel go into `AUDIO.Sampler`.
* The view opens in your browser only. Your settings stay in that browser.
