# AFTERLIGHT

A tiny, browser-first survival sandbox inspired by the open-ended scavenging and uncertainty of survival roguelikes such as Cataclysm: Dark Days Ahead.

## Run it

Open `index.html` in a modern browser. There is no build step, package manager, external dependency, or server requirement. GitHub Pages can publish the repository root.

## What is here

- Continuous world-space X/Y/Z character movement with inertia.
- Free-floating movement: no gravity, no forced ground plane, and no grid-step movement.
- A compact 3D simulation presented through an isometric 2.5D canvas renderer.
- Procedurally scattered buildings, environmental props, supplies, and wandering threats.
- Health, food, water, energy, and a small inventory.
- Scavenging and item use.
- Keyboard and touch controls.

## Controls

| Input | Action |
|---|---|
| W A S D / Arrow keys | Move along the horizontal world plane |
| Space | Rise |
| Shift / Control | Sink |
| Alt | Temporary movement boost |
| E | Collect a nearby supply |
| I | Open the field pack |
| U | Use the selected item |
| Escape | Pause |

On touch screens, use the on-screen directional pad and rise/sink buttons.

## Scope

This is intentionally a bare-minimum playable foundation, not a full CDDA recreation. The renderer draws a stylized 2.5D view; simulation positions, velocities, distances, and movement remain continuous 3D values. The character is a free-floating survivor in this version, so gravity and floor-based collision are deliberately absent.

## License

No third-party runtime libraries or assets are bundled.


## Current prototype setup

The launch flow now asks for post-apocalypse world settings (random or custom elapsed time, plus an apocalypse category) and survivor details (name, optional race/ethnic background, occupation, country of origin, and starting-location text). Character identity does not alter stats; occupation selects a small starting supply kit. The elapsed-time and apocalypse-type settings are currently recorded and shown in the run log; they do not yet drive a geographically accurate global simulation. Country/location fields are character metadata in this prototype, not a map lookup.
