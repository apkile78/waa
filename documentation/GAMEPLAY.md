# Design notes

## Core promise

A small survival sandbox where the character is free to move through three-dimensional space. The world is simulated in continuous XYZ coordinates and shown through a compact 2.5D isometric renderer.

## Systems

- **Movement:** acceleration, inertia, drag, altitude control, and a temporary boost.
- **World:** deterministic-style procedural scatter per run, with building collision volumes and collectible supplies.
- **Needs:** food and water decrease over time; severe deprivation affects health.
- **Threats:** wandering entities approach when nearby. Contact is a readable hazard, not a graphic combat system.
- **Inventory:** simple stack-by-instance item list with direct use effects.
- **Run loop:** scavenge, manage needs, avoid threats, and see how long the survivor lasts.

## Deliberate constraints

This is a bare-minimum vertical slice. It does not attempt to reproduce CDDA's enormous item catalog, crafting trees, factions, vehicle simulation, or detailed turn-based systems. The free-floating movement requirement takes priority over conventional grounded survival movement.

## Next sensible expansions

1. Better 3D collision and navigation around buildings.
2. Save/load and a persistent world seed.
3. More meaningful scavenging locations and item variety.
4. Sound, weather, and day/night lighting.
5. A more capable renderer while keeping simulation independent.


## World and character setup (prototype)

A new run starts after the apocalypse. World setup supports a random elapsed age from 1 day to 50 years or a custom age in that range, plus a selectable broad apocalypse category. Character setup stores a name, optional race/ethnic background, role, country of origin, and starting-location text. Roles select starting supplies; race/ethnic background has no gameplay modifiers.

**Current limitation:** the playable map remains the existing compact procedural district. The country and location inputs are not yet connected to real country boundaries, geocoding, or planet-scale traversal. Apocalypse age/type are configuration metadata and do not yet alter procedural world conditions. These are planned systems, not implemented features.
