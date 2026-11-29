# Case D: EB-RSM, wall-resolved — setup log

Base: case C (SST, wall-resolved, medium mesh 76 800 cells, DNS inlet with ε from Lee & Moser).
Turbulence settings from the OpenFOAM v2412 tutorial
`verificationAndValidation/turbulenceModels/planeChannel` (setup `EBRSM`).
One change per step; each step keeps everything from the previous one.

---

## Step 0 — tutorial settings on our case

| Item | Setting |
|---|---|
| Model | `EBRSM`, all defaults (`couplingFactor 0`, `simpleGradientDiffusion false`) |
| Wall BCs | R = 0, f = 0, k = 0, ε `epsilonWallFunction` + `lowReCorrection` |
| Inlet | U, k, ε, R from the DNS (`timeVaryingMappedFixedValue`); f zeroGradient |
| Schemes | as C, plus `div(phi,R)`, `div(phi,f)`, `div(R)` |
| Relaxation | U 0.7, R 0.4, ε 0.5, f 0.5 (tutorial) |
| Start | uniform fields |

| Result | |
|---|---|
| Outcome | **Diverged** at iteration 58 |
| First problem | Iteration 15: non-realizable stresses (Rxy² > Rxx·Ryy) in the wall cells at the slit lips (top wall, 0.5 < \|x\| < 1) |
| Then | Spreads along both walls (iteration 20), ε negative, crash |

**Conclusion:** the R equation fails at the wall (first seen at the slit lips; step 1 shows it is the whole first wall-cell row).
Next: `simpleGradientDiffusion true` (acts on the R equation).

---

## Step 1 — `simpleGradientDiffusion true`

| Item | Setting |
|---|---|
| Change | `EBRSMCoeffs { simpleGradientDiffusion true; }` |

**What it does:** changes the turbulent-diffusion term of the R and ε equations,
from the tensor form D = (C_μ/σ) τ R + ν I (Daly–Harlow) to a scalar D = ν_t/σ + ν
(Lardeau & Manceau 2014, recommended for complex flows).
**Effect:** a model change, so it can change the results slightly (diffusion of R and ε),
not only convergence. It removes the coupling of R_xy into the diffusion of the normal stresses.

| Result | |
|---|---|
| Outcome | **Diverged** at iteration 830 (step 0: 58) |
| First problem | Iteration 10: non-realizable stresses in the first cell row along **both walls, everywhere** |
| Then | Rxy residual stuck at 1 from iteration ~50; unphysical solution (C_f ≈ 0.3–0.4, DNS 0.0275); crash at iteration 830 |

**Conclusion:** helps (crash 14× later) but does not fix it. The failure is in the first wall cells
along the whole wall from the first iterations, so it is not the slit lips: the uniform start
(R = ⅔k I up to the wall) does not match the near-wall behaviour of R.
Next: start from a field consistent with the wall (SST solution of case C).

---

## Step 2 — start from the SST solution (case C)

| Item | Setting |
|---|---|
| Change | 0/ fields from the converged SST run: U, p, k, ν_t copied; R = ⅔k I − 2ν_t S; ε = 0.09 k ω |

| Result | |
|---|---|
| Outcome | *to run* |
