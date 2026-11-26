# Drive_Cs_Console

A console-based driving game built with C# and .NET.

Drive_Cs_Console is a small driving game that runs directly in the Windows console. The objective is simple: stay on the road, avoid the grass, collect coins, and see how far you can drive without crashing.

The game was developed as a personal programming project to explore C#/.NET game development, console rendering, and low-level Windows functionality.

## Screenshots

<p align="center">
  <img width="240" alt="screenshot1" src="https://github.com/user-attachments/assets/c5f8523c-5893-4dcb-bc71-483ef641189b" />
  &nbsp;&nbsp;
  <img width="240" alt="screenshot2" src="https://github.com/user-attachments/assets/6f5f3148-1b41-494a-a235-6c1d3575499a" />

</p>

## Gameplay

The game features a procedurally generated road that moves toward the player. The road can shift left or right, requiring the player to react and adjust their position to avoid touching the grass.

### Features

- Procedurally generated road with randomized turns.
- Player-controlled steering and acceleration.
- Increase the speed and thus also the difficulty at your own leasure.
- Collectible coins scattered across the road.
- Distance tracking to keep track of your progress.
- Collision detection when driving onto the grass.
- Restart functionality after a collision.
- Colored console graphics using Windows console features.

### Known Bug
- When the console window is too small to fit all content, either vertically or horizontally. Visual bugs can occur.

## Controls

| Key | Action |
|---|---|
| A / Left Arrow | Steer left |
| D / Right Arrow | Steer right |
| W / Up Arrow | Accelerate |
| S / Down Arrow | Brake |
| R | Restart after a collision |
| Escape | Quit the game |

## Technologies

Drive_Cs_Console is built using C# and the .NET platform, with additional Windows functionality to provide real-time input handling and a colored console-based game environment.

| Technology | Purpose |
|---|---|
| [C#](https://learn.microsoft.com/en-us/dotnet/csharp/) | The primary programming language used to implement the game, its gameplay logic, and rendering. |
| [.NET 9](https://dotnet.microsoft.com/) | The runtime and development platform used to build and execute the game. |
| [Windows API (Win32)](https://learn.microsoft.com/en-us/windows/win32/) | Provides low-level Windows functionality for handling console input and managing the console environment. |
| [System.Runtime.InteropServices](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices) | Enables communication between C# and native Windows functions through platform interop. |
| [System.Text](https://learn.microsoft.com/en-us/dotnet/api/system.text) | Provides `StringBuilder`, which is used to construct the console's rendered output. |
| [Visual Studio](https://visualstudio.microsoft.com/) | The development environment used to write, build, and debug the project. |

## Getting Started

### Requirements

- Windows operating system.
- [.NET 9 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) or a compatible runtime.
  *running the 1.0.0 release does not require you to install .NET 9, as it is self-contained

### Running the Game

1. Download or clone this repository.
2. Open the solution file `ConsoleApp1.sln` in Visual Studio.
3. Build the project.
4. Run the application in a Windows console.

## Project Structure

| File | Description |
|---|---|
| `WindowsConsole.cs` | Handles Windows console initialization, input processing, and keyboard input. |
| `game.cs` | Contains the main game loop, game state, and overall gameplay flow. |
| `playField.cs` | Generates, updates, and renders the road, grass, and collectible coins. |
| `player.cs` | Handles player movement, steering, acceleration, and collision detection. |

## Project Status

**Completed.**

Drive_Cs_Console is a finished personal project. The game is playable from start to finish, with its core gameplay mechanics implemented.

The project is primarily intended as a demonstration of C# programming, game logic, and console-based rendering.
