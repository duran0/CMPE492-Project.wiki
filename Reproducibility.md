# Reproducibility

This page provides **step-by-step instructions** to reproduce the simulations and metrics used in the CMPE 492 project. The goal is that any technically competent reader with COMSOL access can regenerate the core outputs without needing extra clarification.

If reproduction fails, open a GitHub issue and include:
- COMSOL version
- Solver log (or screenshot)
- The step at which the failure occurred

---

## 1. Software Requirements

### Required
- **COMSOL Multiphysics**
- **Physics Module:** Transport of Diluted Species (TDS)

### Optional (Post-processing)
- Python 3.x  
- NumPy  
- Matplotlib  

No proprietary toolboxes beyond COMSOL are required.

---

## 2. Repository Structure

Relevant directories:

    comsol/        # COMSOL .mph files
    analysis/      # Post-processing scripts
    data/          # Exported CSV results
    docs/          # GitHub Pages
    wiki/          # Wiki markdown pages

Ensure the repository is cloned locally before proceeding.

---

## 3. Opening the Baseline Model

1. Launch **COMSOL Multiphysics**
2. Open the baseline model file (example path):

       comsol/baseline_transport_model.mph

3. Verify the model loads **without missing physics interfaces** or module errors.

Note:
- Keep the baseline model tagged as `v1.0` (or equivalent) so results remain traceable.

---

## 4. Geometry Verification

Confirm the geometry matches the intended compartmental structure:

- **Outer domain:** Cortex  
- **Inner domain:** Medulla  
- **Inlet boundary:** Antigen inflow boundary  
- **Other boundaries:** No-flux (insulating)  

No geometry edits are required for baseline reproduction.

---

## 5. Physics Setup Check (TDS)

### 5.1 Governing Equation
Ensure Transport of Diluted Species is configured as diffusion-only:

- No convection term enabled
- No reaction term enabled
- Initial condition is zero concentration

Initial condition:

- c(t = 0) = 0

### 5.2 Diffusivity Assignment (Heterogeneous Domains)
Confirm domain-specific diffusivities:

- Cortex domain uses: `D_cortex`
- Medulla domain uses: `D_medulla`

Both should be defined as parameters (Global Definitions → Parameters) or equivalent.

---

## 6. Boundary Conditions

### 6.1 Inlet Boundary (Concentration)
Set inlet to a fixed concentration:

- Type: Concentration (Dirichlet)
- Value: `c0` (inlet concentration parameter)

### 6.2 Remaining Boundaries (No Flux)
Set all non-inlet boundaries to:

- Type: No Flux (Neumann)

This prevents artificial mass loss and keeps transport interpretation clean.

---

## 7. Study Configuration

### 7.1 Study Type
- Study: **Time Dependent**

### 7.2 Time Range
Use a horizon long enough to capture delayed medulla exposure. Typical:

- Start: 0 s  
- End: 6000 s  

Time stepping:
- Automatic time stepping is acceptable for baseline.
- If sweeps become unstable, enforce smaller maximum step (see Section 13).

---

## 8. Parametric Sweep (Diffusivity Ratio)

### 8.1 Ratio Definition
Define the diffusivity ratio:

- r = D_medulla / D_cortex

### 8.2 Sweep Range
Sweep r over:

- r ∈ [0.1, 1]

Implementation options (pick one and document it in the issue/report):
- Option A: Sweep `D_medulla` while keeping `D_cortex` constant
- Option B: Sweep `r` and define `D_medulla = r * D_cortex`

Recommendation:
- Option B is cleaner and reduces parameter bookkeeping errors.

---

## 9. Running the Simulation

1. Select the Time Dependent study
2. Click **Compute**
3. Confirm all parameter sweep points (if enabled) finish successfully
4. Save the model after successful runs to preserve solver state

Practical checks:
- If computation time explodes, your mesh or tolerances are too aggressive.
- If results look “too flat,” you likely mis-assigned the inlet boundary or initial condition.

---

## 10. Result Extraction (Minimum Required Outputs)

### 10.1 Volume-Averaged Concentration (Cortex vs Medulla)
Compute volume-averaged concentration separately for each compartment.

In COMSOL, use:
- Results → Derived Values → Volume Average
- Selection: Cortex domain
- Selection: Medulla domain

Export both time series to CSV.

Suggested output naming:
- `data/cortex_avg_conc.csv`
- `data/medulla_avg_conc.csv`

### 10.2 Time-to-Threshold Metric (Recommended)
Define a threshold concentration as a fraction of inlet concentration:

- c_th = α * c0, where α is typically 0.5 (or report your chosen α)

Compute:
- t_cortex = first time cortex average reaches c_th
- t_medulla = first time medulla average reaches c_th

Define uptake delay:
- Δt = t_medulla − t_cortex

This metric is robust and easy to compare across parameter sweeps.

---

## 11. Post-Processing

### 11.1 Inside COMSOL (Quick Figures)
Recommended plots:
- Time series of volume-averaged concentration (cortex and medulla on same axes)
- Concentration slices / isosurfaces at selected times
- Diffusive flux magnitude or streamlines (if used)

Export images for the report or GitHub Pages.

### 11.2 External (Optional)
If you use `analysis/` scripts:
- Load exported CSV files
- Regenerate plots consistently (same labels, units, axis limits)
- Save final figures under `analysis/figures/`

---

## 12. Validation Checklist (Sanity Checks)

Before trusting results, verify:

- Cortex concentration rises earlier than medulla
- Medulla uptake delay increases as r decreases
- At r ≈ 1, cortex and medulla time profiles become more similar
- No negative concentrations appear
- Mass behavior is qualitatively consistent with boundary conditions

If any check fails, do not “hand-wave” it. Treat it as a bug.

---

## 13. Known Failure Modes and Fixes

| Symptom | Likely Cause | Fix |
|---|---|---|
| Solver divergence during sweep | Time step too large / mesh too fine | Reduce max time step; coarsen mesh; relax tolerances |
| Flat concentration curves | Inlet BC not applied / wrong selection | Re-check inlet boundary selection and value `c0` |
| No cortex vs medulla difference | D values equal or mis-assigned | Verify domain selections and D assignments |
| Extremely slow runtime | Overly fine mesh or output overload | Reduce mesh resolution; reduce plot sampling; export fewer times |
| Strange oscillations | Aggressive time stepping | Cap max step; switch to stricter stepping |

---

## 14. Versioning and Traceability

Maintain traceability by tagging major states:

- `v1.0` — baseline transport model reproducible
- `v1.1` — heterogeneity sweep enabled (example)
- `v1.2` — output metrics standardized (example)

Every change affecting results must be linked to:
- a GitHub issue
- a milestone
- and a brief note of what changed and why

---

## 15. Reproducibility Statement

All results in this project are generated from the models and procedures documented above.  
No hidden parameters or undocumented post-processing steps are used.

