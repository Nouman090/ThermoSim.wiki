# Migration Guide

Upgrading to **3.2.2** from 3.2.1 or earlier.

```bash
pip install --upgrade ThermoSim
python -c "import ThermoSim; print(ThermoSim.__version__)"
```

Most of 3.2.2 is bug fixes, and most scripts run unchanged. But **four changes
alter values or types**, and one of them silently changes numbers you may have
already recorded. Read the first section even if nothing else.

---

## New in 3.2.3

Two additions, both backward-compatible defaults you can switch off.

### `Point_print()` gained a `Condition` column

Making `Q` strictly numeric in 3.2.2 was right, but it left the table showing a
bare `NaN` wherever the state is single-phase. A `Condition` column now carries
the label:

```
StatePointName       Q        Condition
             1     NaN      Superheated
             2 0.87394        Two-phase
             3 0.00000 Saturated liquid
             4     NaN       Sub-cooled
```

Pass `condition=False` for the previous columns. The full label, with its
margin from saturation, is still in `phase`.

### Cycle diagrams trace real process paths

`plot_Ts_diagram`, `plot_Ph_diagram` and `plot_hs_diagram` no longer join state
points with straight lines. An isobaric segment now shows its saturation kinks
— sub-cooled → saturated liquid → saturated vapour → superheated — a throttle
stays isenthalpic, and expansion or compression follows a constant-efficiency
condition line instead of a chord that would make entropy fall in
mid-expansion.

Pass `process_path=False` for the old polygon, or tune `path_N` (default 60)
for the sampling density. Segments that can't be traced fall back to a straight
line silently. See [Plotting](Plotting).

---

## Breaking changes

### 1. `Q` is numeric or `None` — never a string

Up to 3.2.1, `Prop.Q` was overwritten with a descriptive string for
single-phase states. The readable label now lives in a separate attribute.

```python
p = Model.add_point('water', '1', P=8e6, T=753.15)

p.Q          # 3.2.1: 'Superheated (184.99 K)'   3.2.2: None
p.phase      # 3.2.2: 'Superheated (184.99 K)'
```

| Old | New |
|---|---|
| `print(point.Q)` for a label | `print(point.phase)` |
| `if point.Q == 'Saturated liquid'` | `if point.phase == 'Saturated liquid'` |
| `if point.Q > 0.9` | still fine **inside** the dome; `None` outside |

The last one is the trap. Any comparison on `Q` now raises `TypeError` when the
point is single-phase, where it previously compared a float with a string
(which also raised, but at a different place). Guard it:

```python
if point.Q is not None and point.Q < 0.88:
    print("wet expansion")
```

This is also what makes `Separator` fail cleanly instead of crashing with
`TypeError: '<' not supported between instances of 'float' and 'str'`.

### 2. `Efficiency` is `nan`, not `"Not Applicable"`

For refrigeration and heat-pump cycles:

```python
import math

# 3.2.1
if Model.Efficiency == "Not Applicable":       # ❌ never true now
    ...

# 3.2.2
if math.isnan(Model.Efficiency):               # ✅
    print(f"COP_R = {Model.COP_R:.3f}")
```

A string in a numeric field broke plotting and every comparison. `COP_R` and
`COP_HP` are exposed as attributes.

### 3. `COP_R` and `COP_HP` have changed value — the old ones were wrong

**This one silently changes results.** Up to 3.2.1:

- `COP_R` returned `Q_out / W` — which is the **heat-pump** figure
- `COP_HP` returned `Q_out / W + 1` — which corresponds to nothing physical

Now:

| | Formula |
|---|---|
| `COP_R` | `Q_in / Power_In` — cooling |
| `COP_HP` | `Q_out / Power_In` — heating |

Verify with the first law, which requires their difference to be exactly one:

```python
print(f"{Model.COP_HP - Model.COP_R:.10f}")
```

```
1.0000000000
```

**Any recorded COP from 3.2.1 or earlier needs recomputing.** A cycle
previously reported at `COP_R = 4.27` is really `COP_R = 3.27`.

### 4. `sensitivity_index` means something different

`compute_sensitivity_indices()` used to normalise **both** axes to [0, 1]
before taking the gradient. For any monotonic, near-linear sweep the normalised
rise and run are both 1, so it returned ≈ 1.0000 for **every** parameter and
could not rank them — the one thing it exists for.

It is now the mean **elasticity**, `|(dY/dX)·(X/Y)|`: dimensionless, so
parameters in kelvin and pascals stay comparable.

```
                3.2.1     3.2.2
eta_t          1.0000    1.0076
T1             1.0000    0.2715
P_cond         1.0000    0.0719
P1             1.0000    0.0816
```

The new numbers say turbine efficiency is roughly four times as influential as
inlet temperature and twelve times as influential as either pressure. The old
ones said nothing at all.

`mean_gradient` is a new key holding the raw signed slope. Old recorded indices
carry no information; discard rather than convert them.

---

## Changes you'll probably welcome

### Mass flow propagates again with `Calculate=True`

**The most consequential fix in the release.** Since 3.1.1, `Turbine`, `Pump`
and `Compressor` kept the resolved mass flow local and never wrote it to their
ports, on the assumption the propagation graph would handle it. But that graph
is only built by `Solve()` — so the documented `Calculate=True` workflow left
every downstream point at `Mass_flowrate=None`, and the next heat exchanger
couldn't solve.

If you worked around this by setting `Mass_flowrate` on every point, you can
now remove all but the first. Leaving them in is harmless as long as they agree.

### Therminol-66 works at all

`T66.json` was missing the `entropy` block the code required, so **every**
Therminol-66 state raised `KeyError: 'entropy'`. The fluid was completely
unusable. Entropy is now integrated analytically from the Cp polynomial, and
`'T66'` is accepted as an alias. See [Fluids](Fluids).

### `Solve()` is quiet, and honest

- Silent unless `verbose=True`. A 50-point sweep no longer emits thousands of
  lines.
- Convergence uses a **relative** tolerance via the new `tol` argument
  (default `1e-8`). The old hard-coded absolute `1e-6` J/kg is ~3 × 10⁻¹³
  relative on a typical enthalpy — below what a CoolProp round-trip can
  reproduce.
- Returns `False` **and warns** when it converges with components still
  unsolved. It previously returned `True` silently.

```python
if not Model.Solve():
    print("incomplete — check the warning")
```

If a script that always "worked" now reports failures, it was probably always
failing. Read the warning.

### Heat exchangers

- A failed 3-unknown solve no longer corrupts your model. The anchor is
  validated against the solvable-case table *before* anything is written, and
  rolled back on failure. Both valid anchors are tried before giving up.
- `SimpleHEX` is idempotent — a second `Cal()` used to raise "insufficient
  inputs", which made every `Solve()` iteration report phantom failures.
- A two-sided `SimpleHEX` now solves both sides, not one.
- An over-specified `Q` is checked rather than silently ignored.
- The `effectiveness` argument is reachable. It was the last `elif` in a chain
  that had already consumed every case, so it silently did nothing.
- A cold-side-only unit reports `Ex_D = "Not Calculated"` instead of raising
  internally and printing to stdout. If you summed `Ex_D` across components,
  your total will differ — the old behaviour contributed a spurious negative.
- `LMTD` is stored on the component and shown in `__str__`.

### Solvable-case counts corrected

The module docstring claimed **18 of 20** three-unknown cases were solvable. It
is **8 of 20**. Two-unknown is **10 of 15**, not the 13 the spreadsheet's
summary line claims. The code, the per-row columns and the CHANGELOG now agree,
and the set lives in one constant so it can't drift again. See the
[HEX Solver Reference](Heat-Exchanger-Solver-Reference).

If you built on the 18/20 claim, some combinations you believed solvable were
never implemented.

### `Splitter` no longer breaks mass conservation

Re-running a splitter with refined fractions — the standard regenerative
Rankine pattern — used to poll every port and average the inferred inlet flows.
The outlets still held values from the first guess, so the average of stale
outlets and a correct inlet was wrong, and conservation failed downstream. The
known inlet is now authoritative.

### Smaller fixes

- Printing an unsolved `Source`, `Sink`, `Mixer`, `Splitter`, `Separator`,
  `Pipe` or `Expansion_valve` says `not yet solved` instead of raising.
- `ModelSummary()` skips unsolved components with a warning instead of raising
  `TypeError: unsupported operand type(s) for +=: 'float' and 'NoneType'`.
- `ModelSummary()` takes `verbose` (default `True`, so direct calls are
  unchanged).
- `plot_energy_summary()` no longer raises `NameError` on `Compressor`.
- `plot_hex_profile()` reports a clear error instead of dividing by `None`.
- `'Water'` (capitalised) removed from the incompressible list — it was
  silently losing its saturation dome.
- `tabulate` added to dependencies. A clean install then `import ThermoSim`
  previously raised `ModuleNotFoundError`.
- `Point_print()` no longer advertises private attributes.
- `custom_order` defaults to `None` rather than a mutable list.
- Bare `except:` replaced with `except Exception:` at 22 sites.
- `heat_exchangers_old.py` deleted; `.gitignore` added.

---

## Two fixes that may be missing from your build

Some 3.2.2 builds in circulation do **not** include the following two changes,
even though the release notes list them. Test before relying on either.

### `add_point()` returning the point

```python
inlet = Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
print(inlet is Model.Point['1'])
```

Should print `True`. If it prints `AttributeError: 'NoneType' object has no
attribute ...`, or `inlet` is `None`, your `add_point` is missing its `return`.
The fix is one line at the end of `ThermodynamicModel.add_point`:

```python
        if self._propagation_enabled:
            object.__setattr__(node, '_flow_propagator', self._make_propagator())
        return node
```

Until then, use the dictionary:

```python
Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
inlet = Model.Point['1']
```

### `Pipe` distinguishing `0` from unspecified

```python
Model.add_point('water', 'a', P=2e6, T=600, Mass_flowrate=1)
Model.add_point('water', 'b')
Pipe(Model, 'L', 'a', 'b', Pressure_drop=0, Temperature_drop=0, Calculate=True)
```

Should solve, giving a lossless pipe with `Ex_D = 0`. If it raises
`Pipe L: Need at least 2 of (P_in, P_out, Pressure_drop)`, your build still
defaults both drops to `0` and tests `!= 0`, so an explicitly lossless pipe is
indistinguishable from an unspecified one.

The fix is to default both parameters to `None` and test `is not None` in the
four places that compare against zero. Until then, don't create lossless pipes
— connect the components to a shared state point instead, which is better
modelling anyway.

---

## Upgrade checklist

1. `pip install --upgrade ThermoSim`, confirm `3.2.2`.
2. Search your code for `.Q` used as a label → change to `.phase`.
3. Search for comparisons on `.Q` → guard against `None`.
4. Search for `"Not Applicable"` → replace with `math.isnan()`.
5. **Recompute any recorded `COP_R` / `COP_HP`.**
6. Discard recorded `sensitivity_index` values.
7. Test the return value of every `Model.Solve()` call.
8. Re-check any `Ex_D` totals that included a cold-side-only exchanger.
9. Run the two tests above for the possibly-missing fixes.
10. Re-run your models and diff the outputs. Differences are expected in COPs,
    sensitivity indices, exergy totals, and anywhere mass flow previously went
    missing.

---

## See also

- [Installation](Installation)
- [Troubleshooting](Troubleshooting) — errors by message
- [API Reference](API-Reference) — current signatures
- [Changelog](https://github.com/Nouman090/ThermoSim/blob/main/CHANGELOG.md)
