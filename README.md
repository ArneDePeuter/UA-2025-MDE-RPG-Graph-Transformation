# RPG Graph Transformation

Assignment for the Model Driven Engineering course at the University of Antwerp. The same game semantics as the [RPG simulator](https://github.com/ArneDePeuter/UA-2025-MDE-RPG-Simulator), but expressed as prioritised graph transformation rules instead of Python code. Each rule is a left-hand side, a right-hand side and optionally a negative application condition.

The rules are in [`rules`](./rules), and [`rule_runner.py`](./rule_runner.py) runs the simulation.

Built on muMLE, the modelling framework used in the course. Run the scripts from within a muMLE checkout so its packages can be imported.
