# Example: Organic Rankine Cycle

An ORC is a Rankine cycle running an organic working fluid instead of water, so
it can make power from a heat source too cool for steam. Geothermal brine,
engine jacket water, industrial waste heat — anything from roughly 80 to
350 °C.

This example recovers work from **10 kg/s of 130 °C geothermal brine** using
R245fa. It's also the first example where a **pinch-analysis heat exchanger
sizes the cycle for you**: we never specify the working fluid's mass flow rate,
and the evaporator works it out.

---

## Why not water

At 130 °C, water's saturation pressure is 2.7 bar. A steam cycle here would
have a tiny pressure ratio, enormous specific volumes at the condenser, and
would expand deep into the wet region.

R245fa boils at 107.8 °C at 15 bar — a workable pressure with sensible
equipment sizes. More importantly it's a **dry** fluid: its saturation vapour
curve slopes the opposite way to water's, so expansion from saturated vapour
ends up **superheated**, not wet. No blade erosion, and no need for the
superheater a steam cycle would require.

See [Fluids](Fluids) for a comparison of R245fa, n-Propane and Toluene.

---

## The script

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, HeatExchanger

wf = 'R245fa'
P_evap, P_cond = 15e5, 2.506e5        # 107.8 °C / 40.0 °C

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point(wf, '1', P=P_evap, Q=1)          # sat. vapour — NO mass flow
Model.add_point(wf, '2', P=P_cond)
Model.add_point(wf, '3', P=P_cond, Q=0)          # sat. liquid
Model.add_point(wf, '4', P=P_evap)

Model.add_point('water', 'b1', P=5e5, T=403.15, Mass_flowrate=10)   # brine in
Model.add_point('water', 'b2', P=5e5)                               # brine out

Pump(Model, 'Pump', '3', '4', n_isen=0.75, Calculate=True)

HeatExchanger(Model, 'Evaporator', PPT=8, HEX_type='Evaporator', HeatAdded=True,
              Hot_In_state='b1', Hot_Out_state='b2',
              Cold_In_state='4',  Cold_Out_state='1', Calculate=True)

Turbine(Model, 'Turbine', '1', '2', n_isen=0.80, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='2', Hot_Out_state='3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump', '3', '4', n_isen=0.75, Calculate=True)   # re-solve for work

Model.ModelSummary()
```

### The order matters here

The pump runs **first**, before the evaporator. That's deliberate: the
evaporator needs a known cold-inlet enthalpy to have only two unknowns left
(`H_ho` and `mc`), and the pump is what supplies it.

The pump solves the *state* at `'4'` without needing a mass flow — specific
enthalpy doesn't depend on it. Its `work` is meaningless on that first call, so
we re-run it at the end once the flow is known. Re-using the ID replaces the
component; see [Component Overview](Component-Overview#naming).

### What we didn't specify

Neither the R245fa mass flow nor the brine outlet temperature. Unknowns are
`{H_ho, mc}`, which is **case 12** in the
[HEX Solver Reference](Heat-Exchanger-Solver-Reference) — solvable. The pinch
constraint supplies the second equation, and the exchanger sizes the cycle.

---

## Results

```
══════════════════════════════════════════════════
 ENERGY ANALYSIS
══════════════════════════════════════════════════
              Component       Energy
          Pump power in 6.111710e+03
  Evaporator heat added 1.075728e+06
      Turbine power out 1.262013e+05
Condenser heat rejected 9.556383e+05
              Net power 1.200896e+05
         Efficiency (%) 1.116357e+01

══════════════════════════════════════════════════
  EXERGY ANALYSIS
══════════════════════════════════════════════════
       Component  Ex_destruction
            Pump     1451.934990
      Evaporator    55727.187830
         Turbine    28613.471977
       Condenser    48191.413027
Total Ex. destr.   133984.007824
```

```
Evaporator (Evaporator):
  Hot  : 130.0 → 104.6 °C  mh=10.000 kg/s
  Cold : 40.7 → 107.8 °C  mc=4.764 kg/s
  Q    : 1075727.93 W
  UA   : 27282.641477388705 W/K
  LMTD : 39.429024002294184 K
  Ex_D : 55727.18783017984
  Solved: True
```

| | |
|---|---|
| Thermal efficiency | **11.16 %** |
| Net power | **120.1 kW** |
| R245fa flow (**solved**) | **4.764 kg/s** |
| Brine outlet (**solved**) | **104.6 °C** |
| Evaporator duty | 1075.7 kW |
| Pinch | 8.000 K |

Always confirm the pinch landed where you asked:

```python
from ThermoSim.plotting import CyclePlotter
print(CyclePlotter(Model).plot_hex_profile('Evaporator'))
```

```
8.000032523946459
```

Exactly `PPT`, which is what "the pinch sized the cycle" means.

---

## 11 % is not the number that matters

A first-law efficiency of 11 % looks dreadful next to a Rankine cycle's 34 %.
It is also the wrong yardstick.

The brine arrives at 130 °C. A Carnot engine between 130 °C and 40 °C manages
22.3 %, so 11.2 % is **half of the theoretical maximum** — and the theoretical
maximum is low because the heat source is cool, not because the cycle is bad.

The honest measure is what fraction of the brine's *exergy* you converted:

```python
ex_in = Model.Point['b1'].Ex - Model.Point['b2'].Ex
print(f"brine exergy in : {ex_in/1e3:.2f} kW")
print(f"net power out   : {Model.Net_power/1e3:.2f} kW")
print(f"second-law eff. : {Model.Net_power/ex_in*100:.2f} %")
```

```
brine exergy in : 254.07 kW
net power out   : 120.09 kW
second-law eff. : 47.27 %
```

**47 % of the available work potential, captured.** That is a respectable
machine. Quoting 11 % without this context is the most common way ORC
performance gets misrepresented.

Note the gap between energy and exergy: 1076 kW of heat carries only 254 kW of
work potential. Low-grade heat is abundant and nearly worthless — which is
exactly why it's still sitting there waiting to be used.

---

## The expansion ends dry

```python
print(Model.Point['2'].phase)
```

```
Superheated (19.04 K)
```

Superheated by 19 K after an 80 %-efficient expansion from **saturated
vapour**. Do the same thing to steam and you'd land at Q ≈ 0.79.

`Q` is `None` here, not a number — quality is undefined outside the dome. Code
that assumes a turbine outlet is always two-phase will break on an ORC. Read
`phase`, or test for `None` first.

The practical consequences are real: no erosion, no moisture-removal stages, no
superheater, and a simple single-stage turbine is adequate.

---

## Choosing the evaporator pressure

The one decision with a genuine optimum, and it's a sharp trade-off.

```python
import CoolProp.CoolProp as CP

def build(P_evap):
    wf, P_cond = 'R245fa', 2.506e5
    M = ThermodynamicModel(); M.set_dead_state()
    M.add_point(wf, '1', P=P_evap, Q=1)
    M.add_point(wf, '2', P=P_cond)
    M.add_point(wf, '3', P=P_cond, Q=0)
    M.add_point(wf, '4', P=P_evap)
    M.add_point('water', 'b1', P=5e5, T=403.15, Mass_flowrate=10)
    M.add_point('water', 'b2', P=5e5)
    Pump(M, 'Pump', '3', '4', n_isen=0.75, Calculate=True)
    HeatExchanger(M, 'Evaporator', PPT=8, HEX_type='Evaporator', HeatAdded=True,
                  Hot_In_state='b1', Hot_Out_state='b2',
                  Cold_In_state='4', Cold_Out_state='1', Calculate=True)
    Turbine(M, 'Turbine', '1', '2', n_isen=0.80, Calculate=True)
    HeatExchanger(M, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
                  Hot_In_state='2', Hot_Out_state='3',
                  Cold_In_state=None, Cold_Out_state=None, Calculate=True)
    Pump(M, 'Pump', '3', '4', n_isen=0.75, Calculate=True)
    M.ModelSummary(verbose=False)
    return M

print(f"{'P bar':>6} {'Tsat C':>7} {'m kg/s':>7} {'eta %':>7} "
      f"{'net kW':>8} {'brine out C':>11}")
for P in (8e5, 10e5, 12e5, 15e5, 18e5, 21e5, 24e5):
    try:
        M = build(P)
        print(f"{P/1e5:>6.0f} {CP.PropsSI('T','P',P,'Q',0,'R245fa')-273.15:>7.1f} "
              f"{M.Point['1'].Mass_flowrate:>7.3f} {M.Efficiency:>7.2f} "
              f"{M.Net_power/1e3:>8.1f} {M.Point['b2'].T-273.15:>11.1f}")
    except Exception as e:
        print(f"{P/1e5:>6.0f}  FAILED: {str(e)[:70]}")
```

```
 P bar  Tsat C  m kg/s   eta %   net kW brine out C
     8    80.6  11.441    7.87    189.5        73.0
    10    89.7   9.433    9.13    186.0        81.8
    12    97.7   7.488   10.08    166.5        90.9
    15   107.8   4.764   11.16    120.1       104.6
    18   116.5   2.001   11.97     55.0       119.2
    21  FAILED: [Evaporator] PPT violation at hot-inlet/cold-outlet: ΔT=5.768 K < PPT=
    24  FAILED: [Evaporator] PPT violation at hot-inlet/cold-outlet: ΔT=-1.108 K < PPT=
```

**Efficiency and power point in opposite directions**, and much more violently
than in a steam cycle.

Raising the pressure raises the boiling temperature, which raises efficiency —
but it also squeezes the temperature window between the brine and the boiling
fluid, so less heat can be transferred before the pinch is reached. The flow
falls from 11.4 to 2.0 kg/s, the brine leaves at 119 °C with most of its heat
untouched, and net power collapses from 190 kW to 55 kW.

At 21 bar the cycle is impossible: boiling at 121.8 °C leaves only 8.2 K of
approach to 130 °C brine, below the 8 K pinch. ThermoSim refuses rather than
returning a number you shouldn't trust.

**Maximum power sits at the low end, around 8 bar.** For a geothermal plant
that's usually the right target — the brine is free, so converting more of it
beats converting a little of it efficiently. If the heat source had a fuel
cost, you'd choose differently.

This is the general ORC design tension, and it's the reason a real plant would
consider a second pressure level.

---

## Where the exergy goes

```
Evaporator  55.7 kW  (41.6 %)
Condenser   48.2 kW  (36.0 %)
Turbine     28.6 kW  (21.4 %)
Pump         1.5 kW  ( 1.1 %)
```

Unusually, the **heat exchangers dominate** — 78 % of the destruction, against
21 % in the turbine. In a steam cycle the turbine is the biggest single loss.

The reason is the small temperature differences everywhere. In a low-grade
cycle the exergy content is small to begin with, so an 8 K approach that would
be negligible in a boiler at 500 °C is proportionally significant here.

The practical implication is worth testing rather than asserting:

```
base       PPT=8, eta_t=0.80  ->  net 120.1 kW
PPT 8 -> 4                    ->  net 153.8 kW   (+33.8)
eta_t 0.80 -> 0.82            ->  net 123.2 kW   (+3.2)
```

Halving the pinch is worth **ten times** two points of expander efficiency.
**In an ORC, spend on heat exchanger area before you spend on the turbine** —
the reverse of the advice for a steam cycle, where turbine efficiency dominates
everything (see [Sensitivity Analysis](Sensitivity-Analysis)).

A tighter pinch means more surface, so the real decision is capital cost per
kilowatt. But the thermodynamics points clearly in one direction.

---

## Common errors

**`[Evaporator] PPT violation at hot-inlet/cold-outlet`**
The boiling temperature is too close to the source. Lower the evaporator
pressure, reduce `PPT`, or find a hotter source.

**`No valid anchor exists for unknowns={'H_ci', 'H_ho', 'mc'}`**
Three unknowns because the pump hadn't run and `'4'` was still empty. Solve the
pump first.

**A `SimpleHEX` evaporator "works" but the profiles cross**
`SimpleHEX` does not enforce `PPT`. Use `'Evaporator'` for a boiling cold
stream, and check with `plot_hex_profile()`.

**Efficiency looks terrible**
It's a low-grade cycle. Compute the second-law efficiency before concluding
anything.

**Turbine outlet `Q` is `None`**
Correct — dry fluids leave the dome. Read `phase`.

---

## See also

- [Fluids](Fluids) — R245fa, n-Propane, Toluene compared
- [Heat Exchanger](Heat-Exchanger) — the `Evaporator` type
- [HEX Solver Reference](Heat-Exchanger-Solver-Reference) — why case 12 works
- [Exergy Analysis](Exergy-Analysis) — second-law efficiency
