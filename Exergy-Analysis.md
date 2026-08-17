# Exergy Analysis

Energy is conserved, so a first-law analysis can never tell you *where* a plant
is wasting its potential. Exergy — the maximum useful work a stream could
deliver against the surrounding environment — is not conserved. It is destroyed
by every irreversibility, and tracking where it goes tells you where to spend
your engineering effort.

ThermoSim computes exergy for every state point and every component
automatically.

---

## The dead state

Exergy is measured **relative to an environment**. A stream at ambient
conditions has zero exergy — not because it has no energy, but because there is
nowhere for that energy to go.

```python
Model.set_dead_state(T0=298.15, P0=101325)   # the defaults: 25 °C, 1 atm
```

Call this **before** adding points. Exergy is computed when a point solves, so
points created earlier will not see a later change.

```python
from ThermoSim.state import Prop
from ThermoSim import config

config.set_dead_state(298.15, 101325)
Prop('water', 'd', P=101325, T=298.15).ex      # 0.000000 J/kg
```

Steam at the dead state is worth exactly nothing, which is the point.

### It matters which environment you choose

```python
for T0 in (288.15, 298.15, 308.15):
    config.set_dead_state(T0=T0, P0=101325)
    p = Prop('water', 'x', P=8e6, T=753.15, Mass_flowrate=1)
    print(f"T0={T0-273.15:.0f} °C  ex={p.ex/1e3:8.2f} kJ/kg")
```

```
T0=15 °C  ex= 1431.80 kJ/kg
T0=25 °C  ex= 1368.15 kJ/kg
T0=35 °C  ex= 1305.90 kJ/kg
```

The same steam is worth 10 % more against a 15 °C environment than a 35 °C one.
A plant in Norway genuinely can extract more work from identical steam than one
in Bangladesh. When you compare designs, hold the dead state fixed — and state
what it was.

---

## Specific and total exergy

For a flowing stream:

**ex = (h − h₀) − T₀·(s − s₀)**

| Attribute | Unit | Meaning |
|---|---|---|
| `ex` | J/kg | Specific flow exergy |
| `Ex` | W | Total exergy rate, `ex × Mass_flowrate` |

`ex` is always available once a point solves. `Ex` needs a mass flow rate and
is `None` without one.

```python
p = Prop('water', 'x', P=1e6, T=500)
p.ex     # 860906.7 J/kg
p.Ex     # None
```

---

## Exergy destruction

Every component reports `Ex_D` — the exergy that entered but did not leave:

**Ex_D = ΣEx_in − ΣEx_out − W_out**

```python
Model.ModelSummary()
```

```
       Component  Ex_destruction
         Turbine   179967.035791
       Condenser   110152.838879
            Pump           -0.0
          Boiler  Not Calculated
Total Ex. destr.    290119.87467
```

`Ex_D` is a `float` **or** the string `"Not Calculated"`, so filter by type
before summing. `Model.Total_Ex_d` already does.

### Reading this table

The reversible pump destroys nothing — `-0.0` is floating-point noise on an
exact zero, and a good sanity check that the accounting works.

The turbine destroys 180 kW. Compare that with the work it *lost* to
inefficiency: an ideal turbine here produces 1266 kW and the real one 1076 kW,
a shortfall of 190 kW. The exergy destroyed accounts for it almost exactly.
**That correspondence is the whole value of exergy analysis** — it tells you
the turbine is where your work went, and how much better it could get.

The condenser destroys 110 kW while rejecting 2100 kW of heat. Almost all that
energy was worthless anyway — it's near ambient — which is precisely why a
condenser looks catastrophic on a first-law energy balance and modest on an
exergy one.

---

## Why the boiler says "Not Calculated"

A cold-side-only heat exchanger is heated by a source that isn't in your model.
Its exergy destruction depends on the temperature of that source:

**Ex_D = Ex_Q,source − (Ex_co − Ex_ci)**

Heat delivered at 2000 K carries far more exergy than the same heat at 800 K,
so without knowing the source there is no answer. ThermoSim reports
`"Not Calculated"` rather than inventing one.

To get a number, model the source explicitly — as the hot side of a real
[Heat Exchanger](Heat-Exchanger), or via a [Source](Source-and-Sink).

> ⚠️ **Changed in 3.2.2.** This case used to raise internally and print raw
> values to stdout. A brief intermediate version reported the negative of the
> cold-side gain, which made `Total_Ex_d` come out negative.

---

## Second-law efficiency

First-law efficiency compares work out with *heat* in. Second-law efficiency
compares work out with the *exergy* in — what was actually available.

```python
ex_supplied = Model.Point['1'].Ex - Model.Point['4'].Ex
print(f"exergy into feedwater : {ex_supplied/1e3:.2f} kW")
print(f"net power out         : {Model.Net_power/1e3:.2f} kW")
print(f"first-law efficiency  : {Model.Efficiency:.2f} %")
print(f"second-law efficiency : {Model.Net_power/ex_supplied*100:.2f} %")
```

```
exergy into feedwater : 1358.35 kW
net power out         : 1068.23 kW
first-law efficiency  : 33.72 %
second-law efficiency : 78.64 %
```

The same cycle is 34 % efficient by the first law and 79 % by the second.

Neither number is wrong — they answer different questions. The 34 % says most
of the *heat* leaves in the condenser, which is unavoidable: Carnot forbids
better. The 79 % says that of the *useful work potential* actually delivered to
the steam, the cycle captures nearly four fifths. The remaining fifth is the
290 kW of destruction in the table above, and that part is not forbidden by
anything — it is engineering, and it can be improved.

---

## Sign conventions

| Component | Positive `Ex_D` means |
|---|---|
| Turbine, Pump, Compressor | Irreversibility in the machine |
| Heat exchanger (two-sided) | Irreversibility from the temperature difference |
| Heat exchanger (hot side only) | Exergy discarded with the rejected heat |
| Mixer | Irreversibility from blending unequal streams |
| Splitter | Always zero — splitting is reversible |
| Expansion valve | The entire pressure drop, unrecovered |
| Source | `+Ex` entering the system |
| Sink | `−Ex` leaving the system |

Small negative values (of order 10⁻⁸) are round-off on a genuinely reversible
component. Large negative values indicate a modelling error — most often a
`HeatAdded` flag pointing the wrong way.

---

## Where to look first

Exergy analysis is most useful as a ranked list. Sort it:

```python
losses = [(c.ID, c.Ex_D) for c in Model.Component.values()
          if isinstance(c.Ex_D, (int, float))]
for name, ex in sorted(losses, key=lambda x: -x[1]):
    print(f"  {name:12s} {ex/1e3:8.2f} kW  "
          f"({ex/Model.Total_Ex_d*100:5.1f} %)")
```

```
  Turbine        179.97 kW  ( 62.0 %)
  Condenser      110.15 kW  ( 38.0 %)
  Pump            -0.00 kW  ( -0.0 %)
```

Sixty-two per cent of the destruction is in one component. Improving the
turbine by a point of isentropic efficiency will do more for this plant than
anything you can do to the pump.

[`plot_exergy_bar()` and `plot_exergy_pie()`](Plotting) draw exactly this.

---

## Common errors

**All exergy values are `None`**
No mass flow rate. `ex` will still be set; `Ex` needs a flow.

**Exergy didn't change after `set_dead_state()`**
It only affects points created afterwards. Set it first.

**`Total_Ex_d` seems too low**
Components reporting `"Not Calculated"` are excluded. Check for cold-side-only
heat exchangers.

**Large negative `Ex_D` on a heat exchanger**
Usually `HeatAdded` set the wrong way round, or hot and cold streams swapped.

**Second-law efficiency above 100 %**
You've divided by the wrong exergy input. Use the exergy *supplied to the
cycle*, not the exergy of a single stream.

---

## See also

- [State Points](State-Points) — `ex` and `Ex`
- [Model Operations](Model-Operations) — `Total_Ex_d`
- [Plotting](Plotting) — exergy bar and pie charts
- [Source and Sink](Source-and-Sink) — boundary exergy
