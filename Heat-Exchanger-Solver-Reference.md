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
superheating / condensation / subcooling — added in 3.2.5, so the pinch does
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

---

## 2-unknown cases

**10 of the 15 combinations are solvable**, and solvability is the same for all
three pinch HEX types.

| # | Unknowns | Free variable | Derived from energy balance | Solvable |
|---|---|---|---|---|
| 1 | `H_hi, H_ho` | — | ΔH_h both unknown → Q undefined | ❌ |
| 2 | `H_ci, H_co` | — | ΔH_c both unknown → Q undefined | ❌ |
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

### Why the five fail

**Cases 1 and 2 — same-side pair.** Both enthalpies on one side are unknown,
so that side's ΔH is unknown, so Q cannot be evaluated from it. There is
nothing to anchor against.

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
**10 solvable of 15** for two unknowns and **8 of 20** for three.

The spreadsheet's own summary line reads "13 solvable, 2 always unsolvable",
which predates cases 8, 9 and 15 being downgraded to ❌ — its per-row ✅/❌
column, which is correct, gives 10. The module docstring in versions up to
3.2.1 claimed "18/20" for three unknowns, which was never right.

The code, the per-row columns and the CHANGELOG now all agree. The solvable set
lives in one place, `HeatExchanger._SOLVABLE_2_UNKNOWN`, so it cannot drift
again.

---

## See also

- [Heat Exchanger](Heat-Exchanger) — using the component
- [Troubleshooting](Troubleshooting)
- [The Solver](The-Solver) — model-level iteration
