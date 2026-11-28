# CFD project talk — working notes

Build: `latexmk -pdf CFD_Presentation_Ali_and_Anthony.tex` (in this folder).
Files: `slides_main.tex` (talk), `slides_appendix.tex`, `figures/{schematics,literature,results}`.
Macros: `\figplaceholder[w][h]{text}`, `\punch{...}`, `\runinfo{...}` (compute footnote), `\machine`, `\todo{...}` (red; must be zero before the talk).

## Storyline (10 min, ~14 main slides — trim to ~12 once results exist)
1. **Why it matters**: impinging jets put the peak wall load where the flow stops. DNS C_f,max = 0.0275 at x/B = 0.87.
2. **Why RANS struggles here** (Lecture 8b, slides 7–8): in plane strain the exact P_k = a(<v'^2> − <u'^2>) can take either sign, but the linear EVM gives 4 ν_t a² ≥ 0. Ries et al. (2018), Fig. 6b: measured P_k < 0 near the wall under the normal (90°) jet.
3. **Client question + QoI** (C_f,max, its location, x_R, profiles).
4. **What the DNS can and cannot settle.** No mean V, no axis data, so no DNS P_k. We *diagnose* production; we do not validate it.
5. **Model matrix**: A k–ε WF, B SST WF, C SST WR (+ optional RSM).
6–7. Domain/BCs; mesh and y⁺. Wall functions are marginal at Re_B = 5700: at y⁺ = 30 the first cell is 0.045B at the C_f peak and 0.14B at x/B = 10.
8–9. Convergence (residuals + C_f,max history); GCI on C_f,max.
10–11. Validation: C_f(x), profiles U and k.
12–13. Why: P_k / k fields near stagnation; anisotropy (DNS normal stresses vs what the EVM implies).
14–15. Cost vs accuracy; recommendation.

## Key messages (careful wording)
- "P_k ≥ 0 by construction" holds for linear EVM with ν_t ≥ 0. That is mathematics, not a finding.
- Do **not** claim the DNS shows P_k < 0 for T5700. We have no data for it. Ries is a round jet (Re, geometry differ) and serves as motivation only.
- In OpenFOAM v2412, SST already limits production: `Pk(G) = min(G, c1*betaStar*k*omega)`, c1 = 10, and ν_t uses the strain magnitude (checked in `kOmegaSSTBase.C`). Standard `kEpsilon` has no limiter. Any k–ε vs SST difference near stagnation may come from this patch, which is a *hypothesis to test*.
- The 2D steady mean flow is a modelling choice. The DNS has 3D streamwise vortices that cause the C_f plateau at x/B ≈ 4–5 (paper Sec. 5). RANS is not expected to reproduce that bump, and we will say so.
- Wall functions: τ_w → 0 at stagnation, so y⁺ → 0 there on any mesh. They are formally invalid there by construction.

## Data facts (T5700)
- Wall file: C_f, Nu over 0 < x/B < 20 (1060 pts); the values are flat beyond x/B ≈ 20.
- Profiles at x/B = 1..9, 192 pts each, y/B ∈ (0.002, 1.997): U, k, u'², v'², w'², −u'v'.
- Upper-wall reverse flow: min U/U_b = −0.32 at x/B = 5, −0.08 at x/B = 9. Reattachment x_R ≈ 10B (paper text, Sec. 5.1).
- Channel inflow: Re_τ = 181.5, in wall units.

## Can we extract more data from paper figures?
- Duponcheel Figs 20, 23 and 24 (C_f, U, k, stresses) are **already in the public files**. Digitizing them adds nothing.
- Figs 18/19 (mean streamlines) could give the upper-wall separation/reattachment points and the secondary bubble. Worth digitizing only if we use x_R as a QoI; the text already gives ≈ 10B.
- Ries Fig. 6b / 9b (production) and Secchi (round jet, H/D = 2) cover a different geometry. Use them as motivation or for qualitative comparison only, never as validation of our planar case.

## RSM (stretch)
v2412 has `LRR`, `SSG` (high-Re, use wall functions) and `EBRSM` (wall-resolved). Plan: once A–C are done, try SSG + WF on the medium WF mesh, then EBRSM on the WR mesh. Only RSM lets P_k change sign, so it is the one place where "is P_k < 0 near stagnation?" can even be asked. It is still not validated against DNS. Report it only if it converges, and present it as exploratory.

## Animation
The case is steady, so iteration history is pseudo-time. Options: (a) C_f(x) or the k field evolving over iterations, labelled "solver iterations" (fits the convergence slide); (b) a sweep through the three meshes; (c) the same contour across models A → B → C. Prefer (c) for the "why" slides and (a) as an optional extra.

## Compute tracking
Every run gets a row in `../cases/run_log.csv` (to be created): case, model, wall treatment, mesh, cells, cores, iterations, ExecutionTime, ClockTime, date. Machine: i9-12900K (8P+8E, 24 threads), 125 GB, Fedora 43, OpenFOAM v2412. Pin runs to the P-cores (`taskset`) with a fixed core count so timings are comparable.

## Open questions
- [x] Talk: Mon 30 Nov 2026; slides due Monday night.
- [x] **Full 2D domain**, x/B ∈ [−40, 40], no symmetry plane (decided 27 Nov). Matches the DNS; the solver is free to find an asymmetric solution. Report the left/right C_f,max difference as a check.
- [ ] Inlet ε/ω length-scale choice; run a sensitivity check.
- [ ] Targets (5 % / 10 %) carried over from the abstract: keep them or restate?
- [ ] Speaker split (draft: Ali 1–7, Anthony 8–15).
- [ ] Verify the bib entries marked VERIFY.
