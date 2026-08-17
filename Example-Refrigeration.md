# Example: Refrigeration Cycle

A vapour-compression refrigeration cycle — the machine in every fridge, freezer
and air conditioner. It's a power cycle run backwards: instead of heat in and
work out, it's work in and heat moved from cold to hot.

That reversal changes how ThermoSim reports it. There is **no thermal
efficiency**; `Model.Efficiency` is `nan` and you read `COP_R` and `COP_HP`
instead.

**R134a, evaporating at 2 bar (−10 °C), condensing at 10 bar (39.4 °C),
0.1 kg/s.**

---

## The script

```python
from ThermoSim import (ThermodynamicModel, Compressor,
                       Expansion_valve, HeatExchanger)

wf = 'R134a'
P_evap, P_cond = 2e5, 10e5

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point(wf, '1', P=P_evap, Q=1, Mass_flowrate=0.1)   # sat. vapour
Model.add_point(wf, '2', P=P_cond)                           # compressor out
Model.add_point(wf, '3', P=P_cond, Q=0)                      # sat. liquid
Model.add_point(wf, '4', P=P_evap)                           # after the valve

Compressor(Model, 'Compressor', '1', '2', n_isen=0.80, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='2', Hot_Out_state='3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Expansion_valve(Model, 'Valve', '3', '4', Calculate=True)
HeatExchanger(Model, 'Evaporator', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='4', Cold_Out_state='1', Calculate=True)

Model.ModelSummary()
```

Two specifications carry all the design intent:

- `Q=1` at `'1'` — the compressor takes **saturated vapour**. Compressing wet
  vapour damages real compressors, so this is a hard requirement, not a
  convenience.
- `Q=0` at `'3'` — the valve is fed **saturated liquid**. This is what puts the
  valve outlet inside the dome and makes the evaporator work.

The `Evaporator` is `HeatAdded=True`: heat entering the refrigerant is the
useful output — it's the cooling. The condenser rejects it.

---

## Results

```
══════════════════════════════════════════════════
 ENERGY ANALYSIS
══════════════════════════════════════════════════
              Component       Energy
    Compressor power in  4191.124422
Condenser heat rejected 17903.428369
  Evaporator heat added 13712.303948
      COP Refrigeration     3.271748
          COP Heat Pump     4.271748

══════════════════════════════════════════════════
  EXERGY ANALYSIS
══════════════════════════════════════════════════
       Component Ex_destruction
      Compressor     774.604228
       Condenser     855.758347
           Valve     732.466357
      Evaporator Not Calculated
Total Ex. destr.    2362.828933
```

```
fluid  Mass_flowrate StatePointName         P          T             H        Q
R134a            0.1              1  200000.0 -10.076272 392618.895536 1.000000
R134a            0.1              2 1000000.0  53.397312 434530.139752      NaN
R134a            0.1              3 1000000.0  39.387631 255495.856060 0.000000
R134a            0.1              4  200000.0 -10.076272 255495.856060 0.334428
```

| | |
|---|---|
| Cooling duty | **13.71 kW** |
| Heat rejected | 17.90 kW |
| Compressor work | **4.19 kW** |
| `COP_R` (cooling) | **3.272** |
| `COP_HP` (heating) | **4.272** |
| Valve outlet quality | 0.334 |

---

## Reading a refrigeration cycle in ThermoSim

The summary looks different because ThermoSim classifies the cycle from
`Q_in > Q_out`. Here heat rejected exceeds heat added, so it's a refrigeration
or heat-pump cycle, and:

```python
import math

print(Model.Efficiency)                  # nan
print(math.isnan(Model.Efficiency))      # True
print(f"COP_R  = {Model.COP_R:.4f}")     # 3.2717
print(f"COP_HP = {Model.COP_HP:.4f}")    # 4.2717
```

Guard with `math.isnan()`, never a string comparison:

```python
if math.isnan(Model.Efficiency):
    print(f"COP_R = {Model.COP_R:.3f}")
else:
    print(f"η = {Model.Efficiency:.2f} %")
```

> ⚠️ **Changed in 3.2.2.** `Efficiency` was the **string** `"Not Applicable"`,
> which broke plotting and every numeric comparison. The COP formulas were also
> wrong: `COP_R` returned the heat-pump figure and `COP_HP` returned something
> with no physical meaning. Recorded COPs from 3.2.1 or earlier need
> recomputing — see the [Migration Guide](Migration-Guide).

### The first-law check

```python
print(f"COP_HP - COP_R = {Model.COP_HP - Model.COP_R:.10f}")
```

```
COP_HP - COP_R = 1.0000000000
```

**Exactly one.** It must be: `COP_HP − COP_R = (Q_out − Q_in)/W`, and the first
law says `Q_out − Q_in = W` for a cycle. Anything else means the energy balance
doesn't close.

This is the single best sanity check on a refrigeration model. Run it before
you trust any other number.

---

## Where the work goes

The compressor consumes 4.19 kW and moves 13.71 kW of heat. You get 3.27 units
of cooling per unit of electricity — a COP above 1 is not a violation of
anything, because you are *moving* heat, not creating it.

Comparison with the reversible limit:

```python
T_evap = Model.Point['1'].T
T_cond = Model.Point['3'].T
carnot = T_evap / (T_cond - T_evap)
print(f"Carnot COP  = {carnot:.3f}")
print(f"second-law  = {Model.COP_R/carnot*100:.1f} %")
```

```
Carnot COP  = 5.318
second-law  = 61.5 %
```

61 % of the reversible limit. Respectable for a single-stage cycle with a
throttling valve.

### The valve is a third of the loss

```
Compressor  774.6 W  (32.8 %)
Condenser   855.8 W  (36.2 %)
Valve       732.5 W  (31.0 %)
```

The expansion valve destroys almost as much exergy as the compressor, and it
has no moving parts and consumes no power. Every joule of pressure energy in
that throttle is discarded.

An ideal turbine in its place would **recover 5.88 kW per kg/s and destroy
nothing**, and leave the refrigerant drier — which incidentally increases
evaporator capacity too. [Expansion Valve](Expansion-Valve) works that
comparison through.

So why does every fridge use a valve? Because a two-phase turbine at this scale
is expensive, unreliable and hard to seal, and the recovery doesn't pay for it.
Large industrial plants sometimes do fit one. Modelling both is a quick way to
size the prize before deciding.

The evaporator reports `"Not Calculated"` for the same reason the boiler does
in a power cycle — it's one-sided, and its destruction depends on the
temperature of the space being cooled, which isn't modelled.

---

## Condenser pressure is the design variable

Condensing temperature is set by whatever you're rejecting heat to — ambient
air, cooling water — so it's usually a constraint rather than a choice. But it
dominates performance:

```python
def build(P_evap, P_cond, eta=0.80):
    wf = 'R134a'
    M = ThermodynamicModel(); M.set_dead_state()
    M.add_point(wf, '1', P=P_evap, Q=1, Mass_flowrate=0.1)
    M.add_point(wf, '2', P=P_cond)
    M.add_point(wf, '3', P=P_cond, Q=0)
    M.add_point(wf, '4', P=P_evap)
    Compressor(M, 'Compressor', '1', '2', n_isen=eta, Calculate=True)
    HeatExchanger(M, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
                  Hot_In_state='2', Hot_Out_state='3',
                  Cold_In_state=None, Cold_Out_state=None, Calculate=True)
    Expansion_valve(M, 'Valve', '3', '4', Calculate=True)
    HeatExchanger(M, 'Evaporator', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
                  Hot_In_state=None, Hot_Out_state=None,
                  Cold_In_state='4', Cold_Out_state='1', Calculate=True)
    M.ModelSummary(verbose=False)
    return M

print(f"{'P_cond':>7} {'T_cond C':>9} {'COP_R':>7} {'COP_HP':>7} "
      f"{'Carnot':>7} {'2nd law %':>9}")
for Pc in (6e5, 8e5, 10e5, 12e5, 14e5, 16e5):
    M = build(2e5, Pc)
    Te, Tc = M.Point['1'].T, M.Point['3'].T
    carnot = Te / (Tc - Te)
    print(f"{Pc/1e5:>7.0f} {Tc-273.15:>9.2f} {M.COP_R:>7.3f} {M.COP_HP:>7.3f} "
          f"{carnot:>7.3f} {M.COP_R/carnot*100:>9.1f}")
```

```
 P_cond  T_cond C   COP_R  COP_HP  Carnot 2nd law %
      6     21.57   5.745   6.745   8.313      69.1
      8     31.33   4.139   5.139   6.354      65.1
     10     39.39   3.272   4.272   5.318      61.5
     12     46.31   2.710   3.710   4.665      58.1
     14     52.42   2.308   3.308   4.209      54.8
     16     57.91   1.999   2.999   3.870      51.7
```

COP falls by **65 %** across this range — from 5.75 to 2.00 — for a condensing
temperature that rises 36 K. `COP_HP − COP_R = 1` holds in every row.

Two things worth extracting:

**Condenser fouling is expensive.** A dirty condenser that raises condensing
temperature 10 K costs roughly a fifth of the cooling capacity per unit of
electricity. This is why maintenance schedules exist.

**Second-law efficiency falls too**, from 69 % to 52 %. The cycle isn't just
facing a harder task, it's getting *relatively* worse at it — because a larger
pressure ratio means more superheat at the compressor discharge and a bigger
throttling loss across the valve. Both irreversibilities scale with the ratio.

---

## The P-h diagram

For a refrigeration cycle this is the diagram to draw, not T-s:

```python
from ThermoSim.plotting import CyclePlotter

plotter = CyclePlotter(Model)
plotter.plot_Ph_diagram(['1', '2', '3', '4', '1'],
                        title='R134a, 2 → 10 bar')
```

The cycle appears as a near-rectangle, and every process is legible at a
glance: the valve is a **vertical line** (isenthalpic — that's what it means),
the evaporator and condenser are **horizontal** (constant pressure), and the
compressor is the slanted line whose horizontal extent is exactly the work
input.

---

## Heat pump, same model

A heat pump is this cycle with the useful output redefined: you want the
condenser's heat, not the evaporator's cooling. Nothing in the model changes —
just read `COP_HP` instead of `COP_R`.

At these conditions, 4.27 kW of heat delivered per kW of electricity. A
resistance heater gives you 1.0. That factor of four is the entire argument for
heat pumps.

Real heat pumps run higher condensing temperatures to feed radiators, so
consult the sweep above: at 16 bar / 58 °C the COP is 3.0, still triple
resistance heating. Note also R134a's critical temperature is only 101 °C,
which caps how hot a water circuit it can serve — see [Fluids](Fluids) for
alternatives.

---

## Common errors

**`Model.Efficiency` is `nan`**
Expected for a refrigeration cycle. If you wanted a power cycle, check the
`HeatAdded` flags — a reversed one flips the classification.

**`COP_R` is `None`**
ThermoSim classified this as a power cycle (`Q_in > Q_out`). Same check.

**`COP_HP - COP_R` isn't 1**
The energy balance doesn't close. Usually a mass flow set inconsistently, or an
exchanger that didn't solve. Check `Solution_Status` on every component.

**Compressing wet vapour**
Numerically fine, physically destructive. Keep `Q=1` or higher at the
compressor inlet. See [Compressor](Compressor).

**Valve outlet is superheated**
The valve inlet wasn't saturated liquid. Throttling superheated vapour keeps it
superheated and gives you no refrigeration. Set `Q=0` at the condenser outlet.

**Negative or absurd COP**
`HeatAdded` reversed on one exchanger. The evaporator is `True`, the condenser
`False`.

---

## See also

- [Compressor](Compressor) · [Expansion Valve](Expansion-Valve)
- [Model Operations](Model-Operations) — `COP_R`, `COP_HP` and the `nan`
- [Fluids](Fluids) — R134a's limits and the alternatives
- [Plotting](Plotting) — the P-h diagram
