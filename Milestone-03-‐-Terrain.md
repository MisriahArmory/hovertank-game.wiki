# Purpose
Produce a proper game world that players can interact with.

# Non-Gameplay Requirements
None

# Gameplay Requirements
* There should be terrain in the game.
* Players' cubes should always remain above terrain.
* If terrain elevation increases or decreases, players' cubes should maintain their distance from the terrain.
* Players should be able to see in the UI their current height from the terrain beneath them. In the original Wulfram 2, this was a bar gauge that was filled to some amount to indicate distance from the terrain.

# Non-functional Requirements
## Mod Support
* Terrain maps should be loadable assets from disk to allow for modding.
* Terrain maps should be provided such that texture and mesh are separate, to allow for map reskinning.