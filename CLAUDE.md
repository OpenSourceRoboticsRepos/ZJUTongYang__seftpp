# CLAUDE.md

## What it is
Search-based path planner (hybrid A* over x, y, heading and tether homotopy class) for a tethered differential-drive robot whose
tether must stay inside an admissible angle at the robot ("self-entanglement-free", SEF) and under a maximum length (TLA).
C++14, OpenCV only to read the map. HEAD is the code of arXiv 2308.15931; commit `bd8bab4` is the code of the ICRA 2023 paper.

## Layout
- `cpp/src/main.cpp`: three hard-coded cases and `planner_wrapper()` (initial tether from a 4-direction Dijkstra).
- `cpp/src/planner.cpp`: `planner()` (search), `nodeExpansion()` (validity checks: self-crossing, collision, SEF, TLA).
- `cpp/src/sparsity.cpp`: conditions that make the waypoint checks unnecessary. Switch: `USE_IMPROVED_NODE_EXPANSION` in `include/sparsity.h`.
- `cpp/src/map.cpp`: map, obstacle corners, tether shortening (`deformTether`, `straightenATwoSegmentCurve`).
- `cpp/include/case.h`: old experiments, all commented out at HEAD.

## Build and run
HEAD does not build or run as cloned: `CMakeLists.txt` names the deleted `solver.cpp` and omits `sparsity.cpp`, `map.h` lacks
`<cmath>`, the map was deleted (it is in the history, `bd8bab4:cpp/map/original_map.bmp`) and its path is a Windows one.
`docker/build_variants.sh` repairs copies of the sources; tracked files stay unchanged.

## Docker
See the header of `Dockerfile`.
- `docker/bench.cpp`: one cell of Table I, calling the upstream `planner_wrapper()`.
- `docker/run_demo.py`, `docker/table1.csv`: all cells against Table I. `docker/check_path.py`: independent geometry check.
- `docker/run_icra.py`: runs the 2022 version with its own `main()`.

## Known problem
The triangle in `Map::straightenATwoSegmentCurve` is `static`, so it is set only at the first call and the tether becomes a straight line
through obstacles. Table I is reproduced exactly only with this behaviour; `run_demo.py --fixed` runs without it.
