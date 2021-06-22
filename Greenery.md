## Overview
Greenery is the system of plants in Equilibrium. In the game, plants release oxygen and use CO2, along with proper temperature, light and water, to grow. Greenery also serves as the food source of animals. Maintaining proper greenery is part of the mechanism for maintaining proper wildlife, and in turn, a proper atmosphere.

## Implementation
A plant entity is a lung component (takes in CO2, releases oxygen), a growth component, a seeding component, and a position/size component. Greenery evolves with the greenery system which modifies growth components based on light, temperature, water, and CO2.