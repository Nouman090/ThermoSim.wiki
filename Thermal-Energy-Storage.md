# Thermal Energy Storage

`TES` models a latent-heat thermal store — a tank of phase-change material that
absorbs heat during **charging** and releases it during **discharging**.

The PCM sits at a fixed melting temperature `T_melt`. The pinch constraint
`PPT` sets how close the working fluid can approach it, which in turn sets the
outlet temperature:

- **Charging:** hot fluid gives up heat → `T_hot_out = T_melt + PPT`
- **Discharging:** cold fluid picks up heat → `T_cold_out = T_melt − PPT`

Unlike a [Heat Exchanger](Heat-Exchanger), a TES has a **capacity** (in joules)
and a **duration** (in hours), because it stores energy over time rather than
transferring it continuously.

---

## Minimal example

Charging a store with Therminol-66 heat-transfer oil:

```python
from ThermoSim import ThermodynamicModel, TES

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('T66', 'hi', P=1e5, T=573.15, Mass_flowrate=5)   # 300 °C
Model.add_point('T66', 'ho', P=1e5)

store = TES(Model, 'Store', PPT=10, Charge='Charging', T_melt=500.15,
            Hot_In_state='hi',  Hot_Out_state='ho',
            Cold_In_state=None, Cold_Out_state=None,
            Charging_time=6, Discharging_time=6, per_loss=0.05,
            Calculate=True)
print(store)
```

```
Store (TES - Charging):
  Charging Power   : 771917.9980500526 W
  Discharging Power: None W
  Capacity         : 16673428757.881136 J
  Solved           : True
```

The oil enters at 300 °C and leaves at **237.00 °C**, which is
`T_melt + PPT` = 227 + 10. That's as close as the oil may approach the 227 °C
PCM while still having a driving temperature difference to give up heat.

Over 6 hours at 772 kW, the store banks 16.7 GJ, or **4.63 MWh**.

---

## Parameters

`TES(Model, ID, PPT, Charge, T_melt, Hot_In_state, Hot_Out_state, Cold_In_state, Cold_Out_state, Charging_time, Discharging_time, per_loss, Capacity=None, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this store |
| `PPT` | `float` | – | Pinch-point temperature difference, K |
| `Charge` | `str` | – | `'Charging'` or `'Discharging'` |
| `T_melt` | `float` | – | PCM melting temperature, **K** |
| `Hot_In_state` | `str` or `None` | – | Hot inlet — used when charging |
| `Hot_Out_state` | `str` or `None` | – | Hot outlet — used when charging |
| `Cold_In_state` | `str` or `None` | – | Cold inlet — used when discharging |
| `Cold_Out_state` | `str` or `None` | – | Cold outlet — used when discharging |
| `Charging_time` | `float` | – | Charge duration, **hours** |
| `Discharging_time` | `float` | – | Discharge duration, **hours** |
| `per_loss` | `float` | – | Fractional standing loss, 0–1. `0.05` = 5 % lost between charge and discharge. |
| `Capacity` | `float`, optional | `None` | Stored energy, **J**. Supply it, or let ThermoSim derive it. |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

Times are in **hours** while everything else in ThermoSim is SI — this is the
one exception, and it exists because storage durations are naturally quoted in
hours. Capacity is still in joules.

Use the hot pair when charging and the cold pair when discharging; set the
unused pair to `None`.

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `Capacity` | J | Energy stored during charging |
| `CapacityD` | J | Energy available on discharge, `Capacity × (1 − per_loss)` |
| `Charging_Power` | W | Rate during charging |
| `Discharging_Power` | W | Rate during discharging |
| `Ex_D` | W | Exergy destruction |
| `Solution_Status` | `bool` | `True` once solved |

---

## Charging and discharging as a pair

A realistic study runs both halves, passing the charged capacity into the
discharge step:

```python
from ThermoSim import ThermodynamicModel, TES

# ── charge ────────────────────────────────────────────────
M1 = ThermodynamicModel(); M1.set_dead_state()
M1.add_point('T66', 'hi', P=1e5, T=573.15, Mass_flowrate=5)      # 300 °C
M1.add_point('T66', 'ho', P=1e5)
charge = TES(M1, 'Store', PPT=10, Charge='Charging', T_melt=500.15,
             Hot_In_state='hi', Hot_Out_state='ho',
             Cold_In_state=None, Cold_Out_state=None,
             Charging_time=6, Discharging_time=6, per_loss=0.05,
             Calculate=True)

# ── discharge: let the pinch decide how much comes back ───
M2 = ThermodynamicModel(); M2.set_dead_state()
M2.add_point('T66', 'ci', P=1e5, T=433.15, Mass_flowrate=5)      # 160 °C
M2.add_point('T66', 'co', P=1e5)
discharge = TES(M2, 'Store', PPT=10, Charge='Discharging', T_melt=500.15,
                Hot_In_state=None, Hot_Out_state=None,
                Cold_In_state='ci', Cold_Out_state='co',
                Charging_time=6, Discharging_time=6, per_loss=0.05,
                Calculate=True)

print(f"banked      : {charge.Capacity/3.6e9:.3f} MWh  "
      f"at {charge.Charging_Power/1e3:.1f} kW")
print(f"after losses: {charge.Capacity*0.95/3.6e9:.3f} MWh")
print(f"deliverable : {discharge.CapacityD/3.6e9:.3f} MWh  "
      f"at {discharge.Discharging_Power/1e3:.1f} kW")
print(f"oil out     : {M2.Point['co'].T-273.15:.2f} °C")
```

```
banked      : 4.632 MWh  at 771.9 kW
after losses: 4.400 MWh
deliverable : 3.680 MWh  at 613.3 kW
oil out     : 217.00 °C
```

Three separate numbers, and the gaps between them are the whole story.

**4.632 MWh** went in. **4.400 MWh** survives the 5 % standing loss. But only
**3.680 MWh** can actually be extracted under these conditions, because the oil
cannot be heated past `T_melt − PPT` = 217 °C. At 5 kg/s over 6 hours, that
temperature ceiling caps the duty before the stored energy runs out.

The remaining 0.72 MWh is still in the store; it just cannot be delivered to
*this* stream at *this* flow rate. Raise the mass flow, extend the discharge
time, or accept a lower outlet temperature and it becomes available.

Note too that heat does not come back at the temperature it went in. Oil
entered at 300 °C and returns at 217 °C. Energy is largely recovered;
**exergy** is not — see [Exergy Analysis](Exergy-Analysis).

### Supplying `Capacity` explicitly

If you pass `Capacity=charge.Capacity` instead of letting the pinch decide,
ThermoSim checks the result and rejects it:

```
[Store] Discharging PPT violation: the supplied Capacity would heat the
stream to 227.65 °C, above the limit of 217.00 °C (T_melt - PPT). The store
does not hold enough usable exergy for this duty — reduce Capacity, raise the
mass flow, or shorten Discharging_time.
```

That's the same physical limit stated as an error rather than solved around.

> ⚠️ **Changed in 3.2.2.** The capacity-driven branches computed the outlet
> enthalpy straight from the stored energy and never checked it against the
> pinch. An over-sized `Capacity` therefore produced an outlet *hotter than
> the PCM heating it* — 227.65 °C from a 227.00 °C store — with no warning.

---

## Common errors

**`[ID] Discharging PPT violation.`** (no capacity given)
The cold inlet is already hotter than `T_melt − PPT`, so the store cannot heat
it any further. Either the inlet is too hot, `PPT` is too large, or you need a
higher-temperature PCM.

**`[ID] Discharging PPT violation: the supplied Capacity would heat the stream to ... above the limit of ...`**
You asked the store to deliver more than the pinch allows at this flow rate and
duration. Omit `Capacity` to let ThermoSim report what is actually
deliverable, or increase the mass flow / discharge time.

**`[ID] Charging PPT violation.`**
The mirror case: the hot inlet is colder than `T_melt + PPT`, so it cannot
transfer heat into the store — or the supplied `Capacity` would cool it below
that limit.

**`Hot mass-flow mismatch in ID`**
Different flows on the two ports of the active side. Set it on the inlet.

**Capacity comes out `None`**
Not enough was given to derive it. Supply `Capacity` explicitly, or give the
inlet state plus a mass flow so ThermoSim can compute the rate and multiply by
the duration.

**Using the wrong port pair**
Charging uses `Hot_*`; discharging uses `Cold_*`. Filling in the other pair
leaves the active side undefined.

**`T_melt` in Celsius**
It's in kelvin, like every other temperature in ThermoSim. 227 °C is `500.15`.

---

## See also

- [Heat Exchanger](Heat-Exchanger) — continuous transfer without storage
- [Fluids](Fluids) — Therminol-66 and other heat-transfer fluids
- [Exergy Analysis](Exergy-Analysis)
