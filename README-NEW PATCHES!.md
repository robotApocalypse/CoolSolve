# CoolSolve units patches

> **About this fork.** This is a modified version of [CoolSolve](https://github.com/CoolProp/CoolSolve)
> by Sylvain Quoilin (ISES Research Group, Université de Liège), part of the
> [CoolProp](https://github.com/CoolProp/CoolProp) project, released under the MIT License (see LICENSE).
> The `unitsystem` branch adds selectable units via `$UnitSystem` (K/kPa/kJ, Molar, Rad), unit labels,
> diagrams in the model's units, and a units fix for `intenergy`. Changes by Kiowa Wells, written with
> help from Claude (Anthropic). All credit for CoolSolve itself goes to its original authors.
`coolsolve-units.mbox` holds five commits on top of CoolSolve commit
`c8c3fb1` (CoolProp/CoolSolve). Apply it to a fork with the steps below.

| # | Commit | What it does |
|---|--------|--------------|
| 1 | Make $UnitSystem select temperature, pressure and energy units | `$UnitSystem` now changes the units the model is solved in: C/K/F/R, Pa/kPa/bar/MPa/atm/psia, J/kJ. `R#` and `Po#` follow these units. The `unitSystem = ...` key in `coolsolve.conf` sets units for a whole folder. |
| 2 | Show unit annotations in the Units column | `T1 = 298 [K]` and `T1 = 298 "[K]"` now show K in the Units column. This is a label only; nothing is converted. |
| 3 | Support the Molar basis and Rad angles of $UnitSystem | `Molar` makes h, u, s, cp and cv per kmol, density kmol/m³ and volume m³/kmol. `Rad` makes the trig functions use radians. |
| 4 | Draw diagrams in the units of the model | Diagrams read a model in any units, Molar included, and the Diagrams tab shows its axes in your units (K, kPa, kJ/kg, …), updating after each solve. |
| 5 | Infer the units of intenergy, cv, T_sat and P_sat results | Fixes a CoolSolve bug: models using `intenergy()`, `cv()`, `T_sat()` or `P_sat()` showed no units in the Units column. |

The full test suite passes with all five commits applied (1,513 test cases).
Each commit also adds its own tests and updates CoolSolve's documentation.

Still unsupported: `Eng`, `Btu` and `kcal` give a warning; molar humid air,
NH3H2O and incompressible fluids give an error; on a molar basis, diagram axes
still show per-kg values.

## Example

```ees
$UnitSystem SI Molar Deg kPa K kJ
T_r = 298.15 [K]
S_r = entropy(C3H8,T=T_r,P=101.325) + 10*entropy(O2,T=T_r,P=101.325*0.21) + 37.6*entropy(N2,T=T_r,P=101.325*0.79)
```

`S_r` comes out in kJ/K per kmol of propane, with no `molarmass()` factors.

## Install on a new fork

1. Fork **github.com/CoolProp/CoolSolve** (**Fork → Create fork**).
2. On your fork, upload `coolsolve-units.mbox` to the `main` branch
   (**Add file → Upload files → Commit changes**).
3. Open a Codespace on `main` (**Code → Codespaces → Create codespace on
   main**) and run this in its terminal:

   ```bash
   cp coolsolve-units.mbox /tmp/ && git fetch https://github.com/CoolProp/CoolSolve.git c8c3fb1e49e7c0743528718897ed43d9fdd0041f && git checkout -B unitsystem c8c3fb1e49e7c0743528718897ed43d9fdd0041f && git am /tmp/coolsolve-units.mbox && git rebase c8c3fb1e49e7c0743528718897ed43d9fdd0041f --exec "git commit --amend --no-edit --reset-author" && git push --force origin unitsystem
   ```

   This builds the `unitsystem` branch from CoolSolve commit `c8c3fb1` with the
   five commits and makes you the author. On a fork that already has a
   `unitsystem` branch, `--force` replaces it. Delete the Codespace afterwards
   (github.com/codespaces → ⋯ → Delete).
4. Go to **Actions**. On a new fork, first click **I understand my workflows,
   go ahead and enable them**. Then **Release packages → Run workflow**,
   choose the `unitsystem` branch, and run it.
5. When the run shows a green ✓, download **coolsolve-windows** (or
   **coolsolve-macos**) from its **Artifacts**. Close CoolSolve (on Windows,
   end `coolsolve.exe` in Task Manager) and run the installer. Windows may
   warn that the installer is unsigned: **More info → Run anyway**.

If a run fails, re-run it once; a temporary download failure is the usual cause.

## Check it

- On GitHub, open
  `github.com/<you>/CoolSolve/compare/c8c3fb1e49e7c0743528718897ed43d9fdd0041f...unitsystem`.
  It should show exactly these five commits.
- In CoolSolve, solve:

  ```ees
  $UnitSystem SI Mass Deg kPa K kJ
  T1 = 298 [K]
  s_N2 = entropy(N2, T=298.15, P=100)*molarmass(N2)
  u_K = unitsystem('K')
  ```

  `T1` shows K in the Units column, `s_N2` ≈ 191.6 (kJ/kmol·K) and `u_K` = 1.
