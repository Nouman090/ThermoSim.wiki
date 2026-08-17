# Model Operations

`ThermodynamicModel` is the container everything lives in. It holds your state
points and components, sets the exergy reference, and produces the reports.

```python
from ThermoSim import ThermodynamicModel

Model = ThermodynamicModel()
Model.set_dead_state()
```

That's the first two lines of every ThermoSim script.

---

## The two dictionaries

A model is essentially two dictionaries:

| Attribute | Contents |
|---|---|
| `Model.Point` | `{name: Prop}` — every state point |
| `Model.Component` | `{ID: Component}` — every component |

```python
Model.Point['1'].T              # 753.15
Model.Component['Turbine'].work # 1076280.94
list(Model.Point)               # ['1', '2', '3', '4']
```

Both are ordinary dicts, so re-using a key **replaces** the entry. See
[Component Overview](Component-Overview#naming).

---

## Methods

| Method | Purpose |
|---|---|
| `set_dead_state(T0, P0)` | Set the exergy reference environment |
| `add_point(fluid, name, **props)` | Create a state point; returns it |
| `Solve(...)` | Iteratively solve all components |
| `ModelSummary(verbose=True)` | Compute and report energy and exergy |
| `Point_print(header=None)` | Table of all state points |
| `Component_print()` | Print every component |
| `save_model(filename)` | Write state points to JSON |
| `load_model(filename)` | Read state points from JSON |
| `enable_flow_propagation()` | Build the mass-flow graph |
| `flow_graph_summary()` | Print the flow network |
| `add_Connection(...)` | Create a point between two components |

---

## `set_dead_state()`

`set_dead_state(T0=298.15, P0=101325)`

Sets the reference environment for exergy. Call it **before** adding points —
exergy is computed when a point solves, so points created earlier won't see a
later change.

```python
Model.set_dead_state()                      # 25 °C, 1 atm (defaults)
Model.set_dead_state(T0=288.15, P0=101325)  # 15 °C — ISO conditions
```

See [Exergy Analysis](Exergy-Analysis).

---

## `add_point()`

`add_point(fluid, StatePointName, Mass_flowrate=None, **properties)`

Creates a `Prop`, registers it under `StatePointName`, and **returns** it:

```python
inlet = Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
inlet is Model.Point['1']     # True
```

> ⚠️ **Changed in 3.2.2.** This returned `None`, so the natural
> `inlet = Model.add_point(...)` didn't work.

See [State Points](State-Points) for the property rules.

---

## `ModelSummary()`

Aggregates every component into energy and exergy reports, and stores the
results as attributes.

```python
Model.ModelSummary()                # prints both tables
Model.ModelSummary(verbose=False)   # compute only, no printing
```

### Attributes it sets

| Attribute | Unit | Description |
|---|---|---|
| `Net_power` | W | `Power_Out − Power_In` |
| `Efficiency` | % | Thermal efficiency, or `nan` for a refrigeration cycle |
| `COP_R` | – | Cooling COP, `Q_in / Power_In`. `None` for a power cycle. |
| `COP_HP` | – | Heating COP, `Q_out / Power_In`. `None` for a power cycle. |
| `Q_in` | W | Heat added — exchangers with `HeatAdded=True` |
| `Q_out` | W | Heat rejected — exchangers with `HeatAdded=False` |
| `Power_In` | W | Total pump and compressor work |
| `Power_Out` | W | Total turbine work |
| `Total_Ex_d` | W | Sum of all component exergy destruction |
| `Energy` | DataFrame | The energy table |
| `Ex_D_df` | DataFrame | The exergy table |

```python
Model.ModelSummary(verbose=False)
print(f"{Model.Efficiency:.2f} %")     # 33.72 %
print(f"{Model.Net_power/1e6:.3f} MW") # 1.068 MW
```

### Power cycle or refrigeration cycle?

ThermoSim decides from `Q_in > Q_out`. A power cycle gets `Efficiency`; a
refrigeration or heat-pump cycle gets `COP_R` and `COP_HP` while `Efficiency`
is `nan`.

```python
import math
if math.isnan(Model.Efficiency):
    print(f"COP_R = {Model.COP_R:.3f}")
else:
    print(f"η = {Model.Efficiency:.2f} %")
```

> ⚠️ **Changed in 3.2.2.** `Efficiency` was the **string** `"Not Applicable"`
> for refrigeration cycles, which broke plotting and any numeric comparison.
> The COP formulas were also wrong — see the
> [Migration Guide](Migration-Guide).

### Unsolved components

Components that never solved contribute nothing and are reported:

```
UserWarning: ModelSummary(): 1 component(s) contributed nothing because
they are not solved: ['Mixer']. Call Solve() first, or check the errors
it reported.
```

> ⚠️ **Changed in 3.2.2.** This raised `TypeError` on `Q_in += None`.

---

## `Point_print()`

A table of every state point, with temperature converted to °C for display.

```python
Model.Point_print()
```

```
fluid  Mass_flowrate StatePointName         P          T            H       Q        Condition           ex
water              1              1 8000000.0 480.000000 3.349645e+06     NaN      Superheated 1.368150e+06
water              1              2    8000.0  41.508765 2.273364e+06 0.87394        Two-phase 1.119019e+05
water              1              3    8000.0  41.508765 1.738398e+05 0.00000 Saturated liquid 1.749016e+03
water              1              4 8000000.0  41.750886 1.818858e+05     NaN       Sub-cooled 9.795062e+03

Available columns: ['fluid', 'Mass_flowrate', 'StatePointName', 'P', 'T', 'H',
                    'S', 'Q', 'D', 'Cp', 'ex', 'Ex', 'phase', 'Condition']
```

`NaN` in the `Q` column means single-phase — quality is undefined outside the
saturation dome. The **`Condition`** column next to it says what the state
actually is, so the table stays readable without cross-referencing `phase`.

`Condition` is the short form of `phase`, with the numeric margin stripped:
`'Superheated (184.99 K)'` becomes `'Superheated'`. The full label is still in
the `phase` column if you want the margin.

Turn it off with `condition=False`:

```python
Model.Point_print(condition=False)     # the pre-3.2.3 columns
```

> ⚠️ **New in 3.2.3.** Before 3.2.2, `Q` was overwritten with a descriptive
> string for single-phase states, so the table read `Superheated (184.99 K)` in
> the `Q` column. Making `Q` strictly numeric fixed the arithmetic but left the
> table showing bare `NaN`. `Condition` restores the readability without
> putting a string back in a numeric column.

Pass `header` to choose columns:

```python
df = Model.Point_print(header=['StatePointName', 'T', 'P', 'phase'])
```

It returns the DataFrame, so you can post-process:

```python
df = Model.Point_print()
df.to_csv('states.csv', index=False)
```

---

## `save_model()` and `load_model()`

Writes the dead state, all state points, and component *definitions* to JSON.

```python
Model.save_model('cycle.json')

M2 = ThermodynamicModel()
M2.load_model('cycle.json')
print(sorted(M2.Point))       # ['1', '2', '3', '4']
```

**Only state points are restored.** Components are recorded in the file but not
rebuilt:

```
Model loaded from 'cycle.json'
  4 state points restored.
  Component definitions in file: ['Turb', 'Cond', 'Pump', 'Boiler']
  NOTE: Components must be re-created from the script or re-attached manually.
```

This is deliberate — components hold references to solver state that doesn't
round-trip cleanly. Treat the file as a **record of results**, not a
substitute for your build script. Keep the script; it's the real model.

---

## `add_Connection()`

Creates a state point and records that it links two components:

```python
Model.add_Connection(turbine, 'Out_state', condenser, 'Hot_In_state',
                     'water', '2', P=0.008e6)
```

Equivalent to `add_point()` plus wiring both components to that name. Most
scripts just use `add_point()` and pass the name to each component, which is
clearer.

---

## A complete session

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=0.008e6)
Model.add_point('water', '3', P=0.008e6, Q=0)
Model.add_point('water', '4', P=8e6)

Turbine(Model, 'Turb', '1', '2', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Cond', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='2', Hot_Out_state='3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump', '3', '4', n_isen=1.0, Calculate=True)
HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='4', Cold_Out_state='1', Calculate=True)

Model.ModelSummary(verbose=False)
print(f"η        = {Model.Efficiency:.2f} %")
print(f"net power= {Model.Net_power/1e6:.3f} MW")
print(f"Q_in     = {Model.Q_in/1e6:.3f} MW")
print(f"Ex_D     = {Model.Total_Ex_d/1e3:.1f} kW")
```

```
η        = 33.72 %
net power= 1.068 MW
Q_in     = 3.168 MW
Ex_D     = 290.1 kW
```

---

## Common errors

**`KeyError: '2'` when creating a component**
The point doesn't exist yet. Add all your points before the components that
reference them.

**Component missing from the summary**
Duplicate ID — the second replaced the first.

**`Efficiency` is `nan`**
ThermoSim classified this as a refrigeration cycle because `Q_out ≥ Q_in`.
Check `COP_R` instead. If you expected a power cycle, verify the `HeatAdded`
flags on your exchangers.

**Exergy values look wrong after changing the dead state**
`set_dead_state()` doesn't retroactively update existing points. Call it before
adding any.

**`ModelSummary()` totals ignore a component**
Its `Ex_D` is the string `"Not Calculated"`, so it's excluded from
`Total_Ex_d`. Common for cold-side-only heat exchangers — see
[Heat Exchanger](Heat-Exchanger#exergy-destruction).

---

## See also

- [The Solver](The-Solver)
- [State Points](State-Points)
- [Exergy Analysis](Exergy-Analysis)
- [Plotting](Plotting)
