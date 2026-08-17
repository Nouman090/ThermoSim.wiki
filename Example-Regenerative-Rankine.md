# Example: Regenerative Rankine Cycle

A Rankine cycle with an **open feedwater heater**: bleed part of the steam
partway down the turbine and mix it directly into the feedwater. The bled steam
makes no more work, but the boiler receives water that is far hotter, and the
trade is favourable.

This is the first example with a **branch**, so it's also where the extraction
fraction has to be solved for rather than assumed.

Same conditions as [Example Simple Rankine](Example-Simple-Rankine): 80 bar,
480 °C, 0.08 bar condenser, 1 kg/s. Extraction at 7 bar.

---

## The circular problem

The feedwater heater must deliver **saturated liquid** at 7 bar — point `'6'`
is pinned at `Q=0`, because a pump inlet must not be two-phase. That fixes the
mixer's outlet enthalpy, which fixes the extraction fraction *y*:

**y·h₂ₐ + (1−y)·h₅ = h₆**

But h₅ is the condensate pump's outlet, and h₂ₐ is the turbine's extraction
enthalpy. You need the enthalpies to get *y*, and you need *y* to set the flows.
No build order gets this right in one pass.

The fix is a two-pass build. Solve with a guessed fraction to get the
enthalpies, compute the real one, then re-run the splitter.

---

## The script

```python
from ThermoSim import (ThermodynamicModel, Turbine, Pump,
                       Splitter, Mixer, HeatExchanger)

Model = ThermodynamicModel()
Model.set_dead_state()

P1, P2, P3 = 8e6, 0.7e6, 0.008e6
eta_t, eta_p = 0.85, 1.0

Model.add_point('water', '1',  P=P1, T=753.15, Mass_flowrate=1)
Model.add_point('water', '2',  P=P2)          # turbine 1 exit
Model.add_point('water', '2a', P=P2)          # extraction to the FWH
Model.add_point('water', '2b', P=P2)          # on to turbine 2
Model.add_point('water', '3',  P=P3)          # turbine 2 exit
Model.add_point('water', '4',  P=P3, Q=0)     # condenser exit
Model.add_point('water', '5',  P=P2)          # condensate pump exit
Model.add_point('water', '6',  P=P2, Q=0)     # FWH exit — saturated liquid
Model.add_point('water', '7',  P=P1)          # feed pump exit

# ── first pass: a guess, just to populate the enthalpies ──
Turbine(Model, 'turbine1', '1', '2', n_isen=eta_t, Calculate=True)
Splitter(Model, 'Splitter', '2', ['2a', '2b'], [0.5, 0.5], Calculate=True)
Pump(Model, 'Pump1', '4', '5', n_isen=eta_p, Calculate=True)

# ── the extraction fraction that makes point 6 saturated ──
y = ((Model.Point['6'].H - Model.Point['5'].H) /
     (Model.Point['2a'].H - Model.Point['5'].H))
print(f"Extraction fraction y = {y:.6f}")

# ── second pass: re-run the splitter with the real value ──
Splitter(Model, 'Splitter', '2', ['2a', '2b'], [y, 1-y], Calculate=True)

Turbine(Model, 'turbine2', '2b', '3', n_isen=eta_t, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='3', Hot_Out_state='4',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump1', '4', '5', n_isen=eta_p, Calculate=True)
Mixer(Model, 'Mixer', ['5', '2a'], '6', Calculate=True)
Pump(Model, 'Pump2', '6', '7', n_isen=eta_p, Calculate=True)
HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='7', Cold_Out_state='1', Calculate=True)

Model.ModelSummary()
```

```
Extraction fraction y = 0.196475
```

Note `Pump1` is created three times. Component IDs are dictionary keys, so each
one **replaces** the last — which is what we want here, because its inlet
enthalpy improves as the cycle closes. See
[Component Overview](Component-Overview#naming).

---

## Results

```
══════════════════════════════════════════════════
 ENERGY ANALYSIS
══════════════════════════════════════════════════
              Component       Energy
     turbine1 power out 5.159136e+05
         Pump1 power in 5.606721e+02
     turbine2 power out 4.689081e+05
Condenser heat rejected 1.668382e+06
         Pump2 power in 8.072322e+03
      Boiler heat added 2.644571e+06
              Net power 9.761887e+05
         Efficiency (%) 3.691293e+01

══════════════════════════════════════════════════
  EXERGY ANALYSIS
══════════════════════════════════════════════════
       Component Ex_destruction
        turbine1   60408.982001
        Splitter              0
           Pump1            0.0
        turbine2   78407.042974
       Condenser    87532.70264
           Mixer   49824.878233
           Pump2           -0.0
          Boiler Not Calculated
Total Ex. destr.  276173.605847
```

### Against the simple cycle

| | Simple | Regenerative | Change |
|---|---|---|---|
| Efficiency | 33.72 % | **36.91 %** | **+3.19 points** |
| Net power | 1068.2 kW | 976.2 kW | −8.6 % |
| Heat added | 3167.8 kW | 2644.6 kW | **−16.5 %** |
| Heat rejected | 2099.5 kW | 1668.4 kW | −20.5 % |
| Exergy destroyed | 290.1 kW | 276.2 kW | −4.8 % |

**Power went down and efficiency went up.** That is the whole point and it is
worth sitting with. Bleeding 19.6 % of the steam costs 92 kW of turbine work,
but it saves 523 kW of boiler duty, because the feedwater now arrives at
164.9 °C instead of 41.8 °C. Trading a little work for a lot of avoided heat
is a good trade whenever what you're paying for is fuel.

If you need the power back, raise the mass flow. Efficiency is a ratio and
doesn't care.

---

## Mass flow through the branch

You set `Mass_flowrate` once, at point `'1'`. Everything else follows:

```python
Model.enable_flow_propagation()
Model.flow_graph_summary()
```

```
============================================================
  FLOW NETWORK SUMMARY
============================================================
  1 (1.0000 kg/s)  →  2 (1.0000 kg/s)
  2 [SPLIT] (1.0000 kg/s)  →  2a (0.1965 kg/s)
  2 [SPLIT] (1.0000 kg/s)  →  2b (0.8035 kg/s)
  2a (0.1965 kg/s)  →  6 [MIXER] (1.0000 kg/s)
  2b (0.8035 kg/s)  →  3 (0.8035 kg/s)
  3 (0.8035 kg/s)  →  4 (0.8035 kg/s)
  4 (0.8035 kg/s)  →  5 (0.8035 kg/s)
  5 (0.8035 kg/s)  →  6 [MIXER] (1.0000 kg/s)
  6 (1.0000 kg/s)  →  7 (1.0000 kg/s)
  7 (1.0000 kg/s)  →  1 (1.0000 kg/s)
============================================================
```

Conservation checks by eye at both junctions: 0.1965 + 0.8035 = 1.0000 at the
split and again at the mixer. This is the first thing to run when a branched
cycle gives implausible power.

> ⚠️ **Changed in 3.2.2.** The second `Splitter` call is exactly where earlier
> versions broke. They polled *every* port and averaged the inferred inlet
> flows — but the outlets still held flows from the 0.5/0.5 guess, so the
> average of stale outlets and a correct inlet was wrong, and mass conservation
> failed downstream. The known inlet is now authoritative.

---

## The mixer is the price

```
Mixer   49824.878233
```

50 kW destroyed, 18 % of the total — from a component that does nothing but
combine two streams. Mixing 165 °C extraction steam with 42 °C condensate is
irreversible, and the exergy destroyed is the cost of doing it directly instead
of through a surface.

That is the thermodynamic argument for a **closed** feedwater heater: keep the
streams separate, transfer heat across a wall with a small approach
temperature, and you destroy far less. It costs a heat exchanger and a drain
system. To model it, replace the `Mixer` with a two-sided
[Heat Exchanger](Heat-Exchanger) and let the pinch set the terminal
temperature difference.

Note also that the two turbines together destroy 139 kW against the single
turbine's 180 kW in the simple cycle. Splitting the expansion at 7 bar means
less steam goes through the wet, lossy end.

---

## Where the extraction pressure should be

The choice of 7 bar was not arbitrary, but it also wasn't optimised. Sweep it:

```python
import numpy as np
from ThermoSim.analysis import SensitivityAnalyzer

def build(params):
    P2 = params['P2']
    M = ThermodynamicModel(); M.set_dead_state()
    for n, kw in [('1', dict(P=8e6, T=753.15, Mass_flowrate=1)),
                  ('2', dict(P=P2)),  ('2a', dict(P=P2)),
                  ('2b', dict(P=P2)), ('3', dict(P=0.008e6)),
                  ('4', dict(P=0.008e6, Q=0)), ('5', dict(P=P2)),
                  ('6', dict(P=P2, Q=0)), ('7', dict(P=8e6))]:
        M.add_point('water', n, **kw)

    Turbine(M, 'turbine1', '1', '2', n_isen=0.85, Calculate=True)
    Splitter(M, 'Splitter', '2', ['2a', '2b'], [0.5, 0.5], Calculate=True)
    Pump(M, 'Pump1', '4', '5', n_isen=1.0, Calculate=True)
    y = ((M.Point['6'].H - M.Point['5'].H) /
         (M.Point['2a'].H - M.Point['5'].H))
    Splitter(M, 'Splitter', '2', ['2a', '2b'], [y, 1-y], Calculate=True)
    Turbine(M, 'turbine2', '2b', '3', n_isen=0.85, Calculate=True)
    HeatExchanger(M, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
                  Hot_In_state='3', Hot_Out_state='4',
                  Cold_In_state=None, Cold_Out_state=None, Calculate=True)
    Pump(M, 'Pump1', '4', '5', n_isen=1.0, Calculate=True)
    Mixer(M, 'Mixer', ['5', '2a'], '6', Calculate=True)
    Pump(M, 'Pump2', '6', '7', n_isen=1.0, Calculate=True)
    HeatExchanger(M, 'Boiler', PPT=5, HEX_type='SimpleHEX', HeatAdded=True,
                  Hot_In_state=None, Hot_Out_state=None,
                  Cold_In_state='7', Cold_Out_state='1', Calculate=True)
    return M

sa = SensitivityAnalyzer(build, {'P2': 0.7e6})
sa.multi_output_sweep('P2', np.arange(0.2e6, 2.2e6, 0.2e6),
    outputs={'Efficiency (%)': lambda m: m.Efficiency,
             'Net Power (kW)': lambda m: m.Net_power / 1e3,
             'Extraction y':   lambda m: m.Point['2a'].Mass_flowrate},
    x_label='Extraction pressure [Pa]')
```

```
 Efficiency (%)  Net Power (kW)  Extraction y        P2
      36.526992     1036.155199      0.133711  200000.0
      36.794653     1006.985384      0.167310  400000.0
      36.888575      985.345174      0.188230  600000.0
      36.927854      967.794432      0.203760  800000.0
      36.926387      952.425822      0.216221 1000000.0
      36.891383      938.365699      0.226670 1200000.0
      36.835895      925.358515      0.235708 1400000.0
      36.767165      913.218984      0.243699 1600000.0
      36.689522      901.808351      0.250882 1800000.0
      36.605706      891.019978      0.257420 2000000.0
```

There's a genuine optimum, and it's **flat**. Efficiency peaks at 36.93 %
around 8 bar, and anything from 4 to 14 bar is within a tenth of a point of it.
Our 7 bar choice gives 36.91 % — close enough that refining it would be false
precision.

That flatness is the useful finding. The extraction fraction climbs steadily
(13.4 % at 2 bar to 25.7 % at 20 bar) and net power falls monotonically, so if
efficiency is nearly constant across the range, choose the extraction pressure
on other grounds: a lower one keeps more power, and a real plant would also
weigh where the turbine casing can physically accept a bleed.

Note that the build function repeats the two-pass splitter trick — it has to,
because *y* depends on P2. This is why a build function must construct
everything from scratch each call.

---

## Using `Solve()` instead

You can let the iterative solver find it, but be careful what you ask for:

```python
# build everything WITHOUT Calculate=True, then:
if not Model.Solve(verbose=True):
    print("incomplete")
```

With point `'6'` pinned at `Q=0` and a guessed 0.2/0.8 split, this **will not
converge cleanly** — you'll get:

```
UserWarning: Solve() converged but 1 of 8 component(s) are still unsolved:
['Mixer']. Reasons: {'Mixer': 'Mixer Mixer: Outlet enthalpy mismatch.
Given: 697001.79 J/kg, Calculated: 706376.36 J/kg'}
```

That is not a solver failure; it's the model telling you the truth. Mixing
0.2 kg/s of extraction with 0.8 kg/s of feedwater does not happen to land on
saturated liquid, and you asserted that it must. Either free point `'6'` (drop
the `Q=0` and let the mixer decide), or solve for *y* explicitly as above.

The explicit two-pass version is both faster and clearer here. Reach for
`Solve()` when the loop has no closed form. See [The Solver](The-Solver).

---

## Diagrams

```python
from ThermoSim.plotting import CyclePlotter
plotter = CyclePlotter(Model)

plotter.plot_Ts_diagram(['1', '2b', '3', '4', '5', '6', '7', '1'],
                        title='Regenerative Rankine')
plotter.plot_exergy_bar(as_percentage=True)
```

The `loop_points` list follows the **main** path — the extraction branch
`'2a'` leaves it and rejoins at the mixer, so it can't be part of a single
closed loop. Plot the branch separately if you want it, or accept that the
diagram shows the 80 % of the flow that goes all the way round.

---

## See also

- [Example Simple Rankine](Example-Simple-Rankine) — the baseline
- [Splitter](Splitter) · [Mixer](Mixer) — the branch components
- [Mass Flow Propagation](Mass-Flow-Propagation) — the flow graph
- [The Solver](The-Solver) — when iteration is the right tool
