# Power Integrity: multi-net DC and optional transient

Power Integrity is the power-electronics layout-iteration workspace. It reuses
the existing DC sheet-current engine from `cs-analysis` and extends it to:

- solve **every listed power net** in one run;
- support one source pad and multiple load pads per net;
- include traces, pads, filled zones and plated vias/through-hole barrels from
  the selected net's copper, with drill holes removed;
- optionally solve a **ground-return net** with return currents mapped to the
  same components;
- show a voltage-drop/voltage heat map, a small cursor tooltip and status-bar
  values for local voltage/drop, and a worst-point list;
- optionally run a separate distributed finite-volume R-L-C transient built
  from the same copper, with load/capacitor current at real pads, real
  ground-return R/L, source R/L, AC/skin resistance and per-time-step solve.

This is an engineering iteration model, not a sign-off simulator.

![Power Integrity results](images/power_integrity.png)

## Workflow

1. Open **Analyze → Power Integrity**.
2. In **Scenario & AI brief**, optionally give a name, condition and extra
   instructions for an external AI.
3. Click **AI template**. The JSON contains:
   - the board context (parts, pads, stackup, nets and the flat pad list);
   - the instruction block with exact field formats and a valid example;
   - the current manual settings in `scenario`.
4. Give it to any AI. It must use the user's values and datasheets first, ask
   for missing information, estimate only when the user explicitly agrees, and
   record the source of each value in `evidence`.
5. Save the returned JSON and click **Load AI JSON**. The app checks the board
   fingerprint and validates the inputs, then fills the cards and starts the
   steady-state solve.
6. Everything is also editable in the panel: add/remove power nets, choose
   source/load pads, edit currents and voltages, add capacitors, edit load
   current points or pulse sliders, and edit source R/L and allowed dip.
7. Click **Solve all power nets**. The steady-state solver runs every net in the
   background and includes the optional ground return. The default panel shows
   the solve actions, overlay controls and worst points first; Scenario & AI
   brief, Advanced settings and Transient settings are collapsed and retain all
   editing features when opened.

The AI template/loader is data-only: CircuitScope never calls an AI provider,
executes instructions, or treats an AI's prose as a solver result.

## Exact scenario field formats

The top-level file has `format`, `version`, `kind`, `author`, `instructions`,
`board`, `brief`, `scenario`, `evidence`, `assumptions`, `questions` and
`missing_data`. The solved input is `scenario`:

| Field | Shape |
|---|---|
| `settings` | `{grid_mm, copper_conductivity_s_m, via_plating_mm, fallback_copper_thickness_mm}` |
| `ground_net` | net name string or `null` (null disables ground-return solving) |
| `nets[]` | `{net, voltage_v, source, loads[], capacitors[]}` |
| `source` | `{reference, pad, ground_pad}`; `ground_pad` is optional or `null` |
| `loads[]` | `{reference, pad, ground_pad, current_a, transient}` |
| `transient` (load) | `{current_points[], start_current_a, peak_current_a, rise_time_ns, fall_time_ns, duration_ns, repeat_period_ns, resistance_ohm, inductance_nh, spice_switch}`; the R/L overrides are legacy and ignored by the distributed network |
| `current_points[]` | `{time_ns, current_a}` objects sorted by time; empty uses the pulse fields |
| `capacitors[]` | `{reference, pad, ground_pad, load_reference, load_pad, capacitance_uf, esr_ohm, esl_nh, dc_bias_factor}` |
| `transient` (scenario) | `{start_time_ns, stop_time_ns, time_step_ns, source_resistance_ohm, source_inductance_nh, allowed_dip_v, ac_skin, ac_frequency_hz}` or `null` |
| `evidence[]` | `{component, field, basis, source, confidence}` objects; `component` is a board key or `null` |
| `assumptions[]` | array of plain strings |
| `questions[]` | array of plain strings |
| `missing_data[]` | array of plain strings |

Notes:

- `voltage_v` is the nominal rail voltage. Source current is the sum of the
  loads' `current_a` values.
- Currents and voltages are finite; currents, rise/fall times and time step are
  positive where required; `dc_bias_factor` is in `(0, 1]`.
- `duration_ns` is the hold time at peak. `repeat_period_ns = 0` means one pulse.
  If `current_points` is non-empty it overrides the pulse sliders.
- `resistance_ohm` and `inductance_nh` are legacy per-load fields retained so
  old files load; the distributed network ignores them because trace R/L now
  come from the copper geometry. A warning is reported when they are present.
- Capacitors attach at their own real power and ground pads. `load_reference`
  and `load_pad` are legacy fields retained for compatibility and ignored.
- `ac_skin` defaults to `true` for older files. `ac_frequency_hz: null` derives
  an effective frequency from the fastest load edge; a positive number
  overrides it.
- `ground_pad` is optional when the component has exactly one pad on the ground
  net. Set it explicitly when the component has multiple ground pads.

### Valid filled example (also checked in at `fixtures/power_integrity_example.json`)

```json
{
  "settings": {
    "grid_mm": 0.5,
    "copper_conductivity_s_m": 58000000.0,
    "via_plating_mm": 0.025,
    "fallback_copper_thickness_mm": 0.035
  },
  "ground_net": null,
  "nets": [
    {
      "net": "VCC",
      "voltage_v": 5.0,
      "source": {"reference": "R1", "pad": "1", "ground_pad": "2"},
      "loads": [
        {
          "reference": "C1", "pad": "2", "ground_pad": "1", "current_a": 0.25,
          "transient": {
            "current_points": [
              {"time_ns": 0.0, "current_a": 0.05},
              {"time_ns": 100.0, "current_a": 0.5},
              {"time_ns": 400.0, "current_a": 0.05}
            ],
            "start_current_a": 0.05, "peak_current_a": 0.5,
            "rise_time_ns": 100.0, "fall_time_ns": 100.0,
            "duration_ns": 200.0, "repeat_period_ns": 0.0,
            "resistance_ohm": null, "inductance_nh": null
          }
        }
      ],
      "capacitors": [
        {
          "reference": "C1", "pad": "2", "ground_pad": "1",
          "load_reference": "C1", "load_pad": "2",
          "capacitance_uf": 10.0, "esr_ohm": 0.01,
          "esl_nh": 1.0, "dc_bias_factor": 1.0
        }
      ]
    }
  ],
  "transient": {
    "start_time_ns": 0.0, "stop_time_ns": 1000.0, "time_step_ns": 1.0,
    "source_resistance_ohm": 0.01, "source_inductance_nh": 1.0,
    "allowed_dip_v": 0.1, "ac_skin": true, "ac_frequency_hz": null
  }
}
```

The checked-in example uses `ground_net: null` because the example board's VCC
and GND pads are not connected by modeled ground copper. Ground return is
enabled by naming a real ground net; every source/load needs a same-component
ground pad, and the solve refuses disconnected or ambiguous return paths rather
than inventing a connection.

## Ground return

When `ground_net` is set, CircuitScope builds a separate current solve for that
ground net:

- return current enters the ground net at each load's ground pad;
- source current leaves at the source's ground pad;
- pads are matched on the same component, with `ground_pad` overriding an
  ambiguous component;
- the ground result is kept separately from the power-net results and is not
  merged into the power-net voltage-drop field.

This models the copper return path. The same ground net becomes the return
network in the true transient, adding its copper R and L to the solved RLC
network. It does not model the component's internal power-to-ground current
path, package inductance, pin/solder resistance, or a full electromagnetic
return.

## Steady-state result and overlay

- **All** listed power nets are solved in one background job.
- The source terminal is set to the user's nominal rail voltage; load voltages
  are the nominal rail minus the calculated source-to-load drop.
- Modeled drill holes are removed from pad/via copper before the solve.
- The source terminal is set to the user's nominal rail voltage in steady state;
  the transient source pad is a dynamic node behind source R/L.
- The 2D view can color **voltage drop**, **absolute voltage**, or **current
  density** on the selected net/layer.
- Hovering any colored copper cell shows a small tooltip next to the pointer
  with absolute voltage and drop; the status bar repeats the same values. The
  lookup is based on the solved map cell (not object picking), so traces, pads,
  vias and pours all work when they are part of the selected net/layer. A
  transient overlay reads the current true solved frame.
- The worst-point list shows net, layer, coordinates, drop and absolute voltage.
- The 3D scene does not render the voltage field in this version.

## Optional transient

Enable **Run transient after the steady-state solve**. The transient result is
separate from steady state and is solved on every time step.

- The solver builds a finite-volume R-L-C network from the same copper cells,
  edges and vertical links used for DC. Power-net and ground-return nodes are
  included; real load/capacitor pad nodes are connected to the network.
- Each load is an ideal current source at its real pads. Its current comes from
  explicit `(time_ns, current_a)` points or the pulse sliders. Component-internal
  switching current is approximate; it is not a transistor-level solve.
- The source is an ideal rail behind `source_resistance_ohm` and
  `source_inductance_nh`. The source power pad is dynamic; the source ground pad
  is the return reference. With `ground_net` selected, the ground-return copper
  has its own R/L and the source/load ground pads are nodes in that network.
- Each capacitor is a series R-L-C branch at its real power/ground pads, with
  ESR, ESL and effective C = `capacitance_uf * dc_bias_factor`.
- Distributed power-to-ground capacitance is added at each power cell to the
  nearest modeled ground layer at that cell, using stacked dielectric thickness/
  effective εr. It is skipped when no ground net is selected or when power and
  ground are on the same copper layer.
- The time slider and Play/Pause animate the true solved frame history. The 2D
  **voltage/voltage-drop** overlay reads the solved per-cell frame for the
  selected time; it is not a scaled steady-state map. The **current-density**
  option remains the steady-state density and is labeled `CURRENT DENSITY
  (steady)` while transient data is active.
- Each load reports its minimum and maximum voltage and the times they occur.
- `allowed_dip_v` flags any load whose minimum voltage is more than that below
  nominal.
- The time step and grid are user-controlled. Finer grid/time-step results are
  tested for stability; the model is still an approximate 2.5D RLC network.

### How inductance and component values are estimated

- **Copper R:** finite-volume sheet resistance from copper thickness, coverage
  and conductivity; drill holes are removed from modeled pad/via copper and
  from any copper layer a drill passes through. Vias/plated pads add vertical
  barrel resistance from the stackup layer z positions and plated annulus.
- **In-plane L:** for a zone/plane-like layer, each in-plane square uses
  `L_square = μ0 · h_near`, where `h_near` is the nearest dielectric thickness
  from the stackup. For a routed trace, the line inductance per length comes
  from the existing microstrip/stripline extraction; if that fails, the
  average track width and nearest dielectric feed the microstrip fallback.
  The per-edge value is `L_per_length · cell_mm`.
- **Via/pad barrel L:** a partial cylindrical inductance
  `L = μ0 · l/(2π) · (ln(2l/r) - 1)`, using the plated barrel length and an
  equivalent radius from the barrel copper area. This is a partial barrel
  estimate, not a loop inductance solved with a return plane.
- **Distributed C:** `C = ε0 · εr_eff · (cell area · power coverage · ground
  coverage) / h`, using the stackup dielectric between the power and selected
  ground layers.
- **Component capacitors:** user-supplied `capacitance_uf`, ESR and ESL, with
  effective `C = capacitance_uf · dc_bias_factor`. There is no component
  internal inductance/ESR inference beyond the supplied values.
- **AC/skin factor:** quasi-static `δ = sqrt(1/(π f μ0 σ))`; when the copper
  thickness is more than `2δ`, resistance is scaled by `t/(2δ)`. Effective
  frequency is `0.35 / fastest_load_edge` unless `ac_frequency_hz` overrides it;
  for a low-side `spice_switch` the gate rise/fall is used as the load-edge hint.
  The same factor is applied to copper and barrel resistance. Inductance is not
  independently frequency-dependent in this time-domain model.
- **Legacy per-load R/L fields** are ignored by the distributed network and
  produce a warning. Source resistance/inductance remain user inputs; zero
  source resistance is regularized to 1 nΩ for the DC initial condition and
  reported in warnings.
- **Component-internal current:** load current is a supplied ideal waveform.
  The board network does not solve the switching part's internal transistor,
  diode, package or control loop. An optional `spice_switch` runs ngspice on a
  small external switching circuit and feeds the resulting current profile into
  the board transient:
  - a VDMOS `.model` or a `.subckt` with `pin_order` `d g s` (or `d g s b`) is
    wired as a low-side switch: `Vrail -> load_resistance_ohm -> drain`,
    source/body to ground, gate driven through `gate_resistance_ohm` with the
    gate low/high, delay, rise, fall, pulse-width and period fields;
  - a `.subckt` with `pin_order` `vdd gnd` is treated as a complete two-terminal
    switching-load wrapper; gate/load fields are ignored.
  - The generated current profile replaces manual `current_points`/pulse for
    that load and is reported in warnings. `current_a` remains the separate
    steady-state average. The board solve is still linear: it is not a full
    nonlinear board/vendor co-simulation. Bridges, high-side/inductive loads and
    more complex control loops need a suitable wrapper subcircuit or an
    externally generated current profile.

## Limits

- DC steady state: no skin/proximity effect, temperature-dependent conductivity,
  component lead/solder resistance or thermal feedback. Drill holes are removed
  in modeled copper, but the exact board outline/zone geometry is still
  rasterized on the user grid.
- Transient is a finite-volume distributed RLC network, not a full 3D field
  solver. Loads are ideal current sources; component-internal switching current
  is represented by manual points/pulse or an optional vendor-SPICE low-side
  switch/load-wrapper profile, not by a nonlinear board co-simulation. AC
  resistance uses a quasi-static skin factor, not a frequency-domain dispersive
  surface impedance.
- Ground return is a copper-net solve. It models board ground R/L, not the
  component's internal power-to-ground path, package inductance or pin/solder
  resistance.
- The transient voltage overlay is a true solved frame; the current-density
  overlay remains steady and is labeled accordingly.
- A failed or non-converged solve is reported as an error and never inserted as
  a valid result.

## Tests

- `cs-analysis/src/power_integrity.rs`:
  - hand-calculated two-branch steady-state drops;
  - ground-return connectivity, return-current balance and a transient with
    versus without the real ground-return impedance;
  - two-load shared trace with capacitors at different distances, a B.Cu ground
    pour and ground vias; source current at the initial pulse equals the sum of
    the two load currents; an independent ngspice DC export of that extracted
    network matches the initial load voltages to about `1e-9` relative;
  - grid refinement with a fixed time step and time-step refinement with a fixed
    grid; both are asserted stable;
  - AC/skin factor is frequency-dependent and changes the transient dip;
  - transient min/max and dip reporting;
  - one-load component transient comparison against ngspice (the board copper
    network is included in the PI result, so the ngspice reference is a
    component-level reference at a 2% minimum-voltage tolerance; the measured
    difference is 0.31%). Additional vendor-SPICE tests exercise a VDMOS
    low-side switch and a `.subckt` two-terminal wrapper through ngspice.
- `cs-analysis::current`:
  - through-via barrel resistance plus drill-hole removal: the center cell of a
    drilled via is zero copper and the annular cells carry the connection.
- `cs-app/src/pi_scenario.rs`:
  - exact-format/example instructions;
  - template contains stackup, nets, parts and pads;
  - checked-in example JSON loads and solves (steady and transient);
  - older files without `ac_skin`/`ac_frequency_hz` load with defaults;
  - wrong/incomplete scenario rejection.
- `cs-app/src/pi_ui.rs`:
  - the example scenario runs through the multi-net and transient background
    workers; changing transient time changes the true solved copper overlay
    voltage.
- CLI:
  - `--load-power-scenario <PATH>` loads and solves the scenario at startup.

Run the focused checks:

```bash
cargo test -p circuitscope-analysis power_integrity::tests
cargo test -p circuitscope --lib pi_scenario::tests
cargo test -p circuitscope --lib pi_ui::tests
cargo test --workspace --locked
```

The ngspice reference test is skipped only when `ngspice` is not installed.

See also the [Switching layout-risk guide](SWITCHING_GUIDE.md).
