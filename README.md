# GreatUniHack 2026 – Floppy Disk Adventure

A 2D resource-collection and exploration game developed in six hours during GreatUniHack 2026 using Godot and GDScript.

## Game Overview

The game combines physical hardware with digital gameplay by using floppy disks to control which areas of the game world the player can access.

Depending on which floppy disk is inserted, the corresponding island becomes accessible. Each island contains different resources that the player can collect and spend on upgrades.

## Floppy Disk Mechanics

| Floppy Disk | Accessible Island | Resource |
|---|---|---|
| Forest | Forest Island | Wood |
| Mountain | Mountain Island | Brick |
| Foundry | Foundry Island | Metal |
| No disk | Central Island | None |

Inserting a floppy disk opens the gate to its corresponding island. Removing the disk closes the gates and teleports the player back to the central island.

## Features

- Physical floppy disk integration.
- Dynamic island access and gate mechanics.
- Resource collection and automatic respawning.
- Resource-based upgrade system.
- Custom tile data for island-specific resource spawning.
- Player movement and environmental collisions.

## Controls

- **WASD / Arrow Keys** – Move around the map.
- **E** – Interact.
- **Insert or remove floppy disks** – Control island accessibility.

## Technologies Used

- Godot 4
- GDScript
- Git and GitHub
- Floppy disk hardware

## Running the Game

1. Clone the repository.
2. Open Godot.
3. Import `game/project.godot`.
4. Run the project.

Without floppy disk hardware, the disk state can be simulated by changing the contents of `FloppyTest.txt` to `Forest`, `Mountain`, `Foundry` or `Not Present`.

## Development

This project was developed collaboratively during GreatUniHack 2026 within a six-hour development window. The project focused on combining physical hardware with game mechanics to create a unique and interactive gameplay experience.
