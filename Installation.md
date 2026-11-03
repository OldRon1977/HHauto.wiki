# Installation

## Prerequisites

A browser with a userscript manager:

| Browser | Manager |
| --- | --- |
| Chrome, Chromium, Edge | [Tampermonkey](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) |
| Firefox | [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/) |

## Install the script

**[Install HHAuto.user.js](https://github.com/OldRon1977/HHauto/raw/main/HHAuto.user.js)**

Tampermonkey opens its install page, you confirm, then you reload the game. The
script adds its menu to the top right of the game window.

## Updates

The script carries an update URL, so Tampermonkey offers new versions on its own.
If you ever installed a development build by hand, its version number can be
higher than the released one — Tampermonkey then sees no update, and the release
has to be installed manually once.

## Supported games

haremheroes.com, hentaiheroes.com, gayharem.com, comixharem.com, hornyheroes.com,
pornstarharem.com, transpornstarharem.com, gaypornstarharem.com, mangarpg.com,
amouragent.com

## Optional: automatic login

A companion userscript, `HHAuto-Login.user.js`, fills in the ChibiPass login
form and clicks through to the game. HHAuto works without it.

**Read this before you install it.** You write your e-mail and password into two
constants at the top of its source. That is plain-text storage of your password
inside your userscript manager, and it is the whole security consideration
around this script.

It sends nothing anywhere: the credentials go into the input fields of the
official ChibiPass login page, where you would type them yourself. The script
has no `fetch`, no `XMLHttpRequest`, no `sendBeacon`, no WebSocket, declares
`@grant none` and never touches cookies or storage. It is about 100 lines.

The risk is the file itself. Anything that can read your userscript storage can
read the password: another person on the same machine, Tampermonkey or browser
sync, a cloud backup, or a copy of the file you sent somewhere.

1. Install it:
   <https://github.com/OldRon1977/HHauto/raw/main/bonus-scripts/HHAuto-Login.user.js>
2. Open it in the Tampermonkey editor and replace `YOUR_EMAIL` and
   `YOUR_PASSWORD` with your ChibiPass credentials.
3. Delete the `@match` lines for the games you do not play.
4. Turn **off** userscript and browser sync for this script, so the filled-in
   copy stays on this machine.
5. Use a password unique to the game.

Before you hand the file to anyone — a bug report included — reset the two
constants to `YOUR_EMAIL` and `YOUR_PASSWORD`.

