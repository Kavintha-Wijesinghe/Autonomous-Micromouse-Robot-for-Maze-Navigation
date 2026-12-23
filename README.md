# Autonomous Micromouse Robot | Maze Navigation

**Robotics software and autonomous navigation portfolio**

A C++ project centered on maze exploration, flood-fill path planning and simulated robot navigation. The main implementation maintains a map of detected walls, calculates cell costs, selects accessible routes and updates its path as new maze information becomes available.

## Project focus

- Flood-fill path planning and cost propagation.
- Maze exploration and shortest-path reasoning.
- Grid-based cell and wall representation.
- Graph-based navigation and movement control.
- Simulator integration for evaluating navigation logic.

## Navigation workflow

```mermaid
flowchart TD
    A[Read simulated wall sensors] --> B[Update maze representation]
    B --> C[Recalculate flood-fill costs]
    C --> D[Select accessible neighboring cell]
    D --> E[Execute move or turn]
    E --> F{Goal reached?}
    F -->|No| A
    F -->|Yes| G[Explore remaining cells and plan route]
```

## Repository guide

| Module | Purpose |
| --- | --- |
| [Main.cpp](Flood%20Fill%20Simulation/Main.cpp) | Exploration, cost updates and navigation |
| [Cell.h](Flood%20Fill%20Simulation/Cell.h) | Maze cell and wall representation |
| [Maze.h](Flood%20Fill%20Simulation/Maze.h) | Maze data structures |
| [MazeGraph.h](Flood%20Fill%20Simulation/MazeGraph.h) | Graph-based representation |
| [API.cpp](Flood%20Fill%20Simulation/API.cpp) | Simulator communication |
| [Flood-fill simulation](Flood%20Fill%20Simulation) | Main C++ source and build configuration |

## Getting started

Install a C++ compiler and CMake 3.20 or later, then configure the Micromouse simulator according to the [setup instructions](Flood%20Fill%20Simulation/README.md). The current build configuration uses C++11. On case-sensitive systems, ensure the CMake source filename matches the tracked `Main.cpp`. Build and simulator integration have not been retested in this documentation update.

## Supporting reference materials

The repository also includes Altium controller and power supply files for hardware reference and engineering study. These are supporting reference designs rather than independently authored hardware deliverables.

- [Controller schematic and PCB references](mms/mms-python-master/piccolaAltium)
- [Power supply schematic and PCB references](mms/mms-python-master/piccolaPowerSupply)
- [Supporting resources, original sources and acknowledgements](ACKNOWLEDGEMENTS.md)

## Scope

The portfolio focuses on maze-navigation software, autonomous planning and simulation. Physical robot performance, competition participation and hardware validation are not claimed. See the [acknowledgements](ACKNOWLEDGEMENTS.md) for upstream dependencies and hardware provenance.
