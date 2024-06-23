# Purpose
Prove we can get something resembling a game running.

# Non-Gameplay Requirements
* On launch, players should see a window with a splash screen with a play button.
* On clicking the play button, players should enter the game mode.
* When clicking X on the window, the game should close.

# Gameplay Requirements
* On entering the game mode, players should be able to see one or more cubes.
* In game mode, players should be able to move a cube with `w`, `a`, `s`, `d`, according to traditional gameplay controls.

# Non-functional Requirements
## Mod Support
* Rendering and game logic should be as decoupled as possible.
* Visual components should be loaded from files that could be swapped by modders.