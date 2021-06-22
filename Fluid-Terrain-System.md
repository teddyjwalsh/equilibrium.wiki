## Overview
The Fluid/Terrain system is conceptually a simulation of fluid flowing over defined terrain. In doing so the fluid erodes the terrain away forming a natural landscape.

## Implementation
The fluid/terrain system should be implemented as a single system and one singleton component. The singleton component contains the height map, the water buckets, the floating terrain, and the evaporated water data. The system handles all of the interaction between this data.
