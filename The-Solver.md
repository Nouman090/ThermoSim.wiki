# The Solver

`Model.Solve()` calls `Cal()` on every component, repeatedly, until the state
points stop changing. It exists because most real cycles cannot be solved in a
single pass — a regenerative cycle's feedwater heater needs a pump outlet that
depends on a condenser that depends on a turbine that depends on the extraction
fraction.

If your cycle *can* be built in dependency order, you don't need it. Use
`Calculate=True` and skip this page.

---

## When you need it

| Situation | Approach |
|---|---|
| Every component's inputs are known when you create it | `Calculate=True` |
| The cycle closes a loop | `Model.Solve()` |
| Streams split and recombine | `Model.Solve()` |
| You don't want to think about ordering | `Model.Solve()` |

Build the components without `Calculate=True`, then solve:

```python
Turbine(Model, 'T1', '1', '2', n_isen=0.85)
Splitter(Model, 'Sp', '2', ['2a', '2b'], [0.2, 0.8])
Mixer(Model, 'Mix', ['5', '2a'], '6')
# ... more components ...

Model.Solve()
Model.ModelSummary()
```

Mixing the two styles is fine. Anything already solved is simply re-solved,
which is harmless.

---

## Parameters

`Model.Solve(max_iter=10, verbose=False, custom_order=None, tol=1e-8)`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `max_iter` | `int` | `10` | Maximum iterations before giving up |
| `verbose` | `bool` | `False` | Print each component as it is attempted |
| `custom_order` | `list[str]` or `None` | `None` | Force a specific solve order by component ID |
| `tol` | `float` | `1e-8` | Relative convergence tolerance on enthalpy |

**Returns** `True` if the model converged *and* every component solved;
`False` otherwise.

---

## Default solve order

When you don't supply `custom_order`, components are attempted in this
priority:

1. **Pass-through** — Turbine, Pump, Compressor, Pipe, Expansion Valve
2. **Junctions** — Splitter, Separator, Mixer
3. **Heat exchangers** — `SimpleHEX` first, then the pinch types sorted by
   hot-inlet temperature, hottest first
4. **Everything else**

The logic is that pass-through components propagate states furthest with the
least information, so running them first gives the junctions and exchangers
something to work with.

Any component that fails is skipped and retried on the next iteration, by which
time its inputs may have arrived.

---

## Convergence

After each iteration, ThermoSim compares every point's enthalpy with its value
at the start:

**|ΔH| ≤ tol × max(|H|, 1.0)**

The test is **relative**. Enthalpies run to millions of J/kg, so an absolute
tolerance would be meaningless.

> ⚠️ **Changed in 3.2.2.** The tolerance was a hard-coded absolute `1e-6` J/kg,
> which on a 3 × 10⁶ J/kg enthalpy is ~3 × 10⁻¹³ relative — below what a
> CoolProp round-trip can reproduce.

If nothing new solves for three consecutive iterations, the solver stops early
and warns rather than spinning to `max_iter`.

---

## Watching it work

```python
Model.Solve(verbose=True)
```

```
  solved turbine1
  solved Pump1
  solved Pump2
  solved Splitter
  could not solve Mixer: Mixer Mixer: Outlet enthalpy mismatch.
      Given: 697001.79 J/kg, Calculated: 706376.36 J/kg
  could not solve Condenser: SimpleHEX Condenser: cannot determine the
      heat duty. ...
  solved Boiler
  iter 0 | 5 of 8 solved | solved this iter: ['turbine1', 'Pump1', 'Pump2',
      'Splitter', 'Boiler']
  ...
  iter 1 | 7 of 8 solved | solved this iter: ['turbine2', 'Condenser']
  iter 2 | 7 of 8 solved | solved this iter: []
Converged in 3 iterations.
```

Failures in early iterations are **normal** — the Condenser above simply
didn't have its inlet yet, and solved fine on iteration 1. What matters is the
final count.

Without `verbose=True` the solver is silent.

> ⚠️ **Changed in 3.2.2.** `Solve()` and the flow network printed
> unconditionally, so a 50-point sensitivity sweep emitted thousands of lines.

---

## "Converged" does not mean "solved"

Convergence means the state points stopped changing. A component that can never
solve simply keeps failing, and the points it would have written keep not
changing — which looks exactly like convergence.

ThermoSim therefore checks the component list too, and tells you:

```python
ok = Model.Solve()
```

```
UserWarning: Solve() converged but 1 of 8 component(s) are still unsolved:
['Mixer']. Reasons: {'Mixer': 'Mixer Mixer: Outlet enthalpy mismatch.
Given: 697001.79 J/kg, Calculated: 706376.36 J/kg'}. Results from
ModelSummary() will be incomplete.
```

`ok` is `False`. Always check the return value:

```python
if not Model.Solve():
    print("incomplete — check the warning above")
```

> ⚠️ **Changed in 3.2.2.** This case returned `True` with no warning.

The example above is a genuine modelling error, and worth understanding: point
`'6'` was pinned at `Q=0`, but mixing 0.2 kg/s of extraction steam with 0.8 kg/s
of feedwater doesn't happen to land on saturated liquid. Either free the point,
or solve for the extraction fraction that makes it true — see
[Example Regenerative Rankine](Example-Regenerative-Rankine).

---

## Forcing an order

If the default priority solves things in an unhelpful sequence, override it:

```python
Model.Solve(custom_order=['Pump1', 'Boiler', 'turbine1', 'Condenser'])
```

Components you don't list are appended in their default order, so nothing is
silently skipped.

This is rarely necessary. Reach for it when a heat exchanger keeps failing
because a downstream component would have supplied its missing input, and the
iteration count is climbing.

---

## Mass flow

`Solve()` builds the flow-propagation graph before iterating, so mass flow set
on any point spreads through the network — including across splitters and
mixers. See [Mass Flow Propagation](Mass-Flow-Propagation).

This happens automatically. You only need `enable_flow_propagation()` directly
if you want propagation without solving.

---

## Common problems

**`Solve() did NOT converge after 10 iterations.`**
Genuinely circular dependencies, or values oscillating. Raise `max_iter`, or
loosen `tol` slightly. If it oscillates rather than creeping, you likely have
two components fighting over the same point.

**`Solve() stopped: no new component was solved for 3 consecutive iterations.`**
The remaining components are blocked on something that will never arrive. Run
with `verbose=True` and read the first failure — later ones are usually
knock-on effects.

**Everything solves but the numbers are wrong**
Check for duplicate component IDs — a second component with the same ID
replaces the first. See [Component Overview](Component-Overview).

**`ModelSummary()` warns about unsolved components**
Same root cause; `Solve()` returned `False`. Fix the failing component first.

---

## See also

- [Component Overview](Component-Overview) — `Calculate=True` vs `Solve()`
- [Mass Flow Propagation](Mass-Flow-Propagation)
- [Model Operations](Model-Operations) — reporting once solved
- [Troubleshooting](Troubleshooting)
