# Keyboards for QMK Keymap HUD

The keyboards that [QMK Keymap HUD](https://github.com/mroukema/qmk-keymap-hud) shows. The app starts with this repo, and can also use another one, a folder or a zip.

| Keyboard | Folder |
| --- | --- |
| Chrumm v2.1 | [`keyboards/chrumm-trackball/v2.1`](keyboards/chrumm-trackball/v2.1) |
| Chrumm v2.2 | [`keyboards/chrumm-trackball/v2.2`](keyboards/chrumm-trackball/v2.2) |
| Skyline | [`keyboards/skyline`](keyboards/skyline) |
| Explorer Pi, 48 keys | [`keyboards/explorer-pi/3x6_6`](keyboards/explorer-pi/3x6_6) |

The drawings show the keymap in [qmk_userspace](https://github.com/mroukema/qmk_userspace). For another keymap on the same board, copy its folder and change the drawings.

## Make your own

1. Make a folder with a `keyboard.json` and one SVG per layer. The [guide](guide.md) has all the details.
2. In the app's menu, choose that folder under **Keyboards**. It shows your changes as you save them.
3. To share it, put it in a public GitHub repo. Others then type `owner/name` under **Keyboards**.

A repo can have keyboards in any folders. A folder that groups related ones, such as `chrumm-trackball`, is only for tidiness.

## Check

GitHub runs the app's own reader on every push. To run it here:

```sh
node tools/check-keyboards.mjs
```

It needs Node.js 22, and names the file and the key of every mistake. `tools/check-keyboards.mjs` is made by `npm run check-script` in the app's repo, so don't edit it here.

The drawings must also match the keymap. [The check in qmk_userspace](https://github.com/mroukema/qmk_userspace/blob/mroukema-dev-hud/tools/drawings/readme.md) does that. To run both before each push, run `git config core.hooksPath .githooks` once in your clone.

## License

Copyright 2026-2027 Mark Roukema. The drawings and the rest of this repo are under the GNU General Public License, [version 2](LICENSE) or, at your option, any later version. It comes without any warranty.

[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) has the license of the one part by others, the XML reader inside `tools/check-keyboards.mjs`.
