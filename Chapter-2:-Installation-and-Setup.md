
# **Chapter 2: Installation and Setup**

## **Installation**

To install the **ThermoSim** module, follow the steps below. This module is compatible with Python 3.6+.

### **Installing via PyPI**

You can install the module directly from PyPI using `pip`:

`pip install ThermoSim`

## **Quick Start**

Once installed, you can start using the module by importing it into your Python script.

### **Example Usage**
```pyrhon
import ThermoSim

# Initialize the thermodynamic model
model = ThermoSim.ThermodynamicModel()

# Define fluid state points
model.add_point('water', StatePointName='1', P=6.09e5, T=158+273.15, Mass_flowrate=555.9)
model.add_point('water', StatePointName='2', P=6.09e5, T=None, Mass_flowrate=555.9)

# Add components (e.g., pump, heat exchanger)
pump = model.Pump(model, 'Pump', In_state='1', Out_state='2', n_isen=0.75, Calculate=True)

print(Model)
```