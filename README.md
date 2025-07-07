# ProceduralWorldGenerator

Scripts and shaders for a custom procedural world generation system built in Godot.

## 🚀 Features

- Generates a tiled procedural world using noise-based algorithms  
- Organized with modular GDScript files and custom shaders  
- Supports both seamless and non-tiling world modes  
- Includes example scene setup demonstrating tile-based generation

## 🗂 Repository Structure

```
ProceduralWorldGenerator/
├── WorldConfiguration.gd # Holds settings (world size, noise params)
├── WorldGenProcess.gd # Core logic for tile/noise-based generation
├── WorldGenerator No Tiling # Scene for non-seamless world
├── WorldGenerator With Tiling# Scene for seamless tiled world
└── player/ # Player scene for camera/interaction
```

## 🧩 Prerequisites

- [Godot Engine](https://godotengine.org) (recommended 4.x series)

## 🎮 Setup & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/gegamongy/ProceduralWorldGenerator.git
   cd ProceduralWorldGenerator
   ```

2. Move the content to the root for either:

- WorldGenerator With Tiling – seamless world
- WorldGenerator No Tiling – standard non-seamless world

3. Adjust parameters in WorldConfiguration.gd (e.g., seed, dimensions, noise scale).

4. If you don't have one, create an "Images" folder at the root. Generated images will be stored there.

5. Follow SceneSetup.txt files for step instructions.

6. Once done, setup is finished. From now on, you can run the scene to see world generated at runtime.

7. Use the demo player scene to explore the generated terrain.

🛠️ Internals

- WorldConfiguration.gd: settings container (seed, size, noise/frequency values)
- WorldGenProcess.gd: main generation algorithm (2D noise, tile assignment, placement logic)
- Shaders (*.gdshader): custom shaders for biome effects or height-based visuals
- Player: basic camera controller to navigate the generated world

🧪 Customization

- Update noise and threshold values in WorldGenProcess.gd for different world styles.
- Add new tile types (e.g., mountains, water) by extending configuration and generation logic.
- Enhance shaders to support richer visuals (biomes, elevation-based colors).

📹 Related Videos

If you enjoy watching tutorials, please have a look at the videos where I explain how it works:

- Part 1: https://www.youtube.com/watch?v=82QYTld-QeA
- Part 2: https://www.youtube.com/watch?v=JS4EqwKDDqc
- Part 3: https://www.youtube.com/watch?v=rBlUGZBfO70
