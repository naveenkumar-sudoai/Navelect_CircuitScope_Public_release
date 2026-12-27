# CircuitScope Switching Layout Risk Guide

The **Switching & EM** workspace now includes a first-order switch-node layout risk check. It uses the actual router copper of a selected switch-node net and nearby parallel victim traces, then estimates:

- capacitive + inductive coupling to nearby traces;
- the switch-node trace's partial loop inductance and `L·di/dt` voltage;
- a 3D risk-field visual with animated flow pulses.

It is a layout-guiding engineering estimate. It is **not** an EMI compliance simulation, a full-wave solver or a calibrated measurement.

## Inputs

Select or enter:

- **Aggressor / switch net** — the switching node net. It must have routed tracks on the chosen outer layer.
- **Outer layer** — `F.Cu` or `B.Cu` (the first/last copper layer).
- **Switch voltage** — voltage swing on the switching node, in V.
- **Switch current** — current swing in the switching loop, in A.
- **Rise time** — rising-edge time, in ns; sets `dv/dt`.
- **Fall time** — falling-edge time, in ns; sets `di/dt`.
- **Switching frequency** — reported with the case and used for the visual pulse rate.
- **Victim termination** — the assumed victim load (default 50 Ω) used to turn the estimated capacitive current into a voltage.
- **Search distance** — only victim runs closer than this edge-to-edge distance are included.
- **Field grid** — resolution of the displayed risk field.

By default all other routed nets on the layer are checked. A scenario file can list specific `victim_nets`.

These values must come from the datasheet, schematic, measurement conditions or a credible user/AI source. The app does not invent switching voltage, current or edge rates.

## What is calculated

For each nearby victim net:

- parallel edge spacing and overlap are extracted from the real track geometry;
- the symmetric Hammerstad–Jensen coupled-microstrip model gives even/odd mode parameters and derived mutual capacitance/inductance;
- `dv/dt = switch_voltage / rise_time`;
- `di/dt = switch_current / fall_time`;
- estimated glitch = `(Cm x dv/dt x termination)` + `(M x di/dt)`;
- the result table shows spacing, overlap, `Cm`, `M`, the two voltage contributions and the total estimate.

For the switch-node net itself:

- routed track length, track copper area, via count, extracted microstrip Z0/εeff and reference coverage are reported;
- trace partial inductance is estimated from `Z0 x sqrt(εeff) / c x routed length`;
- `L·di/dt` is reported separately.

The 3D risk field is a **visual risk potential**, not an electric-field solution. It is painted from the switch-node and victim geometry, blurred, and scaled so its peak equals the strongest victim estimate. The numeric victim table is the primary result.

## 3D field

![Switching risk field on the coupled-pair test board](images/switching_risk_overlay.png)

_Example: the coupled-pair fixture with a 24 V / 2 A, 10 ns switching case. The field is scaled to the 742.7 mV first-order victim estimate; it is a risk visual, not an EMI field solution._

Press **Analyze switching risk**;

- the field appears over the board with a violet→magenta→orange→pale-yellow palette;
- the brightest areas are the switch-node/victim regions;
- animated pulses move along the switch-node and top victim tracks;
- the **SWITCH RISK · EST.** legend shows the peak estimate in mV;
- the **Show 3D field** checkbox turns the overlay off/on.

Only the **Switching & EM** workspace draws this field. It is overlaid on the 3D view, so you can rotate/zoom normally. The field and pulse animation are illustrative of the estimate; the numeric result is in the panel/report.

## How to use it for layout changes

The field is useful for choosing where to move copper:

- move sensitive victim traces away or increase spacing;
- shorten parallel runs or avoid running them next to the switch node;
- reduce switch-node copper area;
- shorten/widen the routed switch-node path and improve its return path;
- use a closer ground/return via or guard path;
- re-check after moving parts/vias, then run **Analyze switching risk** again.

The panel also shows the estimated `L·di/dt` of the routed aggressor trace. This is not the complete input-capacitor/switch loop; use the separate FastHenry U-loop section for a user-entered loop, or wait for board-extracted loop extraction.

## AI switching scenario

The switching check has the same file-authoring idea as the thermal bench:

1. Fill the scenario brief (name, condition, extra instructions).
2. Click **AI template**. The JSON includes:
   - instructions for the AI;
   - board context (components, pads, symbol/footprint properties, BOM rows, nets and track summaries);
   - a structural board fingerprint;
   - the current aggressor/layer plus null placeholders for required switching values.
3. Give the file to an external AI. If it does not know the switching voltage/current, rise/fall time, frequency or a valid net/layer, it must ask in `questions` and fill `missing_data`. The prompt also tells the AI it can ask for specific KiCad schematic/project/footprint files or datasheets.
4. Save the filled JSON and click **Load scenario**.

The loader checks the board fingerprint, required values, net/layer validity and numbers. It then populates the fields and runs the switching analysis. Markdown/code-fenced AI responses are accepted by extracting the first JSON object.

**Save scenario** writes the current filled switching case. Small edits can be made directly in the panel; **Save scenario** writes them without regenerating the AI template. Inputs changed after load are marked as modified.

The template/loader is data-only: the app does not call an AI provider or execute instructions in the file.

## Units and limits

- Voltage: V; current: A; edge times: ns; frequency: Hz/kHz.
- Termination: Ω; distances/grid: mm.
- Only outer-layer parallel microstrip pairs are included.
- The coupled model assumes uniform nearest-spacing geometry, average width, zero-thickness metal and a single aggressor. Vias, pads/zones, board-edge fields, nonparallel crossings, multiple aggressors, reference-plane splits, losses, dispersion and full-wave effects are not modelled.
- The victim glitch uses an assumed termination and a simple additive capacitive+inductive estimate.
- The trace inductance is a partial trace estimate, not the complete switch/input-capacitor loop.
- This is not switching-loss analysis, thermal analysis or EMI certification. The thermal bench still takes total watts per component; switching loss must be supplied or derived separately.

## Related documents

- [Thermal quick guide](THERMAL_GUIDE.md)
- [Public release README](README.md)
