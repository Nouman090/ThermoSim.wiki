
# Installation

## From PyPI (Recommended)

```bash
pip install ThermoSIm
```

To install with all optional dependencies:

```bash
pip install ThermoSIm[all]
```

## From GitHub (Latest Development Version)

```bash
pip install git+https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```

## Manual Installation

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
pip install -e .
```

## Dependencies

| Package | Purpose | Required |
|---|---|---|
| CoolProp | Thermodynamic property calculations | ✅ Yes |
| scipy | Numerical solvers (fsolve, brentq) | ✅ Yes |
| matplotlib | Plotting | ✅ Yes |
| numpy | Numerical arrays | ✅ Yes |
| pandas | Data tables | ✅ Yes |
| pymoo | Optimisation | ❌ Optional |
| pytest | Testing | ❌ Optional |

## Verify Installation

```python
import ThermoSIm
print(f"ThermoSIm v{ThermoSIm.__version__} installed successfully!")

# Quick test
from ThermoSIm import ThermodynamicModel
from ThermoSIm.state import Prop

Model = ThermodynamicModel()
Model.set_dead_state()

pt = Prop('water', 'test', P=101325, T=373.15)
print(f"Water at 1 atm, 100°C: H = {pt.H:.0f} J/kg")
```

## Running Tests

```bash
pytest tests/ -v
```