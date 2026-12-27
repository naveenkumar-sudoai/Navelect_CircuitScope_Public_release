# Navelect CircuitScope — Public Releases

Official compiled binary releases of **Navelect CircuitScope**.

- Source code: [naveenkumar-sudoai/Navelect_CircuitScope](https://github.com/naveenkumar-sudoai/Navelect_CircuitScope)
- License: [Apache-2.0](LICENSE)
- Notices: [NOTICE](NOTICE)

This repository is the authoritative publishing location for compiled
CircuitScope releases. The first public release is **v0.1.0 for Linux x86_64**
(2026-12-27).

## Latest release: v0.1.0

| Platform | Status | Download |
|---|---|---|
| Linux x86_64 | Available | [circuitscope](releases/v0.1.0/linux-x86_64/circuitscope) |
| Linux ARM64 | Not built | — |
| Windows x86_64 | Not built or verified | — |
| macOS | Not built or verified | — |

- [Release notes](releases/v0.1.0/README.md)
- [GitHub Release v0.1.0](https://github.com/naveenkumar-sudoai/Navelect_CircuitScope_Public_release/releases/tag/v0.1.0)
- [SHA-256 checksums](releases/v0.1.0/linux-x86_64/SHA256SUMS)
- [Thermal quick guide](THERMAL_GUIDE.md)

### Download and run

```bash
curl -LO https://raw.githubusercontent.com/naveenkumar-sudoai/Navelect_CircuitScope_Public_release/main/releases/v0.1.0/linux-x86_64/circuitscope
chmod +x circuitscope
./circuitscope /path/to/project.kicad_pro
```

Or install it for the current user:

```bash
install -Dm755 circuitscope "$HOME/.local/bin/circuitscope"
```

You can also open a `.kicad_pcb` file or a project folder containing the KiCad
project directly.

Verify the download with:

```bash
cd releases/v0.1.0/linux-x86_64
sha256sum --check SHA256SUMS
```

The checksum line names `circuitscope`, so run that command from the directory
containing both the binary and `SHA256SUMS` (or place both in the same directory
after downloading from the GitHub Release page).

## Thermal quick start

1. Open a KiCad project, then choose **Analyze → Thermal**.
2. Keep the default **Layered board** solver; set ambient and convection.
3. Enter a power in watts for at least one enabled component. Select that
   component if you want to enter optional θJA/θJC/TjMax and a heat side.
4. Press **Solve thermal**.
5. Read the SOLVED summary and 3D heat overlay. The **3D heat layer** selector
   switches copper layers; **Show temperature overlay** hides/shows the map.
6. Fill **Scenario & AI brief**, click **AI template**, let an external AI fill
   the JSON, then use **Load scenario**. Loaded powers populate the manual
   fields and the review panel lists the live inputs.

Read the full [Thermal quick guide](THERMAL_GUIDE.md) for the AI scenario rules,
review fields, units and limitations.

## Platform and runtime notes

This first release is a **Linux x86_64 ELF binary**, built in Debian 12
(bookworm). It requires:

- x86_64 Linux with **glibc 2.35 or newer**
- a working Vulkan or supported OpenGL stack for the 3D view
- Wayland or X11 desktop
- an XDG desktop portal and backend for the native file dialog
  (drag/drop and CLI paths still work without it)

Windows and macOS builds are not published yet. Core features use native
Rust + eframe/wgpu; optional integrations depend on external programs that are
**not bundled**:

- `kicad-cli` for schematic netlist export
- Gmsh for STEP/IGES tessellation
- OpenCASCADE `DRAWEXE` for preserved STEP/IGES colors (Gmsh/neutral fallback otherwise)
- `pdftotext` for local PDF datasheet text
- FastHenry for the switching-loop workflow
- KiTherm/Gmsh/solver stack for the optional higher-fidelity thermal run

The first public build is unsigned. Verify the checksum before running it.
The Apache-2.0 license applies to CircuitScope itself; optional external tools
and bundled font assets keep their own licenses; see [NOTICE](NOTICE).
