
# Heat-Exchanger

A **heat exchanger** transfers thermal energy between two fluid streams (hot and cold sides). The package supports multiple HEX types with pinch-point constraints, effectiveness methods, and detailed temperature profile analysis.

## HEX Types

| Type | Description |
|---|---|
| `double_pipe` | Counter-flow or parallel-flow with both sides fully modeled |
| `Condenser` | Hot side condenses (phase change); cold side may be single-phase |
| `Evaporator` | Cold side evaporates (phase change); hot side may be single-phase |
| `SimpleHEX` | Single-side only (external heat source/sink); no pinch analysis |

## Physics

**Energy balance:**
```
Q = ṁ_hot × (H_hot,in - H_hot,out) = ṁ_cold × (H_cold,out - H_cold,in)
```

**Pinch-point constraint (PPT):**
```
ΔT_min ≥ PPT   (minimum temperature difference)
```

**UA and LMTD:**
```
Q = UA × LMTD
LMTD = (ΔT₁ - ΔT₂) / ln(ΔT₁ / ΔT₂)
```

**Exergy destruction:**
```
Ex_D = (Ex_hot,in + Ex_cold,in) - (Ex_hot,out + Ex_cold,out)
```

## Syntax

```python
HeatExchanger(Model, ID, PPT, HEX_type, HeatAdded,
              Hot_In_state, Hot_Out_state,
              Cold_In_state, Cold_Out_state,
              UA=None, effectiveness=None, Q=None,
              div_N=200, PPT_graph=False, Calculate=False)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `Model` | ThermodynamicModel | — | The model object |
| `ID` | str | — | Unique component name |
| `PPT` | float | — | Pinch-point temperature (K) |
| `HEX_type` | str | — | `'double_pipe'`, `'Condenser'`, `'Evaporator'`, `'SimpleHEX'` |
| `HeatAdded` | bool/None | — | `True` = adds heat to cycle, `False` = rejects heat, `None` = internal |
| `Hot_In_state` | str | — | Hot inlet state point name |
| `Hot_Out_state` | str | — | Hot outlet state point name |
| `Cold_In_state` | str | — | Cold inlet state point name |
| `Cold_Out_state` | str | — | Cold outlet state point name |
| `UA` | float | None | Overall heat transfer coefficient × Area [W/K] |
| `effectiveness` | float | None | Heat exchanger effectiveness (0–1) |
| `Q` | float | None | Heat duty [W] (for SimpleHEX) |
| `div_N` | int | 200 | Number of discretization segments for pinch analysis |
| `PPT_graph` | bool | False | Show pinch-point diagram during calculation |
| `Calculate` | bool | False | Solve immediately if True |

## Output Attributes

| Attribute | Type | Unit | Description |
|---|---|---|---|
| `.Q` | float | W | Heat transferred |
| `.UA` | float | W/K | Overall heat transfer coefficient |
| `.Hot_to_Cold` | float | — | Enthalpy ratio |
| `.Hot_Mass_flowrate` | float | kg/s | Hot side mass flow |
| `.Cold_Mass_flowrate` | float | kg/s | Cold side mass flow |
| `.Ex_D` | float/str | W | Exergy destruction |
| `.Solution_Status` | bool | — | True if solved |

## Cases

### Case 1: Double-Pipe Heat Exchanger (Both Sides Known)

Hot and cold inlets known; one outlet unknown. Mass flows given.

```python
from Thermosim import ThermodynamicModel, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

# Hot side: water from 90°C to unknown
Model.add_point('water', 'H_in',  P=2e5, T=363.15, Mass_flowrate=0.5)
Model.add_point('water', 'H_out', P=2e5)

# Cold side: water from 20°C to unknown
Model.add_point('water', 'C_in',  P=1.5e5, T=293.15, Mass_flowrate=0.3)
Model.add_point('water', 'C_out', P=1.5e5)

HeatExchanger(Model, 'HEX1', PPT=5, HEX_type='double_pipe',
              HeatAdded=None,
              Hot_In_state='H_in', Hot_Out_state='H_out',
              Cold_In_state='C_in', Cold_Out_state='C_out',
              Calculate=True)

print(f"Heat transferred: {Model.Component['HEX1'].Q/1e3:.2f} kW")
print(f"Hot outlet T:     {Model.Point['H_out'].T - 273.15:.2f} °C")
print(f"Cold outlet T:    {Model.Point['C_out'].T - 273.15:.2f} °C")
```

### Case 2: Condenser (Hot Side Phase Change)

Hot side condenses from superheated vapor to saturated liquid. Cold side is single-phase.

```python
Model = ThermodynamicModel()
Model.set_dead_state()

# Hot side: steam at 1 bar, 120°C → saturated liquid
Model.add_point('water', 'H_in',  P=1e5, T=393.15, Mass_flowrate=0.2)
Model.add_point('water', 'H_out', P=1e5, Q=0)  # saturated liquid

# Cold side: cooling water
Model.add_point('water', 'C_in',  P=1.5e5, T=288.15, Mass_flowrate=2)
Model.add_point('water', 'C_out', P=1.5e5)

HeatExchanger(Model, 'Condenser', PPT=5, HEX_type='Condenser',
              HeatAdded=False,
              Hot_In_state='H_in', Hot_Out_state='H_out',
              Cold_In_state='C_in', Cold_Out_state='C_out',
              Calculate=True)

print(f"Heat rejected:   {Model.Component['Condenser'].Q/1e3:.2f} kW")
print(f"Cold outlet T:   {Model.Point['C_out'].T - 273.15:.2f} °C")
```

### Case 3: Evaporator (Cold Side Phase Change)

Cold side evaporates from saturated liquid to superheated vapor. Hot side provides heat.

```python
Model = ThermodynamicModel()
Model.set_dead_state()

# Cold side: R134a at 4 bar, saturated liquid → superheated
Model.add_point('R134a', 'C_in',  P=4e5, Q=0, Mass_flowrate=0.1)
Model.add_point('R134a', 'C_out', P=4e5)  # will be superheated

# Hot side: hot water
Model.add_point('water', 'H_in',  P=2e5, T=353.15, Mass_flowrate=0.5)
Model.add_point('water', 'H_out', P=2e5)

HeatExchanger(Model, 'Evaporator', PPT=5, HEX_type='Evaporator',
              HeatAdded=None,
              Hot_In_state='H_in', Hot_Out_state='H_out',
              Cold_In_state='C_in', Cold_Out_state='C_out',
              Calculate=True)

print(f"Heat absorbed:   {Model.Component['Evaporator'].Q/1e3:.2f} kW")
print(f"Cold outlet T:   {Model.Point['C_out'].T - 273.15:.2f} °C")
print(f"Superheat:       {Model.Point['C_out'].Q}")
```

### Case 4: SimpleHEX (External Heat Source)

Only one side is modeled. You specify the heat duty `Q` directly.

```python
Model = ThermodynamicModel()
Model.set_dead_state()

# Boiler: heat water from 30 bar, 30°C to 30 bar, 450°C
Model.add_point('water', 'Boiler_in',  P=30e5, T=303.15, Mass_flowrate=1)
Model.add_point('water', 'Boiler_out', P=30e5, T=723.15)

HeatExchanger(Model, 'Boiler', PPT=5, HEX_type='SimpleHEX',
              HeatAdded=True,
              Hot_In_state=None, Hot_Out_state=None,
              Cold_In_state='Boiler_in', Cold_Out_state='Boiler_out',
              Calculate=True)

print(f"Heat added: {Model.Component['Boiler'].Q/1e6:.2f} MW")
```

### Case 5: Effectiveness Method

Both inlets and mass flows known; outlets unknown. Use effectiveness instead of PPT.

```python
Model = ThermodynamicModel()
Model.set_dead_state()

Model.add_point('water', 'H_in',  P=2e5, T=363.15, Mass_flowrate=0.5)
Model.add_point('water', 'H_out', P=2e5)
Model.add_point('water', 'C_in',  P=1.5e5, T=293.15, Mass_flowrate=0.3)
Model.add_point('water', 'C_out', P=1.5e5)

HeatExchanger(Model, 'HEX2', PPT=5, HEX_type='double_pipe',
              HeatAdded=None,
              Hot_In_state='H_in', Hot_Out_state='H_out',
              Cold_In_state='C_in', Cold_Out_state='C_out',
              effectiveness=0.75,
              Calculate=True)

print(f"Heat transferred: {Model.Component['HEX2'].Q/1e3:.2f} kW")
```

### Case 6: Unknown Mass Flow (PPT-Based Solving)

One mass flow unknown. The solver uses pinch-point constraint to determine it.

```python
Model = ThermodynamicModel()
Model.set_dead_state()

# Hot side: known mass flow
Model.add_point('water', 'H_in',  P=2e5, T=363.15, Mass_flowrate=0.5)
Model.add_point('water', 'H_out', P=2e5, T=313.15)

# Cold side: mass flow unknown
Model.add_point('water', 'C_in',  P=1.5e5, T=293.15)
Model.add_point('water', 'C_out', P=1.5e5)

HeatExchanger(Model, 'HEX3', PPT=5, HEX_type='double_pipe',
              HeatAdded=None,
              Hot_In_state='H_in', Hot_Out_state='H_out',
              Cold_In_state='C_in', Cold_Out_state='C_out',
              Calculate=True)

print(f"Cold mass flow: {Model.Component['HEX3'].Cold_Mass_flowrate:.4f} kg/s")
```

## Print Component Data

```python
print(Model.Component['HEX1'])
```

Output:

```
HEX1 (HEX - double_pipe):
  Hot  : 90.0 → 50.0 °C  (0.5 kg/s)
  Cold : 20.0 → 60.0 °C  (0.3 kg/s)
  Q    : XXXXX W
  UA   : XXXXX W/K
  Ex_D : XXXXX
  Solved: True
```


## Complete Example

```python
from Thermosim import ThermodynamicModel, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()

# Hot side
Model.add_point('water', 'H_in',  P=2e5, T=363.15, Mass_flowrate=0.5)
Model.add_point('water', 'H_out', P=2e5)

# Cold side
Model.add_point('water', 'C_in',  P=1.5e5, T=293.15, Mass_flowrate=0.3)
Model.add_point('water', 'C_out', P=1.5e5)

# Create heat exchanger
HeatExchanger(Model, 'Recuperator', PPT=5, HEX_type='double_pipe',
              HeatAdded=None,
              Hot_In_state='H_in', Hot_Out_state='H_out',
              Cold_In_state='C_in', Cold_Out_state='C_out',
              Calculate=True)

# Results
hex = Model.Component['Recuperator']
print(f"Heat transferred:   {hex.Q/1e3:.2f} kW")
print(f"UA value:           {hex.UA:.2f} W/K")
print(f"Exergy destruction: {hex.Ex_D/1e3:.2f} kW")
print(f"Hot outlet:         {Model.Point['H_out'].T - 273.15:.2f} °C")
print(f"Cold outlet:        {Model.Point['C_out'].T - 273.15:.2f} °C")
```

---

