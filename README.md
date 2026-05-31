# NanoTekSpice

A **digital logic circuit simulator** written in **C++**. It reads a textual description of an electronic circuit (`.nts` file), wires the components together, and simulates the propagation of signals tick by tick — much like a miniature SPICE for digital electronics.

## Features

- **Component-based design** — every part is a polymorphic component behind a common interface (`IComponent`), built from abstract bases (`AComponent`, `AGate`, `ASpecial`) and produced by a **factory**
- **Tri-state logic** — pins carry `TRUE`, `FALSE` or `UNDEFINED`, matching real digital behaviour before signals settle
- **Tick-based simulation** — components are evaluated per simulation tick with memoization, which cleanly handles **feedback loops** (e.g. flip-flops) without infinite recursion
- **Rich component library:**
  - **Logic gates** — AND, OR, XOR, NOT (and their 4000-series equivalents: 4001, 4011, 4030, 4069, 4071, 4081…)
  - **Elementary** — input, output, clock, true/false generators, logger
  - **Advanced ICs** — 4008 (adder), 4013 (D flip-flop), 4017 (decade counter), 4040, 4094 (shift register), 4512/4514 (multiplexers/decoders), 4801 (RAM), 2716 (ROM)…
- **Interactive shell** — load a circuit then drive it with `display`, `simulate`, `loop`, set input values, etc.
- **Tested & CI** — unit tests for gates, elementary and advanced components, with GitHub Actions

## Build

Requires CMake and a C++ compiler.

```bash
cmake -B build
cmake --build build
```

Produces the `nanotekspice` binary.

## Usage

```bash
./nanotekspice <circuit.nts>
```

A `.nts` file declares the chipset (components) and their links. Once loaded, type commands in the shell:

- `display` — print the value of every output
- `simulate` — run one simulation tick
- `loop` — simulate continuously
- `<input>=<value>` — set an input pin
- `exit`

## Credits

Team project realized as part of the Epitech curriculum — **OOP** module.

- Nielsen Combe-Bracciale
- Mathys Aberkane
