```markdown
# Plotting

All visualisation is handled by the `CyclePlotter` class, completely 
separated from computation.

## Setup

```python
from thermocycle.plotting import CyclePlotter

# Create plotter from a solved model
plotter = CyclePlotter(Model)
```

## 1. T-s Diagram

```python
plotter.plot_Ts_diagram(
    loop_points=['1', '2', '3', '4', '1'],   # cycle path
    fluid='water',           # for saturation dome (auto-detected)
    show_dome=True,          # show saturation dome
    show_labels=True,        # label state points
    title='My Rankine Cycle',
    figsize=(10, 7),
)
```

### Scatter Mode (No Loop)

```python
# Plot all points without connecting lines
plotter.plot_Ts_diagram()
```

## 2. P-h Diagram

```python
plotter.plot_Ph_diagram(
    loop_points=['1', '2', '3', '4', '1'],
    show_dome=True,
    title='P-h Diagram',
)
```

## 3. h-s Diagram (Mollier)

```python
plotter.plot_hs_diagram(
    loop_points=['1', '2', '3', '4', '1'],
    show_dome=True,
    title='Mollier Diagram',
)
```

## 4. Heat Exchanger Temperature Profile

Shows how temperature varies along a heat exchanger 
and identifies the pinch point.

```python
min_dT = plotter.plot_hex_profile(
    hex_id='Recuperator',     # component ID
    div_N=200,                # number of segments
)
print(f"Minimum ΔT (pinch): {min_dT:.2f} K")
```

> ⚠️ Only works for `double_pipe`, `Condenser`, `Evaporator` types (not `SimpleHEX`).

## 5. Exergy Destruction Bar Chart

```python
# Absolute values (kW)
plotter.plot_exergy_bar()

# As percentage of total
plotter.plot_exergy_bar(as_percentage=True)
```

## 6. Exergy Destruction Pie Chart

```python
plotter.plot_exergy_pie()
```

## 7. Energy Flow Summary

```python
plotter.plot_energy_summary()
```

Shows bar chart of: Turbine Work, Pump Work, Heat Added, Heat Rejected.

## Complete Plotting Example

```python
from thermocycle import (
    ThermodynamicModel, Turbine, Pump, HeatExchanger,
)
from thermocycle.plotting import CyclePlotter

# Build cycle
Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', '1', P=8e6, T=753.15, Mass_flowrate=1)
Model.add_point('water', '2', P=0.008e6)
Model.add_point('water', '3', P=0.008e6, Q=0)
Model.add_point('water', '4', P=8e6)

Turbine(Model, 'Turbine', '1', '2', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='SimpleHEX',
              HeatAdded=False, Hot_In_state='2', Hot_Out_state='3',
              Cold_In_state=None, Cold_Out_state=None, Calculate=True)
Pump(Model, 'Pump', '3', '4', n_isen=0.85, Calculate=True)
HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX',
              HeatAdded=True, Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='4', Cold_Out_state='1', Calculate=True)

Model.ModelSummary()

# All plots
plotter = CyclePlotter(Model)
plotter.plot_Ts_diagram(['1', '2', '3', '4', '1'])
plotter.plot_Ph_diagram(['1', '2', '3', '4', '1'])
plotter.plot_hs_diagram(['1', '2', '3', '4', '1'])
plotter.plot_exergy_bar(as_percentage=True)
plotter.plot_exergy_pie()
plotter.plot_energy_summary()
```
```

