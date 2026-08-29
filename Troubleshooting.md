# Troubleshooting

Errors and warnings by message, plus the failures that produce no message at
all. Those last ones are the dangerous category, so they come first.

---

## Wrong answers with no error

### The pinch is violated and everything says `Solved: True`

A heat exchanger with **0 or 1 unknowns** is closed by the energy balance
alone. `PPT` is not what determines the answer, so ThermoSim will hand you a
solution that violates it without complaint.

```python
from ThermoSim.plotting import CyclePlotter
print(CyclePlotter(Model).plot_hex_profile('HRSG'))
```

```
-13.551227231166308
```

A **negative** minimum ΔT means the temperature profiles cross — the "cold"
stream is hotter than the hot stream somewhere inside. The model is physically
impossible.

**Always check the sign after solving a fully-specified exchanger:**

```python
min_dT = CyclePlotter(Model).plot_hex_profile('HRSG')
assert min_dT > 0, f"profiles cross: {min_dT:.2f} K"
```

Raise the outlet temperature of the hot stream, lower the cold-side pressure,
or leave a second unknown so the pinch constraint actually binds. Worked
through on [Example Combined Cycle](Example-Combined-Cycle).

> ⚠️ **Changed in 3.3.0.** Before this version, the plotted pinch depended on
> `div_N` — at `div_N=50` a genuine 8.0 K pinch could read as 9.3 K, because a
> phase-changing stream's true pinch sits exactly at a saturation crossing
> and a uniform `div_N` grid only landed on it by chance. ThermoSim now
> inserts the exact enthalpy of every such crossing into the profile in
> addition to the `div_N` grid, so the reported pinch no longer depends on
> resolution — `div_N=10` and `div_N=5000` agree. If you're on an earlier
> version, use `div_N=200` or more before trusting a comfortable margin.

### Everything is exactly 1 kg/s

The fallback fired. Look for:

```
UserWarning: Mass-flow rate through Pipe1 set to 1 kg/s (none was given).
```

You never set a flow, or the point you set it on isn't connected to the rest.
Run `Model.flow_graph_summary()`. If your power figures look suspiciously
round, this is why.

### A component vanished from the summary

Duplicate ID. Component IDs are dictionary keys, so a second component with the
same ID **replaces** the first:

```python
Turbine(Model, 'T1', '1', '2', n_isen=0.85, Calculate=True)
Turbine(Model, 'T1', '3', '4', n_isen=0.90, Calculate=True)
# Model.Component['T1'] is the second turbine only
```

`list(Model.Component)` shows what actually exists. This is occasionally
deliberate — re-running a [Splitter](Splitter) with a refined fraction relies
on it — but usually a typo.

### Mass flows disagree on a turbine, pump or compressor

Setting different flows on the two ports of a turbine, pump or compressor is
**not** currently reported. The component reads the inlet, computes work from
it, and writes to the outlet only if the outlet is `None`:

```python
Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=2)
Model.add_point('water', '2', P=0.008e6, Mass_flowrate=1)
t = Turbine(Model, 'T1', '1', '2', n_isen=0.85, Calculate=True)

t.work                            # computed from 2 kg/s
Model.Point['2'].Mass_flowrate    # still 1
```

`Pipe` and `Expansion_valve` do raise `Mass-flow rate mismatch`. The remedy for
all of them is the same: **set `Mass_flowrate` on one point only** and let it
propagate.

### Exergy values didn't change after `set_dead_state()`

It only affects points created **afterwards**. Exergy is computed when a point
solves. Call it before adding any points.

### `Total_Ex_d` seems too low

Components reporting the string `"Not Calculated"` are excluded — typically a
cold-side-only boiler or evaporator. That's deliberate: its destruction depends
on a source temperature the component can't know. Model the source explicitly
if you need the number.

---

## State point errors

**`ValueError: State 'e': provide exactly 2 independent properties, got 3`**
Drop one. With two, the third is computed for you.

**`ValueError: Invalid property 'X'. Valid keys: {'S', 'H', 'D', 'T', 'Q', 'P'}`**
Typo or wrong case. The keys are capitalised.

**`ValueError: CoolProp error ... (water): Pressure to PQ_flash [30000000 Pa] may not be above the numerical critical point`**
You asked for a quality above the critical pressure, where there's no
saturation dome. Use `P, T` or `P, H`.

**`ValueError: CoolProp error ... Initialize failed for backend ... fluid: "watr"`**
Fluid name not recognised. Check against
`CP.get_global_param_string("FluidsList")`. Refrigerants need the `R` prefix.

**A `P, T` pair inside the dome gives odd results or raises**
`P` and `T` are **not independent** inside the saturation dome. At 1 bar, water
boils at 99.97 °C whatever the quality. Use `P, Q` or `P, H`. See
[Fluids](Fluids).

**A point never solves; `Solution_Status` stays `False`**
Only one property was given. This is legal — ThermoSim waits in case a
component supplies the second — and normal for outlet points. If nothing ever
supplies it, the component that should have is failing; find that first.

**`TypeError: '>' not supported between instances of 'NoneType' and 'float'`**
You compared `Q` on a single-phase point. `Q` is numeric only inside the dome.

```python
if point.Q is not None and point.Q < 0.88:
    ...
```

**`UserWarning: State 'x': T = 400.0 °C is outside the fitted Therminol-66 range (-3 – 350 °C)`**
Extrapolated correlations. Treat the numbers with suspicion.

**`KeyError: 'entropy'` on Therminol-66**
You're on 3.2.1 or earlier, where T66 was completely unusable. Upgrade — see
the [Migration Guide](Migration-Guide).

---

## Heat exchanger errors

**`[ID] Unsolvable 2-unknown combination {'mh', 'mc'}: mh and mc only ever appear as a fixed ratio, so there are infinitely many solutions (case 15).`**
The energy balance fixes only the *ratio* of the two flows, never their
magnitudes. Supply one.

**`SimpleHEX ID: cannot determine the heat duty. Supply Q explicitly, or fully define at least one side`**
Neither side is fully defined and no `Q` was given.

**`SimpleHEX ID: supplied Q=999000.00 W is inconsistent with the state points (Q=2357748.84 W from the energy balance).`**
You gave `Q` *and* fully specified a side, and they disagree by more than 1 %.
Drop `Q`, or fix the endpoint temperatures.

**`SimpleHEX ID: the cold side has 2 unknowns ... At most one of (inlet H, outlet H, mass flow) may be unknown once Q is known.`**
`SimpleHEX` does one energy balance per side. Supply more inputs, or switch to
`double_pipe` so the pinch supplies the extra equation.

**`[ID] No valid anchor exists for unknowns={...}`**
A 3-unknown combination the pinch diagonal can't resolve. Check the table in
the [HEX Solver Reference](Heat-Exchanger-Solver-Reference) — only 8 of 20
work.

**`[ID] Cannot apply the ... anchor: ... temperature is unknown.`**
The anchoring end needs a resolved temperature.

**`[ID] PPT violation at hot-inlet/cold-outlet: ΔT=5.768 K < PPT=8`**
Your specified temperatures leave less than `PPT` between the streams. Lower
the cold-side pressure, reduce `PPT`, or find a hotter source. This one is a
*good* error — see the pressure sweep on [Example ORC](Example-ORC), where it
marks the boundary of the feasible design space.

**`ValueError: CoolProp error for state '_ho_lo' (Air): For now, we don't support T [59.75 K] below Tmelt(p) [59.7669 K]`**

The two- and three-unknown solvers bracket their root search at the fluid's
`TMIN`, and CoolProp rejects that point for **`Air`, `Nitrogen`, `CO2` and
`Oxygen`**. Water and the refrigerants are unaffected.

| Fluid | `TMIN` | Usable as an unknown side? |
|---|---|---|
| `water` | 273.16 K | ✅ |
| `R245fa` | 171.05 K | ✅ |
| `R134a` | 169.85 K | ✅ |
| `Air` | 59.75 K | ❌ |
| `Nitrogen` | 63.15 K | ❌ |
| `CO2` | 216.59 K | ❌ |
| `Oxygen` | 54.36 K | ❌ |

**Workaround: reduce the exchanger to a single unknown** by specifying an
outlet temperature on the affected side. With one unknown the solver uses the
energy balance directly and never builds a bracket. That's what the recuperator
on [Example Brayton Cycle](Example-Brayton-Cycle) and the HRSG on
[Example Combined Cycle](Example-Combined-Cycle) both do — and in both cases
the specified temperature is a real design decision anyway.

Then check the pinch with `plot_hex_profile()`, because with one unknown it
isn't enforced.

**`ValueError: SimpleHEX has only two points — no internal profile.`**
`SimpleHEX` has no temperature profile by construction. Switch to a pinch type.

**`ValueError: X has a missing or zero mass flow rate (hot=None, cold=1.0)`**
One side never got a flow. Heat exchanger sides are **independent** — nothing
crosses between hot and cold — so each needs a flow from its own branch.

---

## Solver problems

**`Solve() did NOT converge after 10 iterations.`**
Circular dependencies or oscillation. Raise `max_iter`, or loosen `tol`. If
values oscillate rather than creep, two components are fighting over the same
point.

**`Solve() stopped: no new component was solved for 3 consecutive iterations.`**
The remainder are blocked on something that will never arrive. Run
`Solve(verbose=True)` and read the **first** failure — later ones are usually
knock-on effects.

**`UserWarning: Solve() converged but 1 of 8 component(s) are still unsolved: ['Mixer']`**
Convergence means the state points stopped changing, which is also what happens
when a component never solves. `Solve()` returns `False` here. Always test it:

```python
if not Model.Solve():
    print("incomplete — check the warning above")
```

**`Mixer Mixer: Outlet enthalpy mismatch. Given: 697001.79 J/kg, Calculated: 706376.36 J/kg`**
You pinned the mixer outlet (typically `Q=0`) at a state the mass balance
doesn't produce. Either free the point, or solve for the fraction that makes it
true. See
[Example Regenerative Rankine](Example-Regenerative-Rankine).

**Failures appear in early iterations then disappear**
Normal. A component whose inlet hasn't arrived yet fails and is retried. Only
the final count matters.

---

## Component errors

**`Separator S: the inlet is single-phase (Superheated (46.97 K)) at 226.85 °C, 10.00 bar. A flash drum needs a two-phase inlet (0 < Q < 1).`**
Throttle or heat the stream into the dome first.

**`Splitter Sp: Split fractions sum to 0.900000, normalizing to 1.0`**
Mass is still conserved, but the split isn't what you wrote — `[0.3, 0.6]`
becomes an effective `[0.333, 0.667]`. If you're computing a fraction `y`, pass
`[y, 1-y]` rather than two independently rounded numbers.

**`Mixer ID: outlet mass flow is unknown and cannot be derived`**
No inlet has a mass flow. Mixing ratios depend on actual flows.

**`Pipe X: Need at least 2 of (P_in, P_out, Pressure_drop)`**
Only one pressure to work from. Give the outlet a pressure, or state a
`Pressure_drop`. If you passed `Pressure_drop=0` and still get this, your build
predates the `None`-vs-zero fix — see the
[Migration Guide](Migration-Guide#two-fixes-that-may-be-missing-from-your-build).

**`Pipe X: Pressure inconsistency. Specified drop: ... Calculated: ...`**
You gave both end pressures *and* a drop, and they disagree. Drop one of the
three.

**`River out: Inlet mass flow rate is missing`**
Sources and Sinks are standalone — they have no partner port to inherit from.
Set `Mass_flowrate` explicitly on every boundary point.

**`[Store] Discharging PPT violation: the supplied Capacity would heat the stream to 227.65 °C, above the limit of 217.00 °C (T_melt - PPT).`**
You asked the store to deliver more than the pinch allows. Omit `Capacity` to
let ThermoSim report what's actually deliverable, or raise the mass flow or
discharge time. See [Thermal Energy Storage](Thermal-Energy-Storage).

---

## Model and reporting

**`KeyError: '2'` when creating a component**
The point doesn't exist yet. Add all points before the components that
reference them.

**`Model.Efficiency` is `nan`**
ThermoSim classified this as a refrigeration cycle because `Q_out ≥ Q_in`.
Read `COP_R`. If you expected a power cycle, check the `HeatAdded` flags — a
reversed one flips the classification.

```python
import math
if math.isnan(Model.Efficiency):
    print(f"COP_R = {Model.COP_R:.3f}")
```

**`COP_HP - COP_R` isn't exactly 1**
The first law requires it to be. The energy balance isn't closing — usually an
inconsistent mass flow, or a component that didn't solve.

**`UserWarning: ModelSummary(): 1 component(s) contributed nothing because they are not solved`**
`Solve()` returned `False`. Fix the failing component first; the summary is
incomplete until you do.

**`TypeError: unsupported operand type(s) for +: 'float' and 'str'`**
You summed `Ex_D` without filtering. It's a float **or** the string
`"Not Calculated"`:

```python
total = sum(c.Ex_D for c in Model.Component.values()
            if isinstance(c.Ex_D, (int, float)))
```

**Large negative `Ex_D` on a heat exchanger**
`HeatAdded` set the wrong way round, or hot and cold streams swapped. Small
negatives (order 10⁻⁸) are round-off on a genuinely reversible component and
are fine.

**Second-law efficiency above 100 %**
You divided by the wrong exergy input. Use the exergy *supplied to the cycle*,
not that of a single stream.

**Components missing after `load_model()`**
By design — only state points are restored. Component definitions are recorded
but not rebuilt. Keep your build script; it's the real model.

---

## Sensitivity and plotting

**`ValueError: build_func is required for sweep analysis`**
You constructed `SensitivityAnalyzer()` with no build function. Fine for
`analyze_csv`, not for a sweep.

**Every sweep result is identical**
Your build function ignores `params`. Every value it should vary must come from
the dict.

**Every sweep result is `NaN`**
The build function raises on every call. Call it once by hand with your base
parameters and read the traceback.

**A full summary table prints for every evaluation point**
Your build function calls `ModelSummary()`. Remove it — the analyzer calls it
with `verbose=False`.

**`Output 'X' extraction failed at ...`**
The lambda raised — usually `m.Point['2'].Q` on a run where the outlet left the
dome. Guard against `None`.

**`ValueError: Component 'X' not found in model`** (plotting)
Wrong ID, or replaced by a later component with the same ID.

**`ValueError: X has not been solved yet.`** (plotting)
Solve first, and check `Solve()`'s return value.

**`UserWarning: Point '2' missing S or T`**
An unsolved point in `loop_points`. It's skipped, leaving a gap in the cycle
line.

**The cycle line traverses backwards**
`loop_points` is drawn exactly as listed. Repeat the first name at the end to
close the loop.

**No saturation dome**
Either the fluid is genuinely incompressible (Therminol-66), or auto-detection
failed. Pass `fluid='water'` explicitly. If you're on 3.2.1 or earlier and
wrote `'Water'` capitalised, that was a bug — upgrade.

**Plots never appear**
No display. Set the backend before importing:

```python
import matplotlib
matplotlib.use('Agg')
```

Then `fig.savefig(...)`, or use `save_csv=True`.

---

## Installation

**`ModuleNotFoundError: No module named 'ThermoSim'`**
Installed into a different Python. Use `python -m pip install ThermoSim`.

**`ModuleNotFoundError: No module named 'tabulate'`**
3.2.1 or earlier, where it was missing from the dependencies. Upgrade, or
`pip install tabulate`.

**Wrong version after upgrading**
An editable install from source shadows the PyPI one. `pip uninstall
ThermoSim` (possibly twice) and reinstall.

---

## Still stuck

A checklist that catches most of what's left:

1. `print(ThermoSim.__version__)` — is it `3.2.2`?
2. `Model.Solve(verbose=True)` — read the **first** failure only.
3. `Model.Point_print()` — which points are missing values?
4. `Model.flow_graph_summary()` — is the network connected as you think?
5. `plot_hex_profile(id)` on every pinch exchanger — is `min_dT` positive?
6. `list(Model.Component)` — any duplicate IDs?
7. Check for `UserWarning`s you've been scrolling past.

If none of that helps, open an
[issue](https://github.com/Nouman090/ThermoSim/issues) with the smallest
script that reproduces it.

---

## See also

- [Migration Guide](Migration-Guide) — what changed in 3.2.2
- [The Solver](The-Solver) · [HEX Solver Reference](Heat-Exchanger-Solver-Reference)
- [API Reference](API-Reference)
