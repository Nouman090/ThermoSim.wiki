# Tutorial

The [Quick Start](Quick-Start) showed you a working cycle. This page explains
the workflow well enough that you can build your own — including the parts that
aren't obvious until you get them wrong.

We'll build a Rankine cycle, improve it with reheat, then look at what changes
when a cycle has a branch.

---

## The mental model

ThermoSim thinks of a cycle as **state points connected by components**.

- A **state point** is a location — the steam leaving the boiler. It holds a
  complete thermodynamic state plus a mass flow rate.
- A **component** is a process between two (or more) points — a turbine, a
  heat exchanger.

You describe what you know. Components fill in what you don't.

That last sentence is the whole design. You do *not* compute the turbine outlet
enthalpy and then tell ThermoSim about it. You tell it the outlet **pressure**
and the isentropic efficiency, and it works out the enthalpy. The skill in
using ThermoSim well is knowing what to leave out.

---

## Step 1: the container

```python
from ThermoSim import ThermodynamicModel

Model = ThermodynamicModel()
Model.set_dead_state()
```

`set_dead_state()` defaults to 25 °C and 1 atm. It sets the reference
environment against which exergy is measured, and it must come **before** you
add points — exergy is computed at the moment a point solves, and points
already created won't be revisited.

If you're comparing designs, hold the dead state fixed across all of them and
say what it was. Steam is worth about 10 % more against a 15 °C environment
than a 35 °C one; see [Exergy Analysis](Exergy-Analysis).

---

## Step 2: state points

A pure substance's state is fixed by **exactly two** independent intensive
properties. Give any two of `P T H S Q D` and CoolProp computes the rest.

```python
Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
```

Everything is SI. `8e6` Pa is 80 bar; `753.15` K is 480 °C. Bar and Celsius
appear in printed output only, never in input — this trips up nearly everyone
once.

`Mass_flowrate` doesn't count toward the two. It's extensive, not a state
property, and it's optional: without it you still get every specific quantity
(`H`, `S`, `ex`), just not the extensive ones (power, duty, `Ex`).

### Deliberately incomplete points

```python
Model.add_point('water', '2', P=0.008e6)
```

One property. This point cannot solve yet, and that's correct — it's a turbine
outlet, and the turbine will supply its enthalpy. `Solution_Status` stays
`False` until then.

Knowing which points to leave incomplete is the core skill:

| Point is | Give it | Because |
|---|---|---|
| Turbine / pump / compressor outlet | pressure only | The component computes `H` from the efficiency |
| Expansion valve outlet | pressure only | `H` is copied from the inlet |
| Condenser outlet | `P` and `Q=0` | You're specifying saturated liquid — a real design choice |
| Boiler outlet | `P` and `T` | Both are design specifications |

Over-specifying is the most common beginner error. If you give the turbine
outlet both a pressure *and* a temperature, you've told it the answer, and if
your answer disagrees with the efficiency you asked for, ThermoSim will warn
you about the inconsistency rather than silently pick one.

### Which two properties

Inside the saturation dome, `P` and `T` are **not independent** — at 1 bar
water boils at 99.97 °C whatever the quality. Use `P` with `Q`, or `P` with
`H`:

```python
Model.add_point('water', '3', P=0.008e6, Q=0)      # saturated liquid ✅
Model.add_point('water', '3', P=0.008e6, T=314.6)  # ambiguous ❌
```

Outside the dome, `P, T` is fine and usually the most natural pair. See
[Fluids](Fluids) for a full table.

---

## Step 3: components

```python
from ThermoSim import Turbine

Turbine(Model, 'Turbine', '1', '2', n_isen=0.85, Calculate=True)
```

The shape is always the same: model, ID, ports, settings.

**Ports are names, not objects.** You write `'1'`, not `Model.Point['1']`.
This is what lets components be created before the points they'll write to are
solvable.

**The ID is a dictionary key.** Reusing one *replaces* the earlier component.
That's occasionally useful (re-running a splitter with a refined fraction
depends on it) but usually it's a typo. If a component vanishes from your
summary, look for a duplicate ID.

**You rarely need the return value.** `Model.Component['Turbine']` finds it
again. Capture it if you want to read `.work` immediately.

### `Calculate=True` versus `Model.Solve()`

This is the decision that causes the most confusion, and the rule is simple:

> **`Calculate=True`** works if you can create components in an order where
> each one's inputs are already known. **`Model.Solve()`** is for everything
> else.

A simple Rankine cycle is orderable: turbine (inlet known) → condenser (inlet
just filled in) → pump → boiler. Each step's input arrived in the previous
step.

A regenerative cycle is not, because the extraction fraction depends on
enthalpies that depend on the extraction fraction. For those, build the
components without `Calculate=True` and call `Model.Solve()`, which retries
everything until it stops changing.

Mixing the two is fine. Solve what you can immediately, then call `Solve()` to
close the rest.

---

## Step 4: the full cycle

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', '1', P=8e6,     T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=0.008e6)
Model.add_point('water', '3', P=0.008e6, Q=0)
Model.add_point('water', '4', P=8e6)

Turbine(Model, 'Turbine', '1', '2', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='2', Hot_Out_state='3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump', '3', '4', n_isen=1.0, Calculate=True)
HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='4', Cold_Out_state='1', Calculate=True)

Model.ModelSummary(verbose=False)
print(f"η = {Model.Efficiency:.2f} %,  net = {Model.Net_power/1e3:.1f} kW")
```

```
η = 33.72 %,  net = 1068.2 kW
```

### Reading the heat exchangers

```python
Hot_In_state='2', Hot_Out_state='3',
Cold_In_state=None, Cold_Out_state=None,
```

A heat exchanger has four ports. Setting a pair to `None` makes it one-sided:
the condenser has a hot side (the steam) and no modelled cold side, so it just
reports how much heat left. The boiler is the mirror image.

`HeatAdded` tells `ModelSummary()` how to classify the duty: `True` for heat
into the cycle, `False` for heat rejected, `None` for internal recuperation
that shouldn't count as either.

`HEX_type='SimpleHEX'` is a pure energy balance. When you model *both* streams
and want a physically realisable exchanger with a guaranteed temperature
approach, switch to `'double_pipe'`, `'Condenser'` or `'Evaporator'` — those
run a full pinch analysis and can solve for unknowns you didn't supply. See
[Heat Exchanger](Heat-Exchanger).

---

## Step 5: reading the answer

Three views, increasingly detailed.

```python
Model.ModelSummary()        # energy + exergy tables
Model.Point_print()         # every state
Model.Component_print()     # every component
```

`ModelSummary()` also sets attributes you can use programmatically:

```python
Model.Efficiency     # 33.72   (% — or nan for a refrigeration cycle)
Model.Net_power      # 1068234.9  W
Model.Q_in           # 3167759.3  W
Model.Total_Ex_d     # 290119.9   W
Model.COP_R          # None for a power cycle
```

`Point_print()` returns its DataFrame, so it composes with anything pandas
does:

```python
df = Model.Point_print(header=['StatePointName', 'T', 'P', 'phase'])
df.to_csv('states.csv', index=False)
```

Full detail on all of this in [Model Operations](Model-Operations).

---

## Step 6: improving the cycle

Look at the turbine exit:

```python
print(Model.Point['2'].phase)
```

```
Two-phase (Q=0.8739)
```

87 % quality. Real turbine blades erode below about 88 %, so this design is
marginal. The textbook fix is **reheat**: expand partway, return the steam to
the boiler, expand again.

That means two turbines and one more heat exchanger:

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

P_hi, P_re, P_lo = 8e6, 0.7e6, 0.008e6

Model.add_point('water', '1', P=P_hi, T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=P_re)
Model.add_point('water', '3', P=P_re, T=753.15)     # reheated to 480 °C again
Model.add_point('water', '4', P=P_lo)
Model.add_point('water', '5', P=P_lo, Q=0)
Model.add_point('water', '6', P=P_hi)

Turbine(Model, 'HP Turbine', '1', '2', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Reheater', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='2', Cold_Out_state='3', Calculate=True)
Turbine(Model, 'LP Turbine', '3', '4', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='4', Hot_Out_state='5',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump', '5', '6', n_isen=1.0, Calculate=True)
HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='6', Cold_Out_state='1', Calculate=True)

Model.ModelSummary(verbose=False)
print(f"η = {Model.Efficiency:.2f} %,  net = {Model.Net_power/1e3:.1f} kW")
print(f"turbine exit: {Model.Point['4'].phase}")
```

```
η = 35.40 %,  net = 1335.6 kW
turbine exit: Superheated (18.47 K)
```

Both problems solved at once. Efficiency rises from 33.72 % to 35.40 %, net
power by 25 %, and the exit is now **superheated** rather than 87 % wet — there
is no `Q` at all, because the expansion never enters the dome.

Note what changed structurally: nothing about the workflow. Two more points,
one more component, still buildable in order, still `Calculate=True`. Adding
detail to a ThermoSim model is additive.

> Notice also that `Q` is `None` at point `'4'` now, not a number. `Q` is
> numeric **only inside the dome**; outside it, quality is undefined. The
> readable label always lives in `phase`. Code like `if point.Q > 0.9:` will
> raise a `TypeError` on a superheated point — test `phase`, or check for
> `None` first.

---

## Step 7: when ordering fails

Everything so far was orderable. Now add an open feedwater heater: bleed 20 %
of the steam partway down the turbine and mix it into the feedwater.

The problem is circular. The extraction fraction is set by the enthalpies
around the mixer, and those enthalpies depend on the extraction fraction. No
build order gets it right in one pass.

Two ways out.

**Let the solver iterate.** Build without `Calculate=True`, then:

```python
Model.Solve()
```

`Solve()` calls `Cal()` on every component repeatedly until the state points
stop changing. Components that fail early are skipped and retried once their
inputs arrive. Watch it with `Solve(verbose=True)`.

**Always check the return value.** "Converged" means the points stopped
changing — which is also what happens when a component simply never solves:

```python
if not Model.Solve():
    print("incomplete — check the warning above")
```

ThermoSim checks the component list as well as the numbers and warns when they
disagree, but the return value is the thing to test in a script.

**Or solve the loop by hand.** For a feedwater heater the algebra is one line,
so a first pass with a guessed fraction, then a re-run with the real one, is
often clearer than iteration:

```python
Splitter(Model, 'Splitter', '2', ['2a', '2b'], [0.5, 0.5], Calculate=True)

y = ((Model.Point['6'].H - Model.Point['5'].H) /
     (Model.Point['2a'].H - Model.Point['5'].H))

Splitter(Model, 'Splitter', '2', ['2a', '2b'], [y, 1-y], Calculate=True)
```

Re-using the ID replaces the splitter, and the known inlet flow is
authoritative, so the outlets are recomputed from scratch rather than blended
with their stale values.

The complete cycle is on
[Example Regenerative Rankine](Example-Regenerative-Rankine).

---

## Step 8: mass flow

You set `Mass_flowrate` on **one** point. It spreads:

- straight-through components copy it between their two ports
- junctions divide or combine it by fraction or quality
- heat exchangers treat their hot and cold sides as independent streams

Check it whenever flows look wrong:

```python
Model.enable_flow_propagation()
Model.flow_graph_summary()
```

```
  1 (1.0000 kg/s)  →  2 (1.0000 kg/s)
  2 [SPLIT] (1.0000 kg/s)  →  2a (0.1965 kg/s)
  2 [SPLIT] (1.0000 kg/s)  →  2b (0.8035 kg/s)
  2a (0.1965 kg/s)  →  6 [MIXER] (1.0000 kg/s)
  ...
```

You can verify conservation by eye. If a component can't find a flow it warns
and defaults to 1 kg/s — so if your power numbers look suspiciously round,
check for that warning. See [Mass Flow Propagation](Mass-Flow-Propagation).

---

## Step 9: analysis

Once a model solves, three tools turn it into insight.

**Exergy** tells you where the work went:

```python
losses = [(c.ID, c.Ex_D) for c in Model.Component.values()
          if isinstance(c.Ex_D, (int, float))]
for name, ex in sorted(losses, key=lambda x: -x[1]):
    print(f"  {name:12s} {ex/1e3:8.2f} kW")
```

`Ex_D` is a float **or** the string `"Not Calculated"` — the latter for a
one-sided boiler, whose destruction depends on a source temperature the
component can't know. Always filter by type before summing. See
[Exergy Analysis](Exergy-Analysis).

**Plots** show the cycle shape:

```python
from ThermoSim.plotting import CyclePlotter
CyclePlotter(Model).plot_Ts_diagram(['1', '2', '3', '4', '1'])
```

**Sweeps** replace guessing with data:

```python
from ThermoSim.analysis import SensitivityAnalyzer
```

You wrap your cycle in a build function and let the analyzer call it hundreds
of times. See [Sensitivity Analysis](Sensitivity-Analysis).

---

## A checklist for your own cycle

1. Sketch it and number the points.
2. `ThermodynamicModel()` and `set_dead_state()` first.
3. Add every point before any component that references it.
4. Give each point exactly what you *know* — usually pressure for outlets.
5. Set `Mass_flowrate` once.
6. Use `Calculate=True` if you can order it; otherwise build then `Solve()`.
7. Check `Solve()`'s return value, or `Solution_Status` on each component.
8. `ModelSummary()`, then `Point_print()` if something looks off.
9. `flow_graph_summary()` if flows look off.

---

## See also

- [State Points](State-Points) · [Fluids](Fluids)
- [Component Overview](Component-Overview) · [The Solver](The-Solver)
- [Examples](Example-Simple-Rankine) — six complete cycles
- [Troubleshooting](Troubleshooting)
