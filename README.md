# Micromouse Simulator

**[▶ Open version 2](https://YOUR-USERNAME.github.io/micromouse-simulator/v2.html)**

**[▶ Open version 1](https://YOUR-USERNAME.github.io/micromouse-simulator/v1.html)**

A browser simulation that shows how a micromouse solves a maze.
**It is only a simulation.** It is not firmware for a real robot, and its physics is simplified.

## Files
- `v2.html`: version 2, with a 3D maze and an explanation of how it works
- `v1.html`: version 1, the original three-attempt simulator

## How to run
Open `v2.html` in a modern browser. An internet connection is needed to load the 3D library and fonts.

## The three tries (version 2)
1. **Explore:** drive to the goal, then return to the start while exploring more.
2. **Shortest path:** follow the best route found.
3. **Speed run:** drive that route at full speed, with 45° diagonals.

## Limitations
No wheel slip or motor model. Wall correction is a simplified idea, not a real controller.
