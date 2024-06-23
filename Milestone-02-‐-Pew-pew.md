# Purpose
Shoot shit. Prove we can spawn projectiles, detect impact, etc.

# Non-Gameplay Requirements
None

# Gameplay Requirements
* The player should see crosshairs in the middle of the screen to assist with aiming.
* When a player's left-click is down, the cube should enter firing mode.
* While firing, every 0.5s (for now), a projectile should be spawned.
* When a projectile is spawned, it should travel according to the cube's trajectory plus a very high forward trajectory.
* When a projectile collides with another cube, the projectile should despawn.
* When a projectile collides with another cube, the game should communicate the collision to that cube.
* When a player releases left click, the cube should exit firing mode.

# Non-functional Requirements