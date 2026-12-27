# The Balls of the Rings

A fast rune-sorting puzzle for the browser and Android. Turn the ring, catch each ball in the gate of its own color and carry it home.

**Play:** `https://YOUR-USERNAME.github.io/YOUR-REPO/`

## How to play

Bring all 12 balls home: three each of blue, yellow, green and red, one color per corner.

1. A ball appears in the center and shows where it is heading. It never heads toward its own corner.
2. Turn the ring so that the gate of the **same color** is in its path.
3. A caught ball waits in the gate for a moment. Turn the ring to carry it to its corner.
4. A ball you miss rolls on into the wrong corner.

### Bomber and Shifter

Any gate catches these two, so you can send them to any corner. If there is no wrong ball there, they cross the lane and return to the pool.

| Ball | Effect on the first wrong ball in its path |
| --- | --- |
| **Bomber** (orange) | Blows it up. The ball returns to the pool and the Bomber is used up. |
| **Shifter** (turquoise) | Sends it back to the pool and puts a ball of the corner's color in its place, from the pool or from another corner. |

### Game over

- A 4th ball enters a corner.
- A ball is in the wrong place and no Bomber or Shifter is left.
- **Druid only:** no colored balls are left in the pool and the board is not solved.

## Controls

| Action | Touch or mouse | Keyboard |
| --- | --- | --- |
| Turn the ring 90° clockwise | Tap the board outside the center | `Space` or `→` |
| Launch a waiting ball or release a caught one | Tap the center portal | `Enter` or `↑` |

The game pauses by itself when you switch away. On Android, the back button pauses the game.

## Difficulty levels

| | Bard | Craftsman | Druid |
| --- | --- | --- | --- |
| Wait before launch | 3.0 s | 1.8 s | 1.0 s |
| Travel to the ring | 2.4 s | 1.6 s | 1.2 s |
| Time in the gate | 2.5 s | 1.8 s | 1.3 s |
| Bombers / Shifters | 3 / 3 | 2 / 2 | 2 / 2 |
| Correct gate highlighted | Yes | No | No |
| Score factor | 1× | 1.25× | 1.5× |
| Time limit for a 4× multiplier | 90 s | 65 s | 48 s |

Each Bomber or Shifter drawn adds a few seconds to the time limit. Slower games earn 3×, 2× or 1.5×.

## Scoring

- 100 points for each ball in its home corner
- 100 points for each Bomber or Shifter left in the pool when you win
- Streak bonus for balls brought home in a row: +20, +40, +60, +80, then +100 each
- The total is multiplied by the time multiplier and the score factor

The four best winning scores of each level are saved on your device.

## Run it locally

There is no build step. Open `index.html` in a browser, or serve the folder to try the offline mode as well:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

| Path | Contents |
| --- | --- |
| `index.html` | The whole game: HTML, CSS, JavaScript and embedded fonts |
| `manifest.webmanifest` | App name, icons and display settings |
| `sw.js` | Service worker for offline play |
| `icons/` | App icons |
| `licenses/` | Font licenses |

Built with plain JavaScript and Canvas, with no frameworks. Sounds are generated with the Web Audio API.

## Android app

Publish the folder with GitHub Pages, then enter the page address on [PWABuilder](https://www.pwabuilder.com) and choose the Android package. Keep the signing key safe and never commit it.

## Credits

The [Cinzel](https://fonts.google.com/specimen/Cinzel) and [Inter](https://fonts.google.com/specimen/Inter) fonts are used under the SIL Open Font License; see `licenses/`.
