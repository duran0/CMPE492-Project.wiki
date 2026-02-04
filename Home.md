# CMPE 492 – Project Wiki

**Project:** In-body Antigen Detection via Antibodies on a Graphene Field-Effect Transistor (HER2–GFET)

**Student:** Duran Kaan Altın  
**Advisors:** Prof. Tuna Tuğcu, Prof. Kutlu Ülgen  
**Institution:** Boğaziçi University

---

## Welcome
This wiki is the **living technical knowledge base** for the CMPE 492 senior design project.  
It complements:
- **GitHub Pages** → public-facing research overview  
- **Final Report** → archival, graded document  


---

## Quick Navigation
- **Project Overview** – goals, scope, and success criteria  
- **Methodology** – modeling stages and assumptions  
- **Models (COMSOL)** – node-by-node setup, parameters, solver settings  
- **Electronics (GFET)** – equations, operating regimes, noise assumptions  
- **Analysis & Results** – metrics, plots, interpretation  
- **Reproducibility** – how to rerun all simulations  
- **Project Management** – milestones, issues, workflow  
- **References & Standards** – papers, datasets, standards  

---

## Project Overview
**Objective:**  
Develop a reproducible multiphysics simulation framework to study HER2 detection using a GFET biosensor and identify **transport-limited vs electronics-limited** sensing regimes.

**In Scope**
- Diffusion-driven transport modeling  
- Cortex / medulla heterogeneity  
- GFET signal transduction (ΔI_DS)  
- Sensitivity and bottleneck analysis  

**Out of Scope**
- Wet-lab experiments  
- Device fabrication  
- Antibody chemistry optimization  
- RF / antenna co-design  

---

## Methodology (At a Glance)
1. **Baseline Transport Model**  
   Diffusion-only transport in a lymph-node-inspired geometry  
2. **Heterogeneity Analysis**  
   Cortex vs medulla diffusivity and uptake delay  
3. **GFET Coupling**  
   Surface charge → carrier density → drain–source current shift  
4. **Sensitivity & Bottlenecks**  
   Parameter ranking and design insight extraction  

---

## Models (COMSOL)
- **Physics:** Transport of Diluted Species (diffusion-only)  
- **Geometry:** Outer cortex + inner medulla domains  
- **Key Parameters:**  
  - D_cortex  
  - D_medulla  
  - Inlet concentration  
  - Simulation time horizon  
- **Outputs:**  
  - Volume-averaged concentration  
  - Time-to-threshold metrics  
  - Diffusive flux fields  

> See **Models → Transport Model Setup** for click-level COMSOL instructions.

---

## Electronics (GFET)
- **Operating Regime:** Linear (low V_DS)  
- **Core Relation:**  
  ΔI_DS ∝ Δn (effective surface charge modulation)  
- **Assumptions:**  
  - Label-free antigen–antibody binding  
  - Quasi-static electrical response  
  - Thermal noise baseline  

> See **Electronics → GFET Signal Model** for equations and validation.

---

## Analysis & Results
- **Primary Metric:** Cortex–medulla uptake delay  
- **Parametric Sweep:**  
  r = D_medulla / D_cortex ∈ [0.1, 1]  
- **Key Insight:**  
  Tissue heterogeneity can dominate biosensor response time even when electronic sensitivity is high.

> See **Analysis → Sensitivity** for plots and interpretation rules.

---

## Reproducibility
**Requirements**
- COMSOL Multiphysics (Transport of Diluted Species)  
- Optional: Python for post-processing  

**Steps**
1. Open baseline COMSOL model  
2. Run transport study  
3. Execute parametric sweep  
4. Export metrics  
5. Regenerate plots  


---

## Project Management
- **Milestones:**  
  - M1 – Setup & Baseline Lock  
  - M2 – Transport-Limited Analysis  
  - M3 – Electrical Response Integration  
  - M4 – Sensitivity & Design Insights  
  - M5 – Finalization & Submission  

- **Issues:** Structured via Issue Forms; milestones auto-assigned  
- **Labels:** modeling, electronics, analysis, documentation, status/*, priority/*  

---

## References & Standards
- GFET biosensing literature  
- HER2 clinical relevance and immunoassays  
- Diffusion modeling in tissue-like media  
- Ethical and safety considerations (simulation-only work)  

---


