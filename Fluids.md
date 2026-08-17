# Fluids

ThermoSim gets its thermophysical properties from
[CoolProp](http://www.coolprop.org/), which ships with 136 pure fluids and
mixtures. Any of them works — you just pass the name as a string.

There is also one built-in fluid, **Therminol-66**, handled by ThermoSim's own
correlations rather than CoolProp.

---

## Naming

Fluid names are **case-insensitive**:

```python
Model.add_point('water', '1', P=2e5, T=320)
Model.add_point('Water', '2', P=2e5, T=320)
Model.add_point('WATER', '3', P=2e5, T=320)
# all identical: H = 196334 J/kg
```

Use whatever reads best. The examples in this wiki use lowercase `'water'` and
CoolProp's own capitalisation for everything else.

### Common fluids

| Name | Used for |
|---|---|
| `'water'` | Steam cycles, Rankine, cooling water |
| `'Air'` | Brayton cycles, gas turbines, compressors |
| `'R134a'` | Refrigeration, heat pumps |
| `'R245fa'`, `'R1233zd(E)'` | Organic Rankine cycles |
| `'CO2'` | Supercritical CO₂ cycles, transcritical refrigeration |
| `'Ammonia'` | Industrial refrigeration, absorption cycles |
| `'n-Propane'`, `'Isobutane'` | ORC, hydrocarbon refrigeration |
| `'Toluene'`, `'Cyclopentane'` | High-temperature ORC |
| `'Nitrogen'`, `'Hydrogen'`, `'Helium'` | Cryogenics |

To see the full list:

```python
import CoolProp.CoolProp as CP
print(CP.get_global_param_string("FluidsList"))
```

---

## Critical and triple points

Every fluid has limits. Ask CoolProp before you design outside them:

```python
import CoolProp.CoolProp as CP

for f in ('water', 'R134a', 'CO2'):
    print(f"{f}: Tcrit={CP.PropsSI('Tcrit', f):.2f} K  "
          f"Pcrit={CP.PropsSI('Pcrit', f)/1e5:.2f} bar  "
          f"Ttriple={CP.PropsSI('Ttriple', f):.2f} K")
```

```
water: Tcrit=647.10 K  Pcrit=220.64 bar  Ttriple=273.16 K
R134a: Tcrit=374.21 K  Pcrit=40.59 bar  Ttriple=169.85 K
CO2: Tcrit=304.13 K  Pcrit=73.77 bar  Ttriple=216.59 K
```

These matter in practice:

- Above the critical point there is no saturation dome, so `Q` is meaningless
  and `Prop(..., P=..., Q=...)` will fail.
- R134a's critical temperature is only 101 °C, which is why it's unsuitable for
  high-temperature heat pumps.
- CO₂ goes critical at 31 °C — the reason CO₂ refrigeration cycles are usually
  *transcritical*, rejecting heat above the critical point where there's no
  condensation at all.

---

## Choosing property pairs

Two properties fix a state — but not every pair works everywhere.

**Inside the saturation dome, `P` and `T` are not independent.** At 1 bar,
water boils at 99.97 °C; specifying both tells you nothing about how much has
boiled. Use `P` with `Q`, or `P` with `H`:

```python
Model.add_point('water', 'wet', P=1e5, Q=0.5)      # ✅ 50 % quality
Model.add_point('water', 'wet', P=1e5, T=373.12)   # ❌ ambiguous
```

Outside the dome, `P` and `T` are fine and usually the most natural pair.

| Situation | Best pair |
|---|---|
| Superheated vapour or a gas | `P, T` |
| Compressed liquid | `P, T` |
| Two-phase | `P, Q` or `P, H` |
| Turbine or pump outlet | `P, H` (the component supplies `H`) |
| Ideal expansion or compression | `P, S` |

---

## Therminol-66

Therminol-66 is a synthetic heat-transfer oil used in concentrated solar plants
and thermal storage loops. ThermoSim models it with polynomial correlations
fitted to the manufacturer's data, in `ThermoSim/T66.json`.

Accepted names — all equivalent, case-insensitive:

```
'Therminol66'   'Therminol-66'   'T66'   'INCOMP::T66'
```

```python
from ThermoSim.state import Prop

oil = Prop('T66', 'hot', P=1e5, T=400, Mass_flowrate=2)
print(f"T  = {oil.T} K")
print(f"H  = {oil.H:.1f} J/kg")
print(f"S  = {oil.S:.3f} J/(kg·K)")
print(f"Cp = {oil.Cp:.1f} J/(kg·K)")
print(f"ρ  = {oil.D:.2f} kg/m³")
print(f"phase = {oil.phase}")
```

```
T  = 400 K
H  = 221493.4 J/kg
S  = 647.346 J/(kg·K)
Cp = 1930.1 J/(kg·K)
ρ  = 937.24 kg/m³
phase = Incompressible liquid
```

### What's different about it

**It is incompressible and single-phase.** Pressure has no effect on the
properties, and `Q` is always `None` — the oil never boils in its working
range. You must supply `T` or `H` as one of your two properties.

**Its valid range is −3 to 350 °C.** Outside that the correlations are
extrapolated and ThermoSim warns:

```
UserWarning: State 'x': T = 400.0 °C is outside the fitted Therminol-66
range (-3 – 350 °C). Properties are extrapolated and may be unreliable.
```

**Entropy is integrated analytically.** s(T) = ∫Cp/T dT contains a logarithmic
term, so unlike the other properties it isn't a polynomial. ThermoSim derives
it from the Cp coefficients, which means the two correlations can never drift
apart.

> ⚠️ **Fixed in 3.2.2.** `T66.json` was missing the `entropy` block that the
> code required, so *every* Therminol-66 state raised `KeyError: 'entropy'`.
> Therminol-66 was completely unusable in 3.2.1 and earlier.

### Round-trip accuracy

The enthalpy correlation and its inverse are independent fits, so converting
T → H → T is not exact:

```python
a = Prop('T66', 'a', P=1e5, T=400)
b = Prop('T66', 'b', P=1e5, H=a.H)
print(b.T)      # 400.01 K  — 0.01 K residual
```

ThermoSim never round-trips your input: whichever of `T` or `H` you supply is
preserved exactly, and only the other is computed. That keeps energy balances
consistent.

---

## Worked example: picking an ORC working fluid

Different fluids suit different heat-source temperatures. Compare three at the
same conditions:

```python
from ThermoSim import ThermodynamicModel, Turbine
import CoolProp.CoolProp as CP

for fluid in ('R245fa', 'n-Propane', 'Toluene'):
    Tc = CP.PropsSI('Tcrit', fluid)
    Model = ThermodynamicModel()
    Model.set_dead_state()
    Model.add_point(fluid, '1', P=8e5, T=Tc - 20, Mass_flowrate=1)
    Model.add_point(fluid, '2', P=1e5)
    t = Turbine(Model, 'T', '1', '2', n_isen=0.80, Calculate=True)
    out = Model.Point['2']
    q = f"{out.Q:.3f}" if out.Q is not None else "  -  "
    print(f"{fluid:11s} Tcrit={Tc-273.15:6.1f} °C  "
          f"w={t.work/1e3:7.1f} kJ/kg  Q_out={q}  {out.phase}")
```

```
R245fa      Tcrit= 153.9 °C  w=   37.3 kJ/kg  Q_out=  -    Superheated (74.92 K)
n-Propane   Tcrit=  96.7 °C  w=   93.2 kJ/kg  Q_out=  -    Superheated (58.13 K)
Toluene     Tcrit= 318.6 °C  w=   78.3 kJ/kg  Q_out=  -    Superheated (142.94 K)
```

All three expand to superheated vapour rather than into the dome — `Q_out` is
`None` for every one. They are **dry** fluids, whose saturation curve slopes
the opposite way to water's. That is precisely why ORCs use them: no wet
expansion, so no blade erosion, and no need for the superheat a steam cycle
requires.

The work ranking is worth a second look, because it is not the one you might
guess. n-Propane extracts the most per kilogram (93.2 kJ/kg) despite having by
far the *lowest* critical temperature — it is a light molecule, and specific
work scales roughly inversely with molecular weight. Toluene runs 220 °C hotter
yet yields less per kilogram, because it is heavy.

That does not make propane the better choice. Work *per kilogram* is not work
*per unit of heat input*, and the fluid you pick is dictated first by your heat
source temperature: at a 150 °C source, Toluene never reaches a sensible
operating point, and at a 300 °C source, propane is far past critical. Match
the fluid to the source, then compare.

---

## Common errors

**`ValueError` from CoolProp on a valid-looking state**
Usually `P` and `T` inside the saturation dome. Use `P, Q` or `P, H`.

**Fluid name not recognised**
Check spelling against `CP.get_global_param_string("FluidsList")`. Refrigerants
need the `R` prefix (`'R134a'`, not `'134a'`), and some have punctuation:
`'R1233zd(E)'`.

**`KeyError: 'entropy'` on Therminol-66**
You're on 3.2.1 or earlier. Upgrade — see the
[Migration Guide](Migration-Guide).

**Therminol-66 warns about temperature range**
The state is outside −3 to 350 °C. The numbers are extrapolated; treat them
with suspicion.

**Enthalpies are negative**
Normal. CoolProp's reference state is arbitrary per fluid — Toluene at 320 K
has h = −120142 J/kg. Only **differences** in enthalpy are physically
meaningful.

---

## See also

- [State Points](State-Points) — the two-property rule
- [Thermal Energy Storage](Thermal-Energy-Storage) — Therminol-66 in use
- [Example ORC](Example-ORC)
