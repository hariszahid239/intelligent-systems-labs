# Lab 1: Grid Path Planning with A* and D* Lite

Intelligent Systems Lab. Robot grid mein start se goal tak shortest path dhoondhna, aur map badalne par path ko dobara plan karna.

## Files
- `astar_dstar_lite.py`: A*, D* Lite, console demo, self-test aur tkinter GUI sab isi file mein hain.

## Requirements
- Python 3 (koi extra library nahi chahiye; GUI ke liye tkinter chahiye).

## How to run
```bash
python astar_dstar_lite.py          # GUI kholta hai
python astar_dstar_lite.py --demo   # console demo
python astar_dstar_lite.py --test   # self-test: D* Lite aur A* ka cost match karta hai
```

## GUI controls
- Left-drag: wall banayein. Right-drag: wall mitayein.
- `A`: A* chalayein. `D`: D* Lite chalayein. `S`: ek step. `Space`: pause/resume.
- `R`: reset. `C`: walls clear.
