# Greenfoot Final Project - Bullet Hell Game

## Group Members
- Mason
- Henry
- Jacky

## Project Status & History
This is a group project involving Mason, Henry, and Jacky. 
Previously, this project was hosted on a school Gmail-based GitHub account, but access to that account has been lost. This repository serves as the new home for the project.

## Individual Contributions (User)
I have committed to the following areas of the project:
- **UI/UX Frontend Interface**: Designed and implemented the user interface and user experience, ensuring a cohesive look and feel across the Menu, Instructions, Game, and Ending screens.
- **Page Transitions**: Managed smooth transitions between different pages/screens (e.g., Main Menu to Game, Pause Screen, Victory Screen).
- **Shortcut Keys**: Implemented global shortcut key functionality for easier navigation (e.g., ESC to return to menu).
- **Ending Page & Sorting Algorithm**: Created the victory/ending page which captures player performance. Implemented the logic to display the leaderboard using a sorting algorithm to rank players by their completion time (ascending order).
- **Forcefield Ability**: Implemented the defensive mechanics for the third character option.

## Project Idea
- Bullet Hell game inspired by Touhou. The objective is to dodge incoming projectiles while defeating enemies and bosses to progress through levels.

## Game Mechanics

### Characters & Abilities
The game features 3 playable characters, each with a unique active ability (Press **V** to use):
1.  **Homing Type**: 
    - **Ability**: Projectiles home in on enemies for a short duration.
    - **Playstyle**: Good for beginners who want to focus on dodging.
2.  **Damage Type**: 
    - **Ability**: Triples the damage output for a limited time.
    - **Playstyle**: High risk, high reward. Best for bursting down bosses.
3.  **Defensive Type**: 
    - **Ability**: Deploys a Forcefield that destroys nearby enemy projectiles.
    - **Playstyle**: Safe lifestyle, allows for aggressive positioning.

### Bosses
There are unique bosses at the end of each stage, requiring different strategies to defeat.
- **Boss 1**: Introduces basic patterns.
- **Boss 2**: Increases difficulty with tighter bullet spreads.
- **Boss 3**: The final challenge with complex movement and attack patterns.

## Features
- **High Score System**: Tracks the fastest completion times. The leaderboard automatically sorts scores to show the top players.
- **Settings Menu**: Adjust volume and other game preferences.
- **Pause System**: Pause the game at any time (use sparingly due to known bugs).

## Controls
- **W**: Move up
- **A**: Move left
- **S**: Move back
- **D**: Move right
- **Space**: Shoot
- **Shift**: Move slower (Precision mode - essential for navigating tight bullet patterns)
- **V**: Activate character ability (40s cooldown, 10s duration)
- **ESC**: Return to Menu (from most screens)

## How to Run
1.  Download and install [Greenfoot](https://www.greenfoot.org/download).
2.  Open the `project.greenfoot` file in the root directory.
3.  Click **Run** in the Greenfoot interface.

## Current Content
- 3 Levels
- 9 Enemies
- 3 Bosses
- 3 Characters with different abilities

## Known Issues
- Greenfoot might not be able to read "EnemySpaceShip0". If this error occurs, copy the suggestion by Greenfoot and replace the image in the `SimpleEnemy` class.
- There are some bugs with the pause screen; try to use it sparingly.
