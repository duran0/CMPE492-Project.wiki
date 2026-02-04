# Models (COMSOL Multiphysics)

This page documents the **computational models** used in the CMPE 492 project.  
The focus is on **transport-limited antigen detection** using a lymph-node-inspired geometry and its coupling to a GFET biosensor.

All models are implemented in **COMSOL Multiphysics** and are designed to be **reproducible, parameterized, and modular**.

---

## 1. Modeling Philosophy

The modeling strategy follows a **physics-first, minimal-complexity** approach:

- Start with the simplest physically meaningful model  
- Introduce complexity only when it produces new insight  
- Separate **transport limitations** from **electronic sensitivity limits**  

This avoids overfitting and improves interpretability.

---

## 2. Model Overview

### Active Model Stack
| Layer | Description |
|------|------------|
| Transport | Diffusion-driven antigen transport |
| Geometry | Lymph-node-inspired 3D compartmentalization |
| Heterogeneity | Cortex vs medulla diffusivity |
| Output Metrics | Volume-averaged concentration, delay |
| Coupling | Effective surface charge input to GFET |

No reactions, convection, or immune dynamics are included at this stage.

---

## 3. Geometry Definition

### 3.1 Conceptual Structure
The geometry is a **simplified lymph-node analog**:

- **Outer domain:** Cortex  
- **Inner domain:** Medulla  
- **Inlet boundary:** Antigen inflow from lymphatic vessel  
- **Remaining boundaries:** No-flux (insulating)  

This abstraction preserves **compartmental transport behavior** without anatomical over-detailing.

### 3.2 Dimensionality
- **3D geometry**
- Axisymmetric simplification is intentionally avoided to preserve spatial gradients

---

## 4. Physics Interface

### 4.1 Transport of Diluted Species (TDS)

**Governing equation:**

$\[
\frac{\partial c}{\partial t} = \nabla \cdot ( D \nabla c )
\]$

Where:
- \( c \) = antigen concentration  
- \( D \) = diffusion coefficient (domain-dependent)

### 4.2 Assumptions
- Transport governed purely by **Fickian diffusion**
- No convection (worst-case transport limitation)
- No reaction or binding kinetics (transport-limited baseline)
- Dilute species approximation valid

These assumptions are deliberate and conservative.

---

## 5. Heterogeneous Diffusion Model

### 5.1 Domain-Specific Diffusivity
| Domain | Diffusivity |
|------|-------------|
| Cortex | $\( D_{cortex} \)$ |
| Medulla | $\( D_{medulla} \)$ |

A **diffusivity ratio** is defined:

$\[
r = \frac{D_{medulla}}{D_{cortex}}
\]$

### 5.2 Parametric Sweep
- Sweep range:  
  $\[
  r \in [0.1, 1]
  \]$
- Purpose: quantify transport delay induced by tissue heterogeneity

---

## 6. Boundary Conditions

### 6.1 Inlet Boundary
- **Type:** Dirichlet  
- **Condition:**  
  $\[
  c = c_0
  \]$
- Represents continuous antigen influx

### 6.2 Remaining Boundaries
- **Type:** Neumann (no flux)  
- Prevents artificial mass loss  

---

## 7. Study & Solver Settings

### 7.1 Study Type
- **Time-dependent**
- Long time horizon to capture delayed uptake

### 7.2 Time Horizon
- Typical range:  
  $\[
  t \in [0, 6000] \; \text{s}
  \]$

### 7.3 Solver Notes
- Automatic time stepping
- Consistent initial conditions: $\( c(t=0)=0 \)$
- Solver stability monitored during parametric sweeps

---

## 8. Output Metrics

### 8.1 Volume-Averaged Concentration
Computed separately for:
- Cortex
- Medulla

Used to quantify **uptake delay**.

### 8.2 Time-to-Threshold
Defined as the time required for the compartment-averaged concentration to reach a fixed fraction of inlet concentration.

---

## 9. Interpretation Rules

- **Fast cortex uptake** → expected due to proximity to inlet  
- **Delayed medulla uptake** → indicator of transport limitation  
- **Persistence of delay at long times** → structural bottleneck, not transient artifact  

These results directly inform **biosensor response time limits**.

---

## 10. Known Limitations

- No antigen–antibody kinetics (added later in system-level interpretation)
- No convection (represents worst-case scenario)
- Geometry is simplified, not anatomically exact

These limitations are intentional and documented.

---

## 11. Related Pages
- **Electronics (GFET)** – electrical response model  
- **Analysis & Results** – plots and quantitative findings  
- **Reproducibility** – step-by-step rerun instructions  

---

## 12. Versioning
- Baseline transport model tagged as `v1.0`
- All modifications tracked via GitHub issues and milestones