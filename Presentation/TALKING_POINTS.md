# Talking points log

Running log of what to SAY (not on the slides). Add as we go; summarize into the script at the end.
Slide numbers refer to the frame numbers shown on the slides.

## 1 · Impinging Jets in Engineering
- Applications: cooling (gas-turbine blades, liquid-metal reactors, electronics), materials processing (glass tempering, steel strip cooling), surface treatment (air knives, drying).
- Why used: very high, localized heat transfer and wall shear where the jet hits. Thin boundary layer at stagnation.
- The DNS paper's motivation: liquid-metal cooling of Gen-IV reactors (SESAME project).
- Profiles in the figure are real DNS data (to scale), not sketches.
- Storyline (2026-12-01): the three flow features (stagnation, wall jet, recirculation) run through the whole talk as the physics thread: introduced on slide 1b, each results slide answers one, conclusions return to them.
- Why high wall shear: the jet must stop and turn; stagnation pressure pushes the fluid out along the wall, it re-accelerates to ~U_b → thin accelerating boundary layer → steep ∂u/∂y. DNS C_f,max 0.0275 at x/B ≈ 0.87 vs ~0.008 for the incoming channel (Re_τ = 181.5): ~3.4×. τ_w = 0 on the axis (flow stopped); peak just beside it.
- Why high heat transfer: fresh (cold) jet fluid is delivered straight to the wall; the thermal layer at stagnation is as thin as it gets and does not grow → steep temperature gradient. Subtle: heat transfer peaks at/near stagnation where τ_w = 0 → not shear-driven there; downstream in the wall jet heat transfer and shear follow each other (Reynolds analogy). DNS wall heat flux available (Wall_flux_Pr1.txt) if we want to show it.
- Recirculation: the wall jet entrains fluid from above; the top plate (slot wall) confines the space so the entrained fluid can't be replaced from outside → it flows back under the top wall → closed bubble, reattaches at x_R ≈ 10B (DNS). Size set by the shear layer between wall jet and bubble (more turbulent → more mixing → closes sooner).
- Applications are NOT split by feature: every application has all three at once (a blade has a stagnation hot spot, a wall jet and recirculation). Applications table stays by type (cooling / materials / surface treatment); the features are the physics thread (slide 1b and results).
- One line: "The jet turns sharply at the wall: a thin, accelerating boundary layer gives high wall shear, and fresh jet fluid at the wall gives high heat transfer."

## 2 · Stagnation, Wall Jet and Recirculation
- Stagnation: plane strain U = ax, V = −ay → S = diag(a, −a), Ω = 0. Irrotational normal strain, no shear.
  - Exact P_k = a(⟨v′²⟩ − ⟨u′²⟩) can be either sign; linear EVM gives 2ν_t S_αβS_αβ = 4ν_t a² ≥ 0 → can only add k (Lecture 8b, slides 7–8).
  - DO NOT claim over-production (textbook expectation, not what we see): no DNS on the axis, and at the closest DNS point (x/B = 1, y/B < 0.3) EVERY model under-predicts k: DNS 0.0165 | A k-ε 0.0145 (−12 %) | D 0.0131 (−21 %) | B 0.0081 | C 0.0084 (≈ −50 %).
  - What we can say: squeezed, not sheared → models calibrated on shear flows disagree on how much k is made there (k-ε ~3× SST on the axis); that k is carried into the wall jet and sets how fast the shear layer becomes turbulent → x_R. k-ε's always-positive production ends up helping it downstream (shortest x_R).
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

## Mesh and y⁺ (main slide removed 2026-11-28: y⁺_max is in the grid-independence table; design in appendix "Mesh Design")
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

## First results, case C (SST WR, medium mesh) — preliminary, check after grid study
- C_f,max 0.02650 vs DNS 0.02755 (−3.8%), x_peak 0.853 vs 0.868. Inlet ε from Lee & Moser DNS dissipation, ω = ε/(β*k). DNS-inlet vs uniform inlet: 0.0264 vs 0.0208 → inlet profile matters.
- Misses the DNS C_f plateau at x/B ≈ 3–5 (3-D streamwise vortices, impossible in 2-D RANS); decays too slowly downstream.
- x_R ≈ 15.1 vs DNS ≈ 10 (+51%; was 15.4 before C was run until x_R stopped changing). Small corner bubble at top wall x/B ≈ 0.6–1.6 (also in DNS Fig. 19).
- k at x/B = 1–3: SST gives LESS k than DNS in the jet shear layer — opposite of the textbook stagnation-overproduction story. Possibly the SST production limiter (P_k ≤ 10β*kω). CHECK (compare with k–ε run A, look at P_k near stagnation) before claiming anything on slide 2.
- ⟨w′²⟩ = ⅔k forced by Boussinesq vs DNS anisotropy (normal_stresses.pdf).
- τ_w evaluated per wall face from the first-cell velocity: τ_w ≈ (ν+ν_t)_wall (u_P − 0)/y_P, y_P = Δy₁/2 ≈ 0.00075B; ν_t,wall = 0 (WR) → τ_w = ν u_P/y_P, accurate because y⁺ < 1 puts P in the viscous sublayer. WF cases (A, B): ν_t,wall from the log law instead. 640 bottom-wall faces; plotted 0 < x/B < 20 (DNS range), left half = symmetry check.
- Profiles slide, the "why" chain (case C, preliminary): too little k in the wall-jet/recirculation shear layer (x/B 3–7, ~half DNS) → weaker −⟨u′v′⟩ (less mixing) → wall jet stays fast too long (x/B 7–9) → C_f too high downstream and x_R too long (~15 vs 10). One cause explains three errors.
- Sign of −⟨u′v′⟩ ≈ ν_t ∂⟨u_x⟩/∂y: positive below the wall-jet velocity peak, negative above it (most of the channel) = momentum carried upward from the fast wall jet into the slow fluid.

## Figures TODO (after all runs)
- Build-up overlays: Plot_results.py writes cumulative versions (DNS+A, +B, +C, +D) for Cf_wall and profiles; beamer \includegraphics<n> on one slide, one click per case (fixed colours per letter).
- Profiles + anisotropy figures now use x/B = 1, 5, 9 (STATIONS in Plot_results.py); all 1..9 remain in Output/ for the appendix.
- Wall-jet velocity peak (max ⟨u_x⟩ near the wall), DNS vs C: height y/B 0.09→0.29 vs 0.08→0.17 (x/B 1→9); speed 0.99→0.57 vs 1.00→0.85. DNS jet spreads and slows; C spreads less and stays fast = "too little mixing" in two numbers. Candidate simple plot: peak height & speed vs x/B for all cases.
- P_k = −⟨u′v′⟩ ∂⟨u_x⟩/∂y > 0 on both sides of the peak ((+)(+) below, (−)(−) above): energy mean flow → turbulence everywhere in the shear layer; only the stagnation normal-strain term can reverse it.
- User feedback: journal-style multi-panel profile plots are a weakness for a talk; need presentation-style figures that show the physical story (intuition first). Revisit once all cases are in.
- Anisotropy figure (R_αα/k, isotropic 2/3): EVM ⟨w′w′⟩/k = 2/3 exactly; ⟨u′u′⟩, ⟨v′v′⟩ = ⅔k ∓ 2ν_t ∂u_x/∂x — deviate only under normal strain (x/B ≈ 1, jet turning), and are mirror images (continuity: ∂u_x/∂x = −∂u_y/∂y). In the wall-jet shear (x/B ≥ 3) EVM → isotropic, while DNS has ⟨u′u′⟩/k ≈ 1, ⟨v′v′⟩/k ≈ 0.5: real shear turbulence prefers the streamwise direction; EVM can only get anisotropy from normal strain. EB-RSM (D) should leave the 2/3 line.

## Grid independence (case C) — done 2026-11-28
- 3 meshes, r = 1.5 in x and y, same grading (systematic, all cells incl. first wall cell scale): 34k / 77k / 173k cells; y⁺max 0.73 / 0.49 / 0.33 (all < 1).
- Cf_max 0.02640 / 0.02650 / 0.02657: monotonic, p ≈ 0.93, GCI medium 1.0 %. x_peak 0.852–0.854, GCI 0.3 %. x_R 15.07 / 15.36 / 15.10: oscillatory → no Richardson; half-spread ±0.15 (±1 %) per Celik et al. 2008.
- Model error vs DNS (−4 % Cf_max, +55 % x_R) ≫ numerical uncertainty → differences are the model, not the mesh. Medium adopted (fine costs 4.8× time for <0.3 % change in Cf_max).
- Coarse k-residual plateau 3.4e-5 (> 2e-5 target), ran to 5000 its, but Cf_max constant to 6 digits after 1000 → converged in the QoI.
- GCI (Celik et al. 2008): h = N^(-1/2), observed order p from the three solutions (fixed-point iteration), Richardson-extrapolated value, GCI = 1.25|e|/(r^p − 1).

## Results: reattachment is set by how fast the shear layer becomes turbulent (2026-11-30, all four runs, medium meshes)
- One relation ties all models together: the faster k builds up in the shear layer, the more mixing, the sooner the bubble closes.
- Peak k across the channel at x/B = 3 vs x_R:  DNS 0.064 → 10 | A k-ε 0.048 → 9.1 | D EB-RSM 0.037 → 11.8 | C SST WR 0.031 → 15.1 | B SST WF 0.026 → 14.8. Same ordering for every case.
- Why k-ε builds k fastest: stagnation-point production. On the jet axis near the wall k-ε has k = 0.0138 vs SST 0.0050 on the same mesh (2.8×) and 0.0080 wall-resolved SST; all start from the same inlet k = 0.0027.
- Careful wording: no DNS data on the stagnation axis (profiles start at x/B = 1), so say "k-ε makes ~3× the stagnation k of SST", not "k-ε is wrong there". At x/B = 3-7 its k is actually close to the DNS.
- k-ε gets x_R right (-9 %) but C_f,max still -56 % (wall functions): one good number does not make a model right.
- Spoken line: "Reattachment is controlled by how fast the shear layer becomes turbulent."

## Results along x: turbulence build-up → jet speed (2026-12-01, preview Simulations/Post_Processing/Figures/along_x_preview.png)
- Three panels vs x/B = 1..9, one number per station: (1) |−⟨u′v′⟩|/k at the shear-stress peak, (2) peak k across the channel, (3) peak ⟨u_x⟩ (wall-jet speed).
- Why −⟨u′v′⟩ is "the mixing": above the jet's velocity peak, eddies moving up (v′ > 0) carry fast fluid up (u′ > 0 at the new height), eddies moving down carry slow fluid down → u′ and v′ correlated → ⟨u′v′⟩ ≠ 0 = net transport of streamwise momentum out of the fast jet into the slow fluid above. Appears as the Reynolds shear stress in the mean-momentum equation (−∂⟨u′v′⟩/∂y), so it is what slows the jet. Spoken line: "−⟨u′v′⟩ is how turbulence carries momentum out of the fast jet into the slow fluid above it."
- Tied to k: the same eddies carry the energy; in a shear layer |⟨u′v′⟩| ≈ 0.3 k (all runs and the DNS from x/B ≈ 5). DNS and k–ε go above (≈0.37–0.43) in the early shear layer x/B = 2–4; SST and RSM stay ≈0.31–0.33.
- DO NOT claim panel 1 proves the SST limiter: RSM (no limiter) also sits at ≈0.31. The limiter stays a likely explanation for SST's slow build-up (switch-off test not run).
- Panel 2: every model builds k too late; k–ε fastest (overshoots at x/B ≈ 5), RSM next, SST slowest (never reaches the DNS peak).
- Panel 3: up to x/B ≈ 3 the wall-resolved runs (C, D) match the DNS peak speed (they resolve the thin near-wall peak; WF runs with a 0.2B first cell start low, ~1.05 vs 1.13). Downstream: the later the k, the longer the jet stays fast. Compare within the same wall treatment (A vs B, D vs C).
- Spoken line: "The models build turbulence too late, and the later the turbulence, the longer the jet stays fast" → leads to x_R.

## C_f along the wall: discussion (2026-12-01)
- C_f×10³ at x/B = 0.87 | 3 | 5 | 8 | 14: DNS 27.6 11.2 9.1 4.2 1.5 | A 9.1 11.1 7.8 3.6 1.6 | B 9.1 11.7 9.6 6.6 2.4 | C 26.5 10.1 8.0 6.0 2.9 | D 28.1 9.2 6.8 4.7 1.4.
- Peak: only resolving the wall captures it (C −4 %, D +2 %, right place); WF runs have 1/3 of the DNS value at the DNS peak, own peak −55 % and twice as far from the axis.
- Why WF fail there ("no equilibrium log layer"): a wall function does not solve the near-wall flow, it assumes the log law u⁺ = (1/κ) ln y⁺ + B, read at the first cell to get τ_w. The log law holds only in a settled (equilibrium) boundary layer: production ≈ dissipation, shear stress ≈ constant ≈ τ_w, long development length, mild pressure gradient. Near stagnation: the layer is brand new (a fraction of B old), strongly accelerating (stagnation pressure pushes it), its turbulence comes from the jet not the wall shear, and at the stagnation point τ_w = 0 → u_τ = 0 → wall units y⁺, u⁺ break down. So the formula does not describe the flow and τ_w comes out wrong. Downstream (x/B ≳ 5) the wall jet has developed → closer to equilibrium → A follows the DNS reasonably.
  Spoken line: "Wall functions assume a settled boundary layer; near the jet the layer is brand new and accelerating, so the assumption fails."
- After the peak (x/B ≈ 2–6): every run follows the DNS decay within ~20 % (x/B = 3: 9.2–11.7 vs 11.2), wall functions included. The decay there is set by the jet momentum spreading along the wall, which all runs carry alike (same jet speed up to x/B ≈ 3, along-x panel 3). Small miss: the DNS plateau at x/B ≈ 3–5 comes from 3-D streamwise vortices, impossible in 2-D RANS.
- Downstream (x/B ≈ 8–14): runs split, and C_f follows the wall-jet speed: SST keeps the jet fast longest → highest C_f (C, B ≈ +40–60 % at x/B = 8); k–ε slows it fastest → lowest (slightly below DNS); D in between (+13 %). Within the same wall treatment: B > A, C > D ✓. Links to the along-x story (late turbulence → fast jet → high wall shear downstream).
- Punch candidate: "Near impingement, the wall treatment decides C_f; downstream, the turbulence model does." (say "impingement" for where the slot jet hits, "wall jet" for the flow along the bottom wall — never a bare "jet")

## Conclusions slide (2026-12-01): headline + grey hint on the slide, full sentence spoken
1. Near impingement, the wall treatment decides. — Wall functions assume a settled boundary layer; where the jet hits the wall it is new and accelerating. Where the flow settles again (downstream, after reattachment), all models recover the DNS.
2. Downstream, the turbulence build-up decides. — The models build shear-layer turbulence farther downstream than the DNS (peak k at x/B ≈ 5–8 instead of 3). Less mixing early keeps the wall jet fast and the recirculation long.
3. Only the RSM splits the energy by direction. — In 2-D every eddy-viscosity model gives ⅔k in each direction; the EB-RSM distributes it like the DNS (⟨u′u′⟩/k ≈ 1, ⟨v′v′⟩/k ≈ 0.4–0.5, ⟨w′w′⟩/k ≈ 0.56).
4. One good number can hide a wrong model. — k–ε gets the reattachment nearly right (−9 %) but misses the peak wall shear by half (−56 %).
5. The recirculation converges last. — Run C first stopped on residuals at 1150 iterations with x_R = 15.36; run to the end it settled at 15.07. Residuals had levelled off while x_R was still moving.
6. The better reattachment costs ten times more. — EB-RSM 11 min vs SST 1 min (medium mesh, 8 cores), and it needed R relaxation 0.25, Cstability 0, relTol 0.05 to converge.
Punch: "Resolve the wall: SST captures the peak wall shear; EB-RSM also brings the reattachment length closer to the DNS." (EB-RSM x_R +18 % vs SST +51 %: closer, not right.)
