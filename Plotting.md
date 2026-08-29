# Plotting

All visualisation lives in `CyclePlotter`, separate from the computation. You
hand it a solved model and ask for diagrams.

```python
from ThermoSim.plotting import CyclePlotter

plotter = CyclePlotter(Model)
plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'])
```

Every method returns its matplotlib `fig, ax` (or, for a HEX profile, the pinch
value), so you can adjust anything afterwards. Every method can also dump its
data to CSV instead of — or as well as — drawing.

---

## The methods

| Method | Draws | Returns |
|---|---|---|
| `plot_Ts_diagram(...)` | Temperature–entropy, with saturation dome | `fig, ax` |
| `plot_Ph_diagram(...)` | log-Pressure–enthalpy, with dome | `fig, ax` |
| `plot_hs_diagram(...)` | Enthalpy–entropy (Mollier), with dome | `fig, ax` |
| `plot_hex_profile(hex_id, ...)` | Hot/cold temperature profile and ΔT | `min_dT` (float, K) |
| `plot_exergy_bar(...)` | Exergy destruction per component | `fig, ax` |
| `plot_exergy_pie(...)` | Share of total exergy destruction | `fig, ax` |
| `plot_energy_summary(...)` | Grouped bars: work and heat | `fig, ax` |
| `export_all_points(...)` | *(no plot)* every state to CSV | path |
| `export_all_components(...)` | *(no plot)* every component to CSV | path |

Solve the model first. An unsolved point has no `T` or `S` to plot, and the
plotter warns and skips it rather than drawing nonsense.

---

## Cycle diagrams

The three cycle diagrams share a signature:

```python
plot_Ts_diagram(loop_points=None, fluid=None, show_dome=True,
                show_labels=True, title='T-s Diagram', figsize=(10, 7),
                save_csv=False, csv_path=None,
                process_path=True, path_N=60,
                loop_labels=None, loop_colors=None)
```

| Parameter | Default | Description |
|---|---|---|
| `loop_points` | `None` | Point names **in cycle order**, first repeated last to close the loop. `None` scatters every point in the model. Pass a **list of such lists** to plot several cycles on one diagram — see [Cascade and multi-pressure systems](#cascade-and-multi-pressure-systems). |
| `fluid` | `None` | Fluid for the saturation dome. Auto-detected from the first point (per loop, in multi-loop mode). |
| `loop_labels` | `None` | Explicit legend label per loop (list of str). `None` entries fall back to the auto label. |
| `loop_colors` | `None` | Explicit color per loop (list of matplotlib color specs). `None` entries fall back to the default palette. |
| `show_dome` | `True` | Draw the saturation dome behind the cycle |
| `show_labels` | `True` | Annotate each point |
| `title` | varies | Plot title |
| `figsize` | `(10, 7)` | Inches |
| `save_csv` | `False` | Also write the plotted data to CSV |
| `csv_path` | `None` | Where. Auto-generates a timestamped name if omitted. |
| `process_path` | `True` | Trace the real process between points instead of joining them with straight lines |
| `path_N` | `60` | Points sampled per process segment |

### A cycle is not a polygon

`process_path=True` is the default and you should normally leave it alone, but
it's worth understanding what it does.

Joining state points with straight lines is wrong, because the line between two
points **is** the process, and most processes are curves. Boiling at constant
pressure is the clearest case: heating water from sub-cooled liquid to
superheated steam passes through

**sub-cooled → saturated liquid → saturated vapour → superheated**

with a sharp kink at each saturation crossing and a dead-flat section between
them, because temperature doesn't change while the fluid boils. A straight line
from point 4 to point 1 cuts diagonally across the dome and misrepresents every
part of it.

ThermoSim now traces each segment properly:

| Process | Path drawn |
|---|---|
| Isobaric heating / cooling | Constant `P`, stepping through `H` — saturation kinks inserted exactly |
| Throttling | Constant `H` — a valve is isenthalpic, not a chord |
| Turbine / pump / compressor | The **condition line**: the same isentropic efficiency applied at every intermediate pressure |
| Anything else | Linear in `(P, H)`, which reproduces the two cases above automatically |

The turbomachinery case deserves a note. Interpolating `(P, H)` linearly
through an expansion makes entropy **fall** in mid-expansion —

```
s along a linear chord : 6.661 → 6.394 → 6.090 → 5.811 → 7.265 kJ/kg·K
```

— which no adiabatic machine does. ThermoSim instead derives the effective
isentropic efficiency from the two endpoints and applies it at every
intermediate pressure, giving the textbook condition line:

```
s along the condition line : 6.661 → 6.680 → 6.709 → 6.764 → 7.265 kJ/kg·K
```

Monotonic, as the second law requires, and the endpoints are still exactly the
states your model solved.

The efficiency is taken from the endpoints rather than from the component's
`n_isen`, so the path stays correct even when you supplied the outlet state
directly instead of an efficiency.

**Set `process_path=False`** to get the old straight-line polygon — useful when
you want a schematic rather than a thermodynamically faithful diagram, or when
you're plotting points that aren't connected by real processes.

Paths fall back to a straight line automatically, with no error, when a segment
can't be traced: incompressible fluids like Therminol-66 (no dome to cross),
unsolved points, or two points of different fluids.

The CSV export still contains the **state points**, not the interpolated path —
it's reference data, not plot data.

```python
plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'],
                        title='Rankine cycle, 80 bar / 480 °C')
```

**The order of `loop_points` is the order the line is drawn.** Get it wrong and
you'll get a plausible-looking figure that traverses the cycle backwards.
Repeat the first name at the end or the loop stays open.

### Which diagram for which job

| Diagram | Best for |
|---|---|
| **T-s** | Steam cycles. Area under the curve is heat; the dome shows wet expansion at a glance. |
| **P-h** | Refrigeration and heat pumps. The universal convention — isenthalpic throttling is a vertical line. |
| **h-s** (Mollier) | Turbine work, read directly as a vertical distance. |

For a refrigeration cycle, reach for `plot_Ph_diagram` first:

```python
plotter.plot_Ph_diagram(['1', '2', '3', '4', '1'])
```

The valve appears as a straight vertical drop, which is exactly what
isenthalpic means, and the evaporator and condenser are horizontal lines
inside the dome.

### Cascade and multi-pressure systems

> ⚠️ **New in 3.3.0.** `loop_points` used to accept only a single flat list.

`loop_points` can be a **list of loops** instead of a single flat list, to
plot several cycles on one diagram — a cascade system's two loops, or the
high- and low-pressure loops of a dual-pressure ORC:

```python
plotter.plot_Ph_diagram([
    ['8', '9', '1', '2', '3', '4'],    # low-temp loop (R23)
    ['3b', '5', '6', '7'],             # high-temp loop (R404a)
], title='Cascade Refrigeration Cycle')
```

```
legend: ['Saturation (R23)', 'Saturation (R404a)', 'Loop 1 (R23)', 'Loop 2 (R404a)']
```

Each loop gets its own color, its own legend entry, and — because the two
loops here use different fluids — its own saturation dome, each labeled with
its fluid so the two domes aren't ambiguous. A loop's fluid is auto-detected
from its own first point, not from a single global `fluid` argument, which is
what makes this work for a cascade's mismatched refrigerants in the first
place.

Loops don't need to be point-disjoint. A cascade condenser genuinely
couples the two cycles, so it's normal for one loop's list to end (or start)
at the same point name the other uses for its corresponding side — write
whichever point names your model actually uses; nothing about multi-loop
plotting requires them to differ.

**When loops share a fluid**, the auto legend label only distinguishes them
by number:

```python
plotter.plot_Ph_diagram([
    ['h1', 'h2', 'h3', 'h4'],   # high-pressure loop
    ['l1', 'l2', 'l3', 'l4'],   # low-pressure loop
])
```

```
legend: ['Saturation', 'Loop 1 (R245fa)', 'Loop 2 (R245fa)']
```

— which tells the loops apart but not which is which, since both are
R245fa. Name them explicitly with `loop_labels`, and override the color
per loop with `loop_colors` if the auto palette doesn't suit:

```python
plotter.plot_Ph_diagram(
    [['h1', 'h2', 'h3', 'h4'], ['l1', 'l2', 'l3', 'l4']],
    loop_labels=['High-Pressure Loop', 'Low-Pressure Loop'],
    loop_colors=['crimson', 'navy'],
)
```

```
legend: ['Saturation', 'High-Pressure Loop', 'Low-Pressure Loop']
```

Both lists are matched to loops by position; leave an entry as `None` to
keep the auto label or color for just that one loop. A single flat
`loop_points` list still works exactly as before — `loop_labels`/
`loop_colors` accept a one-element list there too, e.g.
`loop_labels=['My Cycle']`, overriding the plain `'Cycle'` legend entry.

CSV export tags every row with a `Loop` column (1-based) so a multi-loop
diagram's data stays distinguishable after export.

### Fluids without a dome

Therminol-66 and the other incompressible fluids have no saturation dome. The
plotter detects this and simply omits it — no error.

> ⚠️ **Changed in 3.2.2.** Plain `'Water'` (capitalised) was listed as
> incompressible, so anyone who wrote `'Water'` instead of `'water'` silently
> got a dome-less diagram. CoolProp fluid names are case-insensitive and water
> is an ordinary compressible fluid; only the `INCOMP::` backend entries belong
> on that list.

---

## Heat exchanger profiles

This is the most diagnostically useful plot in the package. It draws both
temperature profiles against cumulative duty and, below, the ΔT between them —
so you can see *where* the pinch is, not just how big it is.

```python
min_dT = plotter.plot_hex_profile('HX')
print(f"pinch = {min_dT:.4f} K")
```

```
pinch = 8.0000 K
```

| Parameter | Default | Description |
|---|---|---|
| `hex_id` | – | The **ID string** of the exchanger in `Model.Component` |
| `div_N` | `200` | Discretisation segments |
| `figsize` | `(12, 5)` | Inches |
| `save_csv`, `csv_path` | `False`, `None` | As above |

The returned `min_dT` is the number to check. It should equal your `PPT` when
the pinch constraint did the work, and be comfortably larger when it didn't.

### Resolution no longer matters

> ⚠️ **Changed in 3.3.0.** Before this version the pinch was a purely
> discretised minimum, so the answer depended on `div_N`:
>
> ```python
> plotter.plot_hex_profile('HX', div_N=50)     # used to read 9.3021 K
> plotter.plot_hex_profile('HX', div_N=200)    # used to read 8.0000 K
> ```
>
> ThermoSim now inserts the exact enthalpy of every phase-boundary crossing
> (onset of boiling / superheating / condensation / subcooling) into the
> profile on top of the `div_N` grid, so a phase-changing stream's true pinch
> — which sits exactly at one of those crossings — is no longer sampled by
> chance. Both calls above now return `7.999991 K` regardless of `div_N`.

The solver uses `div_N=200` internally by default. A very coarse grid can
still smear a *single-phase* profile's curvature slightly between plotted
points, so prefer 200 or more for a publication-quality plot — but the
reported `min_dT` itself is exact at any `div_N` once a phase change is
involved.

### Checking a pinch that wasn't enforced

An exchanger with **0 or 1 unknowns** is closed by the energy balance alone.
`PPT` is *not* what determines the answer, so the resulting profile may violate
it — and ThermoSim won't stop you:

```python
print(plotter.plot_hex_profile('HRSG'))
```

```
-13.551227231166308
```

A **negative** minimum ΔT means the temperature profiles cross: the "cold"
stream is hotter than the hot one somewhere inside. That model is physically
impossible even though every component reported `Solved: True`.

This is the single most valuable habit on this page: **after solving any
fully-specified exchanger, plot its profile and check the sign.** See
[Example Combined Cycle](Example-Combined-Cycle), where exactly this catches a
bad stack temperature.

`SimpleHEX` has no internal profile and raises if you ask for one:

```
ValueError: SimpleHEX has only two points — no internal profile.
```

---

## Exergy charts

```python
plotter.plot_exergy_bar()
plotter.plot_exergy_bar(as_percentage=True)
plotter.plot_exergy_pie()
```

Both read `Ex_D` from every component and **silently skip any whose `Ex_D` is
the string `"Not Calculated"`** — typically a one-sided boiler. That's the
right behaviour, but it means the chart's total can be smaller than you
expect. Check `Model.Total_Ex_d` against the sum if the numbers matter.

`as_percentage=True` is usually the more useful view, because the question
exergy analysis answers is "which component should I improve first", and that's
a ranking question.

---

## Energy summary

```python
plotter.plot_energy_summary()
```

Grouped bars for turbine work, pump work, heat added and heat rejected. It
classifies components by type and by their `HeatAdded` flag, so a heat
exchanger with `HeatAdded=None` (internal recuperation) is correctly left out
of both heat categories.

> ⚠️ **Changed in 3.2.2.** The import-failure fallback path referenced
> `Compressor` without importing it, raising `NameError` instead of degrading
> gracefully.

---

## Getting the data out

Every plotting method takes `save_csv=True`:

```python
plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'],
                        save_csv=True, csv_path='ts.csv')
```

```
✓ T-s diagram data saved to: ts.csv
```

```
 Point  Entropy_kJ_per_kg_K  Temperature_C  Entropy_J_per_kg_K  Temperature_K
     1             6.661264     480.000000         6661.263744     753.150000
     2             7.264876      41.508765         7264.876139     314.658765
     3             0.592491      41.508765          592.491156     314.658765
     4             0.592491      41.750886          592.491156     314.900886
     1             6.661264     480.000000         6661.263744     753.150000
```

Note both unit systems in every file — SI for computation, engineering units
for reading. Omit `csv_path` and you get a timestamped filename.

The HEX profile export is the richest, one row per segment:

```python
plotter.plot_hex_profile('HX', save_csv=True, csv_path='profile.csv')
```

```
['Heat_Transferred_kW', 'Hot_Temperature_C', 'Cold_Temperature_C',
 'Delta_T_K', 'Hot_Enthalpy_J_per_kg', 'Cold_Enthalpy_J_per_kg',
 'Hot_Pressure_Pa', 'Cold_Pressure_Pa']
```

201 rows at the default `div_N=200`. Everything you need to redraw the profile
in Excel or a paper-quality plotting package.

### Bulk export

Two methods bypass plotting entirely:

```python
plotter.export_all_points('points.csv')
plotter.export_all_components('components.csv')
```

```
Component,Type,work,work_kW,Ex_D,Ex_D_kW,Solution_Status,Q,Q_kW
Turbine,Turbine,1076280.94,1076.28,179967.04,179.97,True,,
Condenser,HeatExchanger,,,110152.84,110.15,True,2099524.42,2099.52
Pump,Pump,8046.05,8.05,-1.66e-08,-1.66e-11,True,,
Boiler,HeatExchanger,,,Not Calculated,,True,3167759.32,3167.76
```

Blank cells are genuinely not-applicable — a turbine has no `Q`, a heat
exchanger no `work`.

---

## Customising

The methods return matplotlib objects, so anything matplotlib does is
available:

```python
fig, ax = plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'])

ax.set_xlim(0, 8)
ax.axhline(374.0, ls='--', c='grey', lw=0.8)   # critical temperature
ax.set_title('80 bar / 480 °C, η_t = 0.85')
fig.savefig('rankine_Ts.png', dpi=300, bbox_inches='tight')
```

For consistent styling across many figures, set matplotlib's rcParams before
plotting rather than editing each axis:

```python
import matplotlib.pyplot as plt
plt.rcParams.update({'font.size': 11, 'figure.dpi': 120})
```

`PlotConfig` holds the package's own defaults (colours, marker size, grid
alpha) if you'd rather change them at source.

---

## Headless machines

On a server with no display, switch backend **before** importing the plotter:

```python
import matplotlib
matplotlib.use('Agg')

from ThermoSim.plotting import CyclePlotter
```

Figures then go to files via `fig.savefig(...)`, and `save_csv=True` still
works normally. Do this in CI and in any batch sweep.

---

## Common errors

**`ValueError: Component 'X' not found in model`**
Wrong ID, or the exchanger was replaced by a later one with the same ID.
`list(Model.Component)` shows what's actually there.

**`ValueError: X has not been solved yet.`**
Solve before plotting. If you used `Model.Solve()`, check its return value —
it may have converged with this component still failing.

**`ValueError: SimpleHEX has only two points — no internal profile.`**
By design. Switch the exchanger to `'double_pipe'`, `'Condenser'` or
`'Evaporator'` if you need a profile.

**`ValueError: X has a missing or zero mass flow rate (hot=None, cold=1.0)`**
One side never got a flow. Run `Model.flow_graph_summary()` — see
[Mass Flow Propagation](Mass-Flow-Propagation).

> ⚠️ **Changed in 3.2.2.** This case divided by `None` and raised an opaque
> `TypeError` instead.

**`UserWarning: Point '2' missing S or T`**
An unsolved point in `loop_points`. It's skipped, so the cycle line has a gap.

**Cycle line traverses the wrong way**
`loop_points` is in the wrong order. It's drawn exactly as listed.

**No saturation dome**
Either the fluid is genuinely incompressible (Therminol-66), or auto-detection
failed. Pass `fluid='water'` explicitly.

**Nothing appears**
No display. Use the `Agg` backend and `savefig`, as above.

---

## See also

- [Exergy Analysis](Exergy-Analysis) — what the exergy charts are showing
- [Heat Exchanger](Heat-Exchanger) — `PPT` and the pinch
- [Sensitivity Analysis](Sensitivity-Analysis) — plots across many runs
- [Model Operations](Model-Operations) — `Point_print()` and the DataFrames
