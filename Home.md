# ThermoSim

**ThermoSim** is a Python package for modelling and analysing thermodynamic
power cycles. You describe a cycle as state points connected by components;
ThermoSim fills in everything you didn't specify and reports performance.

Fluid properties come from [CoolProp](http://www.coolprop.org/), so any of its
hundreds of fluids works — water, refrigerants, air, hydrocarbons — plus a
built-in Therminol-66 correlation for heat-transfer oil.

```python
from ThermoSim import ThermodynamicModel, Turbine, Pump, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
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

That's a complete Rankine cycle: 33.72 % thermal efficiency, 1.07 MW net power.
Walk through it line by line in the [Quick Start](Quick-Start).

---

## What it does

**Solves for what you don't know.** Leave an outlet enthalpy, a mass flow rate
or a heat duty unspecified and ThermoSim works it out from energy balances and
pinch constraints. A heat exchanger can close up to three unknowns at once.

**Handles branched cycles.** Mass flow propagates automatically through
splitters, mixers and separators, so a regenerative cycle with an extraction
works without you tracking fractions by hand.

**Analyses, not just simulates.** Exergy destruction per component, pinch
analysis, sensitivity sweeps, and T-s / P-h / h-s diagrams with saturation
domes.

---

## Where to start

| If you want to… | Go to |
|---|---|
| Install it | [Installation](Installation) |
| See a complete cycle in 5 minutes | [Quick Start](Quick-Start) |
| Understand the workflow properly | [Tutorial](Tutorial) |
| Look up a component | [Component Overview](Component-Overview) |
| Copy a working cycle | [Examples](Example-Simple-Rankine) |
| Upgrade from an earlier version | [Migration Guide](Migration-Guide) |
| Fix an error | [Troubleshooting](Troubleshooting) |

---

## Components

| | |
|---|---|
| [Turbine](Turbine) · [Pump](Pump) · [Compressor](Compressor) | Work-transfer machines with isentropic efficiency |
| [Heat Exchanger](Heat-Exchanger) | Pinch analysis, or a simple energy balance |
| [Thermal Energy Storage](Thermal-Energy-Storage) | Charge/discharge storage |
| [Mixer](Mixer) · [Splitter](Splitter) · [Separator](Separator) | Stream junctions and flash separation |
| [Pipe](Pipe) · [Expansion Valve](Expansion-Valve) | Pressure drop and isenthalpic throttling |
| [Source and Sink](Source-and-Sink) | Cycle boundaries |

## Analysis

- [Plotting](Plotting) — T-s, P-h, h-s diagrams, exergy charts, HEX profiles
- [Sensitivity Analysis](Sensitivity-Analysis) — parameter sweeps and contours
- [Exergy Analysis](Exergy-Analysis) — second-law accounting

---

## Conventions

**All inputs are SI.** Pascals, kelvin, J/kg, kg/s. Bar and °C appear in
printed output only.

**Two properties fix a state.** Give any two of `P T H S Q D`; the rest are
computed. See [State Points](State-Points).

**`Calculate=True` solves immediately.** Fine for a cycle you can build in
order. For loops and branches, build the components first and call
`Model.Solve()` — see [The Solver](The-Solver).

---

## Project

- [Source](https://github.com/Nouman090/ThermoSim) · [PyPI](https://pypi.org/project/ThermoSim/) · [Issues](https://github.com/Nouman090/ThermoSim/issues)
- [Changelog](https://github.com/Nouman090/ThermoSim/blob/main/CHANGELOG.md)
- MIT licensed. Created and maintained by
  [Md. Waheduzzaman Nouman](https://github.com/Nouman090) for educational and
  research use.
