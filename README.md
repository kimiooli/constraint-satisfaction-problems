# Constraint Satisfaction Problems

Results below come from the supplied notebook outputs. They have not been independently reproduced.

How does the structure of a constraint graph affect the work needed to find a feasible assignment? The examples range from assigning wireless channels to scheduling robots and building timetables.

## Solver guide

- **Backtracking** — compare variable and value ordering on the same wireless instance.
- **Propagation** — inspect domain reductions from forward checking and AC-3.
- **Graph structure** — explore connected components, tree solving, cutset conditioning and tree decomposition.
- **Local search** — apply min-conflicts with restarts to larger instances.

## Recorded example

The final dungeon experiment reports a feasible assignment with min-conflicts. This is one successful run. Use the benchmark cells to compare solver effort across instances, since timing alone depends on the machine.

## Run locally

[Open the notebook](constraint_satisfaction.ipynb) · Python 3.11 suggested

From the repository root, create a virtual environment and activate it. In Windows Command Prompt:

```bat
python -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r requirements.txt
python -m jupyter lab constraint_satisfaction.ipynb
```

On macOS or Linux, use `python3 -m venv .venv` and `source .venv/bin/activate`, then run the last two commands. Select the environment's Python kernel. Restart the kernel and run the cells in order.

## Academic context

Artificial Intelligence (CE417), Sharif University of Technology. This notebook includes course-provided instructions and scaffolding. The dependency list reflects imports, not a tested environment lockfile.
