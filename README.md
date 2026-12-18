# Ball Game

A browser falling game. Platforms rise from below, each with a gap in a random position — move the ball left and right to drop through the gaps and stay on screen for as long as you can. The game ends when the ball is carried off the top, and your score is shown.

**Live demo:** https://ballgame-0-1.netlify.app/

## How to play

- Press **←** (left arrow) to move left.
- Press **→** (right arrow) to move right.
- Line the ball up with the gap in each platform so it falls through instead of riding the platform upwards.

A keyboard is required — there are no touch controls.

## Built with

- HTML
- CSS
- Vanilla JavaScript (DOM elements and `setInterval`, no canvas or libraries)

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The game area and the ball element. |
| `style.css` | Layout and styling for the game area, ball, platforms and gaps. |
| `script.js` | Movement, platform generation, collision/gap detection and scoring. |

## Run it

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000`.

## Author

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
