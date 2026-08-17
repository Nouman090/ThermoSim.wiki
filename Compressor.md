# Compressor

`Compressor` raises the pressure of a **gas**, consuming shaft work. It is the
gas-phase counterpart of [Pump](Pump), and the component you need for Brayton
and refrigeration cycles.

Work is **positive** — the [energy summary](Model-Operations) subtracts it when
computing net power.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Compressor

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('Air', 'c1', P=1e5,  T=300, Mass_flowrate=1)
Model.add_point('Air', 'c2', P=10e5)          # pressure only

comp = Compressor(Model, 'C1', 'c1', 'c2', n_isen=0.85, Calculate=True)
print(comp)
print(f"pressure ratio = {comp.pressure_ratio}")
```

```
C1 (Compressor):
  P_in            : 1.00 bar
  P_out           : 10.00 bar
  η_isen          : 85.0 %
  η_mech          : 100.0 %
  Work            : 329589.02 W
  Exergy dest.    : 24663.531696571386
  Solved          : True
pressure ratio = 10.0
```

Compare with [Pump](Pump): compressing 1 kg/s of *air* through a 10:1 ratio
costs 330 kW, while pumping 1 kg/s of *water* through 80:1 costs 11 kW. Gas is
expensive to compress because it actually changes volume.

---

## Parameters

`Compressor(Model, ID, In_state, Out_state, n_isen=1.0, n_mech=1.0, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this compressor |
| `In_state` | `str` | – | Point name for the inlet |
| `Out_state` | `str` | – | Point name for the outlet |
| `n_isen` | `float` | `1.0` | Isentropic efficiency, 0–1 |
| `n_mech` | `float` | `1.0` | Mechanical efficiency, 0–1. Work is **divided** by this. |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `work` | W | Shaft power consumed (positive) |
| `pressure_ratio` | – | `P_out / P_in` |
| `Ex_D` | W | Exergy destruction |
| `In`, `Out` | `Prop` | The solved state points |
| `Solution_Status` | `bool` | `True` once solved |

---

## How it works

Identical to [Pump](Pump) in `'Compressible'` mode:

1. Ideal outlet at the outlet pressure with the **inlet entropy**
2. **h₂ = h₁ + (h₂ₛ − h₁) / η_isen**
3. **Ẇ = ṁ·(h₂ − h₁) / η_mech**

Lower efficiency means more work and a hotter outlet.

---

## Compressor or pump?

Both do the same arithmetic in compressible mode; the distinction is about
intent and how the results are reported.

| | Use |
|---|---|
| Liquid being pressurised | [Pump](Pump) |
| Gas or vapour being pressurised | `Compressor` |

`Compressor` also exposes `pressure_ratio`, which is the natural design
variable for gas cycles. Both are counted as work input in `ModelSummary()`.

---

## Worked example: pressure ratio in a Brayton cycle

Compressor work rises steeply with pressure ratio, which is why gas turbines
trade compressor work against cycle efficiency.

```python
from ThermoSim import ThermodynamicModel, Compressor

for rp in (4, 8, 12, 16, 20):
    Model = ThermodynamicModel()
    Model.set_dead_state()
    Model.add_point('Air', '1', P=1e5, T=300, Mass_flowrate=1)
    Model.add_point('Air', '2', P=1e5 * rp)
    c = Compressor(Model, 'C', '1', '2', n_isen=0.85, Calculate=True)
    print(f"rp={rp:3d}  W={c.work/1e3:6.1f} kW  "
          f"T_out={Model.Point['2'].T-273.15:6.1f} °C  "
          f"Ex_D={c.Ex_D/1e3:5.1f} kW")
```

```
rp=  4  W= 172.3 kW  T_out= 197.0 °C  Ex_D= 16.8 kW
rp=  8  W= 287.5 kW  T_out= 308.2 °C  Ex_D= 22.9 kW
rp= 12  W= 366.0 kW  T_out= 382.5 °C  Ex_D= 26.0 kW
rp= 16  W= 427.4 kW  T_out= 439.6 °C  Ex_D= 28.0 kW
rp= 20  W= 478.4 kW  T_out= 486.4 °C  Ex_D= 29.5 kW
```

Note the outlet temperature: at rp = 20 the air leaves at 486 °C before any
fuel has been burnt. That's the practical ceiling on pressure ratio in a simple
cycle — the combustor inlet is already hot, so there's less room to add heat
before the turbine inlet temperature limit.

---

## Common errors

**`Mass-flow rate mismatch in C1: inlet=..., outlet=...`**
Different mass flows on the two ports. Set it on the inlet only.

**Outlet pressure lower than inlet**
That's an expansion. Use [Turbine](Turbine) or
[Expansion Valve](Expansion-Valve).

**Two-phase inlet**
Compressing wet vapour is physically hazardous and numerically fragile.
Superheat the inlet — in a refrigeration cycle, take the compressor inlet at
`Q=1` or above.

**Warning about isentropic consistency**
You supplied the outlet enthalpy *and* an efficiency, and they disagree.
Supply one or the other.

---

## See also

- [Turbine](Turbine) · [Pump](Pump)
- [Example Brayton Cycle](Example-Brayton-Cycle)
- [Example Refrigeration](Example-Refrigeration)
