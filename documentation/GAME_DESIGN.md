# WAA — Game Design Document

_Status: Early concept; details are intentionally provisional._

## 1. High concept

WAA is a one-life, procedurally generated open-world roguelike about reincarnation.

Each run begins with the creation of a character's previous-life background. The game generates how that life ended, processes the character through a mysterious judgment/reincarnation system, and places them in a newly generated world.

The player then lives in that world. The run ends when the character dies or reaches the world's ending.

## 2. Core run structure

1. Main menu: start a new game, load a save, or change settings.
2. Previous-life background creation.
3. Generation of the previous life's story and death.
4. Judgment and transition.
5. Procedural generation of a new world and its starting circumstances.
6. Open-ended gameplay shaped by that world's rules and conditions.
7. Run conclusion through death or an ending.

## 3. Previous-life background

The previous life is part of character creation. It establishes who the character was before reincarnation.

The player can create many kinds of people, including ordinary people, heroes, villains, and morally complicated characters.

The chosen background and the generated details of that life inform the character's karma and the judgment/reincarnation process.

## 4. Karma, judgment, and the Beyond

Karma is a character stat and part of the judgment system.

The setting combines supernatural judgment with mystery: supernatural forces or entities may be involved, but the full nature and rules of the system are not necessarily explained.

Judgment and the previous life can influence the destination and circumstances of reincarnation. The game should not reduce every outcome to a simple good-person/bad-person score.

Beliefs alone should not automatically define a character's morality; the character's actions and life should matter.

## 5. Procedural worlds

The destination is selected by the game. Players do not choose a world type in the initial concept.

Worlds may vary widely, for example:
- Fantasy worlds
- Post-apocalyptic settings
- Underwater worlds
- Science-fiction settings
- Primitive or unfamiliar environments
- Other unexpected scenarios

A world should be more than a randomly generated map. It should have its own environment, inhabitants, history, resources, dangers, and gameplay needs.

Gameplay should adapt to the world. Some runs may emphasize survival, others exploration, action, social systems, or a mixture.

## 6. Run rules

- The initial game is designed around one life per run.
- Death ends the current run and save.
- Reincarnation is the start of the run, not a checkpoint after in-world death.
- An endless mode is a possible future idea, not part of the initial scope.

## 7. Visual direction

Primary visual direction: 8-bit-inspired pixel art.

The game should primarily use pixel art while keeping its architecture open to 2D, 2.5D, and 3D assets.

The gameplay/simulation logic should be kept as independent as practical from how entities are visually represented.

## 8. Initial development approach

Start with a small playable prototype rather than attempting the full procedural game immediately.

Suggested first prototype:
- Main menu
- Previous-life background selection
- A basic generated background/death summary
- A simple judgment transition
- One small pixel-art 2.5D test environment
- Basic player movement

The engine and implementation details should be validated with a small prototype before the project commits to a large technical architecture.

## 9. Design principles

- The player is free to create a hero, villain, or ordinary person.
- The game responds to the character's previous life; it does not force a moral playstyle.
- World generation should create distinct playable situations, not just different scenery.
- The player should be free to make their own life in the generated world.
- The first release should prioritize a complete, understandable one-life loop over an enormous number of unfinished features.
