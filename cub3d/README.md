# cub3d - A Doom-Like Game in C

## 🛠️ Project Overview

`cub3d` is a custom raycasting game inspired by the original Doom, built using the `cub3d` framework from the 42 curriculum. This project goes beyond basic rendering and includes full enemy AI, animations, a boss fight, and more immersive mechanics.

![Gameplay Demo](demo.gif) *(Replace with a GIF or link to a video)*

## 🚀 Features
- **Raycasting Engine** - Implements a custom raycasting engine for 2.5D rendering.
- **Enemies & AI** - Different enemy types with pathfinding and attack logic.
- **Animated Sprites** - Smooth animations for enemies, player actions, and environment.
- **Boss Fight** - A challenging end-game boss with unique mechanics.
- **Dynamic Lighting & Shadows** - Enhances atmosphere and realism.
- **Minimap System** - Displays explored areas in a circular minimap.
- **Weapon Mechanics** - Shooting system with proper hit detection.
- **Smooth Camera Movement** - Implemented a bouncing effect for realism.
- **Mouse & Keyboard Controls** - Enhanced player interactions.

## 🕹️ Controls
| Key | Action |
|-----|--------|
| W, A, S, D | Move forward, left, backward, right |
| Arrow Keys / Mouse | Look around |
| left mouse click | Shoot |

## 📥 Installation & Compilation
### Prerequisites
- Unix-based OS (Linux or macOS)
- `make`, `gcc`, `mlx`

### Build Instructions
1. Clone the repository:
   ```sh
   git clone https://github.com/zekmaro/cub3d.git
   cd cub3d
   ```
2. Compile the project:
   ```sh
   make
   ```
3. Run the game:
   ```sh
   ./cub3D maps/example.cub
   ```

## 📝 Configuration Files
The `.cub` map files define the level layout, textures, and enemy positions. Example format:
```
111111111
100000001
100P00001
10E000001
111111111
```
- `1` - Walls
- `0` - Walkable area
- `P` - Player spawn
- `E` - Enemy spawn

## 🏗️ Future Enhancements
- More enemy types and behaviors
- Improved physics and collision detection
- Multiplayer mode (experimental idea)

## 🏆 Credits
- **Developers:** [zekmaro](https://github.com/zekmaro) [beistvan](https://github.com/beistvan)
- **Framework:** `mlx` (MiniLibX for graphics rendering)
- **Inspiration:** Doom (1993) & Wolfenstein 3D

---
🕹️ Enjoy the game and feel free to contribute!
