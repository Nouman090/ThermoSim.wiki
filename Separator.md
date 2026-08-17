# Separator

`Separator` is a flash drum. It takes a **two-phase** inlet and splits it into
saturated vapour and saturated liquid at the same pressure. The split follows
directly from the inlet quality:

**ṁ_vapour = ṁ_in · Q**  and  **ṁ_liquid = ṁ_in · (1 − Q)**

Separation is (ideally) reversible, so `Ex_D` is essentially zero.

---

## Minimal example

```python
from ThermoSim import ThermodynamicModel, Separator

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'in', P=1e6, Q=0.4, Mass_flowrate=10)
Model.add_point('water', 'v',  P=1e6)
Model.add_point('water', 'l',  P=1e6)

sep = Separator(Model, 'Sep', 'in', 'v', 'l', Calculate=True)
print(sep)
```

```
Sep (Separator):
  Inlet flow       : 10.0000 kg/s (Q=0.4000)
  Vapor outlet     : 4.0000 kg/s
  Liquid outlet    : 6.0000 kg/s
  Pressure         : 10.00 bar
  Exergy destr.    : 1.862645149230957e-09
  Solved           : True
```

40 % quality in, 4 kg/s of saturated vapour and 6 kg/s of saturated liquid out.

---

## Parameters

`Separator(Model, ID, In_state, Out_vap_state, Out_liq_state, Calculate=False)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this separator |
| `In_state` | `str` | – | Point name of the two-phase inlet |
| `Out_vap_state` | `str` | – | Point name for the saturated **vapour** outlet |
| `Out_liq_state` | `str` | – | Point name for the saturated **liquid** outlet |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

Argument order is **vapour first, then liquid**. Getting them the wrong way
round won't raise an error — it will quietly give you a working model of the
wrong plant, so check it.

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `Ex_D` | W | Exergy destruction — essentially zero |
| `In_state` | `str` | Inlet point name |
| `Out_vap_state`, `Out_liq_state` | `str` | Outlet point names |
| `Solution_Status` | `bool` | `True` once solved |

The outlets are set to `Q=1` and `Q=0` at the inlet pressure.

---

## The inlet must be two-phase

A flash drum has nothing to separate unless there are two phases present. The
inlet needs **0 < Q < 1** strictly — `Q=0` and `Q=1` are saturated states with
only one phase.

```python
Model.add_point('water', 'in', P=1e6, T=500, Mass_flowrate=1)   # superheated
Separator(Model, 'S', 'in', 'v', 'l', Calculate=True)
```

```
ValueError: Separator S: the inlet is single-phase (Superheated (46.97 K))
at 226.85 °C, 10.00 bar. A flash drum needs a two-phase inlet (0 < Q < 1).
```

> ⚠️ **Changed in 3.2.2.** Up to v3.2.1 `Prop.Q` was overwritten with a
> descriptive string for single-phase states, so this case crashed with
> `TypeError: '<' not supported between instances of 'float' and 'str'`
> instead of a meaningful message. See the [Migration Guide](Migration-Guide).

---

## Worked example: flash separation after throttling

The classic use — throttle a saturated liquid to a lower pressure, then
separate the flash vapour from the remaining liquid.

```python
from ThermoSim import ThermodynamicModel, Expansion_valve, Separator

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'hp',   P=10e5, Q=0, Mass_flowrate=1)   # sat. liquid
Model.add_point('water', 'flash', P=2e5)                          # after valve
Model.add_point('water', 'vap',   P=2e5)
Model.add_point('water', 'liq',   P=2e5)

Expansion_valve(Model, 'TV', 'hp', 'flash', Calculate=True)
Separator(Model, 'Flash', 'flash', 'vap', 'liq', Calculate=True)

f = Model.Point['flash']
print(f"after valve : {f.T-273.15:.2f} °C, Q = {f.Q:.4f}")
print(f"vapour out  : {Model.Point['vap'].Mass_flowrate:.4f} kg/s")
print(f"liquid out  : {Model.Point['liq'].Mass_flowrate:.4f} kg/s")
```

```
after valve : 120.21 °C, Q = 0.1171
vapour out  : 0.1171 kg/s
liquid out  : 0.8829 kg/s
```

Dropping saturated water from 10 bar to 2 bar flashes about 12 % of it to
steam. The vapour fraction and the mass split are the same number, which is
exactly what the quality means.

---

## Common errors

**`the inlet is single-phase (...). A flash drum needs a two-phase inlet (0 < Q < 1).`**
See above. Throttle or heat the stream into the dome first.

**`Inlet quality = 0.0000. Must be strictly between 0 and 1`**
The inlet is exactly saturated liquid or vapour. There is no second phase to
separate.

**Warning: `Inlet quality cannot be determined because the inlet enthalpy is not set`**
The inlet state isn't solved yet. Outlet pressures and saturated enthalpies are
still propagated, and the mass split is deferred — usually resolved when
`Model.Solve()` runs.

**Outlets at the wrong pressure**
Both outlets are forced to the inlet pressure. A flash drum doesn't change
pressure; put a valve upstream if you need a drop.

---

## See also

- [Splitter](Splitter) — splitting by fraction rather than by phase
- [Expansion Valve](Expansion-Valve) — the usual upstream component
- [State Points](State-Points) — `Q` and `phase`
