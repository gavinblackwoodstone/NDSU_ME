---
name: fea-validation
description: Guide verification of finite-element analyses through mesh sensitivity, boundary-condition checks, energy checks, and independent hand calculations.
---

# FEA Validation

## Use this skill when

- Setting up a static or dynamic finite-element model
- Reviewing stress, deformation, frequency, or thermal results
- Preparing an analysis for a design report

## Validation workflow

1. State the physical problem, loads, supports, material properties, and result targets.
2. Simplify only after explaining what is idealized.
3. Verify units and coordinate directions.
4. Apply boundary conditions that represent the physical support and load paths.
5. Check reaction forces and equilibrium.
6. Run mesh sensitivity studies and report convergence.
7. Validate a critical result with a hand calculation or independent model.
8. Document result locations and whether reported extrema are real or artifacts.

## Do not claim

- Accuracy from visual color plots alone
- Convergence without comparing successive meshes
- Validation from the same assumptions as the model
- Physical validity when boundary conditions or material data are unverified
