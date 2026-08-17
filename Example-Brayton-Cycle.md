# Example: Brayton Cycle

An open-cycle gas turbine, modelled as a closed air-standard loop: compress,
heat, expand, reject. The components are the same shapes as a Rankine cycle,
but the numbers behave completely differently — because you're compressing a
gas rather than pumping a liquid.

**10:1 pressure ratio, 1400 K turbine inlet, 1 kg/s of air.**

---

## The script

```python
from ThermoSim import ThermodynamicModel, Compressor, Turbine, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

rp = 10.0

Model.add_point('Air', '1', P=1e5,     T=300,  Mass_flowrate=1)
Model.add_point('Air', '2', P=1e5*rp)
Model.add_point('Air', '3', P=1e5*rp,  T=1400)
Model.add_point('Air', '4', P=1e5)

Compressor(Model, 'Compressor', '1', '2', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Combustor', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='2', Cold_Out_state='3', Calculate=True)
Turbine(Model, 'Turbine', '3', '4', n_isen=0.88, Calculate=True)
HeatExchanger(Model, 'Exhaust', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='4', Hot_Out_state='1',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)

Model.ModelSummary()
```

The combustor is a one-sided `SimpleHEX` — air-standard analysis models
combustion as heat addition rather than a chemical reaction. `'3'` is specified
at 1400 K because turbine inlet temperature is a **metallurgical limit**, the
real design constraint in a gas turbine.

The exhaust is likewise one-sided: in an open cycle the air genuinely leaves,
and closing the loop back to `'1'` is the standard air-standard bookkeeping
device for the heat it carries away.

---

## Results

```
══════════════════════════════════════════════════
 ENERGY ANALYSIS
══════════════════════════════════════════════════
            Component        Energy
  Compressor power in 329589.023665
 Combustor heat added 886646.533789
    Turbine power out 622705.320163
Exhaust heat rejected 593530.237291
            Net power 293116.296498
       Efficiency (%)     33.058980

══════════════════════════════════════════════════
  EXERGY ANALYSIS
══════════════════════════════════════════════════
       Component Ex_destruction
      Compressor   24663.531697
       Combustor Not Calculated
         Turbine   30663.520022
         Exhaust  264792.946786
Total Ex. destr.  320119.998505
```

```
fluid  Mass_flowrate StatePointName         P           T            H            ex
  Air              1              1  100000.0   26.850000 4.263008e+05  -1120.416632
  Air              1              2 1000000.0  348.226523 7.558898e+05 303805.075337
  Air              1              3 1000000.0 1126.850000 1.642536e+06 917041.370341
  Air              1              4  100000.0  591.426900 1.019831e+06 263672.530155
```

| | |
|---|---|
| Thermal efficiency | **33.06 %** |
| Net power | **293.1 kW** |
| Compressor work | 329.6 kW |
| Turbine work | 622.7 kW |
| **Back-work ratio** | **52.9 %** |
| Compressor discharge | 348.2 °C |
| Turbine exhaust | 591.4 °C |

---

## The back-work ratio is the whole story

**53 % of the turbine's output goes straight back into the compressor.**

Compare the Rankine cycle at the same 1 kg/s: 0.75 %. The pump there costs 8 kW
against 1076 kW produced. Here the compressor costs 330 kW against 623 kW.

That single number explains almost everything about gas turbine design:

- **Efficiency is fragile.** A few points off either machine doesn't cost you a
  few points of cycle efficiency — it erodes the *difference* between two large
  numbers. Setting both machines to the same efficiency and lowering it:

  ```
  eta_c=eta_t=0.85  cycle eta= 30.66%  net= 271.9 kW  BWR=54.8%
  eta_c=eta_t=0.80  cycle eta= 24.93%  net= 215.9 kW  BWR=61.9%
  eta_c=eta_t=0.75  cycle eta= 18.65%  net= 157.2 kW  BWR=70.4%
  eta_c=eta_t=0.70  cycle eta= 11.66%  net=  95.1 kW  BWR=80.8%
  ```

  Fifteen points off the machines costs **nineteen** points of cycle
  efficiency. The same fifteen points applied to a Rankine turbine costs about
  five. Below roughly 0.65 the cycle stops producing net work at all.
- **Gas turbines couldn't be built until the 1930s.** Both machines have to be
  good simultaneously. Neither a bad compressor nor a bad turbine can be
  compensated by the other.
- **Nothing is wasted on the working fluid.** Unlike a Rankine cycle, there's
  no cheap way to raise pressure. Gas genuinely changes volume; that's what
  compression work is.

Note also `ex = −1120 J/kg` at point `'1'`. Slightly negative, because the
inlet is at 1.00 bar while the dead state is 1.013 bar — air below atmospheric
pressure has, strictly, negative flow exergy. It's an accounting artefact of a
round-number inlet pressure, not an error.

---

## Pressure ratio

The one design variable with a genuine optimum, and the two things you might
optimise disagree about where it is.

```python
def build(rp, T3=1400):
    M = ThermodynamicModel(); M.set_dead_state()
    M.add_point('Air', '1', P=1e5,    T=300, Mass_flowrate=1)
    M.add_point('Air', '2', P=1e5*rp)
    M.add_point('Air', '3', P=1e5*rp, T=T3)
    M.add_point('Air', '4', P=1e5)
    Compressor(M, 'Compressor', '1', '2', n_isen=0.85, Calculate=True)
    HeatExchanger(M, 'Combustor', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
                  Hot_In_state=None, Hot_Out_state=None,
                  Cold_In_state='2', Cold_Out_state='3', Calculate=True)
    Turbine(M, 'Turbine', '3', '4', n_isen=0.88, Calculate=True)
    HeatExchanger(M, 'Exhaust', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
                  Hot_In_state='4', Hot_Out_state='1',
                  Cold_In_state=None, Cold_Out_state=None, Calculate=True)
    M.ModelSummary(verbose=False)
    return M

print(f"{'rp':>4} {'eta %':>8} {'net kW':>9} {'T4 C':>8}")
for rp in (4, 8, 12, 16, 20, 25, 30, 40):
    M = build(rp)
    print(f"{rp:>4} {M.Efficiency:>8.2f} {M.Net_power/1e3:>9.1f} "
          f"{M.Point['4'].T-273.15:>8.1f}")
```

```
  rp    eta %    net kW     T4 C
   4    23.40     244.2    773.1
   8    31.16     289.4    632.3
  12    34.37     292.3    559.5
  16    35.95     283.8    511.8
  20    36.70     271.1    476.9
  25    36.95     253.0    443.9
  30    36.70     234.2    418.1
  40    35.18     197.1    379.8
```

**Two different optima.** Net specific power peaks near rp ≈ 12; efficiency
keeps climbing to rp ≈ 25 and then falls too. They are not the same design.

Aero engines chase specific power — thrust per kilogram of engine — so they sit
nearer the power optimum. Stationary power plants chase efficiency, so they run
higher pressure ratios and accept a bigger, heavier machine per kilowatt.

Both optima exist because of a squeeze. Raising rp increases the work extracted
per kilogram, but it also raises the compressor discharge temperature, which
leaves less room to add heat before the fixed 1400 K limit. At rp = 40 the air
is already at 486 °C before any fuel burns.

---

## The exhaust is where the exergy goes

```
Exhaust  264792.946786    ← 83 % of the accounted destruction
```

The exhaust leaves at **591 °C**. That is not waste heat in the usual sense —
it is high-grade, and its exergy dwarfs the losses in either turbomachine.

Two ways to use it, and both are standard practice.

### Recuperation

Preheat the compressor discharge with the exhaust. The compressor leaves air at
348 °C and the turbine dumps it at 591 °C, so there's a 243 K gap to harvest.

```python
rp, PPT = 10.0, 30.0
Model = ThermodynamicModel(); Model.set_dead_state()
Model.add_point('Air', '1', P=1e5,     T=300,  Mass_flowrate=1)
Model.add_point('Air', '2', P=1e5*rp)
Model.add_point('Air', '3', P=1e5*rp, T=1400,  Mass_flowrate=1)
Model.add_point('Air', '4', P=1e5)

Compressor(Model, 'Compressor', '1', '2', n_isen=0.85, Calculate=True)
Turbine(Model, 'Turbine', '3', '4', n_isen=0.88, Calculate=True)

# pinch-limited: heat the cold side to within PPT of the turbine exit
T4 = Model.Point['4'].T
Model.add_point('Air', '2r', P=1e5*rp, T=T4 - PPT)
Model.add_point('Air', '4r', P=1e5)

HeatExchanger(Model, 'Recuperator', PPT=PPT, HEX_type='double_pipe',
              HeatAdded=None,
              Hot_In_state='4',  Hot_Out_state='4r',
              Cold_In_state='2', Cold_Out_state='2r', Calculate=True)
HeatExchanger(Model, 'Combustor', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='2r', Cold_Out_state='3', Calculate=True)
HeatExchanger(Model, 'Exhaust', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='4r', Hot_Out_state='1',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)

Model.ModelSummary(verbose=False)
print(f"eta  = {Model.Efficiency:.2f} %")
print(f"net  = {Model.Net_power/1e3:.1f} kW")
print(f"Q_in = {Model.Q_in/1e3:.1f} kW")
print(Model.Component['Recuperator'])
```

```
eta  = 44.71 %
net  = 293.1 kW
Q_in = 655.7 kW
Recuperator (double_pipe):
  Hot  : 591.4 → 379.3 °C  mh=1.000 kg/s
  Cold : 348.2 → 561.4 °C  mc=1.000 kg/s
  Q    : 230984.67 W
  UA   : 7567.988037423368 W/K
  LMTD : 30.521278360919144 K
  Ex_D : 3884.7086973811383
  Solved: True
```

**33.06 % → 44.71 %**, and the net power is unchanged at 293.1 kW. The
recuperator adds nothing to the output; it removes 231 kW from the fuel bill.
Efficiency rises purely because the denominator shrank.

`HeatAdded=None` is essential here — this is internal heat recovery, and
counting it as heat added would double-count and give you nonsense.

Note the recuperator itself destroys only 3.9 kW. It's a cheap component
thermodynamically; what it costs is surface area, and `UA = 7568 W/K` is the
number a designer would price.

Why fix the cold outlet at `T4 − PPT` rather than let the pinch solve for it?
Because with air on the unknown side the two-unknown solver can't build its
bracket — see the note under Common errors below. Specifying the pinch-limited
temperature directly gets the same answer.

### Bottoming cycle

Rather than returning the exhaust heat to the same cycle, use it to raise steam
and run a second one. That's a combined cycle, and it takes the plant past
50 % — see [Example Combined Cycle](Example-Combined-Cycle).

---

## Diagrams

```python
from ThermoSim.plotting import CyclePlotter
plotter = CyclePlotter(Model)

plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'], title='Brayton, rp = 10')
plotter.plot_exergy_bar(as_percentage=True)
```

There is no saturation dome — air never condenses in this range — so the T-s
diagram is two isobars joined by two near-vertical lines. The visual contrast
with a Rankine T-s diagram is the point: no phase change anywhere.

---

## Common errors

**`ValueError: CoolProp error ... T [59.75 K] below Tmelt(p)`**
A pinch-type exchanger with **two or more unknowns** and `Air` (or `Nitrogen`,
`CO2`, `Oxygen`) on the side carrying an unknown enthalpy. The solver brackets
its search at the fluid's `TMIN`, and CoolProp rejects that point for these
fluids. Reduce the exchanger to a single unknown — usually by specifying an
outlet temperature, as the recuperator above does. Water and the refrigerants
are unaffected.

**Efficiency collapses when you lower the efficiencies**
Expected. At a 53 % back-work ratio, net power is a small difference between
two large numbers. This is the physics, not a modelling error.

**Turbine inlet above 1700 K**
Numerically fine, metallurgically fiction without blade cooling, which
ThermoSim doesn't model. Real engines exceed it only by spending compressor air
on cooling — a cost this air-standard model ignores.

**`Exhaust` shows a huge `Ex_D`**
Correct. The exhaust is genuinely hot and its exergy is genuinely discarded.
That's the finding, not a bug.

---

## See also

- [Compressor](Compressor) · [Turbine](Turbine)
- [Example Combined Cycle](Example-Combined-Cycle) — using that exhaust
- [Fluids](Fluids) — why `'Air'` behaves differently from water
- [Heat Exchanger](Heat-Exchanger) — the recuperator's pinch analysis
