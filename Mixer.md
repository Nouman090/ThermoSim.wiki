# Mixer

`Mixer` combines two or more inlet streams into one outlet. It applies mass and
energy balances:

**ṁ_out = Σ ṁ_i**  and  **ṁ_out·h_out = Σ ṁ_i·h_i**

The outlet enthalpy is the mass-weighted average of the inlets. Mixing is
adiabatic and irreversible — the exergy destroyed is the price of blending
streams at different temperatures.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Mixer

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 's1',  P=1e6, T=400, Mass_flowrate=2)
Model.add_point('water', 's2',  P=1e6, T=350, Mass_flowrate=3)
Model.add_point('water', 'out', P=1e6)

mixer = Mixer(Model, 'Mix', ['s1', 's2'], 'out', Calculate=True)
print(mixer)
```

```
Mix (Mixer):
  Inlet flows    : [2.0000, 3.0000] kg/s
  Total outlet   : 5.0000 kg/s
  Outlet H       : 406924.16 J/kg
  Outlet P       : 10.00 bar
  Exergy destr.  : 13572.422171776328
  Solved         : True
```

The outlet sits at 96.93 °C — between the two inlets, weighted toward the
larger 350 K stream.

---

## Parameters

`Mixer(Model, ID, In_states, Out_state, pressure_loss_fraction=0.0, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this mixer |
| `In_states` | `list[str]` | – | Point names of the inlets — two or more |
| `Out_state` | `str` | – | Point name of the outlet |
| `pressure_loss_fraction` | `float` | `0.0` | Fractional pressure loss, 0–1. `0.02` means a 2 % drop. |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `Ex_D` | W | Exergy destruction |
| `In_states` | `list[str]` | Inlet point names |
| `Out_state` | `str` | Outlet point name |
| `Solution_Status` | `bool` | `True` once solved |

---

## Pressure

All inlets should be at the same pressure — real streams cannot mix otherwise.
The outlet takes the **lowest** inlet pressure, reduced by
`pressure_loss_fraction` if you set one.

If your inlets are at genuinely different pressures, that's a modelling error:
put a [Pump](Pump), [Turbine](Turbine) or [Expansion Valve](Expansion-Valve)
upstream to bring them together first.

---

## Worked example: an open feedwater heater

This is a mixer's most common role — an extraction stream from the turbine
heats the feedwater directly by mixing with it.

```python
from ThermoSim import ThermodynamicModel, Mixer

Model = ThermodynamicModel()
Model.set_dead_state()

# extraction steam from the turbine
Model.add_point('water', 'extract', P=0.7e6, T=453,  Mass_flowrate=0.2)
# feedwater from the condensate pump
Model.add_point('water', 'feed',    P=0.7e6, T=315,  Mass_flowrate=0.8)
Model.add_point('water', 'mixed',   P=0.7e6)

Mixer(Model, 'FWH', ['extract', 'feed'], 'mixed', Calculate=True)

out = Model.Point['mixed']
print(f"outlet: {out.T-273.15:.2f} °C, {out.Mass_flowrate} kg/s, {out.phase}")
print(f"Ex_D  : {Model.Component['FWH'].Ex_D/1e3:.2f} kW")
```

```
outlet: 164.95 °C, 1.0 kg/s, Two-phase (Q=0.0017)
Ex_D  : 49.10 kW
```

The 20 % extraction raises the feedwater from 41.9 °C to 165.0 °C — right up
to saturation at 7 bar, in fact, which is exactly how an open feedwater heater
is normally sized. The outlet comes out barely inside the dome at Q = 0.0017,
so it is effectively saturated liquid and ready for the next pump.

That heat came from steam that would otherwise have made work in the turbine.
Trading a little work for much hotter feedwater is what makes a regenerative
cycle more efficient — see
[Example Regenerative Rankine](Example-Regenerative-Rankine).

---

## Common errors

**`Mixer ID: outlet mass flow is unknown and cannot be derived`**
No inlet has a mass flow rate. At least one must be known — mixing ratios
depend on the actual flows, not just the states.

**Outlet pressure higher than an inlet**
The outlet takes the lowest inlet pressure. If you specified a higher one it
will be overwritten.

**Mixing streams of different fluids**
Not supported. A mixer assumes one fluid throughout; use the same fluid name on
every port.

**Unexpectedly large `Ex_D`**
Mixing streams far apart in temperature destroys a lot of exergy. That's real,
not a bug — it's the thermodynamic argument for a closed feedwater heater
(a [Heat Exchanger](Heat-Exchanger)) instead of an open one.

---

## See also

- [Splitter](Splitter) — the inverse operation
- [Separator](Separator) — splitting by phase rather than by fraction
- [Example Regenerative Rankine](Example-Regenerative-Rankine)
- [Mass Flow Propagation](Mass-Flow-Propagation)
