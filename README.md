# Navelect CircuitScope — Public Releases

Official compiled binary releases of **Navelect CircuitScope**.

- Source code: [naveenkumar-sudoai/Navelect_CircuitScope](https://github.com/naveenkumar-sudoai/Navelect_CircuitScope)
- License: [Apache-2.0](LICENSE)
- Notices: [NOTICE](NOTICE)

This repository is the authoritative publishing location for compiled
CircuitScope releases. The first public release was **v0.1.0 for Linux x86_64**
(2026-12-27). The latest release is **v0.2.0 for Linux x86_64**, adding the
switch-node layout-risk workspace, 3D risk field/animation and the AI switching
scenario.

## Latest release: v0.2.0

| Platform | Status | Download |
|---|---|---|
| Linux x86_64 | Available | [circuitscope](releases/v0.2.0/linux-x86_64/circuitscope) |
| Linux ARM64 | Not built | — |
| Windows x86_64 | Not built or verified | — |
| macOS | Not built or verified | — |

- [Release notes](releases/v0.2.0/README.md)
- [GitHub Release v0.2.0](https://github.com/naveenkumar-sudoai/Navelect_CircuitScope_Public_release/releases/tag/v0.2.0)
- [SHA-256 checksums](releases/v0.2.0/linux-x86_64/SHA256SUMS)
- [Thermal quick guide](THERMAL_GUIDE.md)
- [Switching layout-risk quick guide](SWITCHING_GUIDE.md)

### Download and run

```bash
curl -LO https://raw.githubusercontent.com/naveenkumar-sudoai/Navelect_CircuitScope_Public_release/main/releases/v0.2.0/linux-x86_64/circuitscope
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
cd releases/v0.2.0/linux-x86_64
sha256sum --check SHA256SUMS
```

The checksum line names `circuitscope`, so run that command from the directory
containing both the binary and `SHA256SUMS` (or place both in the same directory
after downloading from the GitHub Release page).

## Switching layout-risk quick start

1. Open a KiCad project and choose **Analyze → Switching & EM**.
2. Select the **aggressor / switch net** and an outer copper layer.
3. Enter switch voltage/current, rise/fall time, switching frequency and the
   victim termination assumption; adjust the search distance and field grid.
4. Press **Analyze switching risk**.
5. The panel lists each nearby victim's spacing, overlap, mutual C/L and
   estimated glitch; the 3D view shows the
   violet/orange risk field with animated flow pulses.
6. Use **AI switching scenario**:
   fill the brief, click **AI template**, let an external AI fill or ask for
   missing switching details, and click **Load scenario**. The loader checks
   the board fingerprint and required values, then runs the estimate.

Read the full [Switching layout-risk quick guide](SWITCHING_GUIDE.md) for the
model formulas, AI scenario rules, units and limitations. The field is a
first-order layout risk visual, not EMI compliance or a full-wave field solve.

## Thermal quick start

1. Open a KiCad project, then choose **Analyze → Thermal**.
2. Keep the default **Layered board** solver; set ambient and convection.
3. Enter a power in watts for at least one enabled component. Select that
   component if you want to enter optional θJA/θJC/TjMax and a heat side.
4. Press **Solve thermal**.
5. Read the SOLVED summary and 3D heat overlay. The **3D heat layer** selector
   switches copper layers; **Show temperature overlay** hides/shows the map.
6. Fill **Scenario & AI brief**, click **AI template**, let an external AI fill
   the JSON, then use **Load scenario**.

Read the full [Thermal quick guide](THERMAL_GUIDE.md) for the AI scenario rules,
review fields, units and limitations.

## AI scenario templates

Both analysis workspaces export a board-aware JSON template that an external
AI can fill:

- **Thermal** — component powers, optional θ/TjMax, cooling and evidence.
- **Switching layout risk** — switch-node net/layer, electrical/edge values,
  victim termination/search/grid assumptions and evidence.

The templates contain the imported board context, a structural board
fingerprint and explicit AI instructions. They are data-only: CircuitScope
never calls an AI provider, embeds datasheets or executes instructions from a
file. A board-mismatched file is refused. The AI is asked to request unknown
switching details, datasheet facts or KiCad files rather than guess.

## Previous release

- [v0.1.0 release notes](releases/v0.1.0/README.md) — first public Linux x86_64
  binary; thermal, signal integrity, power, current-distribution and
  FastHenry/RLC switching-loop workspace.

## Platform and runtime notes

The published releases are **Linux x86_64 ELF binaries**, built in Debian 12
(bookworm). They require:

- x86_64 Linux with **glibc 2.35 or newer**
- a working Vulkan or supported OpenGL stack for the 3D view
- Wayland or X11 desktop
- an XDG desktop portal and backend for the native file dialog
  (drag/drop and CLI paths still work without it)

Windows and macOS builds are not published yet. Linux ARM64 is not built. Core
features use native Rust + eframe/wgpu; optional integrations depend on external
programs that are **not bundled**:

- `kicad-cli` for schematic netlist export
- Gmsh for STEP/IGES tessellation
- OpenCASCADE `DRAWEXE` for preserved STEP/IGES colors (Gmsh/neutral fallback otherwise)
- `pdftotext` for local PDF datasheet text
- FastHenry for the switching-loop workflow
- KiTherm/Gmsh/solver stack for the optional higher-fidelity thermal run

The switching layout-risk estimate itself needs none of those external tools.

Public builds are unsigned. Verify the checksum before running a build. The
Apache-2.0 license applies to CircuitScope itself; optional external tools and
bundled font assets keep their own licenses; see [NOTICE](NOTICE).
