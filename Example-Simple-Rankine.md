# Example: Simple Rankine Cycle

The reference cycle for steam power, and the one every other example on this
wiki is measured against. Four components, four state points, no branches — so
it builds in dependency order and needs no iteration.

**80 bar, 480 °C, condensing at 0.08 bar, 1 kg/s.**

---

## The script

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', '1', P=8e6,     T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=0.008e6)
Model.add_point('water', '3', P=0.008e6, Q=0)
Model.add_point('water', '4', P=8e6)

Turbine(Model, 'Turbine', '1', '2', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='2', Hot_Out_state='3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump', '3', '4', n_isen=1.0, Calculate=True)
HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='4', Cold_Out_state='1', Calculate=True)

Model.ModelSummary()
```

| Point | Location | Specified |
|---|---|---|
| `'1'` | Boiler out / turbine in | 80 bar, 480 °C, 1 kg/s |
| `'2'` | Turbine out / condenser in | 0.08 bar |
| `'3'` | Condenser out / pump in | 0.08 bar, `Q=0` |
| `'4'` | Pump out / boiler in | 80 bar |

Points `'2'` and `'4'` carry one property each. The turbine supplies the
enthalpy at `'2'`, the pump at `'4'`.

---

## Results

```
══════════════════════════════════════════════════
 ENERGY ANALYSIS
══════════════════════════════════════════════════
              Component       Energy
      Turbine power out 1.076281e+06
Condenser heat rejected 2.099524e+06
          Pump power in 8.046047e+03
      Boiler heat added 3.167759e+06
              Net power 1.068235e+06
         Efficiency (%) 3.372210e+01

══════════════════════════════════════════════════
  EXERGY ANALYSIS
══════════════════════════════════════════════════
       Component Ex_destruction
         Turbine  179967.035791
       Condenser  110152.838879
            Pump           -0.0
          Boiler Not Calculated
Total Ex. destr.   290119.87467
```

```python
Model.Point_print()
```

```
fluid  Mass_flowrate StatePointName         P          T            H       Q           ex
water              1              1 8000000.0 480.000000 3.349645e+06     NaN 1.368150e+06
water              1              2    8000.0  41.508765 2.273364e+06 0.87394 1.119019e+05
water              1              3    8000.0  41.508765 1.738398e+05 0.00000 1.749016e+03
water              1              4 8000000.0  41.750886 1.818858e+05     NaN 9.795062e+03
```

| | |
|---|---|
| Thermal efficiency | **33.72 %** |
| Net power | **1068.2 kW** |
| Heat added | 3167.8 kW |
| Heat rejected | 2099.5 kW |
| Turbine work | 1076.3 kW |
| Pump work | 8.0 kW |
| Back-work ratio | **0.75 %** |
| Exergy destroyed | 290.1 kW |

---

## What the numbers are telling you

### Two thirds of the heat leaves in the condenser

3168 kW in, 1068 kW of work out, 2100 kW rejected. That is not a design
failure. A Carnot engine between the same temperature limits (753.15 K and
314.66 K) would manage 58.2 %, and no cycle rejecting heat at 41.5 °C can do
better. The 33.72 % is what remains after the irreversibilities.

The right way to read this is second-law, and it flatters the design
considerably:

```python
ex_supplied = Model.Point['1'].Ex - Model.Point['4'].Ex
print(f"exergy supplied : {ex_supplied/1e3:.2f} kW")
print(f"second-law eff. : {Model.Net_power/ex_supplied*100:.2f} %")
```

```
exergy supplied : 1358.35 kW
second-law eff. : 78.64 %
```

34 % by the first law, 79 % by the second. Both are correct answers to
different questions. The 34 % says most of the *heat* is unavoidably rejected;
the 79 % says that of the *work potential* actually delivered to the steam, the
cycle captures nearly four fifths. Only the missing fifth — 290 kW — is
engineering rather than thermodynamics.

### The pump is nearly free

8 kW consumed against 1076 kW produced: a back-work ratio of 0.75 %.

This is the entire argument for the Rankine cycle. Compressing the *same* fluid
as a gas would cost hundreds of kilowatts — [Compressor](Compressor) shows
330 kW for 1 kg/s of air at a mere 10:1 ratio. Condensing to a liquid before
pressurising is what makes the cycle work, and it's why the condenser is a
feature rather than a loss.

The pump also destroys no exergy here, because we set `n_isen=1.0`. The
reported `-0.0` is floating-point noise on an exact zero — a useful sanity
check that the exergy accounting closes.

### 62 % of the destruction is in the turbine

```python
losses = [(c.ID, c.Ex_D) for c in Model.Component.values()
          if isinstance(c.Ex_D, (int, float))]
for name, ex in sorted(losses, key=lambda x: -x[1]):
    print(f"  {name:10s} {ex/1e3:7.2f} kW  ({ex/Model.Total_Ex_d*100:5.1f} %)")
```

```
  Turbine     179.97 kW  ( 62.0 %)
  Condenser   110.15 kW  ( 38.0 %)
  Pump         -0.00 kW  ( -0.0 %)
```

Compare the turbine's 180 kW of destroyed exergy with the work it *lost*: an
ideal expansion here yields 1266 kW against the real 1076 kW, a shortfall of
190 kW. The two agree to within 5 %. That correspondence is the practical
payoff of exergy analysis — it tells you where the work went and how much is
recoverable.

The condenser destroys 110 kW while rejecting 2100 kW of heat. Enormous on an
energy balance, modest on an exergy one, because heat at 41.5 °C is worth
almost nothing. Do not try to "fix" the condenser.

### The boiler says "Not Calculated"

Deliberate. Exergy destruction in a cold-side-only exchanger depends on the
temperature of the source supplying the heat, which we never modelled. Heat
delivered at 2000 K carries far more exergy than the same heat at 800 K, so
there is no answer to give. Model the source explicitly — see
[Example Combined Cycle](Example-Combined-Cycle), where the HRSG has both
sides — if you need the number.

It also means `Total_Ex_d` here is **incomplete**. The 290 kW is real, but the
combustion irreversibility, typically the largest single loss in a fired plant,
isn't in it.

### The turbine exit is marginal

87.4 % quality. Blade erosion becomes a concern below about 88 %, so this
design sits right on the edge. Two standard fixes:

- **Reheat** — expand partway, return to the boiler, expand again. Raises
  efficiency to 35.40 % and puts the exit into superheat. Worked through in the
  [Tutorial](Tutorial).
- **More superheat** — cheaper to model, limited by boiler metallurgy.

Note that raising boiler *pressure* alone makes this **worse**, not better: it
moves the expansion deeper into the dome. That trade-off is visible in the
sweep below.

---

## Diagrams

```python
from ThermoSim.plotting import CyclePlotter

plotter = CyclePlotter(Model)
plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'],
                        title='Rankine — 80 bar / 480 °C')
plotter.plot_exergy_bar(as_percentage=True)
```

On the T-s diagram, the area enclosed by the loop is the net work and the area
under the boiler line is the heat added — their ratio is the 33.72 % you just
computed, readable by eye.

---

## Parameter study

```python
import numpy as np
from ThermoSim.analysis import SensitivityAnalyzer

def build(params):
    M = ThermodynamicModel(); M.set_dead_state()
    M.add_point('water', '1', P=params['P1'], T=params['T1'], Mass_flowrate=1)
    M.add_point('water', '2', P=params['P_cond'])
    M.add_point('water', '3', P=params['P_cond'], Q=0)
    M.add_point('water', '4', P=params['P1'])
    Turbine(M, 'Turbine', '1', '2', n_isen=params['eta_t'], Calculate=True)
    HeatExchanger(M, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
                  Hot_In_state='2', Hot_Out_state='3',
                  Cold_In_state=None, Cold_Out_state=None, Calculate=True)
    Pump(M, 'Pump', '3', '4', n_isen=1.0, Calculate=True)
    HeatExchanger(M, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
                  Hot_In_state=None, Hot_Out_state=None,
                  Cold_In_state='4', Cold_Out_state='1', Calculate=True)
    return M

base = {'T1': 753.15, 'P1': 8e6, 'P_cond': 0.008e6, 'eta_t': 0.85}
sa = SensitivityAnalyzer(build, base)

sa.multi_output_sweep('P1', np.arange(4e6, 16e6, 2e6),
    outputs={'Efficiency (%)': lambda m: m.Efficiency,
             'Net Power (kW)': lambda m: m.Net_power / 1e3,
             'Exit quality':   lambda m: m.Point['2'].Q},
    x_label='Boiler pressure [Pa]')
```

```
 Efficiency (%)  Net Power (kW)  Exit quality         P1
      31.531053     1016.038167      0.918388  4000000.0
      32.847578     1049.644696      0.893226  6000000.0
      33.722098     1068.234897      0.873940  8000000.0
      34.352785     1078.357982      0.857784 10000000.0
      34.827371     1082.916615      0.843530 12000000.0
      35.192272     1083.445958      0.830515 14000000.0
```

Three curves, three different stories. Efficiency climbs steadily to 14 MPa.
Net power flattens by 12 MPa and is about to turn down. And exit quality falls
through 0.85 at 12 MPa and reaches 0.83 at 14 — well past the erosion limit —
while efficiency is still improving.

The constraint arrives before the optimum does. That is the real reason reheat
exists: it is the only one of these three that pushes back on quality.

Ranked influence across all four parameters:

```
eta_t     S = 1.0076      ← dominant
T1        S = 0.2715
P1        S = 0.0816
P_cond    S = 0.0719
```

Cycle efficiency is very nearly *proportional* to turbine isentropic
efficiency. Spend the money there. See
[Sensitivity Analysis](Sensitivity-Analysis).

---

## Variations to try

| Change | Effect |
|---|---|
| Add reheat at 7 bar | 35.40 %, exit superheated — [Tutorial](Tutorial) |
| Add an open feedwater heater | 36.91 % — [Example Regenerative Rankine](Example-Regenerative-Rankine) |
| `n_isen=0.75` on the pump | Almost nothing. 8 kW → 10.7 kW. |
| `n_isen=0.75` on the turbine | 30.0 %. This is the lever. |
| `P_cond=0.005e6` | Better, until the condenser becomes unbuildable |
| Model the boiler's hot side | Turns `"Not Calculated"` into a real number |

---

## See also

- [Quick Start](Quick-Start) — this cycle, line by line
- [Example Regenerative Rankine](Example-Regenerative-Rankine) — the next step up
- [Exergy Analysis](Exergy-Analysis) — the second-law numbers in full
- [Turbine](Turbine) · [Pump](Pump) · [Heat Exchanger](Heat-Exchanger)
