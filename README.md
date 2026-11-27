# AeroLine Lab
 
**A design, simulation and algorithm-analysis studio for line-follower and maze-solving robots, in a single HTML file.**
 
AeroLine Lab lets you design a robot car in 3D, tune its PID controller in a physics simulation, and compare six path-finding algorithms on editable mazes and line-follower tracks. It then exports solver code for your own microcontroller board.
 
> Open `aeroline_3d_studio_cad_pid_simulation_maze_algorithm_lab.html` in a modern browser. There is nothing to install or build.
 
---
 
## Contents
 
- [Features](#features)
- [Quick start](#quick-start)
- [The four areas of the app](#the-four-areas-of-the-app)
- [Algorithms](#algorithms)
- [Using it for a real line follower](#using-it-for-a-real-line-follower)
- [Supported boards](#supported-boards)
- [How it was verified](#how-it-was-verified)
- [Limitations](#limitations)
- [Tech stack](#tech-stack)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
---
 
## Features
 
| Area | What you get |
|---|---|
| **CAD Studio** | Parametric 3D robot car (chassis, wheels, sensor bar, battery, electronics) with orbit camera and snapshots |
| **PID Simulation** | Differential-drive physics with motor lag, battery sag, IR noise and wheel slip. Includes a dual oscilloscope (error and slip) and lap timer |
| **Algorithms Lab** | Six algorithms on an editable maze, a live **Algorithm Race**, charts, and a maze or line-follower (LFR) comparison mode |
| **Build Lab** | Track diagnostics, hand-rule exploration, a sandboxed code editor with edge-case tests, a build kit and firmware export |
| **Board code export** | Standalone solver code for every algorithm, with your maze embedded, downloadable per file or as one ZIP |
| **Rendering** | HDR bloom, environment reflections, ACES tone mapping, procedural carbon, floor and tyre-tread textures |
 
---
 
## Quick start
 
1. Download or clone this repository.
2. Open `aeroline_3d_studio_cad_pid_simulation_maze_algorithm_lab.html` in Chrome, Edge or Firefox.
3. Stay online the first time: Three.js and its add-ons load from a CDN.
```bash
git clone https://github.com/<your-username>/aeroline-lab.git
cd aeroline-lab
# open the .html file, or serve it locally:
python -m http.server 8000     # then visit http://localhost:8000
```
 
A local server is optional. It is only needed if your browser blocks something when opening the file directly.
 
---
 
## The four areas of the app
 
### 1. CAD Studio
Design the car in millimetres. Adjust chassis, wheel and component placement with sliders, choose a material style, view the centre of gravity and export a snapshot.
 
### 2. PID Simulation
Run the car on a track. Tune Kp, Ki and Kd while watching the oscilloscope:
- **Cyan trace:** line-position error.
- **Red trace:** wheel slip.
- Disturbance sliders add motor lag, low battery voltage and IR glare or noise, so you can test whether your tuning holds up.
### 3. Algorithms Lab
- **Editor:** draw walls, rough tiles (cost 5), set start and goal, generate perfect mazes, or load LFR track presets (ring with spokes, dumbbell loops, spiral, dead-end comb, city grid and more).
- **Race:** six synchronized canvases search the same maze. A live chart shows frontier size, which is the memory pressure of each algorithm.
- **Charts:** radar profile, bar charts for nodes, time and RAM, per-scenario grouped bars, an edge-case survival grid and a capability matrix.
- **Drive test:** a car model with corner speed limits, battery sag, wall-clearance risk and on-board planning time scaled per microcontroller.
### 4. Build Lab
- **Diagnostics:** counts junctions, dead ends and loops. Flags unreachable goals, wide areas a sensor array cannot follow, and junctions closer than the car is long.
- **Explore run:** left- and right-hand rule simulation with an L/S/R/B turn log, loop detection and turn-string simplification.
- **Code tests:** write or paste your own algorithm. It runs in a Web Worker with a time limit and is checked against a Dijkstra reference on 13 cases.
- **Build kit:** parts list, example pin map, PID tuning steps, fault-code table and a bring-up checklist.
- **Firmware:** an ESP32 or Arduino Nano starter sketch for a line follower.
- **Board code:** per-algorithm solver code for your board.
---
 
## Algorithms
 
| Algorithm | Selection rule | Time | Space | Optimal? | Weighted floors |
|---|---|---|---|---|---|
| **BFS** | Oldest node first (queue) | O(V+E) | O(V) | Yes (unweighted) | No |
| **DFS** | Newest node first (stack) | O(V+E) | O(V) | No | No |
| **Dijkstra** | Lowest cost so far (g) | O((V+E) log V) | O(V) | Yes | Yes |
| **A\*** | Lowest g + h (Manhattan) | O(E log V) worst case | O(V) | Yes (admissible h) | Yes |
| **Greedy best-first** | Lowest h only | O(E log V) | O(V) | No | No |
| **Bidirectional BFS** | Two BFS waves meet | about 2·O(b^(d/2)) | O(V), two maps | Yes (unweighted) | No |
 
All six share one search core, so comparisons use the same data structures and the same measurements: nodes expanded, peak frontier, time and route cost.
 
### Benchmark scenarios
Nine seeded, reproducible scenarios: perfect maze, braided maze (loops), open field, mud band (×5 cost), U-pocket trap, unreachable goal, start next to goal, long serpentine and random clutter.
 
---
 
## Using it for a real line follower
 
A line follower reasons about **junctions**, not grid cells. The lab can collapse corridors into a weighted junction graph, so you can see how much smaller the problem becomes.
 
A typical competition strategy that this tool helps you test:
 
1. **Lap 1 (mapping):** follow the line with PID, and apply the left-hand rule at each junction. Log L, S, R or B.
2. **Simplify:** cancel dead-end detours with these rules.
   | Pattern | Result |
   |---|---|
   | LBR | B |
   | LBS | R |
   | RBL | B |
   | SBL | R |
   | SBS | B |
   | LBL | S |
3. **Lap 2 (fast run):** replay the simplified string at higher speed.
**If your robot has no encoders**, edge lengths are unknown, so Dijkstra and A\* add nothing over the hand rule on a loop-free track. **If your track has loops**, the hand rule can circle forever, and you should store the junction graph and run a shortest-path search instead.
 
---
 
## Supported boards
 
The code generator produces one solver per algorithm, with your current maze embedded, plus a RAM-fit bar for each.
 
| Board | Language | Notes |
|---|---|---|
| Arduino Uno / Nano | C++ (.ino) | 2 KB RAM; grid kept in flash. Heap-based searches may not fit a full-size maze |
| Arduino Mega 2560 | C++ (.ino) | 8 KB RAM |
| STM32 Blue Pill | C++ (.ino) | Arduino core |
| ESP8266 / ESP32 | C++ (.ino) | Plenty of RAM for all six |
| Raspberry Pi Pico | MicroPython | `heapq` used for priority queues |
| Raspberry Pi | Python 3 | Prints an ASCII map of the route |
 
RAM figures use the **measured frontier peak on your maze** (plus a 25% margin) in a model of a typical C implementation with 16-bit ids.
 
---
 
## How it was verified
 
- The generated C++ (ESP32-style and Uno-style) and Python programs were compiled and run against three test mazes: **54 programs in total**. Every route cost matched the JavaScript reference.
- The C++ was built with a mock Arduino header on a desktop compiler, not on real hardware. Always test on your own board.
- The six algorithm templates in the code editor were run in the sandbox and returned valid routes.
---
 
## Limitations
 
Please read these before relying on the numbers.
 
- **Estimates, not measurements.** Microcontroller speed factors (Pi ×8, ESP32 ×60, Uno ×1200) are approximate. Battery, motor and crash-risk models are simplified.
- **Grid model.** The track is a grid of cells. Line gaps, exact junction geometry and sensor-array optics are not simulated.
- **RAM model.** RAM figures follow a typical C implementation. Your compiler, libraries and stack use will differ.
- **Firmware is a starting point.** Check pins, motor directions, sensor polarity and thresholds on the bench.
- **Browser required.** The page needs an internet connection the first time to load Three.js from a CDN.
- **Visuals are untested on every GPU.** If the HDR post-processing fails to load, the app falls back to the basic renderer.
---
 
## Tech stack
 
- **Three.js r160** (OrbitControls, RoomEnvironment, EffectComposer, UnrealBloomPass, OutputPass)
- **Tailwind CSS** via CDN for layout
- **Vanilla JavaScript** (ES modules), Canvas 2D and SVG for charts, Web Workers for sandboxed user code
- A small hand-written ZIP encoder for downloads, with no extra libraries
---
 
## Roadmap
 
Planned work, not yet in the current build:
 
- [ ] Realistic electronics models built from datasheet sizes: ESP32 DevKit (51.4 × 28.5 mm, WROOM-32 module 18 × 25.5 × 3.1 mm), L298N module (43 × 43 × 27 mm) and Orange 360 mAh 2S LiPo (55 × 30 × 8 mm)
- [ ] Fully 3D maze view with the car driving the route
- [ ] Rebuilt sensor array, motor and battery geometry with the same bevelled finish as the chassis
- [ ] Optional import of a `.glb` model for a scanned robot
- [ ] Encoder-based edge-length estimation for the junction graph
---
 
## Contributing
 
Issues and pull requests are welcome. When reporting a bug, please include your browser, your GPU if it is a rendering issue, and the console output.
 
1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-change`.
3. Commit your changes and open a pull request.
---
 
## License
 
Choose a license before publishing (for example MIT) and add a `LICENSE` file.
 
```
Copyright (c) <year> <your name>
```
 
---
 
## Acknowledgements
 
- [Three.js](https://threejs.org/) for the 3D engine and post-processing add-ons.
- Espressif's ESP32-WROOM-32 datasheet and vendor listings for reference part dimensions.
 
