# Turbine

`Turbine` expands a fluid from high to low pressure, extracting shaft work.
Give it an inlet state and an outlet **pressure**, and it computes the outlet
state from the isentropic efficiency.

Work is **positive** for a turbine — it produces power.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Turbine

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=0.008e6)          # pressure only

turbine = Turbine(Model, 'T1', '1', '2', n_isen=0.85, Calculate=True)
print(turbine)
```

```
T1 (Turbine):
  P_in            : 80.00 bar
  P_out           : 0.08 bar
  η_isen          : 85.0 %
  η_mech          : 100.0 %
  Work            : 1076280.94 W
  Exergy dest.    : 179967.03579070326
  Solved          : True
```

The outlet point now has a full state — 41.51 °C, quality 0.874 — and inherits
the inlet's mass flow rate of 1 kg/s.

---

## Parameters

`Turbine(Model, ID, In_state, Out_state, n_isen=1.0, n_mech=1.0, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this turbine |
| `In_state` | `str` | – | Point name for the inlet |
| `Out_state` | `str` | – | Point name for the outlet |
| `n_isen` | `float` | `1.0` | Isentropic efficiency, 0–1. `1.0` is a reversible expansion. |
| `n_mech` | `float` | `1.0` | Mechanical efficiency, 0–1. Work is multiplied by this. |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

The outlet point needs only its **pressure**. Anything else you supply must be
consistent, or the turbine will tell you so.

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `work` | W | Shaft power produced (positive) |
| `Ex_D` | W | Exergy destruction |
| `In`, `Out` | `Prop` | The solved inlet and outlet state points |
| `Solution_Status` | `bool` | `True` once solved |

---

## How it works

1. The ideal outlet is found at the outlet pressure with the **inlet entropy**:
   `h₂ₛ = h(P₂, s₁)`
2. The real enthalpy drop is `η_isen` of the ideal drop:
   **h₂ = h₁ − η_isen·(h₁ − h₂ₛ)**
3. Power is **Ẇ = ṁ·(h₁ − h₂)·η_mech**

With `n_isen=1.0` the expansion is isentropic and s₂ = s₁.

---

## Worked example: the cost of irreversibility

```python
from ThermoSim import ThermodynamicModel, Turbine

for eta in (1.00, 0.90, 0.85, 0.75):
    Model = ThermodynamicModel()
    Model.set_dead_state()
    Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
    Model.add_point('water', '2', P=0.008e6)
    t = Turbine(Model, 'T', '1', '2', n_isen=eta, Calculate=True)
    out = Model.Point['2']
    print(f"η={eta:.2f}  W={t.work/1e3:7.1f} kW  "
          f"Q_out={out.Q:.4f}  Ex_D={t.Ex_D/1e3:6.1f} kW")
```

```
η=1.00  W= 1266.2 kW  Q_out=0.7949  Ex_D=  -0.0 kW
η=0.90  W= 1139.6 kW  Q_out=0.8476  Ex_D= 120.0 kW
η=0.85  W= 1076.3 kW  Q_out=0.8739  Ex_D= 180.0 kW
η=0.75  W=  949.7 kW  Q_out=0.9266  Ex_D= 299.9 kW
```

Three things worth noticing. A reversible turbine destroys no exergy, as it
must. Lower efficiency means less work — and the energy that didn't become
work stays in the steam, so the outlet gets **drier**, not wetter. And the
exergy destroyed tracks the work lost almost exactly: at η = 0.85 you lose
190 kJ/kg of work and destroy 180 kJ/kg of exergy.

That last point is the practical argument for exergy analysis — it tells you
where your work went.

---

## Mass flow

The turbine copies the mass flow rate between its ports. Set it on the inlet
and the outlet inherits it, so it propagates down the cycle without you
repeating it.

> ⚠️ **Changed in 3.2.2.** Versions 3.1.1–3.2.1 kept the flow local and never
> wrote it to the outlet, so a cycle built with `Calculate=True` left every
> downstream point at `Mass_flowrate=None` and the next heat exchanger failed.
> See the [Migration Guide](Migration-Guide).

---

## Common errors

**`Mass-flow rate mismatch in T1: inlet=2.0, outlet=1.0 kg/s`**
You set different mass flows on the two ports. A turbine has one stream — set
it on the inlet only.

**Outlet pressure higher than inlet**
That's a compressor, not a turbine. Use [Compressor](Compressor).

**Warning about isentropic consistency**
You supplied the outlet enthalpy *and* an efficiency, and they disagree. Drop
one — either let the turbine compute the outlet from `n_isen`, or supply the
outlet state and read the implied efficiency.

**Very wet outlet (Q below ~0.85)**
Not an error, but real turbines suffer blade erosion below about 88 % quality.
Raise the inlet temperature or the condenser pressure, or use reheat.

---

## See also

- [Pump](Pump) · [Compressor](Compressor) — the work-consuming counterparts
- [Example Simple Rankine](Example-Simple-Rankine) — a turbine in a full cycle
- [Example Regenerative Rankine](Example-Regenerative-Rankine) — turbines in series with extraction
- [Exergy Analysis](Exergy-Analysis)
