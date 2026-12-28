# Navelect CircuitScope v0.3.1

**High-intensity translucent 3D thermal overlay and pointer temperature tooltip — Linux x86_64 (2026-12-28).**

## Download

- Binary: [linux-x86_64/circuitscope](linux-x86_64/circuitscope)
- Checksums: [linux-x86_64/SHA256SUMS](linux-x86_64/SHA256SUMS)
- Thermal quick guide: [THERMAL_GUIDE.md](../../THERMAL_GUIDE.md)

## New in v0.3.1

- **High-intensity translucent 3D thermal overlay**:
  - The 3D thermal field is projected over the normally rendered board copper,
    pads, silkscreen and component bodies instead of replacing their materials.
  - The full cool-violet to hot-yellow thermal range stays visible with a
    high-intensity overlay; transparency keeps board and component detail
    readable.
  - The 3D legend uses the same standard thermal palette; the 2D view keeps its
    standard palette and layer legend.
  - The overlay is drawn in 2D projection over the complete scene, including
    components, with smooth per-vertex colours.
- **Thermal hover temperature tooltip**:
  - Hovering an active cell in the 2D thermal map or 3D thermal view shows a
    compact pointer tooltip with the layer name and temperature.
  - Projected 3D reads are marked, for example `B.Cu (projected) · 82.8 °C`.
  - Uses the same compact hover style as the Power Integrity voltage tooltip.
  - Off-board or inactive cells do not produce a tooltip.
- **Carried forward from v0.3.0**: Power Integrity multi-net/true-transient
  analysis, all-net switching screening, optional openEMS full-wave extraction,
  vendor-SPICE switch profiles, thermal layered solver and AI scenarios,
  switch-node layout risk, signal integrity, power-loss analysis, revision
  review and real STEP/IGES/STL component models.

## Build and verification

- **234 workspace tests passed**; formatting and strict Clippy checks were clean
  at the release snapshot.
- Built on Debian 12 (bookworm), Rust 1.100.1, from source commit `6db4ccf`
  (tag `v0.3.1`).
- Linux x86_64, glibc 2.35 or newer.
- Vulkan or supported OpenGL stack for 3D; Wayland/X11.
- Optional external tools are not bundled: `kicad-cli`, Gmsh, OpenCASCADE
  `DRAWEXE`, `pdftotext`, FastHenry, KiTherm, ngspice and openEMS/CSXCAD are
  needed only for their respective optional workflows.
- Binary SHA-256:
  `7fcfe3cdda52cbfac4eb47f0eeae775d2246b4ad4d62a13d3d123aa1a06f703b`.

## Known limits

- v0.3.1 is released for Linux x86_64 only. Windows, macOS and Linux ARM64
  binaries are not available.
- The binary is unsigned; verify the SHA-256 checksum.
- The 3D thermal overlay is a display projection of the solved layer field.
  It is not a CFD, package or manufacture sign-off model. Cool/transparent
  blending is visual and does not change the thermal equations or results.
- Thermal, SI, PI, switching and openEMS results are engineering estimates, not
  certified sign-off results. External tools may be absent; features report
  readiness or fallback rather than inventing results.
- STEP/IGES textures, UV maps and STEP material parameters are not imported.

## License

Apache License 2.0. See the repository [LICENSE](../../LICENSE) and
[NOTICE](../../NOTICE).
