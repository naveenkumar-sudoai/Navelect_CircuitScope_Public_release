# Navelect CircuitScope v0.1.0

**First public release — Linux x86_64 (2026-12-27).**

## Download

- Binary: [linux-x86_64/circuitscope](linux-x86_64/circuitscope)
- Checksums: [linux-x86_64/SHA256SUMS](linux-x86_64/SHA256SUMS)
- Thermal user guide: [THERMAL_GUIDE.md](../../THERMAL_GUIDE.md)

## What is in this release

- KiCad 6/8/9/10 board import and structural validation, schematic/BOM data,
  KiCad netlist connectivity through optional `kicad-cli`, and 2D/3D board
  inspection.
- Real STEP/STP/IGES/STL component models with whole-folder resolution. STEP
  and IGES per-vertex colours are displayed when OpenCASCADE `DRAWEXE` is
  available; Gmsh/neutral material is the fallback.
- Manual layered thermal bench with power, DNP/enable, optional θJA/θJC/TjMax,
  environment/cooling, stackup overrides and a 3D heat overlay. While the
  overlay is active, normal board copper/pads/silkscreen are replaced by the
  heat map and component bodies are drawn on top with heat shading.
- AI-authorable thermal scenario v2: template export with board context and
  instructions, reference-keyed inputs, board fingerprint protection, evidence,
  assumptions, questions, live loaded-input review and browser/CLI file loading.
- First-order signal integrity, coupled-microstrip modal estimate, first-order
  line loss, power-project analysis and loss-to-thermal handoff, DC current
  distribution, RLC/FastHenry switching workspace, Revision Lab and Markdown
  report export.
- Local PDF datasheet text extraction through optional Poppler `pdftotext`.
- 193 workspace tests passed; formatting and Clippy clean at the release
  snapshot.

## Build/runtime

- Built on Debian 12 (bookworm), Rust 1.100.1, from source commit
  `aef3f4f` (tag `v0.1.0`).
- x86_64 Linux, glibc 2.35 or newer.
- Vulkan or supported OpenGL stack for 3D; Wayland/X11.
- Optional external tools are not bundled. See the repository README.

## Known limits

- v0.1.0 is released for Linux x86_64 only. Windows, macOS and Linux ARM64
  binaries are not available.
- The binary is unsigned; verify the SHA-256 checksum.
- First-party thermal/SI/PI/switching models are first-order engineering
  estimates, not package/CFD/full-wave or manufacturing sign-off.
- External tools can be absent; features report readiness/fallback rather than
  inventing results.
- STEP/IGES textures, UV maps and STEP material parameters are not imported.

## License

Apache License 2.0. See the repository [LICENSE](../../LICENSE) and
[NOTICE](../../NOTICE).
