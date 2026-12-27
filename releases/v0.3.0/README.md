# Navelect CircuitScope v0.3.0

**Power Integrity multi-net/true-transient, all-net switching screening, openEMS full-wave and vendor SPICE — Linux x86_64 (2026-12-28).**

## Download

- Binary: [linux-x86_64/circuitscope](linux-x86_64/circuitscope)
- Checksums: [linux-x86_64/SHA256SUMS](linux-x86_64/SHA256SUMS)
- Power Integrity guide: [POWER_INTEGRITY_GUIDE.md](../../POWER_INTEGRITY_GUIDE.md)
- Switching layout-risk guide: [SWITCHING_GUIDE.md](../../SWITCHING_GUIDE.md)
- Thermal quick guide: [THERMAL_GUIDE.md](../../THERMAL_GUIDE.md)

## New in v0.3.0

- **Power Integrity workspace**:
  - multi-net DC sheet-current solve with one source and multiple load pads per
    net, optional ground-return solve and copper-loss/voltage-drop results;
  - true copper-derived finite-volume R-L-C transient with real load/capacitor
    pad nodes, ground-return R/L, source R/L, distributed plane capacitance and
    a quasi-static AC/skin resistance factor;
  - real per-cell transient voltage frames for the 2D voltage/voltage-drop
    overlay;
  - a cursor tooltip next to the pointer showing absolute voltage and drop over
    traces, pads, vias and pours, plus status-bar hover values;
  - simplified default panel: solve actions, map controls and worst points
    first; Scenario & AI brief, Advanced settings, Transient settings and model
    limits remain available as collapsed headers;
  - optional vendor SPICE switching-load profiles through ngspice: VDMOS
    `.model` and `.subckt` low-side switches (`d g s` / `d g s b` pin order) or
    two-terminal `vdd gnd` switching-load wrappers;
  - AI/manual scenario template and example with board, stackup, nets, parts,
    pads, exact formats and backward-compatible older files;
  - CLI support for `--load-power-scenario PATH` and `--load-power-scenario` in
    the bundled example.
- **Switching & EM**:
  - all-net aggressor screening with automatic dominant aggressor and combined
    victim risk;
  - visible switching AI JSON flow;
  - optional openEMS 3D FDTD outer-layer S-parameter extraction and NF2FF
    far-field output, using an external openEMS/CSXCAD Python environment.
- **Included from v0.2.0**: switch-node layout risk, 3D risk field/animation,
  thermal bench and AI scenarios, FastHenry RLC loop workspace, SI/power/revision
  analysis and KiCad import/2D/3D inspection.

## Build and verification

- **231 workspace tests passed**; formatting and strict Clippy checks were
  clean at the release snapshot.
- Built on Debian 12 (bookworm), Rust 1.100.1, from source commit `8c1ae10`
  (tag `v0.3.0`).
- Linux x86_64, glibc 2.35 or newer.
- Vulkan or supported OpenGL stack for 3D; Wayland/X11.
- Optional external tools are not bundled: `ngspice` is needed for the
  vendor-SPICE switching-load profile, openEMS/CSXCAD Python for full-wave
  extraction, and `kicad-cli`, Gmsh, OpenCASCADE, pdftotext, FastHenry and
  KiTherm for their respective optional workflows.
- Binary SHA-256: `db2b2d793de56f10b169cf71b0166ef3b0f4fc930f9b213920d562dc469c68b5`.

## Known limits

- v0.3.0 is released for Linux x86_64 only. Windows, macOS and Linux ARM64
  binaries are not available.
- The binary is unsigned; verify the SHA-256 checksum.
- Power Integrity loads remain ideal current sources at their reported pads;
  component-internal switching current is approximate unless supplied by a
  manual profile or the optional vendor-SPICE low-side/wrapper run. The board
  transient is still linear and is not a nonlinear board/vendor co-simulation.
  Vendor-SPICE support covers the documented low-side and two-terminal wrapper
  topologies; bridges, high-side/inductive loads and complex control loops need
  a wrapper or externally generated current profile.
- PI AC resistance uses a quasi-static skin-depth factor, not a frequency-domain
  surface-impedance or proximity-effect solve. The current-density overlay
  remains steady; the voltage/voltage-drop overlay uses true transient frames.
- The complex-network ngspice reference is DC; the dynamic complex topology is
  covered by the in-house transient solver and hand KCL checks, not a
  full-wave/field-solver transient.
- The switching layout-risk estimates are first-order and not EMI certification.
  The optional openEMS path is an outer-layer approximation with an ideal
  reference plane; vias, component bodies and real ground-return geometry are
  omitted. Other field solvers remain external/optional.
- Thermal, SI, PI, switching and OpenEMS results are engineering estimates, not
  package/CFD/full-wave manufacture sign-off. External tools may be absent;
  features report readiness/fallback rather than inventing results.
- STEP/IGES textures, UV maps and STEP material parameters are not imported.

## License

Apache License 2.0. See the repository [LICENSE](../../LICENSE) and
[NOTICE](../../NOTICE).
