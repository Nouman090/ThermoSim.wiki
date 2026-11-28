# Installation

ThermoSim needs **Python 3.9 or newer**. Everything else installs with it.

```bash
pip install ThermoSim
```

Check it worked:

```python
import ThermoSim
print(ThermoSim.__version__)
```

```
3.5.1
```

If that prints `3.2.4` or earlier, upgrade — several things documented in this
wiki don't work in older versions. See the
[Migration Guide](Migration-Guide).

```bash
pip install --upgrade ThermoSim
```

---

## What comes with it

| Package | Used for |
|---|---|
| [CoolProp](http://www.coolprop.org/) | All fluid properties |
| NumPy | Arrays, the temperature profiles inside a heat exchanger |
| SciPy | Root-finding in the pinch solver (`brentq`, differential evolution) |
| pandas | The DataFrames returned by `Point_print()` and the sweeps |
| matplotlib | Every plot |
| tabulate | Formatting in `ModelSummary()` |
| SymPy | The ammonia–water (NH3H2O) property correlations |

All are installed automatically. CoolProp ships pre-built wheels for the common
platforms, so nothing needs compiling.

> ⚠️ **Changed in 3.2.2.** `tabulate` was missing from the declared
> dependencies, so a clean install followed by `import ThermoSim` raised
> `ModuleNotFoundError`. If you hit that on an older version, `pip install
> tabulate` is the workaround.

### Optional extras

```bash
pip install "ThermoSim[optimization]"   # adds pymoo
pip install "ThermoSim[test]"           # adds pytest
pip install "ThermoSim[all]"            # both
```

Neither is needed for anything in this wiki.

### Reproducing the published results

The dependencies are declared without version pins, so `pip install ThermoSim`
gets the latest of each. The versions the SoftwareX article's results were
generated with are recorded in
[`requirements-tested.txt`](https://github.com/Nouman090/ThermoSim/blob/main/requirements-tested.txt)
(Python 3.13, CoolProp 8.0.0, SciPy 1.18.1, NumPy 2.5.3, pandas 3.0.5,
matplotlib 3.11.2). To install exactly those:

```bash
pip install -r requirements-tested.txt
```

The file also lists `tespy`, used only by the cross-tool comparison in
[`benchmark/`](https://github.com/Nouman090/ThermoSim/tree/v3.5.1/benchmark)
(ThermoSim itself does not need it), and `pytest` for the tests.

> ✨ **New in 3.5.0.** `requirements-tested.txt` is part of the repository.

> ✨ **New in 3.5.1.** `benchmark/` is part of the repository: the scripts and
> saved results of the TESPy comparison and the supplementary checks. Its
> `README.md` says what each script does and where results can differ between
> platforms. It is not installed by `pip`; clone the repository to get it.

---

## Installing from source

For the latest unreleased changes, or if you want to modify the package:

```bash
git clone https://github.com/Nouman090/ThermoSim.git
cd ThermoSim
pip install -e .
```

The `-e` makes it an *editable* install: Python imports the package straight
from the cloned directory, so your edits take effect without reinstalling.

Run the test suite to confirm the checkout is sound:

```bash
pytest tests/ -v
```

```
274 passed
```

Anything less than all of them passing means something is wrong with the
environment — usually a stale CoolProp, or a partial install. Reinstall before you start
debugging your own model.

---

## Virtual environments

Worth doing, especially if you have other projects pinned to different NumPy or
SciPy versions:

```bash
python -m venv thermo-env

source thermo-env/bin/activate       # macOS / Linux
thermo-env\Scripts\activate          # Windows

pip install ThermoSim
```

Everything installs inside `thermo-env/` and nothing touches your system
Python. Deactivate with `deactivate`.

---

## Jupyter

ThermoSim works in notebooks with no special setup. Plots render inline
automatically under the default backend; if they don't appear, add:

```python
%matplotlib inline
```

For interactive, zoomable diagrams:

```python
%matplotlib widget      # needs: pip install ipympl
```

The plotting methods all return the matplotlib `fig, ax`, so you can adjust
anything after the fact — see [Plotting](Plotting).

---

## Common problems

**`ModuleNotFoundError: No module named 'ThermoSim'`**
The install went to a different Python than the one you're running. Use
`python -m pip install ThermoSim` rather than a bare `pip`, which guarantees
the two match.

**`ModuleNotFoundError: No module named 'tabulate'`**
You're on 3.2.1 or earlier. Upgrade, or `pip install tabulate`.

**CoolProp fails to build**
You're on a platform without a pre-built wheel. Install a compiler
(`build-essential` on Debian/Ubuntu, Xcode command-line tools on macOS), or
use conda: `conda install -c conda-forge coolprop`.

**`import ThermoSim` is slow the first time**
CoolProp builds its fluid tables on first import. Subsequent imports in the
same session are fast; this is normal.

**Plots don't appear**
On a headless machine there's no display for matplotlib to draw to. Either use
the file-writing backend —

```python
import matplotlib
matplotlib.use('Agg')
```

— and save figures with `fig.savefig('cycle.png')`, or use the `save_csv=True`
argument on any plotting method and plot the data elsewhere.

**Wrong version after upgrading**
An editable install from source shadows the PyPI one. Run `pip uninstall
ThermoSim` (possibly twice — once for each) and reinstall the one you want.

---

## Next

- [Quick Start](Quick-Start) — a complete cycle in five minutes
- [Tutorial](Tutorial) — the same thing, explained properly
- [Home](Home)
