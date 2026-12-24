# Introduction to AI: Lab Solutions

Notebook solutions for the Introduction to AI course labs, covering agent fundamentals and uninformed search with step-by-step visualisations.

## Contents

| Notebook | Topic |
|---|---|
| `Intro_to_Ai_lab_1.ipynb` | Intelligent agents: definition, sensors and actuators, agent and environment diagrams |
| `BFS_Tree_and_Graph_Lab_2 (1).ipynb` | Breadth-First Search on a tree and on a graph, animated step by step |
| `DFS_Tree_and_Graph_Lab_2 (1).ipynb` | Depth-First Search on a tree and on a graph, with a short Python data-structures primer (list, stack, queue) |

## What each notebook contains

- **Lab 1** is a theory notebook: the agent definition and the diagrams that go with it. There is no code to run.
- **Lab 2 (BFS and DFS)** builds a small tree or graph by hand, runs the algorithm on it, then animates the traversal with Matplotlib so the order of expansion is visible instead of only the final path.
- The drawing helpers in the search notebooks only render the result. The algorithm cells are kept separate, so each search can be read on its own.

## Requirements

Python 3.10 or newer.

```bash
pip install jupyter matplotlib
```

## How to run

```bash
git clone https://github.com/MohamedNady235/Introduction-To-AI.git
cd Introduction-To-AI
jupyter notebook
```

Open any notebook and run the cells from top to bottom. The animation cells need the setup cells above them to have run first.

## Author

Mohamed Nady Mousa

- GitHub: [@MohamedNady235](https://github.com/MohamedNady235)
- LinkedIn: [Mohamed Nady Mousa](https://www.linkedin.com/in/mohamed-nady-36449b381/)
