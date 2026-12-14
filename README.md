# Flappy Faces

A single-file browser clone of Flappy Bird, built with vanilla JavaScript and the HTML5 Canvas API. No build step, no dependencies — just open the HTML file and play.

## Features

- Endless side-scrolling gameplay with collision detection
- Custom character sprites (base64-embedded, no external assets)
- Local leaderboard with nickname entry, persisted in the browser
- "Your last runs" score history
- Responsive canvas that scales to the viewport, including mobile safe-area insets
- Dark/light color-scheme support for the leaderboard panel
- Touch and keyboard friendly

## Play

Open `index.html` in any modern browser. That's it.

If you prefer to serve it locally:

```bash
# Python 3
python -m http.server 8000

# or Node
npx serve .
