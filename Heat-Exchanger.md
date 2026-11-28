# Heat Exchanger

`HeatExchanger` transfers heat between a hot stream and a cold stream. It is
the most capable component in ThermoSim and the one most worth understanding
properly, because it can solve for things you haven't told it — outlet
enthalpies, mass flow rates, or duty — by working backwards from a pinch-point
constraint.

Two things decide how it behaves:

- **`HEX_type`** — whether it does a full temperature-profile pinch analysis
  (`double_pipe`, `Condenser`, `Evaporator`) or a plain energy balance
  (`SimpleHEX`)
- **How many unknowns you leave it** — 0, 1, 2 or 3

If you only need "this stream is heated by this much", use `SimpleHEX`. If you
need a physically realisable exchanger with a guaranteed minimum temperature
approach, use one of the profile types.

---

## Minimal example

Heat a water stream with a known duty:

```python
from ThermoSim import ThermodynamicModel, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'ci', P=1e6, T=350, Mass_flowrate=1)
Model.add_point('water', 'co', P=1e6)

hx = HeatExchanger(Model, 'Heater', PPT=5, HEX_type='SimpleHEX',
                   HeatAdded=True,
                   Hot_In_state=None, Hot_Out_state=None,
                   Cold_In_state='ci', Cold_Out_state='co',
                   Q=500e3, Calculate=True)

print(f"T_co = {Model.Point['co'].T - 273.15:.2f} °C")
print(f"Q    = {hx.Q/1e3:.1f} kW")
```

```
T_co = 179.88 °C
Q    = 500.0 kW
```

The hot side is `None` — this is a one-sided exchanger, heated by a source
you haven't modelled.

---

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | `ThermodynamicModel` | – | The model to register with |
| `ID` | `str` | – | Your name for this exchanger |
| `PPT` | `float` | – | Pinch-point temperature difference, K. The minimum allowed gap between the streams. |
| `HEX_type` | `str` | – | `'SimpleHEX'`, `'double_pipe'`, `'Condenser'`, `'Evaporator'` |
| `HeatAdded` | `bool` or `None` | – | `True` = heat into the cycle, `False` = heat rejected, `None` = internal recuperation. Drives the [energy summary](Model-Operations). |
| `Hot_In_state` | `str` or `None` | – | Point name for the hot inlet |
| `Hot_Out_state` | `str` or `None` | – | Point name for the hot outlet |
| `Cold_In_state` | `str` or `None` | – | Point name for the cold inlet |
| `Cold_Out_state` | `str` or `None` | – | Point name for the cold outlet |
| `Q` | `float`, optional | `None` | Heat duty, W. Supply it, or let ThermoSim derive it. |
| `effectiveness` | `float`, optional | `None` | NTU-ε effectiveness, 0–1. Alternative to a pinch constraint. |
| `div_N` | `int`, optional | `200` | Number of divisions in the temperature profile. Exact phase-boundary crossings (onset of boiling / superheating / condensation / subcooling) are always added on top of this grid — see [note](#pinch-analysis-types) below. |
| `anchor_exclude_frac` | `float`, optional | `0.1` | 3-unknown solves only: width, as a fraction of the duty, of the window next to the anchored end that is left out of the pinch search. See [the solver reference](Heat-Exchanger-Solver-Reference#the-excluded-window-next-to-the-anchor). |
| `Calculate` | `bool` | `False` | Solve immediately on construction |

Set both `Hot_*` names to `None` for a heater, or both `Cold_*` names to
`None` for a cooler.

---

## Attributes

| Attribute | Unit | Description |
|---|---|---|
| `Q` | W | Heat duty |
| `UA` | W/K | Overall conductance × area |
| `LMTD` | K | Log-mean temperature difference |
| `Hot_to_Cold` | – | Ratio of cold-side to hot-side enthalpy change |
| `Hot_Mass_flowrate` | kg/s | Resolved hot-side flow |
| `Cold_Mass_flowrate` | kg/s | Resolved cold-side flow |
| `Ex_D` | W | Exergy destruction (see caveat below) |
| `Solution_Status` | `bool` | `True` once solved |

---

## SimpleHEX

`SimpleHEX` is a pure energy balance: **Q = ṁ·ΔH** on each side. No temperature
profile, no pinch check. `PPT` is accepted but not enforced.

Each connected side may have **one** unknown among (inlet H, outlet H, mass
flow), which ThermoSim closes against the shared duty `Q`.

**Derive Q from both ends:**

```python
Model.add_point('water', 'hi', P=1e6, T=500, Mass_flowrate=1)
Model.add_point('water', 'ho', P=1e6, T=400)

hx = HeatExchanger(Model, 'Cooler', PPT=5, HEX_type='SimpleHEX',
                   HeatAdded=False,
                   Hot_In_state='hi', Hot_Out_state='ho',
                   Cold_In_state=None, Cold_Out_state=None,
                   Calculate=True)
# Q = 2357.7 kW,  Ex_D = 800079.6 W
```

**Derive the mass flow from Q:**

```python
Model.add_point('water', 'ci', P=1e6, T=350)     # no Mass_flowrate
Model.add_point('water', 'co', P=1e6, T=450)

hx = HeatExchanger(Model, 'H2', PPT=5, HEX_type='SimpleHEX',
                   HeatAdded=True,
                   Hot_In_state=None, Hot_Out_state=None,
                   Cold_In_state='ci', Cold_Out_state='co',
                   Q=800e3, Calculate=True)
# hx.Cold_Mass_flowrate = 1.8751 kg/s
```

If you supply `Q` *and* both endpoints *and* the mass flow, the problem is
over-specified and ThermoSim checks rather than ignores your input — see
[Common errors](#common-errors).

---

## Pinch-analysis types

`double_pipe`, `Condenser` and `Evaporator` build a discretised temperature
profile along the exchanger and enforce that the hot and cold streams never
approach closer than `PPT`.

This is what lets you leave unknowns: the pinch constraint supplies the extra
equation.

```python
Model.add_point('water', 'hi', P=2e5, T=420, Mass_flowrate=2.0)
Model.add_point('water', 'ho', P=2e5, T=340)
Model.add_point('water', 'ci', P=3e5, T=300)
Model.add_point('water', 'co', P=3e5)            # outlet unknown
                                                 # cold mass flow unknown

hx = HeatExchanger(Model, 'HX', PPT=8, HEX_type='double_pipe',
                   HeatAdded=None,
                   Hot_In_state='hi', Hot_Out_state='ho',
                   Cold_In_state='ci', Cold_Out_state='co',
                   Calculate=True)
print(hx)
```

```
HX (double_pipe):
  Hot  : 146.9 → 66.9 °C  mh=2.000 kg/s
  Cold : 26.9 → 114.2 °C  mc=13.553 kg/s
  Q    : 4965145.50 W
  UA   : 137104.8123208391 W/K
  LMTD : 36.21423216190801 K
  Ex_D : 543853.1466137259
  Solved: True
```

Two unknowns — the cold outlet enthalpy and the cold mass flow — were closed by
the pinch constraint. The resulting profile touches exactly 8.0000 K at its
closest point, which is the `PPT` you asked for.

The hot inlet is 146.9 °C at 2 bar, above the ~120 °C saturation temperature
there, and the hot outlet is 66.9 °C, below it — the hot stream condenses
across the unit, so its true pinch sits exactly at that saturation crossing,
not at either end.

> ⚠️ **Changed in 3.3.0.** `mc` moved from 13.521 to 13.553 kg/s (and the
> other pinch-derived values with it). ThermoSim now inserts the exact
> enthalpy of the hot stream's saturation crossing into the profile, instead
> of relying on the `div_N` grid to land near it. `Q` is unaffected here
> because it comes directly from the fully-specified hot side, not from the
> pinch constraint.

Which combinations of unknowns are solvable is not arbitrary; see the
[HEX Solver Reference](Heat-Exchanger-Solver-Reference) for the full table.

### Choosing a type

| Type | Use for | Pinch behaviour |
|---|---|---|
| `SimpleHEX` | Boilers, condensers and heaters where you only need the energy balance | Not enforced |
| `double_pipe` | General counter-flow exchangers, recuperators | Full profile, both anchor directions available (see [which anchor is used](Heat-Exchanger-Solver-Reference#double_pipe-which-anchor-is-used)) |
| `Condenser` | Hot stream condensing | Anchored at the hot-outlet end |
| `Evaporator` | Cold stream evaporating | Anchored at the hot-inlet end |

---

## Exergy destruction

For a two-sided exchanger, `Ex_D = (Ex_hi + Ex_ci) − (Ex_ho + Ex_co)`.

For a **hot-side-only** unit (a condenser or cooler rejecting heat to the
environment) the sink is the dead state, so the rejected heat carries no
exergy and `Ex_D = Ex_hi − Ex_ho`.

For a **cold-side-only** unit (a boiler driven by an unmodelled source),
`Ex_D` is reported as `"Not Calculated"`. This is deliberate: the destruction
depends on the temperature of the source supplying the heat, which the
component has no way to know. Model the source explicitly — as the hot side of
a real exchanger, or via a [Source](Source-and-Sink) — if you need the number.

> ⚠️ **Changed in 3.2.2.** Earlier versions raised internally here and printed
> raw values to stdout. If you sum `Ex_D` across components, a cold-side-only
> exchanger contributes nothing rather than a spurious negative.

---

## A refused solve changes nothing

> ⚠️ **Changed in 3.5.0.** `Cal()` is all-or-nothing.

If an exchanger raises, the four state points and both mass flows are returned
to exactly what they were before the call — every attribute, not only the
enthalpies.

```python
from ThermoSim import ThermodynamicModel, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()
Model.add_point('water', 'hi', P=5e5, T=403.15, Mass_flowrate=10)   # hot inlet, 130 °C
Model.add_point('water', 'ho', P=5e5)                               # hot outlet unknown
Model.add_point('water', 'ci', P=2e5, T=300)
Model.add_point('water', 'co', P=2e5, T=408.15)                     # cold outlet ABOVE the hot inlet

try:
    HeatExchanger(Model, 'HX', PPT=8, HEX_type='double_pipe', HeatAdded=None,
                  Hot_In_state='hi', Hot_Out_state='ho',
                  Cold_In_state='ci', Cold_Out_state='co', Calculate=True)
except ValueError as e:
    print("refused:", str(e)[:75], "...")

print("ho.Mass_flowrate after the refusal:", Model.Point['ho'].Mass_flowrate)
```

```
refused: [HX] PPT violation at hot-inlet/cold-outlet: ΔT=-5.000 K < PPT=8.000 K. ...
ho.Mass_flowrate after the refusal: None
```

Up to 3.4.x the same script printed `10`. Before solving, `Cal()` spreads a known
mass flow across a stream, so the 10 kg/s given on `'hi'` was written onto
`'ho'` — and nothing took it back out when the specification was then refused.
The solvers also write enthalpies, mass flows and exergies into the very point
objects stored in `Model.Point`, so a refusal part-way through (for instance
"Heat flows the wrong way") left a negative cold-side mass flow and an exergy
value behind.

This matters most in a loop that catches the error and carries on — a parameter
sweep, or `Model.Solve()` retrying a component on a later iteration. A refused
attempt can no longer contaminate the next one, and when several anchors are
tried in turn (see the [solver reference](Heat-Exchanger-Solver-Reference)) the
second starts from the state the first started from, not from what it left
behind.

---

## Common errors

**`[ID] Unsolvable 2-unknown combination {'mh', 'mc'}: mh and mc only ever appear as a fixed ratio, so there are infinitely many solutions (case 15).`**
Both mass flows are unknown. The energy balance only ever fixes their *ratio*,
never their magnitudes. Supply one of them.

**`SimpleHEX ID: supplied Q=999000.00 W is inconsistent with the state points (Q=426636.00 W from the energy balance).`**
You gave `Q` and also fully specified a side, and the two disagree by more than
1 %. Drop `Q` and let it be derived, or fix the endpoint temperatures.

**`SimpleHEX ID: the cold side has 2 unknowns [...]. At most one of (inlet H, outlet H, mass flow) may be unknown once Q is known.`**
`SimpleHEX` does one energy balance per side, so it can close exactly one
unknown per side. Either supply more inputs, or switch to `double_pipe` so the
pinch constraint provides the extra equation.

**`SimpleHEX ID: cannot determine the heat duty.`**
Neither side is fully defined and no `Q` was given. Supply `Q`, or fully define
one side (both enthalpies plus the mass flow).

**`[ID] No valid anchor exists for unknowns={...}`**
A 3-unknown problem where the pinch diagonal can't resolve any of the
unknowns. See the [solver reference](Heat-Exchanger-Solver-Reference) for which
combinations work.

**`[ID] Cannot apply the ... anchor: ... temperature is unknown.`**
The anchoring end needs a resolved temperature. Supply the temperature at the
end the pinch is anchored from.

**Pinch violated / negative approach**
Your specified end temperatures already cross, or leave less than `PPT`
between the streams. Check that the hot stream really is hotter than the cold
stream at both ends.

---

## See also

- [HEX Solver Reference](Heat-Exchanger-Solver-Reference) — the full solvable-case table
- [Thermal Energy Storage](Thermal-Energy-Storage) — the related TES component
- [Plotting](Plotting) — `plot_hex_profile()` draws the temperature profile
- [Exergy Analysis](Exergy-Analysis)
