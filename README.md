# Pixel Adventure Unity Project

## Description
This is a 2D platformer game developed in Unity using the Universal Render Pipeline (URP). The project features a player character that can move and jump, a coin collection system, and a countdown timer. It uses assets from the "Pixel Adventure 1" pack.

## Features
- **Player Movement**: Horizontal movement and jumping mechanics.
- **Coin System**: Collectible coins with a manager to track the score.
- **Timer**: A countdown timer that tracks remaining time for the level.
- **Main Menu**: A functional main menu to start the game.
- **Multiple Scenes**: Includes a main menu, a game scene, and a first level (`lvl_1`).

## Project Structure
- `Assets/`: Contains all game scripts, prefabs, and visual assets.
    - `Scenes/`: Unity scenes for the project.
    - `Pixel Adventure 1/`: Sprite and animation assets.
    - `Scripts`: (Directly in Assets) Logic for player, coins, timer, etc.
- `ProjectSettings/`: Unity project configuration files.

## How to Run
1. Open Unity Hub.
2. Add this project folder.
3. Open the project with the appropriate Unity version (check `ProjectVersion.txt` in `ProjectSettings/`).
4. In the Unity Editor, open `Assets/Scenes/MainMenu.unity`.
5. Press the **Play** button to start the game.

## Controls
- **Horizontal Movement**: Use `A`/`D` or Left/Right Arrow keys.
- **Jump**: Press `Space`.

## Technical Details
- **Unity Version**: (Specific version in `ProjectSettings/ProjectVersion.txt`)
- **Render Pipeline**: Universal Render Pipeline (URP)
- **UI**: TextMesh Pro for text rendering.
