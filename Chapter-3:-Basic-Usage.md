# **Chapter 3: Basic Usage**

## **Creating and Setting Up the Model**

This chapter explains how to create the thermodynamic model, define state points, and add components like pumps, turbines, and heat exchangers to simulate thermodynamic systems.

### **1\. The `Prop()` Function**

Before defining state points, let’s understand the **`Prop()`** function, as it is used to calculate and create the thermodynamic state for fluids.  **`Prop()`** is using coolprop for calculating the thermodynamic properties. The **`Prop()`** function returns an object (called `State`) that holds the thermodynamic properties of the fluid at a specific state point.

Here’s how the **`Prop()`** function works:

`State = model.Prop(fluid, StatePointName, Mass_flowrate=None, **properties)`

### **Arguments for the `Prop()` function:**

* **fluid**: The fluid type (e.g., 'water', 'isobutane').

* **StatePointName**: A unique identifier for the state point (e.g., '1', '2').

* **Mass\_flowrate** (optional): The mass flow rate of the fluid at the state point (in kg/s).

* **\*\*properties**: These are the thermodynamic properties to define the state point, such as:

  * **P**: Pressure at the state point (in Pascals).  
  * **T**: Temperature at the state point (in Kelvin).  
  * **H**: Enthalpy at the state point (in J/kg).  
  * **S**: Entropy at the state point (in J/kg·K).  
  * **Q**: Quality of the fluid (used in two-phase fluids)  
  * **State.D**: Density (in kg/m³)

#### **State Object**

The **`Prop()`** function creates a **State** object that holds the thermodynamic properties of the fluid. You can access or update the properties of this object directly.

* **State.T**: Temperature (in Kelvin)

* **State.P**: Pressure (in Pascals)

* **State.H**: Enthalpy (in J/kg)

* **State.S**: Entropy (in J/kg·K)

* **State.D**: Density (in kg/m³)

* **State.Cp**: Specific heat at constant pressure (in J/kg·K)

### **Example Usage of `Prop()` and Accessing Properties:**
```python
# Define a state point for water
State = model.Prop('water', 'Demo', P=6.09e5, T=158 + 273.15)

# Print all properties of the State object
print(State)  # This will display the State object's properties like T, P, H, etc.

# Update the pressure directly
State.P = 7e5  # New pressure in Pascals

# Print updated State object to check changes
print(State)  # The updated properties will be displayed
```
In this example:

* **State** is an object that stores all the thermodynamic properties for the fluid at state point 'Demo’'.

* We can access the temperature, pressure, enthalpy, entropy, density, and specific heat directly using `State.T`, `State.P`, `State.H`, `State.S`, `State.D`, and `State.Cp`, respectively.

* We update the pressure of the state point using **`State.P = 7e5`**.

### **2\. Adding State Point to the Model**

State points represent the thermodynamic conditions (like pressure, temperature, and mass flow rate) at different points in the system. These points are added using the **`add_point()`** method, which internally calls the **`Prop()`** function to calculate and store the properties of the fluid.

#### **Adding State Points**

When adding a state point, you can define only the known parameters (e.g., pressure, temperature etc.) . The missing properties will be calculated by the model based on the provided values.

```python
# Adding a state point for water with a known pressure only

model.add_point('water', StatePointName='1', P=6.09e5, T= 180+273.15, Mass_flowrate=None)

print(model.Points['1'])
```
In this example:

* **'water'** is the fluid.

* **StatePointName='1'** is the unique identifier for the state point.

* **P=6.09e5** sets the pressure.

* **T=180+273.15** sets the themperature.

* **Mass\_flowrate=None** indicates that the mass flow rate is not specified and can be calculated.

You can also set  parameters like pressure (**P**), Temperature (**T**), enthalpy (**H**), entropy (**S**), quality (**Q**), and density (**D**) to `None`:

```python
# Adding a state point for water with a known pressure only

model.add_point('water', StatePointName='1', P=6.09e5, T= None, Mass_flowrate=None)

print(model.Points['1'])
```
Here you can see that the state point '1' is added to the model but properties are not calculated as the sufficient numbers of parameters are not given.


#### **State Points in the Model**

All the state points you add are stored in **`model.Point`**. You can access each state point by its **StatePointName** and view or update its properties.
```python
# Access a state point by its name (e.g., '1')
State = model.Point['1']

# Print the properties of the state point
print(State)
```
### **3\. Updating State Points**

You can also update the properties of any state point after it has been created. For example, to update the pressure of state point '1', you can do:
```
# Update the pressure of state point '1'
model.Point['1'].P = 7e5  # Update pressure to 7e5 Pascals

# Print the updated state point to verify the change
print(model.Point['1'])
```
### 4\. Displaying All State Points

To view all state points and their properties, you can use the model.Point_print() method:
```
# Print all state points in the model
model.Point_print()
```
This will display all the state points and their corresponding properties (e.g., temperature, pressure, enthalpy, density, etc.) and it will return a pandas data frame which contain the proparties of the state points.

---
