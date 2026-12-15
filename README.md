# RANS of a Confined Planar Impinging Jet in OpenFOAM

**Ali I. Al Abed** · MECH 600 Computational Turbulence, McGill University, Fall 2026

![Graphical abstract: case, models, verification, validation against DNS, and recommendation](docs/graphical_abstract.png)

Four RANS models are compared against DNS for a confined planar slot jet
impinging on a wall (Re_B = 5700, H/B = 2; DNS of Duponcheel & Bartosiewicz,
2021). The flow combines a stagnation point, a wall jet and a recirculation
under the top wall, which makes it a hard test for turbulence models.

| Case | Model | Wall treatment |
|---|---|---|
| A | k–ε | wall functions (Spalding) |
| B | k–ω SST | wall functions (Spalding) |
| C | k–ω SST | wall-resolved |
| D | elliptic-blending RSM | wall-resolved |

**Key findings** (mesh uncertainty from three-grid GCI is at most 1 %):

- **Peak wall shear:** resolving the wall captures it within 4 % (SST) and 2 % (RSM);
  wall functions miss it by more than half, because the boundary layer near
  impingement is new and accelerating, not the settled layer they assume.
- **Reattachment length:** SST overshoots by about 50 % with either wall treatment;
  the RSM brings this down to +18 %, at about ten times the cost.
- **k–ε's close reattachment (−9 %) is partly fortuitous:** at impingement it
  produces much more turbulent energy than SST (the stagnation-point anomaly),
  and nothing caps its mixing, so the turbulence builds up early and shortens the
  recirculation. With wall functions it still misses the peak wall shear by more
  than half: one good number can hide a wrong model.
- **Why:** the models are calibrated on equilibrium turbulence. Near impingement
  the DNS mixes more per unit of turbulent energy, so with less mixing the
  turbulence builds up late, the wall jet stays fast and the recirculation grows long.

The full analysis is in the [report](Documents/Report/CFD_Project_Report_AlAbed_Cote.pdf).

This repository holds the OpenFOAM v2412 setups and scripts needed to run the
four cases, repeat the mesh studies, and process the results. Simulation
results are not stored; they are regenerated with the workflow below.

## Scope and limitations

This is a course project, not a peer-reviewed study. The results hold for the
case simulated: 2-D steady RANS of one confined planar jet at one Reynolds
number (Re_B = 5700) and one nozzle-to-plate distance (H/B = 2), validated
against a single DNS. Other Reynolds numbers, geometries, 3-D or unsteady
effects, and heat transfer were not tested, so the model ranking should be
read as evidence for this configuration rather than a general recommendation.

## What is here

| Path | Purpose |
|---|---|
| `Simulations/Cases/` | A: k-epsilon with wall functions; B: SST with wall functions; C: wall-resolved SST; D: wall-resolved EB-RSM. |
| `Simulations/Mesh_Independence_Study/` | Three refinement levels per model and GCI analysis. |
| `Simulations/Post_Processing/` | DNS/RANS extraction, comparison plots, and ParaView settings. |
| `Simulations/Scripts/` | Inlet-profile generation and convergence plots. |
| `Documents/Report/` | Final report (PDF). |
| `docs/` | Graphical abstract image used in this README. |
| `LICENSE` | MIT License for the code and case setups. |

Required initial fields and mapped inlet data are already in the cases.
Computed time directories, processor folders, generated meshes, logs, sampled
RANS results, extracted CSVs, and analysis plots must be produced by running
the workflow below.

## Requirements

Load **OpenFOAM v2412** and its MPI environment. For analysis, use Python 3,
NumPy 2.0 or newer, and Matplotlib (`requirements.txt`). ParaView is needed
for field visualization.

## Getting the DNS data

The reference DNS is not stored here. Download
`DNS_planar_impinging_jet_2018-06-20.tar.gz` from the
[UCLouvain Dataverse](https://doi.org/10.14428/DVN/YXOGEC) (M. Duponcheel, CC BY-SA) and extract it.
From its `jet_turbulent_Re5700_AR2/` folder, copy:

- `Velocity_profiles.txt` and `Wall_flux_Pr1.txt` into
  `Simulations/Post_Processing/Data/DNS/`, for the DNS comparison plots;
- `Channel_profiles.txt` into `Simulations/Scripts/Inlet_Profiles/`, only if
  you want to regenerate the inlet profiles.

```bash
tar -xzf DNS_planar_impinging_jet_2018-06-20.tar.gz
D=database_2018-06-20/jet_turbulent_Re5700_AR2
mkdir -p Simulations/Post_Processing/Data/DNS
cp $D/Velocity_profiles.txt $D/Wall_flux_Pr1.txt Simulations/Post_Processing/Data/DNS/
cp $D/Channel_profiles.txt Simulations/Scripts/Inlet_Profiles/
```

Adjust `D` to wherever the archive extracts. The cases run without the
download, because the inlet profiles derived from the DNS are already in each
case's `constant/boundaryData/`.

## Example: run Case C and compare it with DNS

### 1. Run the case

From this package's root:

```bash
cd Simulations/Cases/C_SST_WR
bash Allrun 4
cd ../../..
```

`4` selects four MPI processes. Use a suitable positive core count for your
computer; omitting the argument uses eight. `Allrun` updates
`system/decomposeParDict` to match and launches MPI without workstation-specific
CPU binding. The same command works in every selected and mesh-study case.

`Allrun` builds the mesh, solves, reconstructs fields, and generates samples
in the case's `postProcessing/` folder. Check the command logs, residuals, wall
friction, and reattachment before accepting convergence. Use a fresh case copy
for an independent run; the script does not clean old outputs.

### 2. Copy the samples into the analysis folder

From the package root, after the run has finished:

```bash
mkdir -p Simulations/Post_Processing/Data/C_SST_WR
cp -r Simulations/Cases/C_SST_WR/postProcessing/sampleLines Simulations/Post_Processing/Data/C_SST_WR/
cp -r Simulations/Cases/C_SST_WR/postProcessing/sampleWalls Simulations/Post_Processing/Data/C_SST_WR/
```

Keep the time folders inside both sampling folders. Use complete samples
from the same run. Repeat for other case names to include them in the comparison.

### 3. Extract and plot

```bash
cd Simulations/Post_Processing
python3 Extract_DNS_results.py
python3 Extract_RANS_results.py
python3 Plot_results.py
cd ../..
```

The DNS inputs must first be copied into `Data/DNS/` (see
[Getting the DNS data](#getting-the-dns-data)). The extractors produce `Output/<case>/` CSV files; the plotter produces
comparison PDFs and `point_quantities.txt` in `Figures/`. No RANS results can
be extracted before case samples have been generated and copied.

## Mesh-independence study

Run `bash Allrun 4` inside the chosen model's `Coarse`, `Medium`, and `Fine`
folders under `Simulations/Mesh_Independence_Study/Cases/`. From each run's
`postProcessing/`, copy `sampleWalls` and `yPlus` into
`Simulations/Mesh_Independence_Study/Data/<model>/<level>/`.

Then, from the package root:

```bash
cd Simulations/Mesh_Independence_Study
cp run_log.csv Data/run_log.csv
python3 GCI.py
cd ../..
```

All three levels must have samples and `yPlus` data. The run log is generated
by their `Allrun` scripts. `Output/` receives the mesh summaries and GCI tables.

## Other tools and documents

- **Convergence plots:** copy a case's `solverInfo...`, `CfMax`, and `sampleWalls`
  folders from its `postProcessing/` into `Simulations/Scripts/Convergence/Data/<case>/`.
  From `Convergence/`, run `python3 Plot_convergence.py <case>`.
- **Inlet profiles:** required inputs are already provided. To regenerate them,
  follow `Simulations/Scripts/Inlet_Profiles/README.md`.
- **ParaView:** remap the state file's saved paths to your generated Case D fields.
- **Report:** `Documents/Report/CFD_Project_Report_AlAbed_Cote.pdf` is the final report.

Folder READMEs give further details. Analysis scripts are the original tested
versions; only `Allrun` launch settings were adapted for the core-count argument.

## References

- M. Duponcheel, Y. Bartosiewicz, *Direct numerical simulation of turbulent heat
  transfer at low Prandtl numbers in planar impinging jets*, Int. J. Heat Mass
  Transfer 173 (2021) 121179. [doi:10.1016/j.ijheatmasstransfer.2021.121179](https://doi.org/10.1016/j.ijheatmasstransfer.2021.121179)
- M. Duponcheel, *DNS of low-Prandtl turbulent heat transfer in planar impinging
  jets* (dataset), Université catholique de Louvain. [doi:10.14428/DVN/YXOGEC](https://doi.org/10.14428/DVN/YXOGEC)
- M. Lee, R. D. Moser, *Direct numerical simulation of turbulent channel flow up
  to Re_τ ≈ 5200*, J. Fluid Mech. 774 (2015) 395–415. [doi:10.1017/jfm.2015.268](https://doi.org/10.1017/jfm.2015.268)
  Used for the inlet dissipation profile.

The remaining model and method references are listed in the report.

## License

The case setups and scripts are under the [MIT License](LICENSE): you may reuse
and adapt them with credit. The report PDF and graphical abstract are shared to
be read and cited, not covered by that license. Third-party data keep their own
terms: the Lee & Moser profile file comes from their public channel database,
and the DNS of Duponcheel & Bartosiewicz is CC BY-SA (see References).
