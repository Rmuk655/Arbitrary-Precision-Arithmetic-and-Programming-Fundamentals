# BigInt Calculator & Programming Fundamentals

A Java arbitrary-precision arithmetic implementation is the flagship project in this repository. Smaller programs in C build systems, OCaml, Linux, shell scripting and Python sit under [`programming-fundamentals/`](programming-fundamentals/).

## Flagship: Arbitrary-Precision Calculator

**[Explore the BigInt Calculator](bigint-calculator/)**

The calculator implements custom arbitrary-precision integer and decimal arithmetic rather than relying on Java's `java.math` arithmetic implementations.

Highlights:
- Arbitrary-precision integer and decimal operations.
- Addition, subtraction, multiplication and division.
- Decimal calculations with 30 digits after the decimal point.
- Division-by-zero handling.
- Command-line interface, runnable JAR and Python wrapper.
- Ant build configuration, Maven descriptor, tests and a [project report](bigint-calculator/report.pdf).

See the [calculator README](bigint-calculator/README.md) for build instructions, usage and implementation details.

## Programming fundamentals

The [`programming-fundamentals/`](programming-fundamentals/) directory groups the smaller programs:

| Area | Directory | Contents |
|---|---|---|
| C linking and build systems | [`c-linking-and-build-systems/`](programming-fundamentals/c-linking-and-build-systems/) | Multi-binary C build, shared headers, modular source files and Make |
| OCaml functional programming | [`ocaml-functional-programming/`](programming-fundamentals/ocaml-functional-programming/) | Recursion, pattern matching, lists, trees, variants, options and exceptions |
| Additional OCaml | [`ocaml-advanced-practice/`](programming-fundamentals/ocaml-advanced-practice/) | List utilities, number theory helpers and Huffman coding |
| Linux command line | [`linux-shell-1/`](programming-fundamentals/linux-shell-1/), [`linux-shell-2/`](programming-fundamentals/linux-shell-2/), [`linux-shell-3/`](programming-fundamentals/linux-shell-3/) | Captured terminal sessions and a directory backup monitor (`backup_monitor.sh`, inotify) |
| Shell scripting | [`linux-shell-scripting/`](programming-fundamentals/linux-shell-scripting/) | File operations, automation, CSV processing and text utilities |
| Python text processing | [`python-text-processing-exercises/`](programming-fundamentals/python-text-processing-exercises/) | File processing, text analysis, sorting and notebook exercises |

## Setup

Ubuntu or WSL with `sudo`. All Python code uses only the standard library, so there is no `requirements.txt`.

```bash
bash setup.sh      # installs gcc/make, OCaml, opam, inotify-tools, gawk, bc, a word list (wamerican), Python 3; builds programming-fundamentals/c-linking-and-build-systems
```

## Build and run

- BigInt calculator: `ant jar`, then `java -jar build/jar/aarithmetic.jar <int|float> <add|sub|mul|div> <a> <b>` (see [bigint-calculator/README.md](bigint-calculator/README.md)).
- C multi-binary build: from `programming-fundamentals/c-linking-and-build-systems/`, `make` builds all targets (`make run_math`, `make run_string`, `make run_data`, `make run_all_ops`, `make clean`; `make DEBUG=1` adds debug flags), per its `Makefile`.

## Limitations

- The calculator does not validate its operands: an empty or non-numeric string is not rejected cleanly (`bigint-calculator/src/main/java/arbitraryarithmetic/BigInteger.java`, constructor).
- Shell, OCaml and Python exercises have no automated tests.

## License

See [LICENSE](LICENSE).
