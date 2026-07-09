# RPG_GAME

Console RPG game written in C# as an Object-Oriented Design project.

## Description

`RPG_GAME` is a console-based RPG game built with C# and .NET 8.

The project contains a modular game structure with separated application logic, model, controller, UI, view, and networking layers.

The player explores a generated dungeon, collects items, fights enemies, manages inventory, crafts equipment, and can play either locally or through a simple client-server mode.

## Features

- Console-based RPG gameplay
- Random dungeon theme generation
- Player movement on a dungeon map
- Item pickup and inventory management
- Weapon equipping and swapping
- Combat system with different attack types
- Enemy movement and encounters
- Crafting mechanics
- Game logging system
- Local game mode
- Network server/client mode

## Technologies

- C#
- .NET 8.0
- Console application
- Object-Oriented Programming
- Client-server networking

## Project Structure

```text
RPG_GAME/
├── App/              # Main game flow, game loop, input handling, configuration, logging
├── Controller/       # Input controller interfaces and local console controller
├── Model/            # Game world, player, items, combat, map, movement, dungeon logic
├── Network/          # Server, client, network protocol and DTOs
├── UI/               # Console rendering and controls configuration
├── View/             # Game view interfaces and console view
├── Program.cs        # Application entry point
├── gameconfig.json   # Game configuration
└── RPG_GAME.csproj   # .NET project file
```

## Requirements

Before running the project, install:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Git

## Installation

Clone the repository:

```bash
git clone https://github.com/Faldekk/RPG_GAME.git
cd RPG_GAME
```

Restore dependencies and build the project:

```bash
dotnet restore
dotnet build
```

## Running the Game

### Local mode

To start the game locally:

```bash
dotnet run --project RPG_GAME
```

### Server mode

To start the game server on the default port `5555`:

```bash
dotnet run --project RPG_GAME -- --server
```

To start the server on a custom port:

```bash
dotnet run --project RPG_GAME -- --server 7777
```

### Client mode

To connect to the default local server:

```bash
dotnet run --project RPG_GAME -- --client
```

To connect to a specific host and port:

```bash
dotnet run --project RPG_GAME -- --client 127.0.0.1:5555
```

## Configuration

The game uses `gameconfig.json` for basic configuration:

```json
{
  "playerName": "Hero",
  "logDirectory": "logs"
}
```

### Available options

| Option | Description |
|---|---|
| `playerName` | Default player name |
| `logDirectory` | Directory where game logs are stored |

## Controls

### Normal mode

| Key | Action |
|---|---|
| `W` / `↑` | Move up |
| `S` / `↓` | Move down |
| `A` / `←` | Move left |
| `D` / `→` | Move right |
| `E` | Pick up item |
| `B` | Open inventory |
| `X` | Swap weapons |
| `1` | Drop left-hand item |
| `2` | Drop right-hand item |
| `J` | Open journal |
| `Q` / `Esc` | Quit |

### Inventory mode

| Key | Action |
|---|---|
| `W` / `↑` | Move selection up |
| `S` / `↓` | Move selection down |
| `E` | Equip selected item |
| `D` | Drop selected item |
| `U` | Use selected item |
| `C` | Craft armor |
| `J` | Open journal |
| `Esc` | Close inventory |

### Combat mode

| Key | Action |
|---|---|
| `1` | Normal attack |
| `2` | Stealth attack |
| `3` | Magical attack |
| `J` | Open journal |
| `Esc` | Quit |

### Death mode

| Key | Action |
|---|---|
| `R` | Respawn |
| `Q` | Quit |
| `J` | Open journal |

## Gameplay Overview

The goal of the game is to explore the dungeon, collect useful items, defeat enemies, and survive encounters.

Basic gameplay loop:

1. Move through the dungeon.
2. Pick up items and weapons.
3. Manage inventory and equipment.
4. Fight enemies using different attack types.
5. Craft armor or combine useful equipment.
6. Defeat enemies and continue exploring.

## Logging

The game supports logging through a configured log directory.

By default, logs are stored in:

```text
logs/
```

The log directory can be changed in `gameconfig.json`.

## Object-Oriented Design

The project is structured around object-oriented principles:

- Separate model, view, controller, UI, and networking layers
- Encapsulated player, world, item, enemy, combat, and inventory logic
- Interfaces for input handling and game view behavior
- Dedicated classes for game loop, state, configuration, logging, and network communication

## Repository

GitHub repository:

```text
https://github.com/Faldekk/RPG_GAME
```

## Author

Created by Faldekk.

## License

No license has been specified in the repository.
