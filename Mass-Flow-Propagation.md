# Mass Flow Propagation

You set `Mass_flowrate` on one point. ThermoSim works out the rest.

```python
Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)   # only here
Model.add_point('water', '2', P=0.008e6)
Model.add_point('water', '3', P=0.008e6, Q=0)
Model.add_point('water', '4', P=8e6)
# ... build components ...
Model.Solve()

# every point now has a flow rate
```

Two mechanisms do this: components copying flow between their own ports, and a
model-wide **flow graph** that handles branches.

---

## Mechanism 1: components

Straight-through components — [Turbine](Turbine), [Pump](Pump),
[Compressor](Compressor), [Pipe](Pipe),
[Expansion Valve](Expansion-Valve) — carry one stream, so inlet and outlet
flows are equal by definition. Each writes the flow to whichever port is
missing it, in either direction.

This needs no graph and happens whenever the component solves, including with
`Calculate=True`.

> ⚠️ **Changed in 3.2.2.** Versions 3.1.1–3.2.1 kept the flow local and never
> wrote it back, on the assumption the graph would handle it. But the graph is
> only built by `Solve()`, so cycles built with `Calculate=True` left every
> downstream point at `Mass_flowrate=None`. This was the single biggest bug in
> 3.2.1 — see the [Migration Guide](Migration-Guide).

---

## Mechanism 2: the flow graph

Junctions can't be handled by simple copying: a [Splitter](Splitter) divides
one flow into several, a [Mixer](Mixer) combines several into one, and a
[Separator](Separator) divides by quality.

`Model.Solve()` builds a directed graph of every point-to-point connection,
attaches a propagator to each point, and replays the flow rates you set. When a
flow is assigned anywhere, it spreads outward through the graph — multiplied by
split fractions, summed at mixers.

`Solve()` does this automatically. To build the graph without solving:

```python
Model.enable_flow_propagation()
Model.disable_flow_propagation()
```

---

## Inspecting the network

```python
Model.flow_graph_summary()
```

```
============================================================
  FLOW NETWORK SUMMARY
============================================================
  1 (1.0000 kg/s)  →  2 (1.0000 kg/s)
  2 [SPLIT] (1.0000 kg/s)  →  2a (0.2000 kg/s)
  2 [SPLIT] (1.0000 kg/s)  →  2b (0.8000 kg/s)
  2a (0.2000 kg/s)  →  6 [MIXER] (1.0000 kg/s)
  2b (0.8000 kg/s)  →  3 (0.8000 kg/s)
  3 (0.8000 kg/s)  →  4 (0.8000 kg/s)
  4 (0.8000 kg/s)  →  5 (0.8000 kg/s)
  5 (0.8000 kg/s)  →  6 [MIXER] (1.0000 kg/s)
  6 (1.0000 kg/s)  →  7 (1.0000 kg/s)
  7 (1.0000 kg/s)  →  1 (1.0000 kg/s)
============================================================
```

This is a regenerative Rankine cycle with a 20 % extraction. One kilogram per
second was set at point `'1'`; everything else was derived. The `[SPLIT]` and
`[MIXER]` tags mark where flow divides and recombines, and you can check
conservation by eye — 0.2 + 0.8 = 1.0 at both.

This is the first thing to run when flows look wrong.

---

## Heat exchangers are different

A [Heat Exchanger](Heat-Exchanger) has **two independent streams**. Its hot and
cold sides each resolve their own flow, and nothing crosses between them —
which is correct, since they're physically separate fluids.

So a boiler does *not* connect its cold-side flow to some hot-side utility. If
both sides are real streams in your cycle, they each need a flow from their own
branch.

---

## Where flows come from

In priority order:

1. **You set it** on a point via `add_point(..., Mass_flowrate=...)`
2. **A component copies it** from its other port
3. **The graph propagates it** across a junction
4. **A heat exchanger derives it** from `Q = ṁ·ΔH`
5. **A default of 1 kg/s**, with a warning

That last one is a fallback, not a feature:

```
UserWarning: Mass-flow rate through Pipe1 set to 1 kg/s (none was given).
```

If your power figures look suspiciously round, check for this warning.

---

## Worked example: tracing an extraction

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, Splitter, Mixer, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

pts = [('1', dict(P=8e6, T=753.15, Mass_flowrate=1)),   # flow set ONCE
       ('2', dict(P=0.7e6)),   ('2a', dict(P=0.7e6)),
       ('2b', dict(P=0.7e6)),  ('3',  dict(P=0.008e6)),
       ('4', dict(P=0.008e6, Q=0)), ('5', dict(P=0.7e6)),
       ('6', dict(P=0.7e6)),   ('7',  dict(P=8e6))]
for name, kw in pts:
    Model.add_point('water', name, **kw)

Turbine(Model, 'turbine1', '1', '2', n_isen=0.85)
Splitter(Model, 'Splitter', '2', ['2a', '2b'], [0.2, 0.8])
Turbine(Model, 'turbine2', '2b', '3', n_isen=0.85)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='3', Hot_Out_state='4',
              Cold_In_state=None, Cold_Out_state=None)
Pump(Model, 'Pump1', '4', '5', n_isen=1.0)
Mixer(Model, 'Mixer', ['5', '2a'], '6')
Pump(Model, 'Pump2', '6', '7', n_isen=1.0)
HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='7', Cold_Out_state='1')

Model.Solve()

for name in ('1', '2', '2a', '2b', '3', '4', '5', '6', '7'):
    print(f"  {name:3s} {Model.Point[name].Mass_flowrate:.4f} kg/s")
```

```
  1   1.0000 kg/s
  2   1.0000 kg/s
  2a  0.2000 kg/s
  2b  0.8000 kg/s
  3   0.8000 kg/s
  4   0.8000 kg/s
  5   0.8000 kg/s
  6   1.0000 kg/s
  7   1.0000 kg/s
```

One assignment produced nine. The extraction leaves the main path at `'2a'`,
rejoins at the mixer, and the flow closes back to 1 kg/s.

---

## Re-running a junction

The **inlet is authoritative** when it's known. If you re-run a splitter with
different fractions, the outlets are recomputed from the inlet rather than
averaged with their stale values.

This matters because refining an extraction fraction is a two-pass operation:

```python
Splitter(Model, 'Sp', '2', ['2a', '2b'], [0.5, 0.5], Calculate=True)  # guess
y = ...                                                                # refine
Splitter(Model, 'Sp', '2', ['2a', '2b'], [y, 1-y], Calculate=True)    # correct
```

> ⚠️ **Changed in 3.2.2.** Earlier versions polled every port and averaged, so
> the second call mixed old outlet flows with the correct inlet and broke mass
> conservation downstream.

---

## Common problems

**A point still has `Mass_flowrate = None`**
Nothing connects it to a point that has one. Run `flow_graph_summary()` and
look for a missing edge — usually a component referencing a point name that
doesn't match.

**Flows don't add up at a junction**
Check the split fractions sum to 1. If they don't, ThermoSim normalises them
with a warning, and the effective split isn't what you wrote.

**`Mass-flow rate mismatch in X: inlet=2.0, outlet=1.0 kg/s`**
You set flows on both ports of a single-stream component and they disagree. Set
it on one port only.

**Everything is 1 kg/s**
The default fallback fired. You never set a flow anywhere, or the point you set
it on isn't connected to the rest.

**Flows are right but the summary is empty**
Flow propagation and component solving are separate. Check
`Solution_Status` — see [The Solver](The-Solver).

---

## See also

- [The Solver](The-Solver)
- [Splitter](Splitter) · [Mixer](Mixer) · [Separator](Separator)
- [Example Regenerative Rankine](Example-Regenerative-Rankine)
