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
- Get visible in bgfx
    - Write compute shaders for basic pixel display
- Get multiple materials system working
- Terrain placement/flow

### Player Movement and Environment Interaction
- Implement player entity
- Implement player movement
- Implement player action
- Inventory system
- Item placement/pickup


### Greenery System
- Implement plant entity
- Implement plant graphics
- Implement growth logic

### Raytracing/Lighting
- Write raytracing compute shader
- Implement as system in engine
- Update greenery system for lighting

### Atmosphere System
- Implement as system in engine
- Implement CO2 system
- Implement oxygen system
- Implement temperature system
- Update greenery system
- Implement Oxygen collector item
- Implement player oxygen system

### Weather system
- Implement water evaporation in fluid system based on temperature
- Implement rain system with water evap as input
- Implement random rain logic with output to fluid system