# Talking points log

Running log of what to SAY (not on the slides). Add as we go; summarize into the script at the end.
Slide numbers refer to the frame numbers shown on the slides.

## 1 · Impinging Jets in Engineering
- Applications: cooling (gas-turbine blades, liquid-metal reactors, electronics), materials processing (glass tempering, steel strip cooling), surface treatment (air knives, drying).
- Why used: very high, localized heat transfer and wall shear where the jet hits. Thin boundary layer at stagnation.
- The DNS paper's motivation: liquid-metal cooling of Gen-IV reactors (SESAME project).
- Profiles in the figure are real DNS data (to scale), not sketches.

## 2 · Stagnation, Wall Jet and Recirculation
- Stagnation: plane strain U = ax, V = −ay → S = diag(a, −a), Ω = 0. Irrotational normal strain, no shear.
  - Exact P_k = a(⟨v′²⟩ − ⟨u′²⟩) can be either sign; linear EVM gives 2ν_t S_αβS_αβ = 4ν_t a² ≥ 0 → overproduces k (Lecture 8b, slides 7–8).
  - τ_w = 0 at stagnation; C_f peaks at x/B = 0.87.
- Wall jet: no equilibrium log layer → wall functions are stretched here.
- Confinement: recirculation under the top wall, reattachment x_R ≈ 10B; sensitive to the model.

## 3 · Computational Domain
- Full domain, no symmetry plane (the jet can choose; and avoids assuming symmetry).
- Inlet: ⟨u_y⟩ and k from the channel DNS (Re_τ = 181.5); k = ½R_αα. ε or ω from the DNS eddy viscosity ν_t = −⟨u′v′⟩/(d⟨u⟩/dy) — model-consistent, no guessed length scale (details in appendix).
- Outlet: convective outflow in the DNS reduces to zero gradient for steady RANS.
- 2-D: the DNS is spanwise periodic, so the mean flow is 2-D; RANS cannot capture the 3-D streamwise vortices (C_f plateau at x/B ≈ 4–5).

## 4 · What We Compare
- Change one thing at a time: A→B model, B→C wall treatment, C→D closure (ν_t → R_αβ).
- A→B is more than "the model": SST k–ω
  - k–ω near the wall, blends (F₁) to k–ε away from it (avoids free-stream ω sensitivity);
  - shear-stress limiter (Bradshaw): ν_t = a₁k / max(a₁ω, S F₂);
  - OpenFOAM production limiter P_k ≤ 10 β* k ω → directly tames the stagnation overproduction from slide 2; standard k–ε has none.
  - With wall functions (B) the near-wall k–ω benefit is mostly bypassed; the limiters are the main difference from A. The near-wall benefit shows up in C.
- EB-RSM = elliptic-blending RSM: solves R_αβ directly, so P_k can change sign; built to integrate to the wall (that's why no wall-function version).
- k–ε cannot be wall-resolved (standard form), so no k–ε wall-resolved run.

## 9 · Instantaneous Flow vs. Mean Flow
- DNS snapshot is one arbitrary x–y plane; any plane is statistically the same (spanwise periodic).
- RANS solves only the mean flow: every eddy in the top panel must be carried by the model through R_αβ.

## Workflow / credibility points
- Anthony ran A, B (+GCI) on the course cluster; we re-ran all cases on one machine for consistent cost numbers, if his independent runs match ours → reproducibility check (only claim it once checked).
- Cost table: cores, wall time, CPU (i9-12900K) for every run.

## Results slides (general)
- All results use each run's chosen mesh after the grid study: WF mesh family for A, B; WR mesh family for C, D (3 meshes each, GCI on C_f,max).
- Show GCI as ± on the point-quantities table: a model "error" vs DNS only counts if it is larger than the mesh uncertainty.
- Profiles slide: for R_αβ show −⟨u′v′⟩ (what EVMs get directly from ν_t) → closure difference is clearest.
- R_αβ for every model: EB-RSM solves it; EVMs (A–C) reconstruct R_αβ = ⅔kδ_αβ − 2ν_t S_αβ (OpenFOAM: `postProcess -func 'turbulenceFields(R)'`).
- In 2-D S_zz = 0 → every EVM gives ⟨w′²⟩ = ⅔k exactly (forced isotropy). DNS has ⟨w′²⟩ separately → shows EVMs can't capture normal-stress anisotropy; RSM can. Candidate extra slide/appendix: normal stresses.

## Conclusions
- Slide is short statements; the detail is spoken. Only keep a turbulence bullet if the results actually show it (don't over-conclude):
  - Stagnation: linear ν_t gives P_k = 4ν_t a² ≥ 0 → k overproduced (check k at x/B ≈ 0–1 vs DNS; SST limiter effect).
  - Wall functions: u* = C_μ^{1/4}k^{1/2} ≠ 0 where τ_w = 0 → wrong C_f near stagnation.
  - In 2-D every EVM gives ⟨w′²⟩ = ⅔k → no anisotropy; DNS and EB-RSM show it.

## Mesh and y⁺ (+ appendix "Mesh Design")
- First cell sized for the worst case: DNS C_f,max → u_τ = U_b√(C_f,max/2) ≈ 0.117 → Δy₁ = ν/u_τ ≈ 0.0015B for y⁺ = 1.
- Δy₁ is the same along the wall; u_τ is lower everywhere else → y⁺ < 1 there (even lower in the top-wall recirculation).
- Caveat: uses the DNS C_f; a model that over-predicts C_f can push y⁺ slightly above 1 → checked a posteriori (yPlus).
- Knobs in blockMesh: cell count N + expansion ratio (last/first cell); growth per cell q = 1.065 in y, 1.009 in x (keep q ≲ 1.1–1.2).

## Appendix / report methods to write (collect as we go)
- C_f = τ_w/(½ρU_b²), τ_w = μ ∂⟨u_x⟩/∂y|wall; OpenFOAM wallShearStress gives τ_w/ρ → C_f = 2|τ_w/ρ| (U_b = 1). DNS uses signed C_f,x; C_f = 0 at stagnation.
- C_f,max + location tracked every iteration: wallShearStress (both walls) + fieldMinMax (magnitude, location) → postProcessing/CfMax.
- Residuals: OpenFOAM initial residual = normalised L1 norm over all cells, one per equation per iteration. residualControl stops when ALL fields below target in the same iteration. Targets p 5e-5, U/k/ω 2e-5 (just above the plateau; ~5 orders drop); plus C_f,max flat (4 digits by ~1500 its).
- Numerics: steady SIMPLE (consistent), linearUpwind for U, limitedLinear 1 for k/ω, Gauss linear corrected Laplacians (mesh orthogonal), relaxation 0.9.
- BCs case C: inlet fixedValue (DNS profile, TODO); outlet p = 0, U/k/ω inletOutlet; walls noSlip, k = 1e-10, omegaWallFunction (→ 6ν/(β₁y²) at y⁺<1), nutLowReWallFunction.
- Mesh: blockMesh 3 blocks, 76.8k cells, Δy₁ = 0.0015B, q_y = 1.065, q_x = 1.009, checkMesh OK (non-orth 0, max AR 256).
- Runs: 8 MPI ranks pinned to P-cores (0,2,…,14), scotch decomposition; cost logged per run in Simulations/run_log.csv.
- ν = 1/5700 (B = U_b = 1).
- Solver: steady simpleFoam with SIMPLEC (consistent yes). PISO/PIMPLE only if steady won't converge (oscillating residuals → unsteady mean flow → URANS + time average). Ours: 5 orders drop + flat C_f,max → steady justified.
- Schemes: ddt steadyState; grad Gauss linear; div(phi,U) bounded Gauss linearUpwind (2nd, upwind-biased); div(phi,k|omega) bounded Gauss limitedLinear 1 (2nd TVD, keeps k, ω > 0); laplacian Gauss linear corrected (non-orth corr = 0 here); dev stress Gauss linear; wallDist meshWave (SST F₁). All 2nd order → consistent with GCI.
- Inlet: timeVaryingMappedFixedValue from constant/boundaryData/inlet (128 DNS points ×2 z-layers so the planar triangulation works); generated by Scripts/Inlet_Profiles, copied into each case. Uniform inlet gave C_f,max 0.0208 vs DNS profile ~0.0264 → inlet profile matters (DNS 0.0275).
