![Cub3D](Cub3D.png)


# cub3D

## General Overview
cub3D is a graphic design project inspired by the world-famous Wolfenstein 3D, considered the first FPS (First Person Shooter) in history. The main objective is to create a dynamic 3D view inside a maze using the Ray-casting technique.

### Key Concepts
- **Ray-casting**: A geometric rendering technique that projects rays from the player's position to determine obstacle distance and simulate a 3D perspective on a 2D screen.
- **DDA (Digital Differential Analysis)**: An algorithm used to find intersections between rays and map walls efficiently.
- **MiniLibX**: A simplified graphic library used to manage windows, pixel drawing, and keyboard/mouse events.

## Technical Aspects
The project is built on several technical pillars:
- **Rendering Engine**: Mathematical calculation of wall height based on perpendicular distance to avoid the "fisheye" effect.
- **Texture Management**: Application of XPM textures on the North, South, East, and West faces of the walls.
- **Parsing**: Analysis and validation of a `.cub` configuration file including texture paths, floor and ceiling colors, and the map structure.
- **Game Loop**: Utilization of MiniLibX hooks to redraw the image in real-time during player movement or rotation.
- **Collision System**: Prevents the player from passing through walls by checking their future position against obstacles.

## Project Structure

| Directory / File | Utility |
|------------------|---------|
| `src/main.c` | Entry point of the program, initializes the global structure and starts the main loop. |
| `src/init/init_game.c` | Initializes game parameters and the player's starting data. |
| `src/init/init_struct.c` | Allocates and prepares the main data structures (t_map, t_player, etc.). |
| `src/init/init_textures.c` | Loads XPM files and converts them into images usable by the MLX. |
| `src/init/init_window.c` | Sets up the graphic window and image buffers for rendering. |
| `src/parsing/check_ext.c` | Verifies the validity of the configuration file extension (.cub). |
| `src/parsing/check_map.c` | Validates the maze structure (closed walls, allowed characters). |
| `src/parsing/check_map2.c` | Complementary functions for geometric validation and parsing errors. |
| `src/parsing/get_color.c` | Retrieves and converts RGB colors for the floor and ceiling. |
| `src/parsing/get_text.c` | Extracts wall texture paths from the configuration file. |
| `src/ray_casting/ray.c` | Implements the core DDA algorithm for ray-casting. |
| `src/ray_casting/wall_display.c` | Calculates wall dimensions and renders pixel columns. |
| `src/events/events.c` | Manages general keyboard hooks and secure program termination. |
| `src/events/player_movement.c` | Calculates new position vectors and handles smooth movement. |
| `src/events/handler_movement.c` | Implements rotation and translation logic (W, A, S, D). |
| `src/events/change_map.c` | Updates the player's position on the map's internal grid. |
| `src/minimap/minimap.c` | Manages the real-time display of a 2D mini-map. |
| `src/utils/draw_pixels.c` | Utility functions for individual pixel drawing or shapes. |
| `src/utils/error.c` | Centralizes error message management and memory cleanup. |
| `src/utils/hooks.c` | Groups callback functions for MLX-specific events. |
| `src/utils/utils1.c` | Miscellaneous utility functions (length calculations, key conversions). |

## Compilation and Execution

### Prerequisites
The project requires `X11` and `Xext` libraries, as well as the `MiniLibX` (provided in the `minilibx-linux` directory).

### Compilation
To compile the project, use the following command:
```bash
make
```

### Execution
Run the program by providing a valid map file as a parameter:
```bash
./cub3D maps/tunnel.cub
```

### Controls
- **W / A / S / D**: Movement (Forward / Left / Backward / Right).
- **Left / Right Arrows**: View rotation.
- **ESC**: Close the program.
