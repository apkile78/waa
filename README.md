# WAA

WAA is a standalone-feeling, fullscreen roguelike experiment built around previous lives, mysterious judgment, and unpredictable reincarnated worlds. It runs directly in a modern browser with no install or build step.

## Try the prototype

The game is a self-contained experience in `index.html`. Open it in a modern browser or publish it with GitHub Pages. Use **Fullscreen** on the title screen (or in-game) for an immersive view.

### Controls
- Move: **WASD** or **arrow keys**
- Jump: **Space**
- Interact: **E**
- On touch devices, use the on-screen direction pad.

## Prototype 0.1

This first slice includes:
- Four previous-life backgrounds.
- Generated life details, traits, and karma.
- A short judgment sequence.
- Random assignment to one of three small world variations.
- A continuous 3D world simulation presented through a 2D pixel-art renderer, with elevation, collision volumes, gravity, and jumping.
- Three discoverable points of interest with distinct choices and outcomes.
- Two world-space NPCs with branching dialogue, trust values, and short-term memory of player behavior; follow-up conversations can change based on earlier choices.
- Karma and reputation changes, optional inventory finds, and a field log that records decisions.

## Simulation and rendering direction

WAA separates world simulation from presentation. The prototype now tracks continuous world-space **X, Y, and Z** positions, terrain elevation, collision volumes, gravity, and jumping. A custom orthographic projection draws that world onto a 2D canvas using pixel-art shapes and sprite-like characters. The player and props are represented as 2D art; they are not 3D character models.

This is an architectural foundation, not a finished 3D engine. The current renderer is deliberately small and dependency-free so the simulation and rendering layers can be replaced or expanded independently.

This is an early prototype. World generation, judgment, and character systems are intentionally lightweight and will be expanded after playtesting.

## Local testing

Download or open `index.html` in a modern browser. No build tools or dependencies are required.

## GitHub Pages

To publish the browser version, open **Settings → Pages** in the repository and choose **GitHub Actions** as the build and deployment source. The repository includes a workflow that publishes the root `index.html` whenever changes reach `main`.
