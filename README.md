# Maze Maker

Generates a random 100 by 100 maze, finds the shortest route through it and draws both in a window.

![A generated maze with its solution drawn in green](docs/screenshot.png)

## Run it

You need Python 3.

```sh
git clone https://github.com/TobyKillen/maze-maker.git
cd maze-maker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

On Windows, use `.venv\Scripts\activate` instead of the `source` line.

Each run makes a new maze. The route from start to end is drawn in green. Close the window to quit.

To change the size, edit `MG(100, 100)` in `main.py`. Use even numbers: with odd ones, the end is walled off.

## How it works

| File | What it does |
| --- | --- |
| `modules/maze_generator.py` | Carves the maze with iterative backtracking |
| `modules/maze_solver.py` | Finds the shortest route with A* search and a Manhattan distance estimate |
| `modules/user_interface.py` | Draws the result with [Pygame](https://www.pygame.org) |
| `main.py` | Runs the three steps in order |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md) and the [security policy](SECURITY.md).

## Licence

[MIT](LICENSE)
