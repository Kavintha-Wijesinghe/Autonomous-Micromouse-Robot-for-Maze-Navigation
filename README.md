# Autonomous Micromouse | Maze Navigation & Flood Fill

A C++ maze-solving project demonstrating autonomous navigation logic in a Micromouse simulator. The implementation records sensed walls, updates flood-fill costs, explores cells and uses the resulting map for routing.

## Algorithm overview

```mermaid
flowchart TD
    A[Simulator wall readings] --> B[Update maze cell map]
    B --> C[Recalculate flood-fill costs]
    C --> D[Choose accessible neighbor]
    D --> E[Move or turn]
    E --> F{Goal reached}
    F -->|No| A
    F -->|Yes| G[Explore remaining cells and plan route]
```

## Source files

| File | Role |
| --- | --- |
| [Main.cpp](Flood%20Fill%20Simulation/Main.cpp) | Exploration, cost updates and navigation |
| [Cell.h](Flood%20Fill%20Simulation/Cell.h) | Cell representation |
| [Maze.h](Flood%20Fill%20Simulation/Maze.h) | Maze data structures |
| [MazeGraph.h](Flood%20Fill%20Simulation/MazeGraph.h) | Graph representation |
| [API.cpp](Flood%20Fill%20Simulation/API.cpp) | Simulator communication |
| [Simulator setup](Flood%20Fill%20Simulation/README.md) | Original setup and upstream acknowledgments |

## Getting started

Clone this repository, install a C++ compiler and the [Micromouse simulator](https://github.com/mackorone/mms), then configure the simulator to use the source folder and your build/run commands. See the original simulator setup linked above.

The CMake configuration requires CMake 3.20 and C++11. It currently references lowercase `main.cpp` while the tracked file is `Main.cpp`; correct that filename locally when building on case-sensitive systems. Build and simulator integration have not been retested.

## Scope

This portfolio project demonstrates algorithm design, graph-based navigation and simulated robotics. Physical robot performance, competition results and hardware validation are not claimed. Existing code and upstream license are preserved.
