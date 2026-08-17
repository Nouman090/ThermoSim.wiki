# Expansion Valve

`Expansion_valve` throttles a fluid from high to low pressure. The process is
**isenthalpic** — enthalpy is unchanged — because a valve does no work and,
being small, exchanges negligible heat:

**h_out = h_in**

No work is recovered, so throttling is highly irreversible. All the pressure
energy becomes exergy destruction.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Expansion_valve

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('R134a', 'v1', P=1e6, T=310, Mass_flowrate=1)
Model.add_point('R134a', 'v2', P=2e5)          # pressure only

valve = Expansion_valve(Model, 'EV', 'v1', 'v2', Calculate=True)
print(valve)
```

```
EV (Expansion Valve):
  P_in  → P_out  : 10.00 → 2.00 bar (ΔP = 8.000 bar)
  Enthalpy       : 251722.28 J/kg (isenthalpic)
  Mass flow      : 1.0000 kg/s
  Exergy destr.  : 6662.475682965945
  Solved         : True
```

The R134a enters at 36.85 °C as a liquid and leaves at −10.08 °C with quality
0.316. That temperature drop with no work input is the whole point of a
refrigeration cycle.

---

## Parameters

`Expansion_valve(Model, ID, In_state, Out_state, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this valve |
| `In_state` | `str` | – | Point name of the inlet |
| `Out_state` | `str` | – | Point name of the outlet |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

The outlet point needs only its **pressure**; the enthalpy is copied from the
inlet.

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `Ex_D` | W | Exergy destruction |
| `In`, `Out` | `Prop` | The solved state points |
| `Solution_Status` | `bool` | `True` once solved |

A valve has no `work` attribute — it produces none.

---

## Why the temperature drops

Enthalpy is constant, but that does **not** mean temperature is constant.

For a liquid throttled below its saturation pressure, some of it must flash to
vapour. The latent heat for that comes from the fluid itself, so the mixture
cools. The result is a two-phase state at the lower pressure — which is why the
outlet of a refrigeration expansion valve is always wet.

For an ideal gas, enthalpy depends only on temperature, so throttling causes no
temperature change at all. Real gases show a small Joule–Thomson effect that
may heat or cool depending on the inversion temperature.

---

## Worked example: throttling versus expanding

The same pressure drop, taken through a valve and through an ideal turbine.

```python
from ThermoSim import ThermodynamicModel, Expansion_valve, Turbine

for label, Comp, kwargs in (('valve  ', Expansion_valve, {}),
                            ('turbine', Turbine, {'n_isen': 1.0})):
    Model = ThermodynamicModel()
    Model.set_dead_state()
    Model.add_point('R134a', 'a', P=1e6, T=310, Mass_flowrate=1)
    Model.add_point('R134a', 'b', P=2e5)
    c = Comp(Model, 'X', 'a', 'b', Calculate=True, **kwargs)
    out = Model.Point['b']
    work = getattr(c, 'work', 0.0) or 0.0
    print(f"{label}  T_out={out.T-273.15:7.2f} °C  Q={out.Q:.4f}  "
          f"W={work/1e3:6.2f} kW  Ex_D={c.Ex_D/1e3:5.2f} kW")
```

```
valve    T_out= -10.08 °C  Q=0.3161  W=  0.00 kW  Ex_D= 6.66 kW
turbine  T_out= -10.08 °C  Q=0.2876  W=  5.88 kW  Ex_D= 0.00 kW
```

Both end at the same temperature — it's fixed by the saturation pressure — but
the turbine extracts 5.88 kW and destroys no exergy, while the valve extracts
nothing and destroys 6.66 kW. The turbine also leaves the refrigerant
**drier** (Q = 0.288 against 0.316), because the energy it removed as work
didn't stay behind to boil more liquid — which incidentally means more
evaporator capacity too.

So why does every domestic fridge use a valve? Because a two-phase turbine at
this scale is expensive, unreliable and hard to seal, and a few kW of recovery
doesn't pay for it. Large plants sometimes do fit one. Modelling both is a
quick way to size the prize before deciding.

---

## Common errors

**Outlet pressure higher than inlet**
A valve only throttles downward. Use [Pump](Pump) or
[Compressor](Compressor) to raise pressure.

**Outlet ends up superheated**
Not an error, just the physics — if the inlet was superheated vapour, the
outlet usually is too. Real refrigeration cycles throttle from **saturated
liquid** (`Q=0`), which is what puts the outlet inside the dome.

**`Mass-flow rate mismatch in EV: inlet=..., outlet=...`**
Different flows on the two ports. Set it on the inlet only.

---

## See also

- [Separator](Separator) — separating the flash vapour that a valve produces
- [Example Refrigeration](Example-Refrigeration)
- [Turbine](Turbine) — the work-recovering alternative
- [Exergy Analysis](Exergy-Analysis)
