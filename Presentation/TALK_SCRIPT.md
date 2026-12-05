# Talk Script: Results and Conclusions

Spoken script for slides 6–11 of `CFD_Project_AlAbed_Cote.pdf` (talk of 1 Dec 2026). Exported from the working doc; reference for the report.

## Time budget and terms

Slides 6 to 11 take about 7 min; the slide numbers follow the new order, with Instantaneous vs. Mean Flow moved up.

| Slide | Title | Time |
| --- | --- | --- |
| 6 | Point Quantities | ~45 s |
| 7 | Instantaneous vs. Mean Flow | ~45 s |
| 8 | Skin Friction Along the Wall | ~60 s |
| 9 | Turbulence Build-Up and Wall-Jet Decay | ~2.5 min |
| 10 | Reynolds-Stress Anisotropy | ~1.5 min |
| 11 | Conclusions | ~1.5 min |

Fixed terms:

- **Impingement:** where the slot jet hits the wall.
- **Wall jet:** the flow along the bottom wall. Never a bare "jet".
- **Shear layer above the wall jet:** where the eddies roll up and the mixing happens.
- **Wall layer:** made by no-slip; it carries the wall shear.
- **Mixing:** the Reynolds shear stress −⟨u′v′⟩.

## Slide 6: Point Quantities (~45 s)

"We compared the four models on two numbers: the peak wall shear and the reattachment length on the upper wall, each with its mesh uncertainty. The peak wall shear splits by wall treatment: resolving the wall catches it within 4 %, while wall functions miss it by more than half. The reattachment length holds the surprise: k–ε, the simplest model, lands within 9 % of the DNS, while SST overshoots by about 50 % with either wall treatment. On the same mesh, the RSM brings SST's +51 % down to +18 %, but at ten times the cost: 11 minutes against one. The mesh uncertainty is at most 1 %, so these differences come from the models. To see where they come from, let's first look at the flow itself."

## Slide 7: Instantaneous vs. Mean Flow (~45 s)

"These pictures show the whole flow at a glance, and the contrast between them says a lot: on top, the DNS at one instant; below it, the mean flow from the RSM. The slot jet comes down, hits the wall and turns into two wall jets, and under the top wall the flow recirculates. In the DNS, the wall jet breaks into eddies a few B from impingement, while the RANS mean is smooth. The vorticity shows where these eddies come from. In red is the shear layer from the edge of the slot jet, turned around the corner so that it now sits above the wall jet; this is where the eddies roll up and the mixing happens. In blue is the wall layer made by no-slip, which carries the wall shear. RANS sees only the mean, so all of this mixing must come from the model. We test that first at the wall, then in the shear layer."

## Slide 8: Skin Friction Along the Wall (~60 s)

"This is the wall layer we just saw, now as the wall shear along the impingement wall, right half. At the peak, near impingement, the resolved runs catch it at the right place, SST within 4 % and the RSM within 2 %, while the wall functions reach only a third of the DNS value there; their own peak is 55 % low and twice as far out. The reason is that wall functions assume a settled boundary layer, and near impingement the layer is brand new and accelerating, with zero wall shear at stagnation. After the peak, between x/B of 2 and 6, all runs follow the DNS decay within about 20 %, wall functions included. Further downstream the runs split: SST stays highest, k–ε lowest and the RSM in between, because C_f now follows how fast the wall jet still is. So near impingement the wall treatment decides, and downstream the turbulence model does, which brings us to why the wall jets keep different speeds."

## Slide 9: Turbulence Build-Up and Wall-Jet Decay (~2.5 min)

"This slide follows the wall jet along x, one value per station, and reads left to right as one chain. Mixing is the Reynolds shear stress, and it has two parts: how much each unit of turbulence mixes, in panel 1, and how much turbulence there is, in panel 2. Panel 3 shows what that does to the wall jet."

### Panel 1: Shear stress per unit energy (~55 s)

"In the shear layer above the wall jet that we saw earlier, eddies carry momentum up and out of the wall jet; turbulence is diffusion on steroids. Panel 1 is that mixing per unit of turbulent energy. Downstream, everyone, the DNS included, sits near 0.3, the equilibrium value from the course. Near impingement the DNS rises to almost 0.4. k–ε follows it, because nothing caps it, while SST is held at 0.31 by its limiter and the RSM barely rises. This matters, because the mixing near impingement is also what feeds the turbulence."

### Panel 2: Turbulence builds up (~45 s)

"The production of k is that same mixing times the velocity gradient, so the more a model mixes per unit of k, the faster k grows. The DNS peaks at x/B of 3. k–ε, which mixed most, reaches the same level, but only at x/B of 5. The RSM comes next, and SST, which mixed least, is the slowest: still rising at x/B of 8, at two-thirds of the DNS peak. Less turbulence early means less mixing to slow the wall jet."

### Panel 3: Wall jet slows down (~40 s)

"The peak velocity shows how fast the wall jet loses its momentum. Within the same wall treatment, k–ε slows the wall jet faster than SST with wall functions, 0.48 against 0.77 at x/B of 9, and the RSM slows it faster than SST wall-resolved, 0.77 against 0.83, with the DNS at 0.57. The same ranking carries to the reattachment length in the table: k–ε 9.1, RSM 11.8, SST 15, against about 10 for the DNS. Late turbulence, a fast wall jet, a long recirculation."

## Slide 10: Reynolds-Stress Anisotropy (~1.5 min)

"Panel 1 asked how much the turbulence mixes; this slide asks how its energy is split between the three directions. The shear feeds only the streamwise fluctuations, u′, and pressure then passes energy on to v′ and w′, so real turbulence is not the same in every direction. Isotropic turbulence would put two-thirds of k in each, the dashed line. In the shear layer above the wall jet, the DNS gives u′ about 0.9 to 1.0 of k, v′ about 0.5 and w′ about 0.55 to 0.6, clearly not isotropic. The three eddy-viscosity models all sit on two-thirds: Boussinesq has one ν_t for every direction, and like diffusion it has no preferred direction. The RSM is the only one that splits the energy, and in the right order, but it keeps a bit too much in u′ and too little in v′, 0.4 against 0.5. That matters, because v′ is what drives the shear stress, which is why the RSM barely rose in panel 1. And v′ is the fluctuation that carries momentum, and in the applications heat, across the layer toward the wall."

## Slide 11: Conclusions (~1.5 min)

*The thread to stress: the models are calibrated on settled flow, and impingement is not settled. Points 1 and 2 are that one idea, at the wall and in the shear layer.*

### Turbulence (~45 s)

"Back to the three features we started with: stagnation, wall jet and recirculation. First, near impingement the wall treatment decides: wall functions assume a settled boundary layer, but there the layer is new and accelerating, so they miss the peak wall shear by half, and only once the flow settles downstream do all models recover the DNS. Second, the same assumption shows up in the shear layer: the models are tuned to the settled value of about 0.3, while near impingement the DNS mixes more. With less mixing the turbulence comes late, the wall jet stays fast and the recirculation grows long, up to +51 % for SST. Third, only the RSM splits the energy by direction, while eddy viscosity puts two-thirds of k in each; its remaining error, too little v′, is also what limits its mixing."

### CFD practice (~30 s)

"Three lessons on practice. One good number can hide a wrong model: k–ε gets the reattachment within 9 %, because nothing caps its mixing, yet its wall functions halve the peak wall shear. The recirculation converges last: our residuals were flat while x_R was still moving by 2 %, so we stopped on x_R, not on residuals. And the better reattachment costs ten times more: 11 minutes for the RSM against one for SST, plus solver changes to make it converge."

### Punch (~10 s)

"So, which RANS model for an impinging jet? Resolve the wall: SST already captures the peak wall shear. If you need the recirculation, the RSM brings it closer, +18 % instead of +51 %, at ten times the cost."

## Backup answers for questions

| Question | Short answer |
| --- | --- |
| Where is panel 1 read? | At the strongest Reynolds shear stress across the channel, in the shear layer above the wall jet. Face points of a sample line, values interpolated from the cells. |
| Is it negative? | Yes: the velocity drops above the wall-jet peak, so −⟨u′v′⟩ < 0. We plot the magnitude. |
| Where does 0.3 come from? | Bradshaw's measured equilibrium value. In k–ε, equilibrium gives √C_μ = √0.09 = 0.3; SST uses it as a₁ = 0.31. |
| Why does k–ε rise in panel 1? | Its ratio is √(C_μ P/ε), with no cap; when production outruns dissipation it rises. It also overshoots at x/B = 5 to 6. |
| Why does the RSM barely rise, with no limiter? | It limits itself: too little v′ (0.4 of k against 0.5), and v′ drives the shear stress. Anisotropy slide, middle row. |
| Does the limiter cause the late turbulence? | Not shown: the RSM is late too. |
| Why do A and C differ near the wall jet peak? | The wall-function mesh smears the near-wall velocity peak; compare only within the same wall treatment. |
| k–ε mixes more than the DNS at x/B = 2 to 4 but builds k later. Why? | It starts with less k at x/B = 1 (1.7 against 2.4), and dissipation matters too. |
| Why are the eddy-viscosity models at exactly two-thirds? | Boussinesq normal stresses are two-thirds k minus 2ν_t times the normal strain; that strain is small in this thin wall jet. u′ and v′ mirror each other by continuity; w′ has no strain term in 2-D. |
| The DNS plateau in C_f at x/B ≈ 3 to 5? | 3-D streamwise vortices, which 2-D RANS cannot have. |
| Over-production at stagnation? | We cannot show it: there is no DNS on the axis, and at x/B = 1 all models are close to or below the DNS. |
