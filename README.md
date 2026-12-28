# Navelect CircuitScope — Public Releases

Official compiled binary releases of **Navelect CircuitScope**.

- Source code: [naveenkumar-sudoai/Navelect_CircuitScope](https://github.com/naveenkumar-sudoai/Navelect_CircuitScope)
- License: [Apache-2.0](LICENSE)
- Notices: [NOTICE](NOTICE)

This repository is the authoritative publishing location for compiled
CircuitScope releases. The first public release was **v0.1.0 for Linux x86_64**
(2026-12-27). The latest release is **v0.3.1 for Linux x86_64**, adding a
high-intensity translucent 3D thermal overlay that keeps board detail visible,
plus a pointer temperature tooltip in the 2D and 3D thermal views.

## Latest release: v0.3.1

| Platform | Status | Download |
|---|---|---|
| Linux x86_64 | Available | [circuitscope](releases/v0.3.1/linux-x86_64/circuitscope) |
| Linux ARM64 | Not built | — |
| Windows x86_64 | Not built or verified | — |
| macOS | Not built or verified | — |

- [Release notes](releases/v0.3.1/README.md)
- [GitHub Release v0.3.1](https://github.com/naveenkumar-sudoai/Navelect_CircuitScope_Public_release/releases/tag/v0.3.1)
- [SHA-256 checksums](releases/v0.3.1/linux-x86_64/SHA256SUMS)
- [Power Integrity quick guide](POWER_INTEGRITY_GUIDE.md)
- [Thermal quick guide](THERMAL_GUIDE.md)
- [Switching layout-risk quick guide](SWITCHING_GUIDE.md)

### Download and run

```bash
curl -LO https://raw.githubusercontent.com/naveenkumar-sudoai/Navelect_CircuitScope_Public_release/main/releases/v0.3.1/linux-x86_64/circuitscope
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
cd releases/v0.3.1/linux-x86_64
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
6. Use **Screen all routed nets as aggressors** for first-order worst-case
   screening, or the optional openEMS full-wave path for outer-layer S11/S21
   and NF2FF output (requires an external openEMS/CSXCAD Python environment).
7. Use **AI switching scenario**:
   fill the brief, click **AI template**, let an external AI fill or ask for
   missing switching details, and click **Load scenario**. The loader checks
   the board fingerprint and required values, then runs the estimate.

Read the full [Switching layout-risk quick guide](SWITCHING_GUIDE.md) for the
model formulas, AI scenario rules, units and limitations. The field is a
first-order layout risk visual, not EMI compliance or a full-wave field solve.

## Power Integrity quick start

1. Open a KiCad project and choose **Analyze → Power Integrity**.
2. Click **Solve all power nets**. The default panel puts the solve action,
   overlay map controls and worst voltage points first; **Scenario & AI brief**,
   **Advanced settings** and **Transient settings** are collapsed.
3. Hover colored copper for a cursor tooltip with absolute voltage and drop.
   The status bar repeats the values; traces, pads, vias and pours are supported.
4. For transient work, enable and open **Transient settings**, set source R/L,
   the load current points/pulse, capacitors and optional AC/skin frequency, then
   run the transient. The voltage overlay reads true solved frames.
5. Optional **Vendor SPICE switch** under a load can run a VDMOS/subcircuit
   low-side switch or a `vdd gnd` wrapper through ngspice and feed its generated
   current profile into the transient. The board solve remains linear.
6. Use **Scenario & AI brief** to export or load the PI JSON scenario.

Read the full [Power Integrity guide](POWER_INTEGRITY_GUIDE.md) for the copper
R/L/C estimates, ground-return model, transient/grid controls, vendor-SPICE
fields and limits. The current-density overlay remains steady.

## Thermal quick start

1. Open a KiCad project, then choose **Analyze → Thermal**.
2. Keep the default **Layered board** solver; set ambient and convection.
3. Enter a power in watts for at least one enabled component. Select that
   component if you want to enter optional θJA/θJC/TjMax and a heat side.
4. Press **Solve thermal**.
5. Read the SOLVED summary and 3D heat overlay. The **3D heat layer** selector
   switches copper layers; **Show temperature overlay** hides/shows the map.
6. Hover an active thermal cell in 2D or 3D for a pointer tooltip with the
   layer name and temperature. Projected 3D reads are marked.
7. Fill **Scenario & AI brief**, click **AI template**, let an external AI fill
   the JSON, then use **Load scenario**.

Read the full [Thermal quick guide](THERMAL_GUIDE.md) for the AI scenario rules,
review fields, units and limitations.

## AI scenario templates

Three analysis workspaces export a board-aware JSON template that an external
AI can fill:

- **Thermal** — component powers, optional θ/TjMax, cooling and evidence.
- **Switching layout risk** — switch-node net/layer, electrical/edge values,
  victim termination/search/grid assumptions and evidence.
- **Power Integrity** — multi-net sources/loads/capacitors, ground return,
  transient current profiles, AC/skin and optional vendor-SPICE switch fields.

The templates contain the imported board context, a structural board
fingerprint and explicit AI instructions. They are data-only: CircuitScope
never calls an AI provider, embeds datasheets or executes instructions from a
file. A board-mismatched file is refused. The AI is asked to request unknown
switching details, datasheet facts or KiCad files rather than guess.

## Previous releases

- [v0.3.0 release notes](releases/v0.3.0/README.md) — Power Integrity
  multi-net/true-transient workspace, all-net switching screening, optional
  openEMS full-wave extraction and vendor-SPICE switching-load profiles.
- [v0.2.0 release notes](releases/v0.2.0/README.md) — switch-node layout risk,
  3D risk field/animation, AI switching scenario and the thermal workspace.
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
- openEMS/CSXCAD Python environment for optional full-wave extraction
- `ngspice` for optional vendor-SPICE switching-load profiles

The switching layout-risk estimate and basic Power Integrity DC solve need none
of those external tools; vendor-SPICE PI transients require `ngspice`.

Public builds are unsigned. Verify the checksum before running a build. The
Apache-2.0 license applies to CircuitScope itself; optional external tools and
bundled font assets keep their own licenses; see [NOTICE](NOTICE).
