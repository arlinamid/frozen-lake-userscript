# Frozen Lake userscript

**English** | [Magyar](README.hu.md)

A Tampermonkey script that freezes over the message box on ChatGPT, Claude, Gemini and Muse when you leave it idle. Small winter scenes play on the ice: ice fishing, a snowball fight, ice hockey and skating.

![The message box on Claude frozen over, with hockey, skating, ice fishing and a snowball fight, then thawing](docs/demo.gif)

[Watch the full video (2:37, no sound)](docs/demo.mp4)

Recorded on claude.ai. The snow and snowmen on top of the box, the greeting and the falling snow are not part of this script.

## Install

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension.
2. Open [`frozen-lake.user.js`](frozen-lake.user.js), copy the code and save it as a new Tampermonkey script.
3. Reload the site, move the pointer out of the message box and wait a few seconds.

## How it works

- **Freezes** after 3.5 seconds of inactivity, if the box is empty.
- **Pauses** and thaws while the pointer is over the box, then carries on with the same scene.
- **Thaws completely** when you start typing.
- Stays off if your system is set to reduce motion.

## Settings

Open the Tampermonkey menu on any of the four sites. The settings are shared between them.

| Menu item (in Hungarian) | What it does |
| --- | --- |
| Bekapcsolva / Kikapcsolva | On / off |
| Jelenet | Scene: all in turn, or just one |
| Befagyás ennyi tétlenség után | Idle time before freezing: 2 to 20 seconds |
| Jég erőssége | Ice strength: 40 to 100% |

## Credits and licence

Modified version of [chupeng-aw/dsh-frozen-lake](https://github.com/chupeng-aw/dsh-frozen-lake), a plugin inspired by the winter message box in Google AI Studio. The ice, figures and scenes are the original author's code, unchanged. Page detection, minimum box height, settings storage and the menu were changed.

Personal, non-commercial use only: see [LICENSE](LICENSE). Not affiliated with Google, OpenAI, Anthropic or Meta.
