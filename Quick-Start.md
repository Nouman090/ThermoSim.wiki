# Quick Start

A complete Rankine cycle, line by line. Five minutes.

If you haven't installed ThermoSim yet, see [Installation](Installation).

---

## The whole thing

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

33.72 % efficient, 1.07 MW net. Now here's what each part did.

---

## 1. The model

```python
Model = ThermodynamicModel()
Model.set_dead_state()
```

`ThermodynamicModel` is a container — two dictionaries, `Model.Point` and
`Model.Component`, plus the methods that report on them.

`set_dead_state()` fixes the reference environment for exergy at 25 °C and
1 atm. Call it **before** adding points: exergy is computed when a point
solves, so points created earlier won't see a later change. You can change the dead_state by following way.
```python
Model.set_dead_state(T0=298.15, P0=1.013e5)
```
---

## 2. The state points

```python
Model.add_point('water', '1', P=8e6,     T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=0.008e6)
Model.add_point('water', '3', P=0.008e6, Q=0)
Model.add_point('water', '4', P=8e6)
```

Four locations in the cycle:

| Point | Where | What we told it |
|---|---|---|
| `'1'` | Boiler outlet / turbine inlet | 80 bar, 480 °C — **two** properties, fully defined |
| `'2'` | Turbine outlet / condenser inlet | pressure only |
| `'3'` | Condenser outlet / pump inlet | 0.08 bar, saturated liquid (`Q=0`) |
| `'4'` | Pump outlet / boiler inlet | pressure only |

Two properties fix a state, so `'1'` and `'3'` are complete. Points `'2'` and
`'4'` have only one each — that's deliberate. The turbine will supply the
enthalpy at `'2'`, the pump the enthalpy at `'4'`. **You specify what you
know and leave the rest to the components.**

Everything is SI: pascals, kelvin, kg/s. `8e6` is 80 bar, `753.15` is 480 °C.

Mass flow appears once, at point `'1'`. It propagates around the loop by
itself — see [Mass Flow Propagation](Mass-Flow-Propagation).

---

## 3. The components

```python
Turbine(Model, 'Turbine', '1', '2', n_isen=0.85, Calculate=True)
```

Every component follows the same shape: the model, your ID for it, the
**names** of the points it connects, then its settings.

Ports are strings — `'1'`, not `Model.Point['1']`.

`Calculate=True` solves it immediately. That works here because we build the
cycle in dependency order: the turbine's inlet is already known when we create
it, then the condenser's inlet is known because the turbine just filled it in,
and so on around the loop. For cycles with branches or loops, build first and
call `Model.Solve()` — see [The Solver](The-Solver).

The heat exchangers look wordier because they have four possible ports:

```python
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX', HeatAdded=False,
              Hot_In_state='2', Hot_Out_state='3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
```

The steam is the **hot** side, entering at `'2'` and leaving at `'3'`. The cold
side is `None` — we haven't modelled the cooling water, we just want the heat
rejected. `HeatAdded=False` tells the summary this is heat *out* of the cycle;
the boiler gets `HeatAdded=True` for heat *in*.

`HEX_type='SimpleHEX'` means a plain energy balance, which is all a boiler or
condenser with an unmodelled other side needs. `PPT` is accepted but not
enforced for `SimpleHEX`. When you *do* model both streams, use one of the
pinch types — see [Heat Exchanger](Heat-Exchanger).

---

## 4. The results

`ModelSummary()` prints the two tables above and stores the numbers as
attributes:

```python
Model.ModelSummary(verbose=False)      # compute, don't print

print(f"efficiency : {Model.Efficiency:.2f} %")
print(f"net power  : {Model.Net_power/1e3:.1f} kW")
print(f"heat in    : {Model.Q_in/1e6:.3f} MW")
print(f"exergy lost: {Model.Total_Ex_d/1e3:.1f} kW")
```

```
efficiency : 33.72 %
net power  : 1068.2 kW
heat in    : 3.168 MW
exergy lost: 290.1 kW
```

To see every state:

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

Points `'2'` and `'4'` are now fully solved — the components filled them in.
`NaN` in the `Q` column means single-phase; the readable label is in `phase`.

---

## 5. A picture

```python
from ThermoSim.plotting import CyclePlotter

plotter = CyclePlotter(Model)
plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'])
```

The list is the cycle in order, with the first point repeated at the end to
close the loop. The saturation dome is drawn automatically.

See [Plotting](Plotting) for P-h and h-s diagrams, exergy charts and heat
exchanger profiles.

---

## What to change first

The cycle is a script, so experimenting is cheap. Some things worth trying:

| Change | Line | What happens |
|---|---|---|
| Superheat more | `T=773.15` on `'1'` | Efficiency up, outlet drier |
| Raise boiler pressure | `P=12e6` on `'1'` and `'4'` | Efficiency up, outlet **wetter** |
| Worse turbine | `n_isen=0.75` | Less work, more exergy destroyed |
| Real pump | `n_isen=0.75` on the pump | Barely moves anything — see [Pump](Pump) |

The last one is the interesting one. Pump work is 8 kW against the turbine's
1076 kW — a back-work ratio of 0.75 %. That ratio is precisely why steam
cycles pressurise a liquid rather than a gas, and it's worth reading
[Compressor](Compressor) to see the same calculation on air.

For running these systematically rather than by hand, see
[Sensitivity Analysis](Sensitivity-Analysis).

---

## Next

- [Tutorial](Tutorial) — the same cycle built more carefully, plus branches
- [State Points](State-Points) — the two-property rule in full
- [Component Overview](Component-Overview) — what every component shares
- [Example Simple Rankine](Example-Simple-Rankine) — this cycle, analysed
