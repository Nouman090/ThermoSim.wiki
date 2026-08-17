# State Points

A **state point** is one location in your cycle — the steam leaving the boiler,
the water entering the pump. It holds the fluid's complete thermodynamic state
at that location, plus its mass flow rate.

State points are `Prop` objects. You almost never create one directly; you call
`Model.add_point()` and ThermoSim creates it for you.

---

## The two-property rule

A pure substance's state is fixed by **exactly two** independent intensive
properties. Give ThermoSim any two and it computes the rest through CoolProp.

```python
from ThermoSim import ThermodynamicModel

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
print(Model.Point['1'])
```

```
State: 1
  Fluid     : water
  P         : 8000000.00 Pa  (80.00 bar)
  T         : 480.00 °C  (753.15 K)
  H         : 3349645.17 J/kg
  S         : 6661.2637 J/(kg·K)
  Q         : None
  Phase     : Superheated (184.99 K)
  Mass flow : 1 kg/s
  ex        : 1368149.834266134 J/kg
  Ex        : 1368149.834266134 W
```

Two properties in, everything else out. `Mass_flowrate` doesn't count toward
the two — it's extensive, not a state property.

---

## Parameters

`Model.add_point(fluid, name, **properties)`

| Parameter | Type | Description |
|---|---|---|
| `fluid` | `str` | CoolProp fluid name, e.g. `'water'`, `'R134a'`, `'Air'`. See [Fluids](Fluids). |
| `name` | `str` | Your label for this point — `'1'`, `'turbine_out'`. Used as the key in `Model.Point`. |
| `Mass_flowrate` | `float`, optional | kg/s. Needed for power, duty and total exergy. |

Give **exactly two** of the following:

| Property | Unit | Notes |
|---|---|---|
| `P` | Pa | Pressure. `8e6` is 80 bar. |
| `T` | K | Temperature. `753.15` is 480 °C. |
| `H` | J/kg | Specific enthalpy. |
| `S` | J/(kg·K) | Specific entropy. |
| `Q` | – | Vapour quality, 0 to 1. Only meaningful inside the saturation dome. |
| `D` | kg/m³ | Density. |

> **Units are always SI.** Pascals, kelvin, J/kg, kg/s. Bar, °C and kJ appear
> only in printed output, never in input.

---

## Attributes

After a point solves, these are available:

| Attribute | Unit | Description |
|---|---|---|
| `P` `T` `H` `S` `Q` `D` | as above | The full state |
| `Cp` | J/(kg·K) | Specific heat at constant pressure |
| `phase` | `str` | Human-readable phase label |
| `Mass_flowrate` | kg/s | May be `None` until the solver propagates it |
| `ex` | J/kg | Specific flow exergy |
| `Ex` | W | Total exergy rate, `ex × Mass_flowrate` |
| `fluid` | `str` | Fluid name |
| `StatePointName` | `str` | The point's label |
| `Solution_Status` | `bool` | `True` once the state is fully determined |

---

## `Q` and `phase`

`Q` is **numeric or `None`**:

- inside the dome → a number from 0 to 1
- outside the dome → `None` (quality is undefined there)

The readable description lives in `phase`:

```python
from ThermoSim.state import Prop

Prop('water', 'a', P=101325, Q=0)      # Q = 0      phase = 'Saturated liquid'
Prop('water', 'b', P=0.008e6, Q=0.85)  # Q = 0.85   phase = 'Two-phase (Q=0.8500)'
Prop('water', 'c', P=8e6, T=753.15)    # Q = None   phase = 'Superheated (184.99 K)'
Prop('water', 'd', P=8e6, T=310)       # Q = None   phase = 'Sub-cooled (258.16 K)'
```

The number in brackets is the margin from saturation in kelvin — 184.99 K of
superheat, 258.16 K of sub-cooling.

> ⚠️ **Changed in 3.2.2.** `Q` used to be overwritten with the descriptive
> string for single-phase states, so `point.Q` could return
> `'Superheated (184.99 K)'` where you expected a number. Any arithmetic or
> comparison on `Q` was unsafe. If your code printed `point.Q` as a label,
> switch to `point.phase`. See the [Migration Guide](Migration-Guide).

---

## Exergy

Every point computes its specific flow exergy against the dead state:

**ex = (h − h₀) − T₀(s − s₀)**

`ex` is always available. `Ex` needs a mass flow rate:

```python
p = Prop('water', 'x', P=1e6, T=500)
p.ex   # 860906.7 J/kg
p.Ex   # None — no mass flow given
```

Set the dead state once, before adding points:

```python
Model.set_dead_state(T0=298.15, P0=101325)   # these are the defaults
```

See [Exergy Analysis](Exergy-Analysis).

---

## Worked example: expansion through a turbine

Find the outlet state of an ideal (isentropic) expansion by carrying entropy
across, then compare with a real turbine at 85 % efficiency.

```python
from ThermoSim import ThermodynamicModel
from ThermoSim.state import Prop

Model = ThermodynamicModel()
Model.set_dead_state()

# Inlet: 80 bar, 480 °C
inlet = Model.add_point('water', 'in', P=8e6, T=753.15, Mass_flowrate=1)

# Ideal outlet at 0.08 bar: same entropy as the inlet
ideal = Prop('water', 'ideal', P=0.008e6, S=inlet.S)

# Real outlet: 85 % of the ideal enthalpy drop
h_real = inlet.H - 0.85 * (inlet.H - ideal.H)
real = Prop('water', 'real', P=0.008e6, H=h_real)

print(f"inlet   h = {inlet.H/1e3:8.1f} kJ/kg   {inlet.phase}")
print(f"ideal   h = {ideal.H/1e3:8.1f} kJ/kg   Q = {ideal.Q:.4f}")
print(f"real    h = {real.H/1e3:8.1f} kJ/kg   Q = {real.Q:.4f}")
print(f"ideal work = {(inlet.H - ideal.H)/1e3:.1f} kJ/kg")
print(f"real  work = {(inlet.H - real.H)/1e3:.1f} kJ/kg")
```

```
inlet   h =   3349.6 kJ/kg   Superheated (184.99 K)
ideal   h =   2083.4 kJ/kg   Q = 0.7949
real    h =   2273.4 kJ/kg   Q = 0.8739
ideal work = 1266.2 kJ/kg
real  work = 1076.3 kJ/kg
```

Both outlets land inside the dome, so `Q` is numeric for both. The real
expansion ends **drier** than the ideal one — Q = 0.874 against 0.795 —
because the irreversibility that costs you 190 kJ/kg of work doesn't leave the
steam; it stays behind as enthalpy. Less work out means more energy still in
the fluid, so less of it has condensed.

Note that `add_point` returns the point it created, so you can capture it
directly instead of going back through `Model.Point['in']`. Both refer to the
same object.

In practice you'd use the [Turbine](Turbine) component, which does all of this
for you.

---

## Modifying a point

Assigning a property re-solves the state:

```python
p = Model.add_point('water', 'x', P=1e6, T=500)
p.T = 600        # re-solves at P = 1e6, T = 600
```

The attribute you assign always wins. The second property is taken from
whatever else is known, in the fixed order **P → T → H → S → Q → D**. So on a
point that knows `T` and `H`, assigning `P` re-solves at constant **T** and
discards the old `H`.

Setting a property on a point with nothing else known simply stores it and
waits:

```python
p = Prop('water', 'y')
p.P = 1e6        # stored; no solve attempted yet
p.T = 400        # now there are two — solves here
```

---

## Common errors

**`ValueError: Invalid property 'X'. Valid keys: ...`**
You passed a property key that isn't one of `P T H S Q D`. Check for typos and
remember the keys are case-sensitive and capitalised.

**`ValueError: State 'e': provide exactly 2 independent properties, got 3`**
You gave three. Drop one — with two, the third is computed for you.

**Point never solves; `Solution_Status` stays `False`**
You gave only one property. This is legal (ThermoSim waits, in case a component
supplies the second), but if nothing ever supplies it the point stays
undefined. This is normal for outlet points, whose enthalpy a component fills
in later.

**`ValueError` from CoolProp on assignment**
The combination is outside the fluid's valid range, or the two properties
aren't independent — `P` and `T` cannot fix a state *inside* the saturation
dome, because they're not independent there. Use `P` with `Q` or `H` instead.

**Two properties that don't intersect**
Asking for a state that doesn't exist — a pressure above critical with a
quality, say — raises from CoolProp. Check the [Fluids](Fluids) page for
valid ranges.

---

## See also

- [Fluids](Fluids) — fluid names, ranges, Therminol-66
- [Model Operations](Model-Operations) — managing points in a model
- [Exergy Analysis](Exergy-Analysis) — the dead state and `Ex_D`
- [Migration Guide](Migration-Guide) — the `Q` → `phase` change
