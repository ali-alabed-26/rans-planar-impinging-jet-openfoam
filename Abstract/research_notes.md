# Agreed model matrix — latest decision

The required comparison is now standard k–epsilon with wall functions, k–omega SST with wall functions, and wall-resolved k–omega SST. This supersedes all SST/RSM proposals below. RSM is outside the committed scope. Both selected model families use linear eddy-viscosity closure; the study diagnoses the shared production restriction rather than promising to overcome it. Model and wall-treatment effects are compared through the wall-function pair and the SST pair respectively. Near-wall meshes must match each treatment, and observed differences must be considered alongside discretization uncertainty. Wall-function suitability is especially limited near stagnation, where local shear vanishes. The abstract has been updated and compiled as one page.

# Current direction — revised after discussion

The abstract now adopts the **confined planar T5700 case** of Duponcheel & Bartosiewicz (2021), Re_B=5700, H/B=2. This supersedes the round-jet recommendation in the initial assessment below. The study is hydrodynamic only, using a Cartesian two-dimensional mean-flow RANS setup. Thermal applications motivate the opening; no thermal predictions are proposed.

## Evidence guiding the rewrite

- Duponcheel Section 3/Table 1: full slot width B, bulk inlet velocity U_b, upper/lower plates, lateral extent L/B=80 (outlets at x/B=±40), periodic DNS spanwise direction. A 2D mean calculation does not claim two-dimensional instantaneous turbulence.
- Their conclusion, preprint pp. 40–41, explicitly favors T5700 (inlet Re_tau≈181) over T4000 (≈133) for RANS calibration because several models struggle with the lower-Re inlet.
- Sections 5.1–5.2 and Figures 18–24 provide mean flow, wall friction and turbulence comparisons. Public profiles contain U, k, three normal stresses and the in-plane shear stress at x/B=1,...,9. The wall file includes Cf. These already support substantial validation.
- Missing for the production analysis: mean V and velocity/stress statistics at and near x/B=0, preferably on a dense common grid or with mean gradients/direct P_k. The paper does not establish negative total production for T5700; this remains a question for the authors.
- Ries Section 5.2/Figure 9 directly supports negative-production motivation, but its DNS geometry is inclined. It is not the planar validation source.
- Bopp and Secchi concern round jets; Cooper is also a round-jet benchmark; Basara develops a specialized hybrid closure. Retain these for later discussion, not as matched planar validation or promised model implementations.
- Lecture8b slides 7–8 derive the nonnegative-production restriction for positive-viscosity linear closures. RSM permits negative production but does not guarantee improvement. A model comparison cannot isolate production error as the sole cause of wall-shear error.

## Abstract choices

Opening: applications → strain/anisotropy → closure restriction → study question. Then matched case, model/wall-treatment comparison and verification, followed by validation and engineering outcome. Two citations serve distinct roles. Missing-data logistics stay outside the abstract, apart from a brief qualification on production reference statistics. Proposed 5% discretization and 10% validation targets for peak Cf remain project goals, not achieved results. Exact differential RSM and compatible wall treatments remain to be checked against the available OpenFOAM version.

The current abstract PDF was compiled and visually checked as one letter-size page, with 11 pt body text and one-inch margins.

---

# Initial assessment (historical; case recommendation superseded above)

# Working assessment — 29 October 2026

The abstract is a proposal, not a claim that simulations or validation have been completed. The geometry and numerical targets are provisional choices for discussion. Both authors are included as supplied. The PDF uses letter paper, 11 pt text and one-inch margins, with the restrained red accent used in Ali's assignments. The project report template was reviewed; its separate title page and report sections are unnecessary for this one-page deliverable.

## Scientific argument and writing structure

Use five steps: physical phenomenon → precise closure restriction → affordable matched case → verification and comparison → validation evidence and intended recommendation. Write in future tense. State what will be measured, not an expected victory for a model.

Define R_ij = <u_i' u_j'> and production per unit mass P_k = -R_ij ∂U_i/∂x_j. Negative P_k returns fluctuation energy to the mean locally. This is distinct from LES subgrid-to-resolved backscatter and from a negative contribution to one component of production. It also differs from pressure–strain redistribution between stress components, whose trace is zero.

For incompressible linear Boussinesq closure with nonnegative turbulent viscosity, P_k = 2 nu_t S_ij S_ij >= 0. The restriction applies to that closure class, not every RANS model. A differential Reynolds-stress model permits negative production but does not guarantee the right stresses, pressure–strain response or production. Stagnation-point overproduction is related, but excessive positive production alone does not demonstrate a missed negative-production region.

Lecture8b_EVM_vs_RSM, slides 7–8, directly derives this argument; Lecture8_ReyStress covers stress transport and redistribution, and Lecture8c_Realizability explains stress constraints. Earlier RANS/two-equation/wall-treatment lectures supply the baseline theory. Lecture9a/b distinguishes LES energy exchange from the present mean/fluctuation exchange. Assignment 3's normal-stress and production analyses offer a useful precedent: validate stresses and energy transfer as well as mean velocity.

## Evidence reviewed

| Source | Role and limitation |
|---|---|
| Ries et al. (2018), Fluids 3, 5, https://doi.org/10.3390/fluids3010005 | Strong direct motivation: negative production near stagnation. DNS is for the inclined 45-degree case; normal impingement is included experimentally. Do not describe it as normal-jet DNS or mix its conditions into the round-jet validation. |
| Secchi, Gatti & Frohnapfel (2026), JFM 1042, A36, https://doi.org/10.1017/jfm.2026.11989 | Normal round jet, Re_D=5300 and H/D=2, fully developed pipe inflow and upper confinement. Useful proposed geometry and off-wall stress profiles. Does not by itself establish accessible numerical negative-production data for this case. |
| Bopp et al. (2026), European Journal of Mechanics/B Fluids 120, 204592, https://doi.org/10.1016/j.euromechflu.2026.204592 | Normal round jet at Re_D=10000; experiment, DNS and a sensitized scale-resolving RANS–RSM. Valuable stress/anisotropy context and alternative author contact. Its model is not equivalent to an ordinary steady OpenFOAM RSM. |
| Cooper et al., Int. J. Heat Mass Transfer 36, 2675–2684 | Published in **1993**, although the local filename says 1992 (received in 1992). Classic round-jet mean/stress benchmark, Re=23000 and 70000. Different operating conditions; not a second validation dataset for the Re=5300 case. |
| Basara & Jakirlic (2003), A new hybrid turbulence modelling strategy for industrial CFD | Background stress/strain coupling strategy. Do not promise implementation of a new hybrid closure within this project. |

## Downloaded data audit

**Secchi–Magagnato round-jet archive:** metadata identifies Secchi & Magagnato (2023), DOI https://doi.org/10.35097/1279 (production year 2021). Local folder attribution alone is incomplete. Contains Re=5300 and 10000, multiple passive-scalar Prandtl numbers, jet CSVs and pipe profiles. The unpacked `data` and `impjet/data` trees overlap; they are not independent sources. Each inspected jet CSV is explicitly described as statistics along the impingement plate. The Re=5300, Pr=1 file has 1000 points: Points:0 spans 0–5.994, Points:1=Points:2=0, and uu is identically zero. Columns include wall mean gradients and pressure, useful for wall-loading assessment after confirming units and normalization. They do not give the off-wall production field. Never infer absence of back-transfer from zero stresses at a no-slip wall.

**Duponcheel–Bartosiewicz planar-jet archive:** turbulent-inlet Re=4000 and 5700 and laminar-inlet Re=4000 cases at AR2. Velocity files give y/B, mean u/U, k/U², three normal stresses and -<u'v'>/U² at x/B=1 through 9. The inspected profile file supplies neither mean v nor the complete mean gradient tensor, and no stagnation-axis profile. Channel profiles help specify turbulent inflow. Wall-flux and temperature files concern thermal validation. This is a useful planar-flow alternative, but the current exports cannot establish total P_k near stagnation. Do not substitute -<u'v'>∂U/∂y for full production in an impinging flow, where normal stresses matter.

**Recommendation:** pursue the Secchi round-jet family first, using one exactly matched case for geometry, inflow, wall loading and off-wall turbulence validation. Prefer Re=5300 for affordability, subject to confirmation of a measurable negative-production region. Do not assert that the 2023 archive and 2026 DNS are the same run; ask the authors. Re=10000 with Bopp-related data is an alternative if more complete data are available. Ries's inclined case has a stronger explicit production diagnosis but requires a larger 3D setup and different geometry. Do not start substantial meshing until the reference choice and instructor approval are settled.

## Data to request from authors (no message has been sent)

Ask for one internally consistent case, not data assembled across Reynolds numbers or geometries:

- Exact Re definition, H/D, confinement, domain boundaries, fluid properties and coordinate/normalization conventions.
- Inlet mean velocity, all available Reynolds stresses, k and dissipation or turbulence scales; pipe-profile interpretation.
- Off-wall mean U_i and all gradients, Reynolds stress components and preferably directly averaged P_k, on a meridional grid or dense profiles through the stagnation region and wall jet.
- Explicit confirmation of whether total P_k becomes negative in that case, its location, magnitude and sampling uncertainty.
- Radial wall pressure and shear, normalization, averaging duration and uncertainty; grid convergence information.
- Clarification of raw second moments versus fluctuation covariances, cylindrical versus Cartesian components, and whether the public archive matches the paper's run.

For an axisymmetric no-swirl mean flow, include the cylindrical hoop-strain term R_theta_theta U_r/r in production, with its regular axis limit. A planar formula would omit a physical contribution.

## Project constraints and scope

The seven requirements images specify OpenFOAM; at least two turbulence models; wall functions versus wall-resolved treatment; at least three systematically refined meshes; Richardson/GCI; convergence of residuals and quantities; validation discrepancy; computational cost; and a justified engineering recommendation. The abstract must identify geometry, conditions, quantity, targets and reference data. No CFD results are required. Case approval is through the abstract. The final report is at most five pages excluding title/references, 11 pt, letter, one-inch margins, no appendix.

The proposed SST/RSM pair tests the actual closure distinction. Exact RSM and compatible wall treatment must be selected after checking the installed OpenFOAM distribution. Axisymmetric steady RANS is an affordability assumption, not an assertion that instantaneous turbulence is axisymmetric. Check reference mean symmetry and confinement compatibility; use modest 3D if required. Check y+ away from the zero-shear stagnation point as well as near it. Wall functions may fail physically there even on a nominally compliant mesh.

The 5% numerical and 10% validation goals in the abstract are proposed project goals, not established uncertainty estimates or grading thresholds. Report signed/absolute normalized production errors near zero, rather than percentages of nearly zero values. For GCI, use a stable nonzero observable such as peak wall shear; assess zero-crossing positions separately.

## Build

From the project root:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=/tmp/cfd_abstract_build Abstract/abstract.tex
cp /tmp/cfd_abstract_build/abstract.pdf Abstract/abstract.pdf
```

Only the one-page PDF is intended as the abstract deliverable; this assessment stays separate.
