# Sensitivity Analysis

`SensitivityAnalyzer` runs your cycle hundreds of times with different
parameters and tabulates the results. It answers the questions you'd otherwise
answer by editing a script and squinting: which parameter matters most, where
the optimum is, whether two parameters interact.

The design rests on one idea: **you supply a build function**, and the analyzer
calls it. Each run builds a fresh model, so nothing leaks between evaluations.

---

## The build function

A function that takes a dict of parameters and returns a **solved** model.

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, HeatExchanger

def build_rankine(params):
    M = ThermodynamicModel()
    M.set_dead_state()

    M.add_point('water', '1', P=params['P1'], T=params['T1'], Mass_flowrate=1)
    M.add_point('water', '2', P=params['P_cond'])
    M.add_point('water', '3', P=params['P_cond'], Q=0)
    M.add_point('water', '4', P=params['P1'])

    Turbine(M, 'Turbine', '1', '2', n_isen=params['eta_t'], Calculate=True)
    HeatExchanger(M, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
                  Hot_In_state='2', Hot_Out_state='3',
                  Cold_In_state=None, Cold_Out_state=None, Calculate=True)
    Pump(M, 'Pump', '3', '4', n_isen=params['eta_p'], Calculate=True)
    HeatExchanger(M, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
                  Hot_In_state=None, Hot_Out_state=None,
                  Cold_In_state='4', Cold_Out_state='1', Calculate=True)
    return M
```

Three rules:

1. **Build everything inside.** A new `ThermodynamicModel` every call. Reusing
   one across runs gives you results contaminated by the previous parameters.
2. **Return a solved model.** Either `Calculate=True` throughout, or end with
   `M.Solve()`.
3. **Don't call `ModelSummary()`.** The analyzer calls it for you, with
   `verbose=False`. Calling it yourself prints a full table per evaluation
   point.

Then the base case:

```python
base = {
    'T1':     753.15,      # 480 °C
    'P1':     8e6,         # 80 bar
    'P_cond': 0.008e6,     # 0.08 bar
    'eta_t':  0.85,
    'eta_p':  1.0,
}

from ThermoSim.analysis import SensitivityAnalyzer
sa = SensitivityAnalyzer(build_rankine, base)
```

Every sweep overrides one or two keys and leaves the rest at base values.

---

## Single-parameter sweep

```python
single_sweep(param_name, values, outputs, x_label=None,
             figsize=(10, 6), plot=True, save_to=None)
```

| Parameter | Description |
|---|---|
| `param_name` | Key in `base_params` to vary |
| `values` | Array of values to try |
| `outputs` | `{display_name: callable(model) -> float}` |
| `x_label` | X-axis label (defaults to `param_name`) |
| `plot` | Draw the chart. `False` for data only. |
| `save_to` | Path to write the results CSV |

**Returns** a `DataFrame` — one column per output, plus the parameter.

```python
import numpy as np

df = sa.single_sweep(
    param_name='T1',
    values=np.arange(623.15, 873.15, 25),
    outputs={
        'Efficiency (%)': lambda m: m.Efficiency,
        'Net Power (kW)': lambda m: m.Net_power / 1e3,
    },
    x_label='Turbine inlet temperature [K]',
)
print(df.to_string(index=False))
```

```
 Efficiency (%)  Net Power (kW)     T1
      32.159746      902.481109 623.15
      32.453260      936.296107 648.15
      32.748300      968.524716 673.15
      33.047209      999.951129 698.15
      33.350935     1031.025829 723.15
      33.659734     1062.026578 748.15
      33.973499     1093.133274 773.15
      34.291923     1124.466731 798.15
      34.614601     1156.110330 823.15
      34.941077     1188.122785 848.15
```

250 K of extra superheat buys 2.8 efficiency points and 32 % more power. Worth
knowing before you argue for a more expensive boiler.

### The `outputs` dict

Anything callable on a solved model works, which means the whole model is
available, not just the headline numbers:

```python
outputs={
    'Efficiency (%)':    lambda m: m.Efficiency,
    'Net Power (kW)':    lambda m: m.Net_power / 1e3,
    'Turbine work (kW)': lambda m: m.Component['Turbine'].work / 1e3,
    'Exit quality':      lambda m: m.Point['2'].Q,
    'Exergy dest. (kW)': lambda m: m.Total_Ex_d / 1e3,
    'Boiler duty (MW)':  lambda m: m.Component['Boiler'].Q / 1e6,
}
```

`'Exit quality'` is worth including on any steam sweep — it's the constraint
that usually bites before efficiency stops improving.

### Failures don't stop the sweep

If a parameter value produces an unsolvable cycle, the analyzer warns, records
`NaN`, and carries on:

```
UserWarning: P1=25000000.0 failed: [Boiler] PPT violation ...
```

`NaN` rows are excluded from the plots automatically. Always scan for warnings
before trusting a sweep — a run of `NaN`s at one end usually means you've swept
past a physical limit, which is itself the answer.

---

## Multi-output sweep

`multi_output_sweep()` takes the same arguments and puts every output on one
chart with multiple y-axes. Use it when the outputs share an x-axis and you
want to see them trade off.

```python
df = sa.multi_output_sweep(
    param_name='P1',
    values=np.arange(4e6, 16e6, 2e6),
    outputs={
        'Efficiency (%)':    lambda m: m.Efficiency,
        'Net Power (kW)':    lambda m: m.Net_power / 1e3,
        'Turbine Work (kW)': lambda m: m.Component['Turbine'].work / 1e3,
    },
    x_label='Boiler pressure [Pa]',
)
print(df.to_string(index=False))
```

```
 Efficiency (%)  Net Power (kW)  Turbine Work (kW)         P1
      31.531053     1016.038167        1020.060583  4000000.0
      32.847578     1049.644696        1055.679778  6000000.0
      33.722098     1068.234897        1076.280944  8000000.0
      34.352785     1078.357982        1088.413302 10000000.0
      34.827371     1082.916615        1094.979526 12000000.0
      35.192272     1083.445958        1097.514790 14000000.0
```

The two curves diverge, which is the point. Efficiency keeps climbing to
14 MPa, but net power has flattened by 12 MPa and is about to fall. Raising
boiler pressure at fixed superheat moves the expansion deeper into the dome —
you gain efficiency and lose both power and blade life. Add `'Exit quality'`
to the outputs and you'll see the constraint arrive.

---

## Two-parameter contour

```python
double_sweep(param1_name, param1_values, param2_name, param2_values,
             output_name, output_func, figsize=(10, 8), save_to=None)
```

Runs the full grid — `len(p1) × len(p2)` evaluations — and draws a filled
contour. **Returns** the long-form DataFrame, not the pivot.

```python
df = sa.double_sweep(
    param1_name='T1', param1_values=np.arange(673.15, 873.15, 50),
    param2_name='P1', param2_values=np.arange(4e6, 14e6, 2e6),
    output_name='Efficiency (%)',
    output_func=lambda m: m.Efficiency,
)

print(df.pivot_table(index='P1', columns='T1',
                     values='Efficiency (%)').round(3).to_string())
```

```
T1          673.15  723.15  773.15  823.15
P1
4000000.0   30.558  31.154  31.789  32.455
6000000.0   31.889  32.478  33.099  33.745
8000000.0   32.748  33.351  33.973  34.615
10000000.0  33.343  33.973  34.608  35.252
12000000.0  33.762  34.434  35.089  35.743
```

Read it in both directions. Down a column (raising pressure at fixed
temperature) gains about 3.2 points; across a row (raising temperature at fixed
pressure) gains about 1.9. Pressure is the stronger lever here — but the
column gains are shrinking as you descend, and temperature's aren't. That
curvature is exactly what a contour plot shows and a pair of single sweeps
doesn't.

Watch the cost: the grid above is 20 runs, but 20 × 20 is 400.

---

## Sensitivity indices

```python
compute_sensitivity_indices(df, param_name, output_name)
```

Reduces a sweep to a few numbers, so parameters in different units can be
ranked against each other.

```python
for p, vals in (('T1',     np.arange(623.15, 873.15, 25)),
                ('eta_t',  np.arange(0.70, 1.01, 0.05)),
                ('P_cond', np.arange(0.005e6, 0.02e6, 0.002e6)),
                ('P1',     np.arange(4e6, 16e6, 1e6))):
    d = sa.single_sweep(p, vals,
                        outputs={'Efficiency (%)': lambda m: m.Efficiency},
                        plot=False)
    idx = sa.compute_sensitivity_indices(d, p, 'Efficiency (%)')
    print(f"{p:8s} S={idx['sensitivity_index']:7.4f}  "
          f"E={idx['mean_elasticity']:+8.4f}  "
          f"grad={idx['mean_gradient']:+.4e}  "
          f"corr={idx['correlation']:+.4f}")
```

```
T1       S= 0.2715  E= +0.2715  grad=+1.2361e-02  corr=+0.9998
eta_t    S= 1.0076  E= +1.0076  grad=+3.9972e+01  corr=+1.0000
P_cond   S= 0.0719  E= -0.0719  grad=-2.2027e-04  corr=-0.9868
P1       S= 0.0816  E= +0.0816  grad=+3.4650e-07  corr=+0.9716
```

| Key | Meaning |
|---|---|
| `sensitivity_index` | Mean **elasticity**, `\|(dY/dX)·(X/Y)\|` — "a 1 % change in the parameter moves the output by S %". Dimensionless, always positive. |
| `mean_elasticity` | The same average **with its sign**: negative when the output falls as the parameter rises. `sensitivity_index` averages the magnitudes instead, so the two differ only in sign when the output moves one way across the whole sweep. |
| `mean_gradient` | Raw slope, in output units per parameter unit. Carries the sign. |
| `correlation` | Pearson correlation over the sweep |
| `output_range`, `output_min`, `output_max` | Output span |
| `param_min`, `param_max` | The range swept |

### Reading these

Turbine efficiency dominates at S ≈ 1.01 — cycle efficiency is very nearly
*proportional* to it, which is what an elasticity of 1 means and exactly what
first-law reasoning predicts. Inlet temperature is a quarter as influential.
Boiler and condenser pressures are an order of magnitude weaker again.

So: **spend your money on the turbine.** A point of isentropic efficiency
returns roughly four times what a point of anything else does.

Two cautions. `sensitivity_index` is a mean of **absolute** elasticity, so it
never tells you *direction* — `P_cond` has a strongly negative gradient (lower
condenser pressure is better) and its index is still positive. Read
`mean_elasticity` for the sign in the same dimensionless units (here
`-0.0719`: a 1 % rise in condenser pressure lowers efficiency by about 0.07 %, relative), or
`mean_gradient` / `correlation` for the sign in raw units.

Both are **local** measures — a per-1 % change evaluated between consecutive
sweep points. For a finite change in the parameter, use the arc form
`(dY/Y_mid)/(dX/X_mid)` rather than extrapolating the index.

And elasticity is only meaningful over the range you swept. A parameter that's
influential from 0.70 to 1.00 may be flat from 0.95 to 1.00. Quote the range
with the number.

> ⚠️ **Changed in 3.2.2.** `sensitivity_index` used to normalise **both** axes
> to [0, 1] before taking the gradient. For any monotonic, near-linear sweep
> the normalised rise and run are both 1, so it returned ≈ 1.0000 for every
> parameter and could not rank anything — the one thing it exists to do. All
> four numbers above were previously `1.0000`. Recorded values from 3.2.1 or
> earlier carry no information; recompute them. `mean_gradient` is new.

> ⚠️ **New in 3.5.0.** `mean_elasticity` — the signed counterpart of
> `sensitivity_index`. Nothing else changed: `sensitivity_index` is still the
> mean absolute elasticity, so every value above is unchanged.

---

## Saving and reloading

Sweeps are slow enough that you don't want to repeat them.

```python
df = sa.single_sweep('T1', T_values, outputs={...},
                     save_to='sweep_T1.csv')
```

```
Results saved to: sweep_T1.csv
```

By default `save_results()` **won't overwrite** — it appends a timestamp and
warns. Pass `overwrite=True` if you mean it:

```python
sa.save_results(df, 'sweep_T1.csv', overwrite=True)
df = sa.load_results('sweep_T1.csv')
```

### Re-plotting saved data

You can analyse a CSV without a build function at all — useful for data from a
colleague, or from a run on a bigger machine:

```python
sa2 = SensitivityAnalyzer()                    # no build_func needed

df = sa2.analyze_csv('sweep_T1.csv',
                     param_name='T1',
                     output_names=['Efficiency (%)', 'Net Power (kW)'])

pivot = sa2.analyze_csv_double('grid.csv', 'T1', 'P1', 'Efficiency (%)')
```

`analyze_csv` sorts by the parameter first, so an out-of-order file still plots
cleanly. Both raise a clear `ValueError` if a named column isn't in the file.

### Comparing two runs

```python
from ThermoSim.analysis import compare_csv_files

compare_csv_files('baseline.csv', 'reheat.csv',
                  param_name='T1',
                  output_names=['Efficiency (%)'],
                  labels=['simple', 'with reheat'])
```

Overlays both datasets on one axis per output. The natural way to show that a
design change helps across a whole operating range rather than at one point.

---

## Cost

Every evaluation builds and solves a complete model. A simple Rankine cycle is
milliseconds; a combined cycle with pinch-analysis exchangers is a few hundred
each, and root-finding cost is not constant across the parameter space.

- Start with 5–10 points to check the shape, then refine.
- A 20 × 20 contour is 400 solves. Try 8 × 8 first.
- `plot=False` skips figure creation, which matters in a loop.
- On a headless machine set `matplotlib.use('Agg')` before importing, or the
  sweep will stall trying to open a window.

---

## Common problems

**`ValueError: build_func is required for sweep analysis`**
You constructed `SensitivityAnalyzer()` with no build function. Fine for
`analyze_csv`, not for a sweep.

**Every result is identical**
Your build function ignores `params` and uses hard-coded numbers. Every value
it should vary must come from the dict.

**Every result is `NaN`**
The build function raises on every call. Call it once by hand with `base` and
read the traceback.

**A table appears for every evaluation point**
Your build function calls `ModelSummary()`. Remove it — the analyzer calls it
with `verbose=False`.

> ⚠️ **Changed in 3.2.2.** `ModelSummary()` printed unconditionally, so a
> 50-point sweep emitted thousands of lines regardless. It now takes `verbose`.

**`UserWarning: compute_sensitivity_indices: 'X' does not vary`**
You passed a constant array. There's no sensitivity to compute.

**`Output 'X' extraction failed at ...`**
The lambda raised — usually `m.Point['2'].Q` on a run where the outlet left the
dome and `Q` became `None`. Guard it:
`lambda m: m.Point['2'].Q if m.Point['2'].Q is not None else 1.0`.

**Efficiency is `nan` in every row of a refrigeration sweep**
Correct behaviour: refrigeration cycles report `COP_R` and `COP_HP` and leave
`Efficiency` as `nan`. Sweep the COP instead.

**`UserWarning: File exists. Saving as: sweep_20260815_143022.csv`**
`save_results` won't overwrite by default. Pass `overwrite=True`.

---

## See also

- [Model Operations](Model-Operations) — the attributes your lambdas read
- [Plotting](Plotting) — single-model diagrams
- [Exergy Analysis](Exergy-Analysis) — a better "what should I improve" metric
- [Example ORC](Example-ORC) — a sweep that finds a genuine optimum
