# CircuitScope Thermal Quick Guide

CircuitScope's Thermal workspace is a **manual steady-state board thermal bench**. You enter component heat powers, cooling assumptions and optional package θ values; CircuitScope computes a board-level temperature field and shows it in 2D and 3D.

It is **not** a CFD simulation or a package/case sign-off model. Junction temperatures are estimates only when you supply θJA or θJC. The app never invents missing thermal data.

![SGP40 3D thermal overlay over normal board and component materials](images/thermal_overlay.png)

## 1. Open the Thermal workspace

1. Open a `.kicad_pro`, `.kicad_pcb` or a KiCad project folder.
2. Click **Analyze** in the left sidebar.
3. Choose **Thermal**.

The **Thermal bench · steady state** panel now shows the solver, scenario controls, cooling settings, stackup/materials, grid quality and component list.

## 2. Set the case

### Solver

- **Layered board (per-copper-layer)** — default. Models every copper layer separately, vertical dielectric/via coupling and top/bottom cooling.
- **Quick board-plane (legacy)** — the older single-plane estimate. Useful for comparison; it is less detailed.

### Environment & cooling

Set at least:

- **Ambient** — °C.
- **Top/Bottom convection** — W/m²K.

Optional cooling controls include radiation/emissivity, a fan/forced-air extra convection term and a top-side heatsink/TIM effective conductance. These are all **manual assumptions**, not measured airflow or a detailed heatsink model. Changing inputs clears the old result; solve again.

### Components & power

1. Find a component in **Components & power** (use the filter for larger boards).
2. Enter its **power in watts**. Use steady-state average dissipation for the case you are modeling.
3. Leave **Enabled** checked for parts that generate heat. Uncheck it for DNP or unheated parts; disabled parts are excluded even if a power value is present.
4. Click a component reference to put it in the 3D view and expose **Selected component thermal model**.

For that selected component you can optionally enter:

- **θJA** — junction-to-ambient K/W. The estimate is `Tj = ambient + P × θJA`.
- **θJC** — junction-to-case K/W. The estimate is `Tj = board surface + P × θJC`.
- **TjMax** — °C. This is a user-entered limit used for a warning; it is not fetched from a datasheet.
- **Heat side** — auto (follow the footprint side), top copper or bottom copper.

If neither θ value is set, the result reports the board-surface temperature only. No junction temperature is invented.

The bench shows **READY** when at least one enabled component has nonzero power. If it shows **NEEDS INPUT**, read the listed blockers: usually no nonzero component power or no board bounds for heat injection.

### Stackup, grid and material values

The set of stackup layer thicknesses, copper/dielectric conductivities, via plating thickness, heat-injection grid and solver quality are editable. Values prefilled from the board are marked; manual thickness edits are marked **manual** and can be reset. These options trade solver time against spatial detail.

## 3. Solve and read the result

Press **Solve thermal**. The solve runs in the background; the panel shows elapsed time and **Cancel**. Changing an input cancels/invalidates an in-flight solve.

After it finishes:

- The **SOLVED** summary shows top/displayed-layer temperatures, totals, iterations and residual.
- The 3D view shows a high-intensity translucent thermal field for the chosen **3D heat layer**, plus a global °C legend and hotspot marker. Normal copper/pads/silkscreen and component bodies remain visible underneath. The full cool-to-hot palette is retained, while the field's transparency still keeps board detail readable.
- **Show temperature overlay** controls the 3D field. It can be toggled without re-solving.
- The heat field is drawn over the complete 3D scene, including component bodies; the overlay stays translucent from the cool violet end through the hot yellow end. Turn the overlay off to inspect the un-tinted board.
- **The 3D heat layer** selector changes the displayed layer. An inner/opposite-side layer is labelled **projected**; it is a projection of real layer data, not a separate fake field.
- Hover over an active cell in **2D or 3D** to show a floating tooltip with the layer name and temperature. Projected 3D reads include **(projected)**.

![Thermal hover tooltip over the 3D board](images/thermal_overlay_tooltip.png)
- The 2D view follows the visible Top/Bottom side and has its own per-layer legend.
- **Clear result** removes the solved result while keeping the inputs.
- The status-bar cursor readout reports the temperature under the pointer when available.

If a component has no θ value, read its **board surface** temperature. If TjMax was entered, a warning may appear; that warning only compares the user-entered estimate with the user-entered limit.

## 4. Get heat powers from Power Analysis (optional)

Power Analysis can compute first-order component losses or map an imported waveform. After you arrive at a loss table:

1. Select the intended component/loss table in the Power Analysis workflow.
2. Use **Apply losses & solve thermal**.

This fills the thermal powers/ambient from the selected loss case and starts a Thermal solve. It is a convenience handoff; it does not turn the thermal solver into a circuit simulator. Competing profiles can overwrite the thermal powers—review the Thermal panel before relying on the result.

## 5. Save a scenario or use an external AI

The Thermal workspace has **Save scenario**, **AI template** and **Load scenario** buttons, plus a **Scenario & AI brief** section.

### Save scenario

**Save scenario** writes the current settings, component powers/θ/sides, stackup overrides and available review evidence to a version 2 JSON file. It never modifies KiCad board files.

### AI-authoring workflow

1. Fill **Scenario & AI brief**:
   - **Scenario name** — e.g. `High load`.
   - **Operating condition** — e.g. `24 V in, 12 V / 5 A out, 40 °C ambient, still air`.
   - **Extra instructions** — e.g. `Use worst-case steady state and cite datasheet pages`.
2. Click **AI template** and save the JSON file.
3. Give that file to an external AI, optionally with the relevant datasheets. The file itself contains:
   - instructions for the AI;
   - board context (component references, footprints, pads/nets, symbol properties, BOM rows and model references);
   - an empty per-component scenario with null power placeholders;
   - a board fingerprint;
   - your scenario brief.
4. Ask the AI to return the same JSON with every `power_w` filled. A value of `0.0` means “no modeled heat” for that part; it is not missing data.
5. Save the AI response as JSON (or `.txt`/`.md`) and click **Load scenario**. The loader also extracts the first JSON object from a Markdown/fenced AI response.

The template tells the AI:

- do not change the board or its fingerprint;
- use the exact component keys;
- fill every component power, using `0.0` where no heat is modeled;
- leave θ/TjMax null unless it has a real source (do not invent datasheet values);
- record `evidence` with basis/source/confidence, plus assumptions, questions and missing data;
- if the board context is insufficient, put specific requests in `questions` and tell you which KiCad schematic/project/footprint files or datasheet details are needed.

No datasheets or raw KiCad files are embedded in the scenario. The app does not call an AI provider, browse the network or execute instructions in the file.

### Loading rules and review

**Load scenario** accepts:

- a completed v2 scenario with every component key present and every `power_w` numeric;
- a legacy v1 scenario (indexed) with a count-only warning;
- JSON inside a Markdown/text response.

It refuses:

- a different board fingerprint;
- unknown or missing component keys;
- an unfinished template with null/missing powers;
- invalid settings, θ values or TjMax values.

The loaded powers, θ/TjMax, heat sides and enabled flags populate the normal manual fields. The status line names up to four powered components. **Loaded scenario review** shows:

- source, author and loader notes;
- a live summary and list of powered, zero-power, disabled and θ/TjMax inputs;
- assumptions, questions, missing data and evidence/confidence.

You can edit the manual fields directly after loading. **Save scenario** writes those edits; you do **not** need to regenerate the AI template for a small change. Inputs changed after load are marked as modified because the evidence may describe the older values.

The board fingerprint is a structural identity check for components, pads/nets, stackup and board bounds. It is not a security signature and does not detect layout-only edits or schematic/BOM revisions.

## 6. Report

Open **Revision Lab → Engineering report** and click **Export Markdown report**. The report includes the board summary, thermal settings/result, per-layer ranges, powered-component surface/junction estimates, scenario metadata and the available SI/PI/switching/revision sections. Sections that were not run are labelled “not run.”

## 7. Units and honest limits

- Power: watts.
- θJA/θJC: K/W.
- Ambient, TjMax and temperatures: °C.
- Convection: W/m²K.
- Linear dimensions: mm.

Remember:

- The first-party result is a **layered board** estimate; Quick mode is the older board-plane approximation.
- It is not a package, case, airflow, TIM-geometry or CFD model. Junction values are hand estimates from your θ inputs.
- Fan/heatsink/TIM terms are effective manual coefficients.
- AI-authored evidence is not automatically verified. Review the sources and questions before trusting a scenario.
- The optional KiTherm adapter is a separate 3D run with its own mesh/material/solver; it is not the same result as the layered board model.
- Optional external tools are not bundled. If one is absent, CircuitScope reports readiness/fallback instead of inventing output.
