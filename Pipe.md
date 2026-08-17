# Pipe

`Pipe` models a connecting line with an optional pressure drop and heat loss.
Use it when the losses between components matter — a long transfer line, or a
run you want to account for explicitly.

If you don't need losses, connect components directly to a shared state point
instead. A pipe with no drops does nothing.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Pipe

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'p1', P=1e6, T=500, Mass_flowrate=1)
Model.add_point('water', 'p2')            # no properties — the pipe sets them

pipe = Pipe(Model, 'Pipe1', 'p1', 'p2',
            Pressure_drop=0.05e6,          # 0.5 bar
            Temperature_drop=3,            # 3 K
            Calculate=True)
print(pipe)
```

```
Pipe1 (Pipe):
  P_in  → P_out  : 10.00 → 9.50 bar (ΔP = 0.500 bar)
  T_in  → T_out  : 500.00 → 497.00 K (ΔT = 3.00 K)
  Mass flow      : 1.0000 kg/s
  Exergy destr.  : 8583.488811952993
  Solved         : True
```

---

## Parameters

`Pipe(Model, ID, In_state, Out_state, Pressure_drop=0, Temperature_drop=0, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this pipe |
| `In_state` | `str` | – | Point name of the inlet |
| `Out_state` | `str` | – | Point name of the outlet |
| `Pressure_drop` | `float` or `None` | `None` | Pressure loss, **Pa**. Positive means the outlet is lower. `None` = derive it from the two end pressures. |
| `Temperature_drop` | `float` or `None` | `None` | Temperature loss, **K**. Positive means the outlet is cooler. `None` = derive it from the two end temperatures. |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

Both drops are absolute values in SI units, not fractions.

`0` and `None` mean different things: `Pressure_drop=0` declares the pipe
lossless in pressure, while `Pressure_drop=None` says "I haven't told you —
work it out from the two end pressures".

> ⚠️ **Changed in 3.2.2.** Both parameters used to default to `0`, and the
> solver tested `!= 0`, so an explicitly lossless pipe was indistinguishable
> from an unspecified one and raised
> `Pipe X: Need at least 2 of (P_in, P_out, Pressure_drop)`.

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `Ex_D` | W | Exergy destruction |
| `Pressure_drop` | Pa | As supplied |
| `Temperature_drop` | K | As supplied |
| `In`, `Out` | `Prop` | The solved state points |
| `Solution_Status` | `bool` | `True` once solved |

---

## Direction of solving

A pipe works in either direction. Give it the inlet and it computes the outlet;
give it the outlet and it works backwards to the inlet. That's useful when you
know the pressure a component *needs* and want to find what must be supplied
upstream.

You can also give both end states and leave the drops as `None`, in which case
the pipe reports what the losses actually are:

```python
Model.add_point('water', 'a', P=2e6,   T=600, Mass_flowrate=1)
Model.add_point('water', 'b', P=1.8e6, T=595)
p = Pipe(Model, 'D', 'a', 'b', Calculate=True)
# p.Pressure_drop = 2.00 bar,  p.Temperature_drop = 5.00 K
```

---

## Worked example: cost of a long transfer line

```python
from ThermoSim import ThermodynamicModel, Pipe

for dP, dT in ((0, 0), (0.2e6, 5), (0.5e6, 15)):
    Model = ThermodynamicModel()
    Model.set_dead_state()
    Model.add_point('water', 'a', P=2e6, T=600, Mass_flowrate=1)
    Model.add_point('water', 'b')
    p = Pipe(Model, 'L', 'a', 'b',
             Pressure_drop=dP, Temperature_drop=dT, Calculate=True)
    out = Model.Point['b']
    print(f"ΔP={dP/1e5:4.1f} bar ΔT={dT:4.1f} K  →  "
          f"P={out.P/1e5:5.2f} bar  T={out.T:6.2f} K  "
          f"Ex_D={p.Ex_D/1e3:6.2f} kW")
```

```
ΔP= 0.0 bar ΔT= 0.0 K  →  P=20.00 bar  T=600.00 K  Ex_D=  0.00 kW
ΔP= 2.0 bar ΔT= 5.0 K  →  P=18.00 bar  T=595.00 K  Ex_D= 17.12 kW
ΔP= 5.0 bar ΔT=15.0 K  →  P=15.00 bar  T=585.00 K  Ex_D= 48.59 kW
```

A lossless pipe destroys nothing, as it should. The exergy destroyed rises with
both losses — useful for judging whether insulating a line or increasing its
diameter is worth the capital cost.

---

## Common errors

**Outlet state already fully specified and inconsistent**
If you give the outlet both P and T *and* specify drops that disagree, the pipe
will overwrite the point. Leave the outlet blank and let the pipe fill it in.

**`Mass-flow rate mismatch in Pipe1: inlet=..., outlet=...`**
Different flows on the two ports. A pipe carries one stream.

**Pressure drop larger than the inlet pressure**
Produces a negative outlet pressure, which CoolProp rejects. Check your units:
`Pressure_drop` is in **pascals**, so 0.5 bar is `0.05e6`, not `0.5`.

**`Pipe X: Need at least 2 of (P_in, P_out, Pressure_drop)`**
The pipe has only one pressure to work from. Either give the outlet a pressure,
or state a `Pressure_drop` (use `0` for a lossless line). The same applies to
temperature.

**`Pipe X: Pressure inconsistency. Specified drop: ... Calculated: ...`**
You gave both end pressures *and* a drop, and they disagree. Drop one of the
three.

---

## See also

- [Expansion Valve](Expansion-Valve) — a large, deliberate isenthalpic drop
- [Exergy Analysis](Exergy-Analysis)
- [Component Overview](Component-Overview)
