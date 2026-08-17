# Component Overview

Every component in ThermoSim follows the same pattern: you construct it with a
model, an ID, and the names of the state points it connects. It registers
itself with the model, and when solved it fills in whatever those points were
missing.

This page covers what they all have in common. Each component's own page covers
its specifics.

---

## The common pattern

```python
Component(Model, ID, <ports...>, <settings...>, Calculate=False)
```

| Argument | Meaning |
|---|---|
| `Model` | The `ThermodynamicModel` to register with |
| `ID` | Your name for this component — the key in `Model.Component` |
| ports | **Names** of state points, as strings, not the point objects |
| settings | Efficiencies, pinch temperatures, split fractions, and so on |
| `Calculate` | Solve immediately, or defer to `Model.Solve()` |

Ports are always **string names**. You write `'1'`, not `Model.Point['1']`.

```python
Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=0.008e6)

Turbine(Model, 'T1', '1', '2', n_isen=0.85, Calculate=True)
#                    ^^^  ^^^  point names, not objects
```

You rarely need to keep the returned object — `Model.Component['T1']` finds it
again.

---

## The full set

| Component | Ports | Solves for |
|---|---|---|
| [Turbine](Turbine) | in, out | Outlet state, work produced |
| [Pump](Pump) | in, out | Outlet state, work consumed |
| [Compressor](Compressor) | in, out | Outlet state, work consumed, pressure ratio |
| [Heat Exchanger](Heat-Exchanger) | up to 4 | Up to 3 unknowns: enthalpies, mass flows, duty |
| [Thermal Energy Storage](Thermal-Energy-Storage) | 2 (hot **or** cold pair) | Outlet state, capacity, power |
| [Mixer](Mixer) | N in, 1 out | Outlet state and flow |
| [Splitter](Splitter) | 1 in, N out | Outlet flows |
| [Separator](Separator) | 1 in, 2 out | Vapour/liquid split |
| [Pipe](Pipe) | in, out | Outlet state after losses |
| [Expansion Valve](Expansion-Valve) | in, out | Outlet state (isenthalpic) |
| [Source and Sink](Source-and-Sink) | 1 | Boundary energy and exergy |

---

## Shared attributes

Every component has:

| Attribute | Type | Description |
|---|---|---|
| `ID` | `str` | The name you gave it |
| `Model` | `ThermodynamicModel` | Its model |
| `Solution_Status` | `bool` | `False` until solved successfully |
| `Ex_D` | `float` or `str` | Exergy destruction in W, or `"Not Calculated"` |
| `Cal()` | method | Solve (or re-solve) this component |

Work-transfer components add `work`. Heat exchangers add `Q`, `UA` and `LMTD`.

`Ex_D` is a `float` **or** the string `"Not Calculated"`, so test its type
before doing arithmetic:

```python
total = sum(c.Ex_D for c in Model.Component.values()
            if isinstance(c.Ex_D, (int, float)))
```

`ModelSummary()` already does this for you.

---

## `Calculate=True` or `Model.Solve()`?

This is the decision that trips people up most.

**`Calculate=True`** solves the component the moment you construct it. It works
when you can build your cycle in dependency order — each component's inputs are
already known by the time you create it. A simple Rankine cycle is like this.

**`Model.Solve()`** solves everything iteratively, in whatever order works. Use
it when the cycle has a **loop** or a **branch**, so that no single ordering
gets everything right on the first pass.

```python
# straight-through cycle: solve as you go
Turbine(Model, 'T', '1', '2', n_isen=0.85, Calculate=True)

# loops or branches: build first, solve after
Turbine(Model, 'T', '1', '2', n_isen=0.85)
Splitter(Model, 'Sp', '2', ['2a', '2b'], [0.3, 0.7])
Model.Solve()
```

Mixing the two is fine — solve what you can immediately, then call `Solve()` to
close the rest. See [The Solver](The-Solver).

---

## Printing a component

Every component has a readable `__str__`:

```python
print(Model.Component['T1'])
```

Unsolved components say so rather than raising:

```
T1 (Turbine): not yet solved.
```

> ⚠️ **Changed in 3.2.2.** `Source`, `Sink`, `Mixer`, `Splitter`, `Separator`,
> `Pipe` and `Expansion_valve` used to raise `AttributeError` or `TypeError`
> when printed before being solved.

For everything at once, use `Model.Component_print()`.

---

## Mass flow

You normally set `Mass_flowrate` on **one** point and let it spread:

- **Straight-through** components (turbine, pump, compressor, valve, pipe) copy
  it between their two ports.
- **Junctions** (mixer, splitter, separator) divide or combine it according to
  their fractions or quality.
- **Heat exchangers** treat each side independently — the hot and cold streams
  have their own flows.

If a component can't determine its flow, most warn and default to 1 kg/s rather
than failing. Check for that warning if your power numbers look suspiciously
round. See [Mass Flow Propagation](Mass-Flow-Propagation).

---

## Re-solving

`Cal()` can be called repeatedly. Components are idempotent — solving an
already-solved component recomputes the same answer rather than failing.

This matters for iterative work, and it's what `Model.Solve()` relies on
internally.

```python
hx.Cal()
hx.Cal()      # fine — same result
```

> ⚠️ **Changed in 3.2.2.** A solved `SimpleHEX` used to raise
> `insufficient inputs` on a second `Cal()`, which made every iteration of
> `Solve()` report failures that weren't real.

---

## Naming

Component IDs and point names are dictionary keys, so reusing one **replaces**
the earlier entry:

```python
Turbine(Model, 'T1', '1', '2', n_isen=0.85, Calculate=True)
Turbine(Model, 'T1', '3', '4', n_isen=0.90, Calculate=True)
# Model.Component['T1'] is now the second turbine only
```

That's occasionally what you want — re-running a [Splitter](Splitter) with a
refined fraction relies on it. Usually it's a typo. If a component seems to
have vanished from your summary, check for a duplicate ID.

---

## See also

- [The Solver](The-Solver) — how `Model.Solve()` orders and iterates
- [Model Operations](Model-Operations) — inspecting and reporting
- [Mass Flow Propagation](Mass-Flow-Propagation)
- [State Points](State-Points)
