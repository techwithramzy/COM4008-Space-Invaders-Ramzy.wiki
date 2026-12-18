Welcome to the COM4008-Space-Invaders-Ramzy wiki!

# **Space Invaders - (Ramzy)**

After presentation and games feedback. I was advised to improve few things on the Space Invaders game, its looking nicer and added some sounds and a few effects. This time the work is individual, so I took our final group game and improved it myself. I kept it small on purpose so that I understand every change I made. I did not change the game rules.

## What I added
- Player image: the white block is now a pixel-art ship. The hitbox is the same.
- Barrier shapes: bunker shapes made from a grid of # and . characters (BARRIER_SHAPE).
- Stars in the background.
- Five sounds: shoot, alien hit, player hit, game over, win.
- Explosion rings when an alien is destroyed.
- Red border when the player is hit.

## How it works
- Barriers: a small block is made for every # in the grid. Blocks break when hit.
- Explosions: each one is stored in a list as [x, y, radius]. The radius grows by 3 each frame and it is removed when it passes 50.
- Hit effect: a counter called hit_flash is set to 10 when the player is hit and goes down each frame while the red border is drawn.

## How to run
1. pip install pygame
2. Keep the .py file, the images and the sounds folder together.
3. Run Space Invaders Simple Improved.py

Controls: LEFT / RIGHT to move, SPACE to shoot, R to restart.

## Process
- Worked on the branch feature/improved-game and merged it with pull request #1.
- Report and screenshots added in pull request #2.
- AI was used to help make the ship image and the sounds. I made the code changes myself and can explain them.