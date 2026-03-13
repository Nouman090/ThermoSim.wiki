# **Chapter 4: Model Components**

In this chapter, we will explore the key components of the thermodynamic model, such as pumps, turbines, heat exchangers,pipe, expansion Valve and other elements that modify the properties of fluids as they flow through the system. Each component plays a significant role in simulating the energy transfers and thermodynamic processes of the system.

## **1. Turbine**
The **Turbine** component in the **ThermoSim** module models the process of energy extraction from a fluid as it flows through the turbine. A turbine reduces the pressure of the fluid and extracts work, which is useful in power generation, refrigeration, and other thermodynamic cycles.

### **Functionality**

* The **Turbine** takes fluid from an **inlet state** and delivers it to an **outlet state**.

* The turbine extracts energy from the fluid and reduces its pressure.

* The **isentropic efficiency** (`n_isen`) and **mechanical efficiency** ('n_mech') are used to simulate real-world behavior of the turbine, considering energy losses.

* The turbine calculates missing state properties (like temperature, enthalpy) based on the known inlet/outlet conditions.

---

### **Constructor and Arguments**

The **Turbine** class is initialized using the following constructor
```
def __init__(self, Model, ID, In_state, Out_state, n_isen=1, n_mech=1, Calculate=False):
```
### **Arguments:**

* **Model**: The thermodynamic model instance that holds state points and components.

* **ID**: The unique identifier for the turbine (e.g., `'Turbine1'`).

* **In\_state**: The state point ID for the fluid entering the turbine (must already exist in `Model.Point`).

* **Out\_state**: The state point ID for the fluid leaving the turbine (can be created or pre-defined).

* **n\_isen** (default \= 1): The isentropic efficiency of the turbine, which indicates how closely the turbine behaves to an ideal (isentropic) expansion. Values range from 0 (no efficiency) to 1 (perfect efficiency).

* **self.n\_mech** (default \= 1): The mechanical efficiency of the turbine, accounting for losses in converting fluid energy to mechanical work. Values range from 0 to 1\.

* **Calculate** (default \= False): A boolean flag to specify whether to immediately calculate turbine properties upon initialization (set to `True` for automatic calculation).

### **Attributes**

* **self.Type**: A string indicating the component type (`'Turbine'`).

* **self.ID**: The unique identifier for the turbine instance.

* **self.Inlet**: The inlet state object, referring to `Model.Point[In_state]`.

* **self.Outlet**: The outlet state object, referring to `Model.Point[Out_state]`.

* **self.n\_isen**: The isentropic efficiency, representing the turbine's ideal behavior.

* **self.n\_mech**: The mechanical efficiency, representing how much work is effectively converted from fluid energy.

* **self.work**: The work extracted by the turbine (in Joules per second or Watts).

* **self.Calc()**: If `Calculate=True`, this method is invoked to perform the property update and calculation.

* **self.Solution\_Status**: A boolean indicating whether the solution has been successfully calculated (`True` or `False`).
---

### **The `Calc()` Method**

The **`Calc()`** method calculates the outlet or inlet properties based on the known inlet or outlet state and the turbine's efficiencies.

The work extracted by the turbine is calculated based on the **mass flow rate**, **enthalpy difference**, and the **mechanical efficiency**.

### **Example Usage:**

#### **Scenario 1: Known Inlet, Unknown Outlet**

In this scenario, we know the inlet properties (pressure, temperature) and want to calculate the outlet properties.

```python
import ThermoSim

model = ThermoSim.ThermodynamicModel()

# Define inlet state point '1' with known properties (P, T, Mass_flowrate)
model.add_point('water', StatePointName='1', P=6.09e5, T=158 + 273.15, Mass_flowrate=500)

# Define outlet state point '2' with known propertie (P(known), T (Unknown))
model.add_point('water', StatePointName='2', P=3.5e5, T=None, Mass_flowrate=None)


# Define a turbine with known inlet (state point '1') and unknown outlet (state point '2')
turbine = model.Turbine(model, 'Turbine1', In_state='1', Out_state='2', n_isen=0.85, n_mech=0.9, Calculate=True)

# Access and print the properties of the outlet state (calculated by the turbine)
print(turbine,"\n")
print("Inlet State Properties:", model.Point['1'])
print("Outlet State Properties:", model.Point['2'])
```

#### **Scenario 2: Known Outlet, Unknown Inlet**

In this scenario, we know the outlet properties and want to calculate the inlet properties.

```python
import ThermoSim

model = ThermoSim.ThermodynamicModel()

# Define inlet state point '1' with known properties (P(known), T(Unknown), Mass_flowrate(known))
model.add_point('water', StatePointName='1', P=6.09e5, T=None, Mass_flowrate=500)

# Define outlet state point '2' with known propertie (P(known), T (known))
model.add_point('water', StatePointName='2', P=3.5e5, T=138.86+273.15, Mass_flowrate=None)


# Define a turbine with unknown inlet (state point '1') and known outlet (state point '2')
turbine = model.Turbine(model, 'Turbine1', In_state='1', Out_state='2', n_isen=0.85, n_mech=0.9, Calculate=True)

# Access and print the properties of the outlet state (calculated by the turbine)
print(turbine,"\n")
print("Inlet State Properties:", model.Point['1'])
print("Outlet State Properties:", model.Point['2'])
```
---

### **Summary of Key Attributes:**

| Attribute | Description |
| :---- | :---- |
| **Type** | Component type (`'Turbine'`) |
| **ID** | Unique identifier for the turbine |
| **Inlet** | Inlet state object (`Model.Point[In_state]`) |
| **Outlet** | Outlet state object (`Model.Point[Out_state]`) |
| **n\_isen** | Isentropic efficiency (ideal behavior) |
| **n_mech** | Mechanical efficiency (real-world performance) |
| **work** | Work extracted by the turbine (J/s or Watts) |
| **Solution\_Status** | Boolean indicating if the solution was successfully calculated |

## **2. Pump**

The **Pump** component in the **ThermoSim** module models the process of increasing the pressure of a fluid. Pumps are widely used in fluid circulation systems to ensure that fluids flow through various parts of a thermodynamic system, such as heat exchangers, turbines, or other components. The pump performs work on the fluid, increasing its pressure and potentially its temperature.

### **Functionality**

* The **Pump** takes fluid from an **inlet state** and delivers it to an **outlet state**.

* The pump increases the pressure of the fluid and may increase its temperature depending on the energy transfer.

* The **isentropic efficiency** (`n_isen`) and **mechanical efficiency** (`n_mech`)are used to simulate real-world pump behavior, considering energy losses.

---

### **Constructor and Arguments**

The **Pump** class is initialized using the following constructor:
```
def __init__(self, Model, ID, In_state, Out_state, n_isen=1, n_mech=1, Calculate=False):
```

### **Arguments:**

* **Model**: The thermodynamic model instance that holds state points and components.

* **ID**: The unique identifier for the pump (e.g., `'Pump1'`).

* **In\_state**: The state point ID for the fluid entering the pump (must already exist in `Model.Point`).

* **Out\_state**: The state point ID for the fluid leaving the pump (can be created or pre-defined).

* **n\_isen** (default \= 1): The isentropic efficiency of the pump, indicating how closely the pump behaves to an ideal (isentropic) compression. Values range from 0 (no efficiency) to 1 (perfect efficiency).

* **n_mech** (default \= 1): The mechanical efficiency of the pump, which accounts for losses in converting mechanical energy to fluid pressure increase. Values range from 0 to 1\.

* **Calculate** (default \= False): A boolean flag to specify whether to immediately perform calculations upon initialization (set to `True` for automatic calculation).

### **Attributes**

* **self.Type**: A string indicating the component type (`'Pump'`).

* **self.ID**: The unique identifier for the pump instance.

* **self.Inlet**: The inlet state object, referring to `Model.Point[In_state]

* **self.Outlet**: The outlet state object, referring to `Model.Point[Out_state]`.

* **self.n\_isen**: The isentropic efficiency of the pump, representing ideal behavior.

* **self.n_mech**: The mechanical efficiency of the pump, representing real-world energy conversion efficiency.

* **self.work**: The work done by the pump (in Joules per second or Watts). 

* **self.Calc()**: If `Calculate=True`, this method is invoked to perform the property update and calculation.

* **self.Solution\_Status**: A boolean indicating whether the solution has been successfully calculated (`True` or `False`).



### **Example Usage:**

#### **Scenario 1: Known Inlet, Unknown Outlet**

In this scenario, we know the properties of the **inlet** state (e.g., pressure, temperature), and we want to calculate the properties of the **outlet** state based on the pump's performance.

#### **Code:**
```python

import ThermoSim

model = ThermoSim.ThermodynamicModel()

# Define inlet state point '1' with known properties (P, T, Mass_flowrate)
model.add_point('water', StatePointName='1', P=3e5, T=158 + 273.15, Mass_flowrate=500)

# Define outlet state point '2' with known propertie (P(known), T (Unknown))
model.add_point('water', StatePointName='2', P=6e5, T=None, Mass_flowrate=None)


# Define a pump with known inlet (state point '1') and unknown outlet (state point '2')
Pump = model.Pump(model, 'Pump1', In_state='1', Out_state='2', n_isen=0.85, n_mech=0.9, Calculate=True)

# Access and print the properties of the outlet state (calculated by the turbine)
print(Pump,"\n")
print("Inlet State Properties:", model.Point['1'])
print("Outlet State Properties:", model.Point['2'])
```

#### **Scenario 2: Known Outlet, Unknown Inlet**

In this scenario, we know the properties of the **outlet** state (e.g., pressure, temperature), and we want to calculate the properties of the **inlet** state based on the pump's performance.

#### **Code:**

```python

import ThermoSim

model = ThermoSim.ThermodynamicModel()

# Define inlet state point '1' with known properties (P(known), T (Unknown)), Mass_flowrate)
model.add_point('water', StatePointName='1', P=3e5, T=None, Mass_flowrate=500)

# Define outlet state point '2' with known propertie (P(known), T (known))
model.add_point('water', StatePointName='2', P=6e5, T=246.61+273.15, Mass_flowrate=None)


# Define a pump with unknown inlet (state point '1') and known outlet (state point '2')
Pump = model.Pump(model, 'Pump1', In_state='1', Out_state='2', n_isen=0.85, n_mech=0.9, Calculate=True)

# Access and print the properties of the outlet state (calculated by the turbine)
print(Pump,"\n")
print("Inlet State Properties:", model.Point['1'])
print("Outlet State Properties:", model.Point['2'])
```
---

### **Summary of Key Attributes:**

| Attribute | Description |
| :---- | :---- |
| **Type** | Component type (`'Pump'`) |
| **ID** | Unique identifier for the pump |
| **Inlet** | Inlet state object (`Model.Point[In_state]`) |
| **Outlet** | Outlet state object (`Model.Point[Out_state]`) |
| **n\_isen** | Isentropic efficiency (ideal behavior) |
| **n_mech** | Mechanical efficiency (real-world performance) |
| **work** | Work done by the pump (J/s or Watts) |
| **Solution\_Status** | Boolean indicating if the solution was successfully calculated |

---
## **3. Pipe**

The **Pipe** component in the **ThermoSim** module models the flow of a fluid through a pipe. Pipes are essential elements in fluid systems, influencing the fluid’s pressure and temperature changes as it flows through. The **Pipe** component calculates the **pressure drop** and **temperature drop** across the pipe based on the fluid’s flow properties.

### **Functionality**

* The **Pipe** models the energy losses due to friction as fluid flows through the pipe, as well as any associated pressure and temperature drops.

* It ensures that the **mass flow rate** is conserved between the inlet and outlet of the pipe.

* The **Pipe** can calculate unknown pressure and temperature values based on the known properties, and the provided **pressure drop** and **temperature drop**.

---

### **Constructor and Arguments**

The **Pipe** class is initialized using the following constructor:

```
def __init__(self, Model, ID, In_state, Out_state, Pressure_drop=0, Temperature_drop=0, Calculate=False):
```

### **Arguments:**

* **Model**: The thermodynamic model instance that holds state points and components.

* **ID**: The unique identifier for the pipe (e.g., `'Pipe1'`).

* **In\_state**: The state point ID for the fluid entering the pipe (must already exist in `Model.Point`).

* **Out\_state**: The state point ID for the fluid leaving the pipe (can be created or pre-defined).

* **Pressure\_drop** (default \= 0): The pressure drop across the pipe (in Pascals). This is the difference between the inlet and outlet pressures.

* **Temperature\_drop** (default \= 0): The temperature drop across the pipe (in Kelvin). This is the difference between the inlet and outlet temperatures.

* **Calculate** (default \= False): A boolean flag to specify whether to immediately perform calculations upon initialization (set to `True` for automatic calculation).

### **Attributes**

* **self.Type**: A string indicating the component type (`'Pipe'`).

* **self.ID**: The unique identifier for the pipe instance.

* **self.In\_state**: The ID of the inlet state point (e.g., `'1'`).

* **self.Out\_state**: The ID of the outlet state point (e.g., `'2'`).

* **self.Pressure\_drop**: The pressure drop across the pipe (in Pascals).

* **self.Temperature\_drop**: The temperature drop across the pipe (in Kelvin).

* **self.Solution\_Status**: A boolean indicating whether the solution has been successfully calculated (`True` or `False`).

* **self.In**: The inlet state object, referring to `Model.Point[In_state]`.

* **self.Out**: The outlet state object, referring to `Model.Point[Out_state]`.

---

### **The `Cal()` Method**

The **`Cal()`** method performs the necessary calculations for the **Pipe** component, including the **mass flow rate**, **pressure drop**, and **temperature drop** across the pipe.

1. **Mass Flow Rate Check**:

   * If the mass flow rate is not specified at either the inlet or outlet, it is inferred from the known state. If both are provided, they must match.

2. **Pressure Drop**:

   * If the inlet pressure is not specified, it is calculated by adding the **pressure drop** to the outlet pressure.

   * If the outlet pressure is not specified, it is calculated by subtracting the **pressure drop** from the inlet pressure.

3. **Temperature Drop**:

   * Similar to the pressure drop, if the temperature at either the inlet or outlet is unknown, it is calculated based on the **temperature drop**.

4. **Solution Status**:

   * After the calculations, the solution status is updated, and the model’s state points are updated.

## **Example Usage:**


In this scenario, we know the properties of the **inlet** state (e.g., pressure, temperature) and want to calculate the properties of the **outlet** state based on the pipe’s performance.

#### **Code:**
```python
import ThermoSim

model = ThermoSim.ThermodynamicModel()

# Define inlet state point '1' with known properties (P, T, Mass_flowrate)
model.add_point('water', StatePointName='1', P=6e5, T=158 + 273.15, Mass_flowrate=500)

# Define outlet state point '2' with known propertie (P(known), T (Unknown))
model.add_point('water', StatePointName='2', P=None, T=None, Mass_flowrate=None)


# Define a pipe with known inlet (state point '1') and unknown outlet (state point '2')
pipe = model.Pipe(model, 'Pipe1', In_state='1', Out_state='2', Pressure_drop=1e5, Temperature_drop=5, Calculate=True)

# Access and print the properties of the outlet state (calculated by the turbine)
print(pipe,"\n")
print("Inlet State Properties:", model.Point['1'])
print("Outlet State Properties:", model.Point['2'])
```

---

### **Summary of Key Attributes:**

| Attribute | Description |
| :---- | :---- |
| **Type** | Component type (`'Pipe'`) |
| **ID** | Unique identifier for the pipe |
| **In\_state** | The ID of the inlet state point |
| **Out\_state** | The ID of the outlet state point |
| **Pressure\_drop** | The pressure drop across the pipe (Pa) |
| **Temperature\_drop** | The temperature drop across the pipe (K) |
| **Solution\_Status** | Boolean indicating if the solution was successfully calculated |
| **In** | Inlet state object (`Model.Point[In_state]`) |
| **Out** | Outlet state object (`Model.Point[Out_state]`) |

## **4. Heat Exchanger**


The HeatExchanger class in the **ThermoSim** module simulates the thermal exchange between two fluid streams—hot and cold—within a heat exchanger. It computes the heat transfer from the hot fluid to the cold fluid, adjusting the outlet conditions based on the type of heat exchanger (e.g., evaporator, condenser, or double-pipe). The class also calculates the overall heat transfer coefficient (UA), effectiveness, and ensures proper energy balance.

---

### **Constructor and Arguments**

The HeatExchanger class is initialized using the following constructor:

```
def __init__(self, Model, ID, PPT, HEX_type, Hot_In_state, Hot_Out_state, Cold_In_state, Cold_Out_state, UA=None, effectiveness=None, Q=None, div_N=200, PPT_graph=False, Calculate=False):`
```
### **Arguments:**

* **Model:** The thermodynamic model instance containing all state points and components.  
* **ID:** Unique identifier for the heat exchanger (e.g., `"HE1"`).  
* **PPT:** Pinch point temperature (PPT), which is the minimum temperature difference between the hot and cold fluids.  
* **HEX\_type:** The type of heat exchanger (e.g., `'Evaporator'`, `'Condenser'`, `'double_pipe'`, `'SimpleHEX'`).  
* **Hot\_In\_state:** The state point ID for the hot fluid entering the heat exchanger.  
* **Hot\_Out\_state:** The state point ID for the hot fluid exiting the heat exchanger.  
* **Cold\_In\_state:** The state point ID for the cold fluid entering the heat exchanger.  
* **Cold\_Out\_state:** The state point ID for the cold fluid exiting the heat exchanger.  
* **UA (default \= None):** The overall heat transfer coefficient times the heat transfer area.  
* **effectiveness (default \= None):** The effectiveness of the heat exchanger (used for energy balance calculations).  
* **Q (default \= None):** The amount of heat transferred, calculated during the energy balance.  
* **div\_N (default \= 200):** The number of discrete temperature divisions used to calculate the temperature profile.  
* **PPT\_graph (default \= False):** Boolean flag to plot the temperature profiles of the hot and cold fluids.  
* **Calculate (default \= False):** If set to `True`, the calculations are immediately performed upon initialization using the `Cal()` method.

### **Attributes**

* **self.ID:** The unique identifier for the heat exchanger component.  
* **self.Type:** Always set to `"HeatExchanger"`.  
* **self.Hot\_In\_state, self.Hot\_Out\_state, self.Cold\_In\_state, self.Cold\_Out\_state:** State point objects for the hot and cold fluids.  
* self.HEX\_type: The type of heat exchanger (e.g., `'Evaporator'`, `'Condenser'`).  
* **self.PPT:** Pinch point temperature.  
* **self.Q:** Heat transferred (in Watts).  
* **self.Hot\_Mass\_flowrate:** Mass flow rate of the hot fluid.  
* **self.Cold\_Mass\_flowrate:** Mass flow rate of the cold fluid.  
* **self.effectiveness:** Effectiveness of the heat exchanger (if applicable).  
* **self.Solution\_Status:** Boolean indicating whether the solution has been successfully computed (`True` or `False`).  
* **self.UA:** Overall heat transfer coefficient times area (if applicable).  

---
### **Example Usage**

### **Scenario: Known Hot Fluid Conditions, Calculate Cold Fluid**
```python

import ThermoSim

model = ThermoSim.ThermodynamicModel()

model.add_point('water', StatePointName='1', P=6e5, T=80 + 273.15, Mass_flowrate=2) # Hot Inlet 
model.add_point('water', StatePointName='2', P=6e5, T= 50+273.15) # Hot Outlet 
model.add_point('water', StatePointName='3', P=6e5, T=20 + 273.15, Mass_flowrate=2) # Cold Inlet 
model.add_point('water', StatePointName='4', P=6e5, T=None) # Cold Outlet 

# Create heat exchanger component 
hx = model.HeatExchanger(model, 'HE1', PPT=5, HEX_type='double_pipe', Hot_In_state='1', Hot_Out_state='2', Cold_In_state='3', Cold_Out_state='4',PPT_graph=True, Calculate=True) 
# Access and print the heat transfer and solution status 
print(hx) 
```
---

### **Key Notes**
* For all cases counter-flow heat exchanger is considered.
* Mass flow rates must be provided for either the hot or cold fluids. If one is missing, it will be inferred from the other sufficient parameters are given.  
* The PPT (Pinch Point Temperature) is critical for determining the minimum temperature difference between the hot and cold fluids. it acts as a constrain.  
* The effectiveness of the heat exchanger should be provided if the energy balance requires it (e.g., for counter-flow heat exchangers).  
* Plotting can be enabled by setting `PPT_graph=True`, which will display the temperature profiles for both the hot and cold fluids.

---

### **Summary of Key Attributes**

| Attribute | Description |
| :---- | :---- |
| ID | Unique identifier for the heat exchanger |
| Type | Always set to `'HeatExchanger'` |
| PPT | Pinch point temperature (minimum temperature difference) |
| Q | Heat transferred (W) |
| Hot\_Mass\_flowrate | Mass flow rate of the hot fluid |
| Cold\_Mass\_flowrate | Mass flow rate of the cold fluid |
| effectiveness | Effectiveness of the heat exchanger (if provided) |
| UA | Overall heat transfer coefficient times area (if applicable) |
| Solution\_Status | Whether the calculations were successfully performed |

The `HEX_type` argument defines the type of heat exchanger being modeled. It plays a crucial role in determining the heat transfer characteristics and the method used to calculate the heat exchange between the hot and cold fluids.

### **Available Types of Heat Exchanger**

The `HEX_type` argument can take various values, including common configurations like `'double_pipe'`, `'Evaporator'`, and `'Condenser'`. Each type represents a specific kind of heat exchanger, and the calculation methods and assumptions may vary based on the selected type.

### **1\.** `'double_pipe'` 

* Description: A double-pipe heat exchanger consists of two concentric pipes, with one fluid flowing through the inner pipe and the other fluid flowing through the outer pipe. This type is used for small heat exchange applications, especially when space is limited.  
* Heat Transfer Mechanism: Heat is transferred between the two fluids through the pipe walls, relying on a temperature gradient between the fluids.  
* Calculation: The model uses a simple approach for calculating the heat transfer between the two streams based on the temperature difference and flow rates.
* Here no phase change occure in any fluid.  
* Example Usage:  

---

### **2\.** `'Evaporator'` 

* Description: The cold fluid changes phase from liquid to gas in the process.  (e.g., Evaporator, Boiler)
* Heat Transfer Mechanism: Heat is transferred from the hot fluid to the cold fluid, causing it to evaporate. 

---

### **3\.** `'Condenser'`

* Description: A condenser heat exchanger is used to reject heat from hot fluid (e.g., steam) to a cold fluid (e.g., water or air), causing the vapor to condense into a liquid.  
* Heat Transfer Mechanism: In a condenser, the hot vapor loses its heat to the cooling fluid, which causes the vapor to condense. This type of heat exchanger is used in power plants, refrigeration systems, and air conditioning.  

---

### **4\.** `'SimpleHEX'` **Heat Exchanger**

* Description: A simple heat exchanger can represent a variety of heat exchangers that do not fall into more specific categories. It's often used as a generic heat exchanger model for educational or testing purposes.  
* Heat Transfer Mechanism: This model uses a simplified approach to calculate heat transfer based on temperature differences and flow rates.
* This heat exchanger can be used where only one fluid is considered. For example we know the feed water inlet state of a boiler and heat transfer to the boiler, then it will calculate the outlet state. here we will provide the only cold fluid inlet state no need to provide the hot fluid info.

* Example Usage:  
 ```python
import ThermoSim

model = ThermoSim.ThermodynamicModel()

model.add_point('water', StatePointName='3', P=6e5, T=20 + 273.15, Mass_flowrate=2) # Cold Inlet 
model.add_point('water', StatePointName='4', P=6e5, T=None) # Cold Outlet
 
# Create heat exchanger component 
hx = model.HeatExchanger(model, 'HE1', PPT=5, HEX_type='SimpleHEX', Hot_In_state=None, Hot_Out_state=None, Cold_In_state='3', Cold_Out_state='4',PPT_graph=True, Calculate=True,Q=5e5) 

print(hx) 
```

### **Summary of HEX\_type Values:**

| HEX\_type | Description | Use Case |
| :---- | :---- | :---- |
| 'double\_pipe' | Two concentric pipes transferring heat between two fluids. | Small-scale applications or where space is limited. |
| 'Evaporator' | Used to absorb heat and evaporate a fluid (e.g., refrigerant). | Common in refrigeration and air conditioning systems. |
| 'Condenser' | Used to reject heat and condense a vapor into a liquid. | Found in power plants and cooling systems. |
| 'SimpleHEX' | Generic heat exchanger used for basic heat transfer calculations. | Suitable for educational purposes or simple simulations. |

## **5. TES (Thermal Energy Storage)**


The `TES` component models a **phase change material energy storage system** that exchanges heat with two fluid streams — one for charging and one for discharging. It is designed to simulate how thermal energy is **stored during melting (charging)** and **released during solidification (discharging)** at a constant melting temperature.

This component is especially useful for modeling **thermal energy storage** systems used in renewable energy integration, waste heat recovery, or HVAC load balancing.

### Constructor and Arguments

```python
def __init__(self, Model, ID, PPT, Charge, T_melt, Hot_In_state, Hot_Out_state,
             Cold_In_state, Cold_Out_state, Charging_time, Discharging_time,
             per_loss, Capacity=None, Calculate=False):
```

### Arguments:

| Argument             | Description |
|----------------------|-------------|
| **Model**            | The main thermodynamic model object containing all state points and components. |
| **ID**               | Unique identifier for the PCM component (e.g., `'PCM1'`). |
| **PPT**              | Pinch Point Temperature (minimum temperature difference for heat exchange). |
| **Charge**           | `"Charging"` or `"Discharging"` which indicating whether the PCM is currently charging or discharging. |
| **T_melt**           | Melting temperature of the PCM (in Kelvin). |
| **Hot_In_state**     | State ID for hot fluid inlet. |
| **Hot_Out_state**    | State ID for hot fluid outlet. |
| **Cold_In_state**    | State ID for cold fluid inlet. |
| **Cold_Out_state**   | State ID for cold fluid outlet. |
| **Charging_time**    | Charging duration (seconds). |
| **Discharging_time** | Discharging duration (seconds). |
| **per_loss**         | Percentage energy loss (e.g., `0.1` for 10%). |
| **Capacity** *(optional)* | Energy capacity in Joules. |
| **Calculate** *(optional)* | Run calculations immediately if `True`. |

### Attributes

| Attribute           | Description |
|---------------------|-------------|
| **Capacity**        | Energy storage capacity. |
| **Solution_Status** | Calculation success flag. |
| **Charge**          | `Charging` or `Discharging` state. |
| **Hot_Mass_flowrate**, **Cold_Mass_flowrate** | Fluid flow rates. |
| **Charging_Power** | Charging Power (Watt) |
| **Discharging_Power** | Discharging_Power (Watt) |
| **Heat_loss** | Amount of heat Loss |
| **Solution\_Status** | Whether the calculations were successfully performed |

### Charging Mode

- Hot fluid gives heat to PCM
- PCM absorbs and stores energy
- Heat loss is subtracted
- Capacity = `Q × Charging_time`

### Discharging Mode

- PCM releases stored heat
- Cold fluid absorbs energy
- Capacity = `Q × Discharging_time`

## Example Usage

### Charging

```python
import ThermoSim

model = ThermoSim.ThermodynamicModel()


model.add_point('water', StatePointName='1', P=6e5, T=80 + 273.15, Mass_flowrate=2) # Hot Inlet 
model.add_point('water', StatePointName='2', P=6e5, T= None) # Hot Outlet 
model.add_point('water', StatePointName='3', P=6e5, T=20 + 273.15, Mass_flowrate=2) # Cold Inlet 
model.add_point('water', StatePointName='4', P=6e5, T=None) # Cold Outlet 

pcm = model.PCM(model, ID='PCM1', PPT=5, Charge="Charging", T_melt=50 + 273.15,
                Hot_In_state='1', Hot_Out_state='2',
                Cold_In_state='3', Cold_Out_state='4',
                Charging_time=600, Discharging_time=600,
                per_loss=0.05, Calculate=True)

print(pcm) 
```

### Discharging

```python
# Now set the pcm module to discharging mode
pcm.Charge="Discharging"
# after change the Charge parameter we have to calculate the whole pcm module again.
pcm.Cal()
print(pcm)
```
## **6. Mixer (Mixing Chamber)**

The `Mixer` component represents a direct-contact mixing chamber where multiple fluid streams combine into a single outlet stream. This is commonly used to model direct-contact feedwater heaters or pipe junctions.

### Thermodynamic Assumptions
* **Adiabatic:** No heat is transferred to or from the surroundings.
* **Isobaric:** The mixing process occurs at a constant pressure. If the outlet pressure is not explicitly defined, the model assumes the mixing pressure is equal to the pressure of the **first** inlet state provided in the list.
* **Conservation:** Total mass and total energy are conserved ($m_{out} = \sum m_{in}$ and $m_{out}h_{out} = \sum m_{in}h_{in}$).

### Initialization Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `Model` | `ThermodynamicModel` | The main model instance this component belongs to. |
| `ID` | `str` | A unique identifier for the component (e.g., `"FWH_Mixer"`). |
| `In_states` | `list[str]` | A list of the string names of the inlet state points. |
| `Out_state` | `str` | The string name of the mixed outlet state point. |
| `Calculate` | `bool` | Optional. If `True`, solves the component immediately upon initialization. Default is `False`. |

### Example Usage

```python
# Define inlet streams
model.add_point(fluid="Water", StatePointName="Cold_Return", Mass_flowrate=2.0, P=10e5, T=373.15)
model.add_point(fluid="Water", StatePointName="Hot_Return", Mass_flowrate=3.0, P=10e5, T=423.15)

# Define an empty outlet stream
model.add_point(fluid="Water", StatePointName="Mixed_Flow")

# Initialize the Mixer
mixer = Mixer(
    Model=model, 
    ID="FWH_Mixer", 
    In_states=["Cold_Return", "Hot_Return"], 
    Out_state="Mixed_Flow"
)
```
## **7. Splitter (Flow Splitter)**

The `Splitter` component divides a single incoming fluid stream into multiple outgoing streams based on specified mass fractions. This is used to model pipe branches, bleed steam lines to feedwater heaters, or bypass valves.

### Thermodynamic Assumptions
* **Isenthalpic & Isobaric:** The physical properties of the fluid do not change across the splitter. The temperature, pressure, specific enthalpy, and specific entropy of all outlet streams are identical to the inlet stream.
* **Conservation:** Total mass is conserved (the sum of all split fractions must equal 1.0). If the provided fractions do not sum to 1.0, the component will issue a warning and automatically normalize them.

### Initialization Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `Model` | `ThermodynamicModel` | The main model instance this component belongs to. |
| `ID` | `str` | A unique identifier for the component (e.g., `"Steam_Splitter_1"`). |
| `In_state` | `str` | The string name of the inlet state point. |
| `Out_states` | `list[str]` | A list of the string names for the outgoing state points. |
| `split_fractions`| `list[float]`| A list of decimal fractions corresponding to the outgoing streams (must sum to 1.0). |
| `Calculate` | `bool` | Optional. If `True`, solves the component immediately upon initialization. Default is `False`. |

### Example Usage

```python
# Define the main inlet stream (10 kg/s)
model.add_point(fluid="Water", StatePointName="Main_Steam", Mass_flowrate=10.0, P=100e5, T=773.15)

# Define empty outlet streams
model.add_point(fluid="Water", StatePointName="To_Turbine")
model.add_point(fluid="Water", StatePointName="To_Heater")

# Initialize the Splitter (70% to turbine, 30% to heater)
splitter = Splitter(
    Model=model, 
    ID="Steam_Splitter_1", 
    In_state="Main_Steam", 
    Out_states=["To_Turbine", "To_Heater"], 
    split_fractions=[0.7, 0.3]
)
```

## **8. Separator (Vapor-Liquid Separator)**

The `Separator` component models an ideal flash drum that takes a two-phase fluid mixture and physically separates it into two distinct streams: a saturated vapor stream and a saturated liquid stream. It is commonly used in geothermal power plants, organic Rankine cycles with flash, or refrigeration cycles.

### Thermodynamic Assumptions
* **Isobaric:** The separation process occurs at constant pressure. $P_{in} = P_{vap} = P_{liq}$.
* **Adiabatic:** No heat is transferred to or from the environment ($Q = 0$).
* **Perfect Separation:** The vapor outlet is 100% saturated vapor ($Quality = 1.0$), and the liquid outlet is 100% saturated liquid ($Quality = 0.0$). There is no liquid entrainment in the vapor stream.
* **Mass Balance:** The mass flow rates are determined by the inlet vapor quality ($x$):
  * $\dot{m}_{vap} = \dot{m}_{in} \cdot x$
  * $\dot{m}_{liq} = \dot{m}_{in} \cdot (1 - x)$

### Initialization Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `Model` | `ThermodynamicModel` | The main model instance this component belongs to. |
| `ID` | `str` | A unique identifier for the component (e.g., `"Flash_Drum_1"`). |
| `In_state` | `str` | The string name of the 2-phase inlet state point. |
| `Out_vap_state`| `str` | The string name of the saturated vapor outlet state point. |
| `Out_liq_state`| `str` | The string name of the saturated liquid outlet state point. |
| `Calculate` | `bool` | Optional. If `True`, solves the component immediately upon initialization. Default is `False`. |

### Example Usage

```python
# 1. Define the 2-phase inlet stream (e.g., 10 kg/s at 5 Bar, 30% Vapor Quality)
model.add_point(fluid="Water", StatePointName="Flash_Inlet", Mass_flowrate=10.0, P=5e5, Q=0.3)

# 2. Define empty outlet streams
model.add_point(fluid="Water", StatePointName="Saturated_Steam_Out")
model.add_point(fluid="Water", StatePointName="Saturated_Water_Out")

# 3. Initialize the Separator
flash_drum = Separator(
    Model=model, 
    ID="Flash_Drum_1", 
    In_state="Flash_Inlet", 
    Out_vap_state="Saturated_Steam_Out", 
    Out_liq_state="Saturated_Water_Out",
    Calculate=True
)

# The 'Saturated_Steam_Out' stream will automatically have 3 kg/s flow at Q=1.0
# The 'Saturated_Water_Out' stream will automatically have 7 kg/s flow at Q=0.0