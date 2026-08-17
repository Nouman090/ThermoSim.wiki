# Splitter

`Splitter` divides one inlet stream into two or more outlets by fixed
fractions. Every outlet inherits the inlet's thermodynamic state — same
pressure, same enthalpy — and takes its share of the mass flow:

**ṁ_i = ṁ_in · fraction_i**

Splitting is reversible, so `Ex_D` is zero.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Splitter

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'in', P=1e6, T=500, Mass_flowrate=10)
Model.add_point('water', 'a',  P=1e6)
Model.add_point('water', 'b',  P=1e6)

sp = Splitter(Model, 'Sp', 'in', ['a', 'b'], [0.3, 0.7], Calculate=True)
print(sp)
```

```
Sp (Splitter):
  Inlet mass flow  : 10 kg/s
  Split fractions  : ['0.3000', '0.7000']
  Outlet flows     : [3.0, 7.0] kg/s
  Exergy destr.    : 0
  Solved           : True
```

---

## Parameters

`Splitter(Model, ID, In_state, Out_states, split_fractions, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this splitter |
| `In_state` | `str` | – | Point name of the inlet |
| `Out_states` | `list[str]` | – | Point names of the outlets — two or more |
| `split_fractions` | `list[float]` | – | One fraction per outlet. Should sum to 1.0; if not, they are normalised with a warning. |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

`Out_states` and `split_fractions` are matched by position, so the first
fraction belongs to the first outlet.

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `Ex_D` | W | Exergy destruction — always `0` |
| `In_state` | `str` | Inlet point name |
| `Out_states` | `list[str]` | Outlet point names |
| `split_fractions` | `list[float]` | The fractions in use |
| `Solution_Status` | `bool` | `True` once solved |

---

## The inlet is authoritative

When the inlet mass flow is known, the outlets are computed from it and any
existing outlet flows are overwritten. Only if the inlet flow is unknown does
ThermoSim work backwards from an outlet.

This matters because splitters are often **re-run with refined fractions**.
A regenerative cycle needs a first pass to find the enthalpies, then solves for
the correct extraction fraction, then re-runs the splitter:

```python
# first pass with a guess
Splitter(Model, 'Sp', '2', ['2a', '2b'], [0.5, 0.5], Calculate=True)

# ... compute the real extraction fraction from the enthalpies ...
y = ((Model.Point['6'].H - Model.Point['5'].H) /
     (Model.Point['2a'].H - Model.Point['5'].H))

# re-run with the correct value
Splitter(Model, 'Sp', '2', ['2a', '2b'], [y, 1-y], Calculate=True)
```

> ⚠️ **Changed in 3.2.2.** Earlier versions polled *every* port and averaged the
> inferred inlet flows. On the second call above, the outlets still held flows
> computed from the old 0.5/0.5 split, so the average of the stale outlets and
> the correct inlet was wrong and mass conservation broke downstream.

---

## Worked example: three-way split

```python
from ThermoSim import ThermodynamicModel, Splitter

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'in', P=1e6, T=500, Mass_flowrate=10)
for name in ('a', 'b', 'c'):
    Model.add_point('water', name, P=1e6)

Splitter(Model, 'Sp', 'in', ['a', 'b', 'c'], [0.5, 0.3, 0.2], Calculate=True)

total = 0
for name in ('a', 'b', 'c'):
    pt = Model.Point[name]
    print(f"  {name}: {pt.Mass_flowrate:.3f} kg/s   "
          f"T={pt.T-273.15:.2f} °C   h={pt.H/1e3:.1f} kJ/kg")
    total += pt.Mass_flowrate
print(f"total {total:.3f} kg/s  (inlet {Model.Point['in'].Mass_flowrate})")
```

```
  a: 5.000 kg/s   T=226.85 °C   h=2891.2 kJ/kg
  b: 3.000 kg/s   T=226.85 °C   h=2891.2 kJ/kg
  c: 2.000 kg/s   T=226.85 °C   h=2891.2 kJ/kg
total 10.000 kg/s  (inlet 10)
```

All three outlets share the inlet's state exactly. A splitter divides flow, not
energy per unit mass.

---

## Common errors

**Warning: `Split fractions sum to 0.900000, normalizing to 1.0`**
Your fractions don't sum to 1. ThermoSim scales them so they do — mass is still
conserved — but the split is probably not the one you intended: `[0.3, 0.6]`
becomes an effective `[0.333, 0.667]`. If you're computing a fraction `y`, pass
`[y, 1-y]` rather than two independently rounded numbers.

The tolerance is `1e-5`, so ordinary floating-point noise won't trigger it.

**`Splitter ID: Cannot infer m_in from outlet 'x' because its split fraction is zero.`**
The inlet flow is unknown and the only known outlet has a fraction of zero, so
the inlet cannot be recovered. Set the inlet mass flow directly.

**Warning: `No mass flow rate is set on any port`**
The state (P, H) propagates to all outlets, but flows stay unresolved. This is
fine mid-build; `Model.Solve()` usually fills it in later. See
[Mass Flow Propagation](Mass-Flow-Propagation).

**Warning: `Outlet mass flows imply different inlet flows`**
The inlet is unknown and the known outlets disagree. ThermoSim uses the mean —
check whether your fractions match the flows you set.

---

## See also

- [Mixer](Mixer) — the inverse operation
- [Separator](Separator) — splitting by phase instead of by fraction
- [Example Regenerative Rankine](Example-Regenerative-Rankine)
- [Mass Flow Propagation](Mass-Flow-Propagation)
