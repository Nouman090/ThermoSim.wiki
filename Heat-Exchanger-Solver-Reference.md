# Heat Exchanger Solver Reference

This page documents which combinations of unknowns a pinch-analysis
[Heat Exchanger](Heat-Exchanger) can solve, and how. Read the
[Heat Exchanger](Heat-Exchanger) page first if you just want to use one.

The authoritative source is
[`docs/HEX_Logic_Table.xlsx`](https://github.com/Nouman090/ThermoSim/blob/main/docs/HEX_Logic_Table.xlsx)
in the repository. The tables below match it.

---

## The six variables

A heat exchanger is described by six quantities:

| Symbol | Meaning |
|---|---|
| `H_hi` | Hot-side inlet enthalpy |
| `H_ho` | Hot-side outlet enthalpy |
| `H_ci` | Cold-side inlet enthalpy |
| `H_co` | Cold-side outlet enthalpy |
| `mh` | Hot-side mass flow rate |
| `mc` | Cold-side mass flow rate |

All four pressures and the pinch-point temperature difference `PPT` are
**always** assumed known.

ThermoSim can close **0, 1, 2 or 3** of these six. More than three is
underdetermined and raises.

---

## Why unknowns can be closed at all

An energy balance alone gives you one equation:

**Q = mh·(H_hi − H_ho) = mc·(H_co − H_ci)**

That closes exactly one unknown. The second equation comes from the **pinch
constraint** — the requirement that the hot and cold temperature profiles
approach no closer than `PPT` anywhere along the exchanger:

**min(ΔT) − PPT = 0**

ThermoSim discretises the exchanger into `div_N` slices, adds the exact
enthalpy of any phase-boundary crossing on either stream (onset of boiling /
superheating / condensation / subcooling — added in 3.3.0, so the pinch does
not depend on `div_N`), builds both temperature profiles, and drives a
root-finder on this residual. That's the extra equation that lets you leave a
second unknown.

For a third unknown, the **anchor** rule supplies one more relation — see
[3-unknown cases](#3-unknown-cases) below.

---

## Anchoring rules

A known enthalpy fixes a known temperature at that end. The pinch diagonal then
fixes the temperature at the opposite corner:

| Known | Gives | Anchor | Resolves | Valid for |
|---|---|---|---|---|
| `H_hi` | `T_hi` | `T_co = T_hi − PPT` | `H_co` | double_pipe, Evaporator |
| `H_ho` | `T_ho` | `T_ci = T_ho − PPT` | `H_ci` | double_pipe, Condenser |
| `H_ci` | `T_ci` | `T_ho = T_ci + PPT` | `H_ho` | double_pipe, Condenser |
| `H_co` | `T_co` | `T_hi = T_co + PPT` | `H_hi` | double_pipe, Evaporator |

`double_pipe` accepts any diagonal. `Evaporator` anchors at the hot-inlet end,
`Condenser` at the hot-outlet end — which reflects where the pinch physically
occurs in each.

### double_pipe: which anchor is used

> ⚠️ **Changed in 3.5.1.** With three unknowns, `double_pipe` no longer keeps
> the first anchor that solves if the result falls below `PPT`.

A `double_pipe` exchanger can have two admissible anchors. They are tried in a
fixed order. If the first gives a profile whose minimum approach is below `PPT`,
the pinch was not at that end, so the attempt is set aside and the other anchor
is tried. If neither meets `PPT`, the first is kept and reported by the usual
warning, or refused with `strict_pinch=True`. `Evaporator` and `Condenser` have
only one anchor and behave as before.

```python
import warnings
from ThermoSim import ThermodynamicModel, HeatExchanger

Model = ThermodynamicModel()
Model.set_dead_state()
Model.add_point('water', 'hi', P=5e5)                        # brine inlet and flow unknown
Model.add_point('water', 'ho', P=5e5, T=379.34)              # brine outlet
Model.add_point('R245fa', 'ci', P=15e5, Mass_flowrate=4.1321)  # cold inlet unknown
Model.add_point('R245fa', 'co', P=15e5, T=395.15, Mass_flowrate=4.1321)

with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter('always')
    hx = HeatExchanger(Model, 'HX', PPT=8, HEX_type='double_pipe', HeatAdded=None,
                       Hot_In_state='hi', Hot_Out_state='ho',
                       Cold_In_state='ci', Cold_Out_state='co', Calculate=True)

print(f"hot inlet  {Model.Point['hi'].T - 273.15:.1f} °C, {Model.Point['hi'].Mass_flowrate:.3f} kg/s")
print(f"cold inlet {Model.Point['ci'].T - 273.15:.1f} °C")
print(f"minimum approach {hx.min_dT:.3f} K, {sum('pinch' in str(w.message) for w in caught)} pinch warning(s)")
```

```
hot inlet  130.0 °C, 10.000 kg/s
cold inlet 40.8 °C
minimum approach 8.000 K, 0 pinch warning(s)
```

On 3.5.0 the same script returned a hot inlet of 151.8 °C at 1.637 kg/s, with a
minimum approach of 7.634 K and a pinch warning.

Where both ends admit a double pinch, the solver returns the first one that
meets `PPT`, not both.

---

## 2-unknown cases

**12 of the 15 combinations are solvable**, and solvability is the same for all
three pinch HEX types.

| # | Unknowns | Free variable | Derived from energy balance | Solvable |
|---|---|---|---|---|
| 1 | `H_hi, H_ho` | `H_ho` | `H_hi = H_ho + Q_cold/mh` | ✅ |
| 2 | `H_ci, H_co` | `H_ci` | `H_co = H_ci + Q_hot/mc` | ✅ |
| 3 | `H_hi, mh` | `mh` | `H_hi = H_ho + Q_cold/mh` | ✅ |
| 4 | `H_ho, mh` | `mh` | `H_ho = H_hi − Q_cold/mh` | ✅ |
| 5 | `H_ci, mc` | `mc` | `H_ci = H_co − Q_hot/mc` | ✅ |
| 6 | `H_co, mc` | `mc` | `H_co = H_ci + Q_hot/mc` | ✅ |
| 7 | `H_hi, H_ci` | `T_hi` | `H_ci = H_co − mh(H_hi−H_ho)/mc` | ✅ |
| 8 | `H_hi, H_co` | `T_hi` | `H_co = H_ci + mh(H_hi−H_ho)/mc` | ❌ |
| 9 | `H_ho, H_ci` | `T_ho` | `H_ci = H_co − mh(H_hi−H_ho)/mc` | ❌ |
| 10 | `H_ho, H_co` | `T_ho` | `H_co = H_ci + mh(H_hi−H_ho)/mc` | ✅ |
| 11 | `H_hi, mc` | `T_hi` | `mc = mh(H_hi−H_ho)/(H_co−H_ci)` | ✅ |
| 12 | `H_ho, mc` | `T_ho` | `mc = mh(H_hi−H_ho)/(H_co−H_ci)` | ✅ |
| 13 | `H_ci, mh` | `T_ci` | `mh = mc(H_co−H_ci)/(H_hi−H_ho)` | ✅ |
| 14 | `H_co, mh` | `T_co` | `mh = mc(H_co−H_ci)/(H_hi−H_ho)` | ✅ |
| 15 | `mh, mc` | — | Ratio fixed, magnitudes free | ❌ |

> ⚠️ **Changed in 3.5.1.** Case 7 (`H_hi, H_ci`) could fail with
> `robust_solver: no root found`, only some of the time, when `mc/mh` was large:
> both ends of the search bracket lay outside the hot fluid's range. The bracket
> is now limited to that range.

### Cases 1 and 2 — same-side pair

> ⚠️ **Changed in 3.4.0.** These were rejected outright up to 3.3.0, reasoning
> that "both enthalpies on one side are unknown, so that side's ΔH — and
> therefore Q — is undefined." That's true taken alone, but incomplete:
> whenever exactly these two are unknown, the *other* side is fully known by
> definition (that's what "2 unknowns" means), so Q is already fixed from
> it — `Q = mc·(H_co − H_ci)` for case 1, `Q = mh·(H_hi − H_ho)` for case 2.

The free variable isn't derived from anything — it's searched directly,
because it's already the exchanger's own `'cold_to_hot'` marching start
point for its stream (`H_ho` for the hot side, `H_ci` for the cold side).
The other corner then falls out of the temperature profile via the known
`Q`, rather than needing a separate formula the way cases 3–14 do.

This makes no assumption about *where* the pinch sits along the exchanger —
unlike the anchor rule below, which assumes it sits exactly at one end. That
matters whenever the unknown stream crosses its own saturation dome: the
true pinch can then sit inside the unit, and cases 1/2 still find it
correctly because they search the whole profile rather than anchoring an
endpoint.

### Why the three fail

**Cases 8 and 9 — knowns confined to one end.** The two known enthalpies sit
at the same physical end of the exchanger. A root can sometimes be found, but
it isn't constrained by the far end and the answer is unreliable. These are
marked unsolvable deliberately rather than returning a number you shouldn't
trust.

**Case 15 — both mass flows.** The energy balance fixes only the *ratio*
mh/mc, never the magnitudes. Doubling both satisfies every equation equally
well, so there are infinitely many solutions. Supply one mass flow.

---

## 3-unknown cases

**8 of the 20 combinations are solvable.** The strategy is: anchor one unknown
via the PPT diagonal, then hand the remaining pair to the 2-unknown solver.
Two pinch points are found in total, so the profile scan excludes the anchored
index.

| # | Unknowns | Anchor | Resolves | Reduces to | Solvable |
|---|---|---|---|---|---|
| 1 | `H_hi, H_ho, H_ci` | `H_co → T_hi` | `H_hi` | case 9 | ❌ |
| 2 | `H_hi, H_ho, H_co` | `H_ci → T_ho` | `H_ho` | case 8 | ❌ |
| 3 | `H_hi, H_ho, mh` | `H_ci→H_ho` or `H_co→H_hi` | `H_ho` or `H_hi` | case 3 / 4 | ✅ |
| 4 | `H_hi, H_ho, mc` | `H_ci→H_ho` or `H_co→H_hi` | `H_ho` or `H_hi` | case 11 / 12 | ✅ |
| 5 | `H_ci, H_co, H_hi` | `H_ho → T_ci` | `H_ci` | case 8 | ❌ |
| 6 | `H_ci, H_co, H_ho` | `H_hi → T_co` | `H_co` | case 9 | ❌ |
| 7 | `H_ci, H_co, mh` | `H_hi→H_co` or `H_ho→H_ci` | `H_co` or `H_ci` | case 13 / 14 | ✅ |
| 8 | `H_ci, H_co, mc` | `H_hi→H_co` or `H_ho→H_ci` | `H_co` or `H_ci` | case 5 / 6 | ✅ |
| 9 | `H_hi, H_ci, mh` | `H_ho→H_ci` or `H_co→H_hi` | `H_ci` or `H_hi` | case 3 / 13 | ✅ |
| 10 | `H_hi, H_ci, mc` | `H_ho→H_ci` or `H_co→H_hi` | `H_ci` or `H_hi` | case 11 / 5 | ✅ |
| 11 | `H_ho, H_ci, mh` | none available | — | — | ❌ |
| 12 | `H_ho, H_ci, mc` | none available | — | — | ❌ |
| 13 | `H_hi, H_co, mh` | none available | — | — | ❌ |
| 14 | `H_hi, H_co, mc` | none available | — | — | ❌ |
| 15 | `H_ho, H_co, mh` | `H_hi→H_co` or `H_ci→H_ho` | `H_co` or `H_ho` | case 4 / 14 | ✅ |
| 16 | `H_ho, H_co, mc` | `H_hi→H_co` or `H_ci→H_ho` | `H_co` or `H_ho` | case 12 / 6 | ✅ |
| 17 | `H_hi, mh, mc` | `H_co → T_hi` | `H_hi` | case 15 | ❌ |
| 18 | `H_ho, mh, mc` | `H_ci → T_ho` | `H_ho` | case 15 | ❌ |
| 19 | `H_ci, mh, mc` | `H_ho → T_ci` | `H_ci` | case 15 | ❌ |
| 20 | `H_co, mh, mc` | `H_hi → T_co` | `H_co` | case 15 | ❌ |

### Three ways to fail

**No anchor exists (rows 11–14).** Every anchoring rule needs a *known*
enthalpy that resolves an *unknown* one. In these rows the only applicable
rules would resolve something already known, so nothing is gained.

**Reduces to an unsolvable 2-unknown case (rows 1, 2, 5, 6 → cases 8/9, and
rows 17–20 → case 15).** The anchor works, but what's left over can't be
solved.

> ⚠️ **Changed in 3.2.2.** Up to v3.2.1 the anchor was applied and written
> straight into `Model.Point` before the reduced case was checked, so these
> rows mutated your state points and *then* raised. ThermoSim now validates
> that the remainder is solvable before committing anything, and rolls back if
> a solve fails. Most solvable rows list two valid anchors; both are tried
> before giving up.

### Rows 3, 4, 7, 8 on Evaporator / Condenser specifically

> ⚠️ **Changed in 3.4.0.** The "Anchor" column for rows 3, 4, 7 and 8 lists
> two options because `double_pipe` can use either. `Evaporator` only has
> `H_hi↔H_co` available and `Condenser` only has `H_ho↔H_ci` — each type is
> restricted to its own half of the diagonal, reflecting where the pinch
> physically occurs for that type. Up to 3.3.0, an `Evaporator` solving rows
> 3/4 (whose only anchor is `H_co→H_hi`) or a `Condenser` solving rows 7/8
> (whose only anchor is `H_ho→H_ci`) raised `"... temperature is unknown"`
> instead of solving, because that anchor sanity-checked the *opposite*
> corner's temperature — which is one of the row's own three unknowns, not
> resolved until afterward. `double_pipe` never hit this, because its other
> listed anchor (`H_ci→H_ho` / `H_hi→H_co`) carries no such check and was
> tried first, so the table's "8 of 20" count was correct throughout; only
> `Evaporator`/`Condenser`'s own narrower anchor sets were artificially more
> restrictive than `double_pipe` for these four rows. Fixed by only enforcing
> that check when the opposite corner is already known.


### The excluded window next to the anchor

> ⚠️ **New in 3.5.0.** The width of this window is now the `anchor_exclude_frac`
> parameter. It was a fixed 10 % before.

An anchor sets the approach at one end of the exchanger to exactly `PPT` by
construction (`T_co = T_hi − PPT`, say). The pinch search that follows must find
a *second* point where the approach reaches `PPT` — so if it also counted the
profile points right beside the anchored end, whose approach is already within a
hair of `PPT`, it would be satisfied by the anchor itself and never look
further. The first `anchor_exclude_frac` of the normalised duty next to the
anchored end is therefore left out of the search.

```python
from ThermoSim import ThermodynamicModel, HeatExchanger

def solve(frac):
    Model = ThermodynamicModel()
    Model.add_point('water', 'hi', P=2e5)                           # H_hi, mh unknown
    Model.add_point('water', 'ho', P=2e5)                           # H_ho unknown
    Model.add_point('water', 'ci', P=3e5, T=300, Mass_flowrate=10)
    Model.add_point('water', 'co', P=3e5, T=340, Mass_flowrate=10)
    return HeatExchanger(Model, 'Evap', PPT=8, HEX_type='Evaporator',
                         HeatAdded=True,
                         Hot_In_state='hi', Hot_Out_state='ho',
                         Cold_In_state='ci', Cold_Out_state='co',
                         anchor_exclude_frac=frac, Calculate=True)

for frac in (0.1, 0.3):                      # 0.1 is the default
    hx = solve(frac)
    print(f"frac={frac}:  mh = {hx.Hot_Mass_flowrate:.5f} kg/s   "
          f"min_dT = {hx.min_dT:.4f} K")
```

```
frac=0.1:  mh = 9.99421 kg/s   min_dT = 8.0000 K
frac=0.3:  mh = 9.99421 kg/s   min_dT = 8.0000 K
```

Three unknowns (`H_hi`, `H_ho`, `mh`), so the `H_co → H_hi` anchor applies and
the window is in play; tripling its width changes nothing.

It only matters in 3-unknown solves — 0, 1 and 2 unknowns have no anchor and so
no window. The *validation* after the solve (`_check_PPT_profile`, `min_dT`) always
uses the whole profile, window included, so a narrow window cannot hide a
violation from the final check.

The default is not a tuned constant the answer depends on. On the 3-unknown
Evaporator reference state used by the test suite (`{H_hi, H_ho, mh}`, true
`mh = 10` kg/s, `PPT = 8` K), the recovered flow is the same to within 10⁻⁴
across a 15-fold range of window widths:

| `anchor_exclude_frac` | Recovered `mh` [kg/s] | Relative error | `min_dT` [K] |
|---|---|---|---|
| 0.02 | 9.999182 | 8.2 × 10⁻⁵ | 7.9988 |
| 0.05 | 9.999182 | 8.2 × 10⁻⁵ | 7.9988 |
| 0.10 | 10.000025 | 2.5 × 10⁻⁶ | 8.0000 |
| 0.20 | 10.000025 | 2.5 × 10⁻⁶ | 8.0000 |
| 0.30 | 10.000025 | 2.5 × 10⁻⁶ | 8.0000 |

Widen it if an anchored solve latches on to a point beside the anchor; narrow it
if a real pinch sits close to the anchored end and is being skipped. For most
exchangers there is no reason to touch it.

---

## Algorithm

```
Cal()
 ├─ collect the four state points, resolve mass flows
 ├─ count unknowns among {H_hi, H_ho, H_ci, H_co, mh, mc}   → n
 │
 ├─ effectiveness given?  → NTU-ε solver
 ├─ n == 0  → energy-balance consistency check, fill the pinch arrays
 ├─ n == 1  → derive directly from the energy balance
 ├─ n == 2  → classify against the 2-unknown table
 │             free variable → brentq on  min(ΔT) − PPT = 0
 ├─ n == 3  → classify against the 3-unknown table
 │             find an anchor, verify the remainder is solvable,
 │             apply it, hand off to the 2-unknown solver
 │             (the anchored index is excluded from the ΔT scan)
 └─ n > 3   → ValueError: underdetermined
```

Post-solve, ThermoSim runs an energy-balance check, computes `Q`, `LMTD`, `UA`
and `Ex_D`, and writes the resolved states back into `Model.Point`.

### When brentq can't bracket

The residual `min(ΔT) − PPT` is a discretised minimum, so it can be jagged and
occasionally has no sign change across the initial bracket. ThermoSim then
narrows the bracket and retries; failing that, it falls back to a
differential-evolution search that minimises `|residual|` without needing a
sign change.

Set `print_residual=True` on the exchanger to watch this happen.

---

## Reading the table in practice

Count what you *haven't* specified, then look it up.

```python
Model.add_point('water', 'hi', P=2e5, T=420, Mass_flowrate=2.0)  # H_hi, mh
Model.add_point('water', 'ho', P=2e5, T=340)                     # H_ho
Model.add_point('water', 'ci', P=3e5, T=300)                     # H_ci
Model.add_point('water', 'co', P=3e5)                            # H_co unknown
                                                                 # mc unknown
```

Unknowns are `{H_co, mc}` → **case 6** → solvable. The free variable is `mc`,
and `H_co` follows from `H_ci + Q_hot/mc`.

If instead you'd also left `T_ho` unspecified, the unknowns would be
`{H_ho, H_co, mc}` → **row 16** → still solvable, via an anchor.

But leaving both mass flows out gives `{mh, mc}` → **case 15** → and you get:

```
[HX] Unsolvable 2-unknown combination {'mh', 'mc'}: mh and mc only ever
appear as a fixed ratio, so there are infinitely many solutions (case 15).
```

---

## A note on the counts

You may see other figures in older material. For the record, the counts are
**12 solvable of 15** for two unknowns (10 up to 3.3.0 — see
[cases 1 and 2](#cases-1-and-2--same-side-pair) above) and **8 of 20** for
three. The 3-unknown count is unaffected by the 3.4.0 change: every row that
would reduce to case 1 or 2 fails earlier, because the anchor it would need
has its *known* side sitting inside that same row's 3 unknowns — rows 1, 2, 5
and 6 above reduce to cases 9/8 instead, not 1/2.

The spreadsheet's own summary line reads "13 solvable, 2 always unsolvable",
which predates cases 8, 9 and 15 being downgraded to ❌ — its per-row ✅/❌
column, which is correct, gave 10 up to 3.3.0 and gives 12 from 3.4.0. The
module docstring in versions up to 3.2.1 claimed "18/20" for three unknowns,
which was never right.

Since 3.5.0 these tables are executed rather than only asserted:
`tests/test_heat_exchanger_solvability_matrix.py` builds a reference state
*forward* (all six quantities known and consistent, minimum approach equal to
`PPT`), hides each of the 15 two-unknown and 20 three-unknown combinations in
turn — the latter for both `Evaporator` and `Condenser` — and checks that every
solvable one recovers the hidden quantities and every refused one raises and
leaves the model untouched.

> ✨ **New in 3.5.1.** The matrix runs both the two-unknown and the three-unknown
> combinations for all three types (140 tests). For `double_pipe`, three
> unknowns are run against a hot-end and a cold-end reference; where the solver
> returns the other double pinch, it is checked independently with CoolProp.

The code, the per-row columns and the CHANGELOG now all agree. The solvable set
lives in one place, `HeatExchanger._SOLVABLE_2_UNKNOWN`, so it cannot drift
again.

---

## See also

- [Heat Exchanger](Heat-Exchanger) — using the component
- [Troubleshooting](Troubleshooting)
- [The Solver](The-Solver) — model-level iteration
