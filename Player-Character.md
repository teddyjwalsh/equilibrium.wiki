## Overview
This page describes the the character that the player takes control of in Equilibrium.

## Movement
The player currently can only move along the contours of the terrain. The terrain contour has implications for how these movement affect the player. For instance, moving up terrain causes the player to use more oxygen than he would on flat terrain. Down terrain uses less energy, etc. Movement oxygen used also increases with weight carried.
If the player movement contour is steep enough downward, the player will "fall" down the contour. If the "fall" is big enough, the player will take damage and possibly die. If the contour is to large upward in the direction the player tries to move, the terrain will simply block the player and it will not move. Many types of greenery will also block player movement. Currently, the player cannot traverse deep water. This should make the player careful about placing springs and terrain modifications.

## Oxygen
The player has a limited size oxygen tank. This oxygen will be passively consumed and will be consumed at a higher rate when actions/movement are performed. If the player runs out of oxygen ... (TBD). The player character also has an oxygen inhaler which means the oxygen tank will refill at a rate correlated with with the global [oxygen](Oxygen) level. Near the beginning of progression, this intake will be insignificant. The player can more quickly refill the oxygen tank with a fixed oxygen store. These oxygen stores will passively inhale oxygen at a much higher rate than the player will and have a larger storage capacity. The player can return to this device and almost instantly refill the player's oxygen tank.

## Implementation
The player character should be implemented as an entity with a position component, a keystate component, an action component, a camera component, an inventory component, and an inhaler component. The systems that act upon the player should be the physics system, the action system, atmosphere system, and the input system.