# Source and Sink

`Source` and `Sink` mark the boundaries of an open system. They don't transform
anything — they account for energy and exergy entering or leaving your model.

Use them when your system is **not** a closed loop: a once-through boiler,
a heat-recovery unit taking exhaust from somewhere else, cooling water drawn
from a river and returned to it.

A closed cycle needs neither.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Source, Sink

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'o', P=1e6, T=500, Mass_flowrate=1)
src = Source(Model, 'Src', 'o', Calculate=True)
print(src)
```

```
Src (Source):
  Energy supply  : 2891218.30 W
  Mass flow      : 1.0000 kg/s
  Exergy         : 860906.6783024753
  Solved         : True
```

A `Sink` on the same state reports the mirror image — the same energy, with
exergy negated, because it is leaving rather than entering.

---

## Parameters

`Source(Model, ID, Out_state, Calculate=False)`
`Sink(Model, ID, In_state, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this boundary |
| `Out_state` / `In_state` | `str` | – | The point where the stream enters (Source) or leaves (Sink) |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

Note the asymmetry: a `Source` names an **outlet** (it feeds the system) and a
`Sink` names an **inlet** (the system feeds it).

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `energy_supply` | W | `ṁ·h` at the boundary state |
| `Ex_D` | W | Exergy crossing the boundary — positive in, negative out |
| `Solution_Status` | `bool` | `True` once solved |

---

## Sign convention

`energy_supply` is `ṁ·h` and is positive for both. What differs is exergy: a
source contributes `+Ex`, a sink `−Ex`.

This means the two components do not cancel in `ModelSummary()`'s exergy total
unless the stream leaves in the same state it arrived — which is exactly the
behaviour you want, since the difference is the exergy your system consumed.

Because `energy_supply` is based on absolute enthalpy, its value depends on the
fluid's reference state and is only meaningful **as a difference** between two
points, not on its own. Compare a source and sink pair; don't read either
number in isolation.

---

## Worked example: an open cooling-water circuit

River water enters at 15 °C, absorbs heat in a condenser and returns at 25 °C.

```python
from ThermoSim import ThermodynamicModel, Source, Sink, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'cw_in',  P=2e5, T=288.15, Mass_flowrate=50)
Model.add_point('water', 'cw_out', P=2e5, T=298.15, Mass_flowrate=50)

src = Source(Model, 'River in',  'cw_in',  Calculate=True)
snk = Sink  (Model, 'River out', 'cw_out', Calculate=True)

print(f"energy in  : {src.energy_supply/1e6:8.3f} MW")
print(f"energy out : {snk.energy_supply/1e6:8.3f} MW")
print(f"heat picked up : {(snk.energy_supply - src.energy_supply)/1e6:.3f} MW")
print(f"exergy in  : {src.Ex_D/1e3:8.1f} kW")
print(f"exergy out : {snk.Ex_D/1e3:8.1f} kW")
```

```
energy in  :    3.159 MW
energy out :    5.251 MW
heat picked up : 2.092 MW
exergy in  :     40.8 kW
exergy out :     -4.9 kW
```

The absolute energy figures are large and reference-dependent; their
**difference**, 2.09 MW, is the physically meaningful quantity — the heat the
cooling water carried away.

The exergy figures are far smaller than the energy ones — 41 kW against
3.16 MW. That gap is the point of second-law accounting: cooling water near
ambient carries plenty of *energy* but almost no *useful work potential*.
Note also that both boundary points need their own `Mass_flowrate`; a Source
and a Sink are not connected to each other, so nothing propagates between them.

See [Exergy Analysis](Exergy-Analysis) for how the dead state sets these
numbers.

---

## Common errors

**`River out: Inlet mass flow rate is missing`**
A boundary needs a flow rate to report energy or exergy, and Sources and Sinks
are standalone — they have no partner port to inherit from. Set
`Mass_flowrate` explicitly on every boundary point.

**Source and Sink attached to the same point**
Legal but meaningless — nothing happens between them. Use two distinct points.

**Energy figures look absurdly large**
They're absolute enthalpies, which depend on the fluid's reference state.
CoolProp puts water's `h ≈ 0` near the triple point, so any hot state gives a
big number. Always take differences.

**Using them in a closed cycle**
A closed loop conserves its own mass and energy; adding a source and sink will
double-count. Leave them out.

---

## See also

- [Exergy Analysis](Exergy-Analysis) — the dead state and sign conventions
- [Model Operations](Model-Operations) — how the summary aggregates components
- [Heat Exchanger](Heat-Exchanger)
