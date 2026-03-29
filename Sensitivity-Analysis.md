
The `SensitivityAnalyzer` lets you study how cycle performance changes 
when you vary one or more design parameters.

## Key Concept: Build Function

You write a **build function** that takes a dictionary of parameters and 
returns a fully-solved model. The analyzer calls this function many times 
with different parameter values.

```python
def build_my_cycle(params):
    """Build and solve a cycle from parameters."""
    M = ThermodynamicModel()
    M.set_dead_state()
    
    T1 = params['T1']
    P1 = params['P1']
    eta_t = params['eta_t']
    # ... define state points and components ...
    
    return M   # return the solved model
```

## Setup

```python
from thermocycle.analysis import SensitivityAnalyzer
import numpy as np

# Base parameter values
base_params = {
    'T1': 753.15,
    'P1': 8e6,
    'P_cond': 0.008e6,
    'eta_t': 0.85,
    'eta_p': 0.85,
}

sa = SensitivityAnalyzer(build_my_cycle, base_params)
```

## 1. Single-Parameter Sweep

Vary **one** parameter while keeping everything else at base values.

```python
df = sa.single_sweep(
    param_name='T1',                                    # which parameter
    values=np.arange(623.15, 873.15, 25),              # values to try
    outputs={                                           # what to measure
        'Efficiency (%)':   lambda m: m.Efficiency,
        'Net Power (kW)':   lambda m: m.Net_power / 1e3,
    },
    x_label='Turbine Inlet Temperature [K]',
)

print(df)  # results as a DataFrame
```

## 2. Multi-Output Sweep

Plot multiple outputs on one chart with separate y-axes.

```python
df = sa.multi_output_sweep(
    param_name='P1',
    values=np.arange(4e6, 16e6, 1e6),
    outputs={
        'Efficiency (%)':    lambda m: m.Efficiency,
        'Net Power (kW)':    lambda m: m.Net_power / 1e3,
        'Turbine Work (kW)': lambda m: m.Component['Turbine'].work / 1e3,
    },
    x_label='Boiler Pressure [Pa]',
)
```

## 3. Two-Parameter Contour Plot

Vary **two** parameters simultaneously and create a contour/heatmap.

```python
df = sa.double_sweep(
    param1_name='T1',
    param1_values=np.arange(623.15, 873.15, 50),
    param2_name='P1',
    param2_values=np.arange(4e6, 14e6, 2e6),
    output_name='Efficiency (%)',
    output_func=lambda m: m.Efficiency,
)
```

## Complete Example

```python
import numpy as np
from thermocycle import (
    ThermodynamicModel, Turbine, Pump, HeatExchanger,
)
from thermocycle.analysis import SensitivityAnalyzer


def build_rankine(params):
    M = ThermodynamicModel()
    M.set_dead_state()
    
    M.add_point('water', '1', P=params['P1'],
                T=params['T1'], Mass_flowrate=1)
    M.add_point('water', '2', P=params['P_cond'])
    M.add_point('water', '3', P=params['P_cond'], Q=0)
    M.add_point('water', '4', P=params['P1'])
    
    Turbine(M, 'Turbine', '1', '2',
            n_isen=params['eta_t'], Calculate=True)
    HeatExchanger(M, 'Condenser', PPT=5, HEX_type='SimpleHEX',
                  HeatAdded=False,
                  Hot_In_state='2', Hot_Out_state='3',
                  Cold_In_state=None, Cold_Out_state=None,
                  Calculate=True)
    Pump(M, 'Pump', '3', '4',
         n_isen=params['eta_p'], Calculate=True)
    HeatExchanger(M, 'Boiler', PPT=5, HEX_type='SimpleHEX',
                  HeatAdded=True,
                  Hot_In_state=None, Hot_Out_state=None,
                  Cold_In_state='4', Cold_Out_state='1',
                  Calculate=True)
    return M


base = {
    'T1': 753.15,
    'P1': 8e6,
    'P_cond': 0.008e6,
    'eta_t': 0.85,
    'eta_p': 0.85,
}

sa = SensitivityAnalyzer(build_rankine, base)

# Effect of turbine inlet temperature
sa.single_sweep('T1', np.arange(623, 873, 25),
                {'η (%)': lambda m: m.Efficiency},
                x_label='T_turbine_in [K]')

# Effect of condenser pressure
sa.single_sweep('P_cond', np.arange(0.004e6, 0.02e6, 0.002e6),
                {'η (%)': lambda m: m.Efficiency},
                x_label='P_condenser [Pa]')

# Two-parameter study
sa.double_sweep('T1', np.arange(623, 873, 50),
                'P1', np.arange(4e6, 14e6, 2e6),
                'Efficiency (%)', lambda m: m.Efficiency)
```

## Output Functions

The `outputs` dictionary maps display names to functions that extract 
values from a solved model:

```python
# Cycle-level outputs
lambda m: m.Efficiency                          # thermal efficiency (%)
lambda m: m.Net_power                           # net power (W)
lambda m: m.Q_in                                # heat input (W)
lambda m: m.Q_out                               # heat rejected (W)
lambda m: m.Total_Ex_d                          # total exergy destruction (W)

# Component-level outputs
lambda m: m.Component['Turbine'].work           # turbine work (W)
lambda m: m.Component['Pump'].work              # pump work (W)
lambda m: m.Component['Turbine'].Ex_D           # turbine Ex_D (W)

# State-point outputs
lambda m: m.Point['2'].T - 273.15               # temperature at state 2 (°C)
lambda m: m.Point['2'].Q                        # quality at state 2
lambda m: m.Component['HEX1'].UA                # UA value of a HEX
