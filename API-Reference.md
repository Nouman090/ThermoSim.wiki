# API Reference

Every public class, method and attribute in ThermoSim 3.2.2, in one place. For
explanation rather than lookup, follow the links to the individual pages.

```python
from ThermoSim import (
    ThermodynamicModel, Prop,
    Turbine, Pump, Compressor,
    HeatExchanger, TES,
    Mixer, Splitter, Separator,
    Source, Sink, Pipe, Expansion_valve,
)
from ThermoSim.plotting import CyclePlotter
from ThermoSim.analysis import SensitivityAnalyzer, compare_csv_files
from ThermoSim import config
```

**All inputs are SI.** Pa, K, J/kg, J/(kg·K), kg/s, W, J. The two exceptions
are `TES` durations (hours) and printed output (bar, °C).

---

## `ThermodynamicModel`

The container. See [Model Operations](Model-Operations).

```python
Model = ThermodynamicModel()
```

### Attributes

| Attribute | Type | Description |
|---|---|---|
| `Point` | `dict[str, Prop]` | Every state point, by name |
| `Component` | `dict[str, Component]` | Every component, by ID |
| `Connection` | `list` | Records from `add_Connection()` |

Set by `ModelSummary()`:

| Attribute | Unit | Description |
|---|---|---|
| `Net_power` | W | `Power_Out − Power_In` |
| `Efficiency` | % | Thermal efficiency, or `nan` for a refrigeration cycle |
| `COP_R` | – | `Q_in / Power_In`. `None` for a power cycle. |
| `COP_HP` | – | `Q_out / Power_In`. `None` for a power cycle. |
| `Q_in` | W | Heat added (`HeatAdded=True` exchangers) |
| `Q_out` | W | Heat rejected (`HeatAdded=False`) |
| `Power_In` | W | Total pump and compressor work |
| `Power_Out` | W | Total turbine work |
| `Total_Ex_d` | W | Sum of numeric `Ex_D` |
| `Energy` | `DataFrame` | The energy table |
| `Ex_D_df` | `DataFrame` | The exergy table |

### Methods

| Signature | Returns | Description |
|---|---|---|
| `set_dead_state(T0=298.15, P0=101325)` | – | Exergy reference. Call **before** adding points. |
| `add_point(fluid, StatePointName, Mass_flowrate=None, **properties)` | `Prop` | Create and register a state point |
| `add_Connection(Comp_1, Comp_1_id, Comp_2, Comp_2_id, fluid, StatePointName, Mass_flowrate=None, **properties)` | – | Create a point and record the link between two components |
| `Prop(fluid, StatePointName='_tmp', Mass_flowrate=None, **properties)` | `Prop` | Create a point **without** registering it |
| `Solve(max_iter=10, verbose=False, custom_order=None, tol=1e-8)` | `bool` | Iterate to convergence. `True` only if converged **and** every component solved. |
| `ModelSummary(verbose=True)` | – | Compute and (optionally) print the tables |
| `Point_print(header=None, condition=True)` | `DataFrame` | Table of all state points; `condition` adds a readable phase column |
| `Component_print()` | – | Print every component |
| `save_model(filename)` | – | Write dead state, points and component *definitions* to JSON |
| `load_model(filename)` | – | Restore **state points only** |
| `enable_flow_propagation(verbose=False)` | – | Build the mass-flow graph |
| `disable_flow_propagation()` | – | Tear it down |
| `flow_graph_summary()` | – | Print the flow network |

`Solve()` returns `False` and warns when it converges with components still
unsolved. Always test it. See [The Solver](The-Solver).

---

## `Prop`

One state point. Normally created via `Model.add_point()`. See
[State Points](State-Points).

```python
Prop(fluid, StatePointName, Mass_flowrate=None, **properties)
```

Give **exactly two** of `P T H S Q D`.

### Attributes

| Attribute | Unit | Description |
|---|---|---|
| `P` | Pa | Pressure |
| `T` | K | Temperature |
| `H` | J/kg | Specific enthalpy |
| `S` | J/(kg·K) | Specific entropy |
| `Q` | – | Vapour quality 0–1 **inside the dome**, otherwise `None` |
| `D` | kg/m³ | Density |
| `Cp` | J/(kg·K) | Specific heat at constant pressure |
| `phase` | `str` | Readable phase label, e.g. `'Superheated (184.99 K)'` |
| `Mass_flowrate` | kg/s | May be `None` until propagation fills it |
| `ex` | J/kg | Specific flow exergy, `(h−h₀) − T₀(s−s₀)` |
| `Ex` | W | `ex × Mass_flowrate`, or `None` without a flow |
| `fluid` | `str` | Fluid name |
| `StatePointName` | `str` | Its label |
| `Solution_Status` | `bool` | `True` once fully determined |

> `Q` is **numeric or `None`**, never a string. The descriptive text lives in
> `phase`. This changed in 3.2.2 — see the [Migration Guide](Migration-Guide).

### Methods

| Signature | Description |
|---|---|
| `update(**kwargs)` | Change defining inputs and re-solve **once**, not per assignment |
| `calculate_missing_properties()` | Force a re-solve |

Assigning a single property also re-solves. The assigned property wins; the
second is taken from what's already known, in the order **P → T → H → S → Q →
D**.

```python
p = Model.add_point('water', 'x', P=1e6, T=500)
p.T = 600                     # re-solves at P = 1e6
p.update(P=5e6, T=700)        # one solve, not two
```

---

## Components

Every component shares this shape:

```python
Component(Model, ID, <ports...>, <settings...>, Calculate=False)
```

Ports are **string names**, not `Prop` objects. See
[Component Overview](Component-Overview).

### Shared

| Member | Type | Description |
|---|---|---|
| `ID` | `str` | Its key in `Model.Component` |
| `Model` | `ThermodynamicModel` | Its model |
| `Solution_Status` | `bool` | `False` until solved |
| `Ex_D` | `float` **or** `str` | Exergy destruction in W, or `"Not Calculated"` |
| `Cal()` | method | Solve or re-solve; idempotent |

Always type-check `Ex_D` before arithmetic:

```python
total = sum(c.Ex_D for c in Model.Component.values()
            if isinstance(c.Ex_D, (int, float)))
```

### Turbomachinery

```python
Turbine(Model, ID, In_state, Out_state, n_isen=1.0, n_mech=1.0, Calculate=False)
Compressor(Model, ID, In_state, Out_state, n_isen=1.0, n_mech=1.0, Calculate=False)
Pump(Model, ID, In_state, Out_state, Compressibility='Compressible',
     n_isen=1.0, n_mech=1.0, Calculate=False)
```

| Extra attribute | Unit | On |
|---|---|---|
| `work` | W | all three — **positive** for both production and consumption |
| `pressure_ratio` | – | `Compressor` only |
| `In`, `Out` | `Prop` | all three |

Turbine work is multiplied by `n_mech`; pump and compressor work is **divided**
by it. The outlet point needs only its **pressure**.

[Turbine](Turbine) · [Pump](Pump) · [Compressor](Compressor)

### `HeatExchanger`

```python
HeatExchanger(Model, ID, PPT, HEX_type, HeatAdded,
              Hot_In_state, Hot_Out_state, Cold_In_state, Cold_Out_state,
              UA=None, effectiveness=None, Q=None,
              div_N=200, PPT_graph=False, Calculate=False,
              print_residual=False)
```

| Parameter | Description |
|---|---|
| `PPT` | Pinch-point temperature difference, K |
| `HEX_type` | `'SimpleHEX'`, `'double_pipe'`, `'Condenser'`, `'Evaporator'` |
| `HeatAdded` | `True` heat in, `False` heat rejected, `None` internal recuperation |
| `Hot_*` / `Cold_*` | Point names, or `None` for a one-sided unit |
| `Q` | Duty in W. Supply or derive. |
| `effectiveness` | NTU-ε, 0–1. Alternative to a pinch constraint. |
| `div_N` | Profile discretisation |
| `print_residual` | Print the root-finder residual |

| Attribute | Unit |
|---|---|
| `Q` | W |
| `UA` | W/K |
| `LMTD` | K |
| `Hot_Mass_flowrate`, `Cold_Mass_flowrate` | kg/s |
| `Hot_to_Cold` | – |

Pinch types can close **0–3** unknowns from
`{H_hi, H_ho, H_ci, H_co, mh, mc}`; more raises. `SimpleHEX` does one energy
balance per side and does **not** enforce `PPT`.

[Heat Exchanger](Heat-Exchanger) · [HEX Solver Reference](Heat-Exchanger-Solver-Reference)

### `TES`

```python
TES(Model, ID, PPT, Charge, T_melt,
    Hot_In_state, Hot_Out_state, Cold_In_state, Cold_Out_state,
    Charging_time, Discharging_time, per_loss,
    Capacity=None, Calculate=False)
```

| Parameter | Unit | Description |
|---|---|---|
| `Charge` | – | `'Charging'` or `'Discharging'` |
| `T_melt` | **K** | PCM melting temperature |
| `Charging_time`, `Discharging_time` | **hours** | The one non-SI input |
| `per_loss` | – | Fractional standing loss, 0–1 |
| `Capacity` | J | Supply or derive |

| Attribute | Unit |
|---|---|
| `Capacity` | J |
| `CapacityD` | J — `Capacity × (1 − per_loss)` |
| `Charging_Power`, `Discharging_Power` | W |

Use the hot pair when charging, the cold pair when discharging; set the other
to `None`. [Thermal Energy Storage](Thermal-Energy-Storage)

### Junctions and boundaries

```python
Mixer(Model, ID, In_states, Out_state, pressure_loss_fraction=0.0, Calculate=False)
Splitter(Model, ID, In_state, Out_states, split_fractions, Calculate=False)
Separator(Model, ID, In_state, Out_vap_state, Out_liq_state, Calculate=False)
Pipe(Model, ID, In_state, Out_state,
     Pressure_drop=None, Temperature_drop=None, Calculate=False)
Expansion_valve(Model, ID, In_state, Out_state, Calculate=False)
Source(Model, ID, Out_state, Calculate=False)
Sink(Model, ID, In_state, Calculate=False)
```

| Component | Key points |
|---|---|
| `Mixer` | `In_states` is a **list**. Outlet takes the lowest inlet pressure. |
| `Splitter` | `Out_states` and `split_fractions` match by position; normalised with a warning if they don't sum to 1. `Ex_D` is always 0. |
| `Separator` | **Vapour first, then liquid.** Inlet must be strictly two-phase. |
| `Pipe` | `None` = derive from the end states; `0` = explicitly lossless. Both in absolute SI. |
| `Source` / `Sink` | Exposes `energy_supply` (W). A `Source` names an **outlet**, a `Sink` an **inlet**. |

[Mixer](Mixer) · [Splitter](Splitter) · [Separator](Separator) ·
[Pipe](Pipe) · [Expansion Valve](Expansion-Valve) ·
[Source and Sink](Source-and-Sink)

---

## `CyclePlotter`

```python
from ThermoSim.plotting import CyclePlotter
plotter = CyclePlotter(Model)
```

| Method | Returns |
|---|---|
| `plot_Ts_diagram(loop_points=None, fluid=None, show_dome=True, show_labels=True, title='T-s Diagram', figsize=(10,7), save_csv=False, csv_path=None, process_path=True, path_N=60, loop_labels=None, loop_colors=None)` | `fig, ax` |
| `plot_Ph_diagram(...)` — same signature | `fig, ax` |
| `plot_hs_diagram(...)` — same signature | `fig, ax` |
| `plot_hex_profile(hex_id, div_N=200, figsize=(12,5), save_csv=False, csv_path=None)` | `min_dT` (float, K) |
| `plot_exergy_bar(figsize=(12,6), as_percentage=False, save_csv=False, csv_path=None)` | `fig, ax` |
| `plot_exergy_pie(figsize=(8,8), save_csv=False, csv_path=None)` | `fig, ax` |
| `plot_energy_summary(figsize=(10,6), save_csv=False, csv_path=None)` | `fig, ax` |
| `export_all_points(csv_path=None)` | path |
| `export_all_components(csv_path=None)` | path |

`loop_points` is the cycle **in order**, first name repeated last. Pass a
**list of such lists** to plot several cycles on one diagram — e.g. a
cascade system's two loops — each with its own color, legend entry, and
saturation dome. `loop_labels` / `loop_colors` override the auto legend
label / color per loop (list, one entry per loop; `None` entries fall back
to the auto value). See [Plotting](Plotting#cascade-and-multi-pressure-systems).

`process_path=True` (the default) traces the real process between points
rather than joining them with straight lines: isobaric segments show their
saturation kinks, throttles stay isenthalpic, and expansion and compression
follow a constant-efficiency condition line. Pass `False` for the old polygon.

A negative `min_dT` from `plot_hex_profile` means the profiles cross — the
model is physically impossible. [Plotting](Plotting)

---

## `SensitivityAnalyzer`

```python
from ThermoSim.analysis import SensitivityAnalyzer
sa = SensitivityAnalyzer(build_func, base_params)
```

`build_func(params: dict) -> ThermodynamicModel` must build **and solve** a
fresh model each call, and must not call `ModelSummary()` itself.

| Method | Returns |
|---|---|
| `single_sweep(param_name, values, outputs, x_label=None, figsize=(10,6), plot=True, save_to=None)` | `DataFrame` |
| `multi_output_sweep(param_name, values, outputs, x_label=None, figsize=(12,8), save_to=None)` | `DataFrame` |
| `double_sweep(param1_name, param1_values, param2_name, param2_values, output_name, output_func, figsize=(10,8), save_to=None)` | `DataFrame` (long form) |
| `compute_sensitivity_indices(df, param_name, output_name)` | `dict` |
| `save_results(df, filename, overwrite=False)` | `Path` |
| `load_results(filename)` | `DataFrame` |
| `analyze_csv(filename, param_name, output_names, x_label=None, figsize=(10,6), plot=True)` | `DataFrame` |
| `analyze_csv_double(filename, param1_name, param2_name, output_name, figsize=(10,8))` | pivot `DataFrame` |

`outputs` maps display name → `callable(model) -> float`.

`compute_sensitivity_indices` returns `sensitivity_index` (mean **elasticity**,
`|(dY/dX)·(X/Y)|` — dimensionless, always positive), `mean_elasticity` (the
same average, signed; new in 3.5.0), `mean_gradient` (raw slope, signed),
`correlation`, `output_range`, `output_min`, `output_max`, `param_min`,
`param_max`.

Module-level:

```python
compare_csv_files(file1, file2, param_name, output_names,
                  labels=None, figsize=(12, 6))
```

[Sensitivity Analysis](Sensitivity-Analysis)

---

## `config`

```python
from ThermoSim import config

config.set_dead_state(T0=298.15, P0=101325)
config.dead_states          # {'T0': 298.15, 'P0': 101325}
```

`Model.set_dead_state()` delegates here. Use `config` directly when working
with bare `Prop` objects outside a model. [Exergy Analysis](Exergy-Analysis)

---

## Quick lookup

| I want to… | Use |
|---|---|
| Create a state | `Model.add_point(fluid, name, P=…, T=…)` |
| Read a temperature | `Model.Point['1'].T` (K) |
| Read a phase label | `Model.Point['1'].phase`, or the `Condition` column of `Point_print()` |
| Get cycle efficiency | `Model.ModelSummary(verbose=False)`, then `Model.Efficiency` |
| Detect a refrigeration cycle | `math.isnan(Model.Efficiency)` |
| Solve a branched cycle | build without `Calculate=True`, then `Model.Solve()` |
| Check a solve really worked | test `Model.Solve()`'s return value |
| Find the biggest loss | sort components by `Ex_D`, filtering by type |
| Check an exchanger is realisable | `plot_hex_profile(id)` > 0 |
| Trace mass flow | `Model.enable_flow_propagation()`, `flow_graph_summary()` |
| Export everything | `CyclePlotter(Model).export_all_points()` |

---

## See also

- [Component Overview](Component-Overview) — the shared contract
- [Migration Guide](Migration-Guide) — what changed in 3.2.2
- [Troubleshooting](Troubleshooting) — errors by message
