# Knit Pop

A cozy merge game with balls of yarn and sleepy cats, built as a playable ad prototype.

**Play:** open the GitHub Pages link of this repository on your phone or desktop.

## How to play

- Drag left and right to aim the ball of yarn, then let go to drop it.
- Two balls of the same colour merge into a bigger one. Chain merges for a combo.
- Dark balls rise from below. A merge next to a dark ball of the same colour wakes it up.
- A sleeping cat in the pile pounces when a merge goes off near it and clears the yarn around it.
- Survive three rounds, each one faster. Don't let the yarn spill over the rim.

## Tech

- One self-contained `index.html`: Phaser 3 (Matter physics), the art, the fonts and the music are all inlined. It needs no server and no internet connection.
- 9:16 portrait, touch and mouse controls, a fixed physics step (the game runs at the same speed on 60 Hz and 120 Hz screens).
- `#day` at the end of the URL starts in the daylight room, and `#ending` shows the winning ending.

## Publishing on GitHub Pages

1. Put `index.html`, `.nojekyll` and this `README.md` in the root of a repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. After a minute the game is live at `https://<user>.github.io/<repository>/`.
