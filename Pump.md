# Pump

`Pump` raises the pressure of a liquid, consuming shaft work. Give it an inlet
state and an outlet **pressure**.

Work is **positive** for a pump — the sign convention is "magnitude of work
transferred", so both turbines and pumps report positive numbers. The
[energy summary](Model-Operations) subtracts pump work and adds turbine work
to get net power.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Pump

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'a', P=0.008e6, Q=0, Mass_flowrate=1)   # sat. liquid
Model.add_point('water', 'b', P=8e6)

pump = Pump(Model, 'P1', 'a', 'b', n_isen=0.75, Calculate=True)
print(pump)
```

```
P1 (Pump):
  Compressibility : Compressible
  P_in            : 0.08 bar
  P_out           : 80.00 bar
  η_isen          : 75.0 %
  η_mech          : 100.0 %
  Work            : 10728.06 W
  Exergy dest.    : 2536.752657535617
  Solved          : True
```

Note the scale: 10.7 kW to pump the same water a turbine extracted 1076 kW
from. Pumping a liquid is cheap because liquid is nearly incompressible —
this is the whole reason the Rankine cycle beats a gas cycle at the same
temperatures.

---

## Parameters

`Pump(Model, ID, In_state, Out_state, Compressibility='Compressible', n_isen=1.0, n_mech=1.0, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this pump |
| `In_state` | `str` | – | Point name for the inlet |
| `Out_state` | `str` | – | Point name for the outlet |
| `Compressibility` | `str` | `'Compressible'` | `'Compressible'` uses CoolProp for the ideal outlet; `'Incompressible'` uses the v·ΔP shortcut |
| `n_isen` | `float` | `1.0` | Isentropic efficiency, 0–1 |
| `n_mech` | `float` | `1.0` | Mechanical efficiency, 0–1. Work is **divided** by this. |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `work` | W | Shaft power consumed (positive) |
| `Ex_D` | W | Exergy destruction |
| `In`, `Out` | `Prop` | The solved state points |
| `Solution_Status` | `bool` | `True` once solved |

---

## Compressible vs incompressible

Both modes are available because they answer slightly different questions.

**`'Compressible'`** (the default) finds the ideal outlet through CoolProp at
constant entropy, exactly like a turbine in reverse:

**h₂ = h₁ + (h₂ₛ − h₁) / η_isen**

**`'Incompressible'`** uses the textbook liquid-pump approximation, treating
specific volume as constant:

**w = v·(P₂ − P₁) / η_isen**

The two agree closely for a liquid well below its critical point:

```python
# same inlet, same pressure rise, same efficiency
Compressible   : work = 10728.06 W
Incompressible : work = 10746.38 W    # 0.17 % apart
```

Use `'Incompressible'` when you want to match a hand calculation or a textbook
worked example, or for a fluid where you don't trust the property data near
saturation. Use the default otherwise.

---

## How it works

1. Ideal outlet at the outlet pressure with the **inlet entropy**
2. Real enthalpy rise is the ideal rise **divided** by `η_isen` — lower
   efficiency means *more* work, the opposite of a turbine
3. Power is **Ẇ = ṁ·(h₂ − h₁) / η_mech**

---

## Worked example: pump work is nearly free

```python
from ThermoSim import ThermodynamicModel, Pump

for P_out in (2e6, 8e6, 20e6):
    Model = ThermodynamicModel()
    Model.set_dead_state()
    Model.add_point('water', 'a', P=0.008e6, Q=0, Mass_flowrate=1)
    Model.add_point('water', 'b', P=P_out)
    p = Pump(Model, 'P', 'a', 'b', n_isen=0.75, Calculate=True)
    rise = Model.Point['b'].T - Model.Point['a'].T
    print(f"P_out={P_out/1e5:5.0f} bar  W={p.work/1e3:6.2f} kW  ΔT={rise:5.2f} K")
```

```
P_out=   20 bar  W=  2.68 kW  ΔT= 0.22 K
P_out=   80 bar  W= 10.73 kW  ΔT= 0.89 K
P_out=  200 bar  W= 26.77 kW  ΔT= 2.23 K
```

Work scales almost linearly with pressure rise, and the temperature barely
moves — a 200 bar rise heats the water by 2.2 K. That near-constant density is
what makes the assumption behind `'Incompressible'` reasonable.

---

## Common errors

**`Mass-flow rate mismatch in P1: inlet=..., outlet=...`**
Different mass flows on the two ports. Set it on the inlet only.

**Inlet is not liquid**
Pumping vapour will "work" numerically but the answer is meaningless. Make sure
the inlet is at or below saturation — `Q=0` is the usual way to state that.

**Cavitation is not modelled**
ThermoSim won't warn you if the inlet pressure is below the fluid's vapour
pressure. That's a real-plant concern you must check yourself.

**Outlet pressure lower than inlet**
Use [Expansion Valve](Expansion-Valve) for throttling, or [Turbine](Turbine) if
you want to recover work.

---

## See also

- [Turbine](Turbine) · [Compressor](Compressor)
- [Example Simple Rankine](Example-Simple-Rankine)
- [State Points](State-Points) — specifying a saturated liquid inlet
