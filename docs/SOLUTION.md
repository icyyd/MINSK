# Solution documentation

## Problem

The team needed to deliver mathematical functions while evaluating software-engineering properties such as cyclomatic complexity and coupling. The result combines a small end-user calculator with an experimental metric tool that inspects Java source.

## Architecture

The project has three layers:

1. `MainGUI` collects input, selects an operation, and displays results.
2. `Prime`, `Quadratic`, and `Cubic` implement the domain operations.
3. `MathFn` and `TrigonometricFn` provide reusable numerical primitives.

`CouplingFactor` is a separate command-line utility. It walks a directory, identifies Java source files, searches for method/class references, and calculates a normalized coupling value.

## Algorithms

### Primality

`Prime.isPrime` rejects values below two, handles two and three directly, eliminates multiples of two and three, then tests possible factors of the form `6k ± 1` up to the square root. Its time complexity is `O(√n)` and its space complexity is `O(1)`.

### Quadratic roots

`Quadratic` stores three coefficients and evaluates the discriminant. The returned roots may be real or represented as strings containing imaginary terms. The class also evaluates a course-specific property: whether the sum of absolute coefficients is prime.

### Cubic roots

`Cubic` uses a closed-form method and branches among three cases:

- one real root plus a complex-conjugate pair;
- three equal real roots;
- three distinct real roots.

It also checks a course-specific property based on whether the sum of absolute coefficients is an odd composite number.

### Coupling factor

The analyzer counts Java files as classes (`n`) and class-name references across files as directed couplings (`c`). It reports:

```text
CF = c / (n² - n)
```

The denominator represents the maximum number of directed relationships among `n` classes without self-coupling.

## Key decisions

- **Custom numerical helpers:** Implementing roots and trigonometric functions exposed algorithmic complexity for the measurement exercise.
- **Swing UI:** A desktop interface kept delivery self-contained and dependency-free.
- **Normalized coupling metric:** A value between low and high interdependence is easier to compare across projects of different sizes.
- **Source scanning:** Regular expressions and text matching kept the analyzer small enough for coursework.

## Limitations

- Floating-point equality checks can be unstable around zero.
- Degenerate equations, invalid leading coefficients, overflow, and precision are not comprehensively handled.
- The coupling analyzer is not a Java parser. Comments, strings, duplicate class names, nested classes, and formatting can produce incorrect counts.
- The GUI mixes presentation and orchestration logic and has no automated tests.

## Recommended modernization

1. Use a tested numerical library or add error bounds and edge-case tests.
2. Return structured real/complex root values instead of formatted strings.
3. Replace source regexes with a Java parser and a symbol-resolution pass.
4. Separate UI, use cases, and domain functions.
5. Add JUnit parameterized tests and a reproducible Gradle build.

## Validation

The documented commands target a standard Java 8+ JDK. Compilation was not executed during the documentation cleanup because the audit environment did not have a JDK installed. The Swing UI also requires a graphical environment; the coupling analyzer runs in a terminal.
