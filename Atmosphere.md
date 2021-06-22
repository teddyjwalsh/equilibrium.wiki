## Overview
The atmosphere in equilibrium includes three sub-systems: [oxygen](Oxygen), [CO2](CO2), and [temperature](Temperature).
These three sub-systems interconnect with the other systems in the game and describe the inhabitability of the planet.
Oxygen and temperature set the inhabitability for humans/wildlife, CO2 and temperature set the inhabitability for greenery. 

## Implementation
The atmosphere should be implemented as one singleton component. The component should contain the average global oxygen, the average global CO2, the average global temperature and the matrix of local temperature deviations. It should also consist of a single system. The system takes care of all lung components as well as changing local temperature with light.