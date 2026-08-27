# Example: Combined Cycle

A gas turbine topping cycle exhausting into a **heat recovery steam generator**
that drives a steam bottoming cycle. It is the most efficient thermal power
plant configuration in commercial use, and the reason is visible in
[Example Brayton Cycle](Example-Brayton-Cycle): a gas turbine throws away
593 kW of 591 °C exhaust per kilogram of air. That exhaust is too hot to
discard and too cool to run a gas turbine on. It is exactly right for steam.

This example couples the two. It's the largest model on the wiki — seven
components, nine state points, two working fluids — and the only one where a
**two-sided pinch exchanger** links two otherwise independent cycles.

**100 kg/s air, rp = 12, 1400 K turbine inlet; steam at 40 bar / 500 °C
condensing at 0.08 bar.**

---

## The script

```python
from ThermoSim import (ThermodynamicModel, Compressor, Turbine,
                       Pump, HeatExchanger)
from ThermoSim.plotting import CyclePlotter

rp, m_air    = 12.0, 100.0
P_hp, P_cond = 40e5, 0.008e6
T_stack      = 423.15                    # 150 °C

Model = ThermodynamicModel()
Model.set_dead_state()

# ── gas turbine (topping) ──────────────────────────────────
Model.add_point('Air', 'g1', P=1e5,     T=300,     Mass_flowrate=m_air)
Model.add_point('Air', 'g2', P=1e5*rp)
Model.add_point('Air', 'g3', P=1e5*rp,  T=1400,    Mass_flowrate=m_air)
Model.add_point('Air', 'g4', P=1e5)
Model.add_point('Air', 'g5', P=1e5,     T=T_stack)

# ── steam cycle (bottoming) ────────────────────────────────
Model.add_point('water', 's1', P=P_hp,   T=773.15)
Model.add_point('water', 's2', P=P_cond)
Model.add_point('water', 's3', P=P_cond, Q=0)
Model.add_point('water', 's4', P=P_hp)

Compressor(Model, 'Compressor', 'g1', 'g2', n_isen=0.86, Calculate=True)
Turbine(Model, 'GasTurbine', 'g3', 'g4', n_isen=0.89, Calculate=True)
HeatExchanger(Model, 'Combustor', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='g2', Cold_Out_state='g3', Calculate=True)
Pump(Model, 'Pump', 's3', 's4', n_isen=0.80, Calculate=True)

# the coupling: both sides real, steam flow unknown
HeatExchanger(Model, 'HRSG', PPT=15, HEX_type='double_pipe', HeatAdded=None,
              Hot_In_state='g4', Hot_Out_state='g5',
              Cold_In_state='s4', Cold_Out_state='s1', Calculate=True)

Turbine(Model, 'SteamTurbine', 's1', 's2', n_isen=0.88, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='s2', Hot_Out_state='s3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump', 's3', 's4', n_isen=0.80, Calculate=True)   # re-solve for work

Model.ModelSummary()
print(Model.Component['HRSG'])
print("min ΔT =", CyclePlotter(Model).plot_hex_profile('HRSG'))
```

### Three things worth noticing in the setup

**No steam mass flow anywhere.** The HRSG solves for it. Unknowns are `{mc}`
alone — one unknown, closed by the energy balance. The steam flow is whatever
the available exhaust heat supports.

**`HeatAdded=None` on the HRSG.** This is internal transfer between two
modelled streams, not heat entering or leaving the plant. Marking it `True`
would double-count the combustor's fuel and give you an efficiency well over
100 %.

**The pump runs twice.** Its first call establishes the state at `'s4'` — which
the HRSG needs as a known cold inlet — before any mass flow exists. Its `work`
only becomes meaningful after the HRSG resolves the flow, so we re-run it.
Re-using the ID replaces the component.

---

## Results

```
══════════════════════════════════════════════════
 ENERGY ANALYSIS
══════════════════════════════════════════════════
              Component       Energy
    Compressor power in 3.617489e+07
   GasTurbine power out 6.657675e+07
   Combustor heat added 8.546506e+07
          Pump power in 6.558533e+04
    HRSG heat exchanged 4.261665e+07
 SteamTurbine power out 1.408432e+07
Condenser heat rejected 2.859792e+07
              Net power 4.442059e+07
         Efficiency (%) 5.197514e+01

══════════════════════════════════════════════════
  EXERGY ANALYSIS
══════════════════════════════════════════════════
       Component   Ex_destruction
      Compressor   2406289.918348
      GasTurbine   3113959.021042
       Combustor   Not Calculated
            Pump     12419.356762
            HRSG   4266085.675114
    SteamTurbine   1819823.962567
       Condenser    1500407.55837
Total Ex. destr.  13118985.492204
```

```
HRSG (double_pipe):
  Hot  : 552.7 → 150.0 °C  mh=100.000 kg/s
  Cold : 41.9 → 500.0 °C  mc=13.044 kg/s
  Q    : 42616654.95 W
  UA   : 552376.5939428271 W/K
  LMTD : 77.15144960298113 K
  Ex_D : 4266085.67867573
  Solved: True
min ΔT = 15.087624846718768
```

> ⚠️ **Changed in 3.2.5.** `min ΔT` moved from 15.86 to 15.09 K. This is a
> 0/1-unknown exchanger — the energy balance alone closes `mc`, so `Q`,
> `mc` and efficiency are unaffected — but the *reported* pinch used to
> depend on how close the `div_N` grid happened to land to the feedwater's
> saturation point. ThermoSim now inserts that crossing exactly, so this is
> the true minimum approach, not a grid artefact.

| | |
|---|---|
| **Combined efficiency** | **51.98 %** |
| Net power | **44.42 MW** |
| Gas turbine net | 30.40 MW |
| Steam turbine net | 14.02 MW |
| Fuel heat input | 85.47 MW |
| Steam flow (**solved**) | 13.044 kg/s |
| HRSG duty | 42.62 MW |
| Pinch | 15.1 K |

---

## The bottoming cycle is free power

```python
gt = Model.Component['GasTurbine'].work - Model.Component['Compressor'].work
st = Model.Component['SteamTurbine'].work - Model.Component['Pump'].work

print(f"gas net      = {gt/1e6:.2f} MW")
print(f"steam net    = {st/1e6:.2f} MW")
print(f"gas-only eta = {gt/Model.Q_in*100:.2f} %")
print(f"combined eta = {Model.Efficiency:.2f} %")
```

```
gas net      = 30.40 MW
steam net    = 14.02 MW
gas-only eta = 35.57 %
combined eta = 51.98 %
```

**The gas turbine alone would be 35.57 % efficient. The combined plant is
51.98 %.** The steam cycle contributes 14.02 MW — 32 % of the plant's output —
while burning **not one additional joule of fuel**. `Model.Q_in` is unchanged;
only the numerator moved.

That 16-point jump is why essentially every new large gas-fired station built
since the 1990s is a combined cycle. The bottoming plant costs capital, not
fuel.

Note the steam cycle's own efficiency is modest: 14.02 MW from 42.62 MW of
HRSG duty is 32.9 %, worse than the standalone Rankine cycle's 33.72 %, because
40 bar / 500 °C steam is a compromise forced by the exhaust temperature. It
doesn't matter. The heat was free.

---

## Checking the HRSG is physically possible

This is the most important habit on this page, and the reason it's worth
reading even if you never build a combined cycle.

An exchanger with **0 or 1 unknowns** is closed by the energy balance alone.
`PPT` is not what determines the answer, so ThermoSim will happily hand you a
solution that violates it. Every component reports `Solved: True`.

Here is the same model with the stack at 120 °C and steam at 60 bar — a more
aggressive, more efficient-looking design:

```
eta = 53.87 %      ← better!
m_steam = 14.086 kg/s
min ΔT = -13.551227231166308
```

**A negative minimum ΔT means the temperature profiles cross.** Somewhere
inside that HRSG the "cold" water is hotter than the exhaust heating it. The
53.87 % is fiction, and nothing in the summary tables says so.

So: after solving any fully-specified exchanger, plot the profile and check the
sign.

```python
min_dT = CyclePlotter(Model).plot_hex_profile('HRSG')
assert min_dT > 0, f"HRSG profiles cross: {min_dT:.2f} K"
```

The pinch in an HRSG is almost always at the **evaporator inlet**, where the
feedwater reaches saturation — 250.4 °C at 40 bar. The gas must be at least
`250.4 + PPT` there, and that constraint, not the stack temperature, is what
really limits the design. Scanning both:

```
P=40 bar  stack=140 °C  minΔT=  8.01   m=13.355  eta=52.37
P=40 bar  stack=150 °C  minΔT= 15.09   m=13.044  eta=51.98    ← chosen
P=40 bar  stack=160 °C  minΔT= 22.16   m=12.732  eta=51.58
P=50 bar  stack=140 °C  minΔT=  3.40   m=13.407  eta=52.75
P=60 bar  stack=140 °C  minΔT= -0.23   m=13.460  eta=53.05    ← impossible
P=60 bar  stack=120 °C  minΔT=-13.55   m=14.086  eta=53.87    ← impossible
```

Efficiency rises monotonically as you push toward the infeasible corner. **The
best-looking design is always the one about to become impossible** — which is
precisely why the pinch check is not optional.

> ⚠️ **Changed in 3.2.5.** The 60 bar / 140 °C row used to read `minΔT=0.39`,
> a hair on the feasible side. That was a `div_N` grid artefact: the true
> pinch sits exactly at the feedwater's saturation point, which the old
> uniform grid didn't sample precisely enough to catch. ThermoSim now
> inserts that crossing exactly, and the corrected value (−0.23 K) shows
> this design was infeasible all along — a case the old resolution-dependent
> check could silently miss in exactly the direction that matters (calling
> an infeasible design feasible), not just report imprecisely.

The chosen point trades 1.9 points of efficiency for 15.1 K of margin. A real
design would tighten that, but only with a profile plot in hand.

---

## Why the stack temperature is specified

You might expect to leave the stack temperature unknown too and let the pinch
solve for both it and the steam flow — unknowns `{H_ho, mc}`, which is
**case 12** and solvable in principle.

It fails here:

```
ValueError: CoolProp error for state '_ho_lo' (Air):
For now, we don't support T [59.75 K] below Tmelt(p) [59.7669 K]
```

The two-unknown solver brackets its root search at the fluid's `TMIN`, and
CoolProp rejects that point for `Air`, `Nitrogen`, `CO2` and `Oxygen`. Water
and the refrigerants are unaffected — which is why the [ORC](Example-ORC) can
leave its brine outlet unknown and this cannot.

The workaround is the one used above: **specify the stack temperature and let
the flow be the only unknown.** That's no hardship, because stack temperature
is a real design decision anyway — it's bounded below by the acid dew point of
the flue gas, typically 100–130 °C for natural gas. See
[Troubleshooting](Troubleshooting).

---

## Where the exergy goes

```
HRSG          4.27 MW  (32.5 %)
GasTurbine    3.11 MW  (23.7 %)
Compressor    2.41 MW  (18.3 %)
SteamTurbine  1.82 MW  (13.9 %)
Condenser     1.50 MW  (11.4 %)
Combustor     Not Calculated
```

The **HRSG is the largest accounted loss** — larger than either turbine. It
transfers 42.6 MW across an average temperature difference of 77 K
(`LMTD = 77.15 K`), and heat crossing a finite temperature gap destroys exergy
in proportion to that gap.

This is the strongest argument for multi-pressure HRSGs. A single-pressure unit
forces all the steam to boil at one temperature, so the gas profile and the
water profile diverge badly at both ends. Real plants use two or three pressure
levels to hug the gas cooling curve more closely, recovering one to two points
of plant efficiency. You could model that here by adding a second steam
pressure with its own evaporator and turbine.

The combustor still reports `"Not Calculated"` — its destruction depends on the
flame temperature, which air-standard analysis doesn't model. In a real
combined cycle that combustion irreversibility is typically the single largest
loss in the plant, often 25–30 % of the fuel exergy, and it is **not** in the
13.1 MW total above. Treat `Total_Ex_d` here as a comparison between the
modelled components, not a complete audit.

---

## Diagrams

```python
plotter = CyclePlotter(Model)

plotter.plot_Ts_diagram(['g1', 'g2', 'g3', 'g4', 'g5'],
                        title='Gas turbine (topping)')
plotter.plot_Ts_diagram(['s1', 's2', 's3', 's4', 's1'],
                        title='Steam cycle (bottoming)')
plotter.plot_hex_profile('HRSG', div_N=400, save_csv=True,
                         csv_path='hrsg_profile.csv')
plotter.plot_exergy_bar(as_percentage=True)
```

Two separate T-s diagrams, because the two cycles use different fluids and a
single loop can't span both. The gas path is open — `'g5'` is the stack, so
don't repeat `'g1'` at the end.

The HRSG profile is the one to study. Plot it at `div_N=400` and you'll see the
characteristic HRSG shape: the water curve flat through the evaporator, the gas
curve falling steadily, and the two closest together right at the point where
boiling begins.

---

## Steam turbine exit

```python
print(Model.Point['s2'].phase)
```

```
Two-phase (Q=0.9126)
```

91.3 % quality — comfortably above the 88 % erosion threshold, unlike the
[simple Rankine cycle](Example-Simple-Rankine) at 87.4 %. The moderate 40 bar
throttle pressure that the HRSG pinch forced on us turns out to help here.
Constraints sometimes cooperate.

---

## Common errors

**`min ΔT` is negative**
The profiles cross. The model is physically impossible regardless of what the
summary says. Raise the stack temperature, lower the steam pressure, or both.

**`CoolProp error ... below Tmelt(p)` on the HRSG**
Two or more unknowns with `Air` on the unknown side. Specify the stack
temperature.

**Efficiency above 60 %**
Almost certainly `HeatAdded=True` on the HRSG, double-counting the fuel. It
must be `None`.

**Steam flow comes out absurd**
Check `Model.Point['s4'].H` is set — the pump must run before the HRSG.

**`Combustor` shows `Not Calculated`**
By design; the source temperature isn't modelled. See
[Exergy Analysis](Exergy-Analysis).

---

## See also

- [Example Brayton Cycle](Example-Brayton-Cycle) — the topping cycle alone
- [Example Simple Rankine](Example-Simple-Rankine) — the bottoming cycle alone
- [Heat Exchanger](Heat-Exchanger) — the HRSG's pinch analysis
- [Plotting](Plotting) — why the profile check matters
