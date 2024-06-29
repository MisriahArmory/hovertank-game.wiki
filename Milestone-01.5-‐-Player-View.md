# Purpose
Set up the player perspective

# Non-Gameplay Requirements
None

# Gameplay Requirements
## Player View and Movement
* The player's point-of-view should be from one of the cubes on the field.
* When the player moves with `w`, `a`, `s`, and `d`, they player cube should move.
* When the player moves their mouse horizontally, their cube, and therefore their camera, should turn.
* The horizontal turning should have some speed limit. This speed limit will later be variable according to the tank chassis.
* The horizontal turning should have some easing in rate. This ease-in rate will later be variable according to the tank chassis.
* When the player moves their mouse vertically, their cube, and therefore their camera, should pitch up or down.
* Vertical pitching direction should be variable for future Y-invert player preferences.
* When the player pitches up and down, there should be a maximum and minimum angle. These angles will later be variable according to the tank chassis.
* There should be a "comfort angle zone." This angle range should be less than the maximum and minimum angle. When the player stops pitching up or down, if their angle is outside of the comfort angle zone, they should pitch to the nearest edge of the comfort angle zone. The comfort angle zone will later be variable according to the tank chassis.

# Non-functional Requirements
None