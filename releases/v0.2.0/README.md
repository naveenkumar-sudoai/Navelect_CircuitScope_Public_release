# Navelect CircuitScope v0.2.0

**Switch-node layout risk, 3D risk field and AI switching scenario — Linux x86_64 (2026-12-27).**

## Download

- Binary: [linux-x86_64/circuitscope](linux-x86_64/circuitscope)
- Checksums: [linux-x86_64/SHA256SUMS](linux-x86_64/SHA256SUMS)
- Switching layout-risk guide: [SWITCHING_GUIDE.md](../../SWITCHING_GUIDE.md)
- Thermal quick guide: [THERMAL_GUIDE.md](../../THERMAL_GUIDE.md)

## New in v0.2.0

- **Switch-node layout risk** in the Switching & EM workspace. Select the
  switch-node/aggressor net and an outer layer, enter switch voltage/current,
  rise/fall time, switching frequency and the victim termination assumption,
  then analyze nearby victim nets from the actual board copper.
- Per-victim numeric results: edge spacing, parallel overlap, mutual
  capacitance/inductance, capacitive/inductive contributions and a first-order
  estimated glitch. The switch-node net also reports routed length, track
  copper area, via count, trace partial inductance and `L·di/dt`.
- **3D risk field**: a violet/orange field scaled to the peak victim estimate
  with animated signal pulses, peak legend and a **Show 3D field** toggle.
  This is a visual risk potential, not an EMI-compliance or full-wave field
  solution.
- **AI switching scenario**: export a board-aware JSON template with net and
  component context, instructions and a structural board fingerprint. The
  template leaves required switching values null so the external AI must ask
  for missing voltage/current/edge rates/frequency or KiCad/datasheet files.
  Loading validates the file, refuses a mismatched board and auto-runs the
  analysis. Save scenario writes the filled case.
- CLI: `--load-switching-scenario`, `--write-switching-ai-template`,
  `--switching-aggressor` and `--switching-layer`.
- The Markdown report includes the switch-node layout-risk inputs, top victim
  estimates, switch-trace `L·di/dt`, assumptions and warnings.

## Also included from v0.1.0

- KiCad 6/8/9/10 board import and structural validation, schematic/BOM data,
  KiCad netlist connectivity through optional `kicad-cli`, and 2D/3D board
  inspection.
- Real STEP/STP/IGES/STL component models with whole-folder resolution. STEP
  and IGES per-vertex colours are displayed when OpenCASCADE `DRAWEXE` is
  available; Gmsh/neutral material is the fallback.
- Manual layered thermal bench with AI-authorable thermal scenarios, 3D heat
  overlay, power/current analysis, first-order signal integrity and
  coupled-microstrip modal estimation, FastHenry/RLC switching workspace,
  Revision Lab, local datasheet extractor and Markdown reports.

## Build and verification

- 200 workspace tests passed; formatting and Clippy checks were clean at the
  release snapshot.
- Built on Debian 12 (bookworm), Rust 1.100.1, from source commit `e3bf700`
  (tag `v0.2.0`).
- x86_64 Linux, glibc 2.35 or newer.
- Vulkan or supported OpenGL stack for 3D; Wayland/X11.
- Optional external tools are not bundled. The switching risk estimate itself
  needs no external tool. See the repository README.

## Known limits

- v0.2.0 is released for Linux x86_64 only. Windows, macOS and Linux ARM64
  binaries are not available.
- The binary is unsigned; verify the SHA-256 checksum.
- The switching layout-risk model is first-order: outer-layer parallel
  microstrip pairs, uniform nearest-spacing geometry, average width,
  zero-thickness metal, one aggressor, an assumed victim termination and
  worst-case additive capacitive+inductive coupling. Vias, zones, crossings,
  multiple aggressors, reference-plane splits, full-wave fields, complete
  power-loop extraction, switching loss and EMI compliance are not modeled.
- The 3D risk field is a blurred visualization scaled from the calculated
  victim estimates, not an independent electromagnetic solver result.
- Thermal, SI, PI and switching models are first-order engineering estimates,
  not package/CFD/full-wave or manufacturing sign-off.
- External tools can be absent; features report readiness/fallback rather than
  inventing results.
- STEP/IGES textures, UV maps and STEP material parameters are not imported.

## License

Apache License 2.0. See the repository [LICENSE](../../LICENSE) and
[NOTICE](../../NOTICE).
