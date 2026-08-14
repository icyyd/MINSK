# MINSK

A Java Swing mathematics toolkit created by a Concordia University SOEN 6611 team to explore correctness, complexity, coupling, and maintainability. It solves quadratic and cubic equations, checks primality, and includes a source-level coupling-factor analyzer.

## What it demonstrates

- Numerical algorithms for real and complex polynomial roots
- An optimized `6k ± 1` primality test
- Custom power, root, and trigonometric helper functions
- Desktop UI development with Java Swing
- Static source inspection for a project-level coupling metric
- Team-based software measurement and refactoring work

## Technology

- Java 8+
- Swing/AWT
- Java NIO file traversal
- No external dependencies

## Run the calculator

```bash
mkdir -p out
javac -d out src/minskg/*.java src/minskg/gui/MainGUI.java
java -cp out minskg.gui.MainGUI
```

Choose primality, quadratic, or cubic mode in the desktop interface and enter the requested coefficients.

## Run the coupling analyzer

```bash
javac -d out src/CouplingFactor.java
java -cp out CouplingFactor
```

At the prompt, enter a source directory. The analyzer discovers Java files, estimates class-to-class references, and reports `c / (n² - n)`.

## Repository structure

```text
src/
├── minskg/
│   ├── Quadratic.java       # Quadratic roots and coefficient property
│   ├── Cubic.java           # Cubic roots and coefficient property
│   ├── Prime.java           # Primality test
│   ├── MathFn.java          # Numerical helpers
│   ├── TrigonometricFn.java # Series-based trigonometric helpers
│   └── gui/MainGUI.java     # Swing calculator interface
└── CouplingFactor.java      # Source-level coupling estimator
```

See [docs/SOLUTION.md](docs/SOLUTION.md) for algorithm details, measurement assumptions, and limitations.

## Project status

This is a preserved 2015 team coursework project. The algorithms and metric tool are educational implementations, not substitutes for validated numerical libraries or parser-based static-analysis tools.

## Team and provenance

This repository is a fork of the team repository and retains its complete Git history. The project credits Nuttakit Phichitsakuldes, Ronak Ramanlal Prajapati, Pratyusha Prathikantham, Syed Ashfaque Uddin Priom, Golnoush Rahimzadeh, Dhanvin Raval, and Kumaran Ayyappan Ravi. Individual contributions are represented by the commit history.

Licensed under the [MIT License](LICENSE).
