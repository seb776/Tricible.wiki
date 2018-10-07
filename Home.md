Welcome to the tricible engine, a spare-time project aiming to build a tool for 3D/2D rendering.
The first use of this will probably be an intro.

The project uses cmake as we plan to deploy to other platforms (win 10 64 bits for now).

Solution:
- engine: The main project, the code base with the rendering system.
- GUI: A small gui to test the engine
- TextureGenerator
- TextureGeneratorGUI

A python script is responsible for generating cmake sources list as a daemon so you can add / remove file from your IDE without needing to change the sources manually.