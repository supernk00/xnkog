# XNK BG — Ultra Edition

## Upload to GitHub
1. Open your repository on github.com and DELETE the old files.
2. Add file > Upload files: drag in EVERYTHING from this folder (index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png, .nojekyll). Commit.
3. Settings > Pages > Deploy from a branch > main > / (root). Save.
4. Open https://YOUR-NAME.github.io/YOUR-REPO/ (after updating, close the tab and open it again so the new version loads).

## Play with friends
One player taps CREATE ROOM, then "Copy invite link" (or Share) and sends it. Friends open the link, type their name, tap JOIN.
Multiplayer uses free public relay servers (HiveMQ, EMQX, Mosquitto) with automatic fallback, so you do not need your own server.

## If it says it cannot reach the servers
Try Wi-Fi or mobile data (some networks block the relays). The room code's first letter after "xnk-" tells which relay server is used.


## Immersive play
XNK BG includes a fullscreen control in the lobby and game HUD. On supported browsers, starting a match also requests fullscreen. Install the site to your home screen for an app-like launch experience.


## Cinematic graphics upgrade
This edition adds physically based material response, improved lighting and shadow quality, richer procedural terrain texture, animated cloud banks, a sun halo, drifting atmospheric particles, and refreshed app icons. Visual quality remains adaptive on lower-powered/mobile devices.
