# Coulomb Force Simulation

A physics simulation that visualizes Coulomb's law in action. This program animates charged particles interacting with each other through electrostatic forces.

## Overview

This is an interactive visualization of **Coulomb's law**, which describes the electrostatic force between electrically charged particles. The simulation shows:

- **500 charged particles** bouncing around a window
- **Red particles** represent positive charges (+1)
- **Blue particles** represent negative charges (-1)
- Particles are attracted to opposite charges and repelled by like charges
- Particles bounce off the window walls with physics-based collision

## Screenshot

![Coulomb Force Simulation](2026-01-31-125623_911x608_scrot.png)

## Features

- Real-time physics simulation using Coulomb's law
- Smooth particle rendering and animation
- Wall collision detection and bouncing
- Random initial charge distribution (~10% positive, ~90% negative)
- Velocity damping for realistic motion

## Physics

The electrostatic force between two charges is calculated using Coulomb's law:

$$F = k \cdot \frac{q_1 \cdot q_2}{r^2}$$

Where:

- `F` is the force magnitude
- `k` is Coulomb's constant (set to 20000 in this simulation)
- `q₁` and `q₂` are the charges (-1 or +1)
- `r` is the distance between charges

## Requirements

- [Raylib](https://www.raylib.com/) - Graphics library for rendering
- C++ compiler (g++, clang, etc.)

## Compilation And Running

```bash
g++ -o charges charges.cpp -lraylib -lGL -lm -lpthread -ldl -lrt -lX11 && ./charges

```

The window will open showing the animated simulation. Close the window to exit.

## Technical Details

### Configuration Constants

- `WIDTH` (900) - Window width in pixels
- `HEIGHT` (600) - Window height in pixels
- `FPS` (60) - Target frames per second
- `NUM_CHARGES` (500) - Number of particles in simulation
- `Speed` (5) - Initial velocity range
- `F` (20000) - Coulomb constant
- `Radius` (6) - Particle radius

### Main Functions

- `InitCharges()` - Initialize particles with random positions, velocities, and charges
- `ComputeForces()` - Calculate electrostatic forces between all particle pairs
- `UpdateCharges()` - Update velocities and positions based on forces
- `DrawCharges()` - Render particles to the screen
- `CollideWalls()` - Handle particle-wall collisions
- `ResetForces()` - Clear force accumulators each frame

## License

Feel free to modify and use as needed!
