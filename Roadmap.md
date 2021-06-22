# Roadmap
This page is intended to be a detailed development roadmap for equilibrium. It should map out in specific dates, what tasks need to be done and when they should be done

### Key Milestones
- BGFX: the graphical system equilibrium will use
- Engine: The game engine in which the game's logic will be implemented as well as tie in the graphical system
- Fluid/Terrain system
- Player Movement/Environment interaction
- Greenery system
- Raytracing/Light
- Atmosphere system
- Weather system


## Milestone Breakdown

### BGFX
- RenderableMesh
- Mesh:
    - OBJ file loading
- Buffer
- Material:
    - Node system
    - uniform system
- Shader
- Camera
- Light
    - Point light
    - Directional light
- Texture
    - OGL Configuration
- Compute Shader
- GUI System
    - Maybe IMGUI?
    - Text
    - Display Boxes
        - Colors
        - Textures
        - Text
    - Buttons
    - Drag and drop

### Engine
BIG unkown!

### Fluid/Terrain system
- Implement system in engine
- Implement terrain component
- Implement fluid component
- Get visible in bgfx
    - Write compute shaders for basic pixel display
- Get multiple materials system working
- Terrain placement/flow

### Player Movement and Environment Interaction
- Implement player entity
    - Oxygen inhaler component
- Implement player movement
- Implement player action
- Inventory component
- Item placement/pickup
- Shovel 
- Bucket

### Greenery System
- Implement plant entity
- Light detector component
- Temp detector component
- Implement atmosphere inhaler component
- Implement plant graphics
- Implement growth system

### Wildlife System
- Animal entity
    - Lung component
    - Position component
    - Animal Brain component
    - Action Component?
- Wildlife system
    - Controls animal brains. Seeks out food/water, scared of humans

### Raytracing/Lighting
- Write raytracing compute shader
- Implement as system in engine
- Update greenery system for lighting

### Atmosphere System
- Implement as system in engine
- Implement CO2 component
- Implement oxygen component
- Implement temperature component
- Update greenery system
- Implement Oxygen collector item
    - Atmosphere inhaler component
- Implement player oxygen system

### Weather system
- Implement water evaporation in fluid system based on temperature
- Implement rain system with water evap as input
- Implement random rain logic with output to fluid system

### Basic Audio Engine
- Integrate basic audio playback into ECS
    - Voicebox component
    - Could be positional