# Example apps

Copy these apps into `garrysmod/data/sf_filedata/mosapps`, then press R on Desktop. Copy package folders intact. The computer/phone must already have the current mosapps loader.

| Example | Files to install | What it tests |
| --- | --- | --- |
| Counter | `counter.txt` | Single-file app, input and saved data |
| Sprite Demo | Entire `sprite_demo/` folder | Relative `ui.txt` helper, automatically loaded `companion.txt`, world sprite and request replies |
| Spinning Boxes | Entire `spinning_boxes/` folder | Built-in animation beside geometry/color/speed loaded from `box_data.txt` |

`sprite_demo.txt` is an optional flat launcher for Sprite Demo. It uses the same app ID and yields to the folder package, so installing both gives one icon. It still needs `sprite_demo/companion.txt`.

The Sprite Demo folder also contains optional standalone-chip examples:

- `demo_chip.txt` with `runtime.txt` and `companion.txt`: upload a button-screen chip and link a screen.
- `companion_chip.txt`: older separately placed companion protocol example. It is not needed by the installable app.

Do not upload `app.txt` as a separate Starfall chip. MaxwellOS loads app entries from the local folder. R inside Sprite Demo or Spinning Boxes reloads their files. See [the app API](../MOSAPPS.md) for descriptor and dependency rules.


## Current experimental store apps

Use App Downloader for complete packages and dependencies. Paint, Calculator, Settings and Servers install automatically when the computer powers on; cached copies work offline. Servers provides shared Start/Stop controls for installed Chatrooms, Tic Tac Toe, Pong, Chess, Battleship and Oregon Trail. All six services host through the computer, without a separate server or hub chip. Keep package subfolders intact, including `system`, `chatrooms`, `tic_tac_toe` and `arcade`.


App icons live in a `MOS_ICON` long-comment block in the app source, using `--[=[MOS_ICON` and `]=]` delimiters. The JSON drawing contains `size: 32` and a `commands` array of bounded `rect`, `line` and `circle` commands with RGB colors. Icon data travels with the app, and does not need a separate image or catalog entry.


Chatrooms now supports saved channels and owner moderation through Manage server, including kicks, persistent bans/mutes and optional room passwords. Background channel messages feed the OS notification bell. `os_release.json` publishes only release-version metadata; the OS core is not distributed here.
