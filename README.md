# WAA

WAA is a browser-first roguelike experiment built around previous lives, mysterious judgment, and unpredictable reincarnated worlds.

## Try the prototype

The first vertical slice is a self-contained browser game in `index.html`. Open it in a modern browser, or publish the repository with GitHub Pages.

### Controls
- Move: **WASD** or **arrow keys**
- Interact: **E** or **Space**
- On touch devices, use the on-screen direction pad.

## Prototype 0.1

This first slice includes:
- Four previous-life backgrounds.
- Generated life details, traits, and karma.
- A short judgment sequence.
- Random assignment to one of three small world variations.
- A top-down pixel-art-inspired exploration map and a simple discovery objective.

This is an early prototype. World generation, judgment, and character systems are intentionally lightweight and will be expanded after playtesting.

## Local testing

Download or open `index.html` in a modern browser. No build tools or dependencies are required.

## GitHub Pages

To publish the browser version, open **Settings → Pages** in the repository and choose **GitHub Actions** as the build and deployment source. The repository includes a workflow that publishes the root `index.html` whenever changes reach `main`.
