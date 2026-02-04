# Electronics (GFET Signal Transduction)

This page documents the **electronic sensing model** used in the CMPE 492 project.  
It explains how **molecular binding events** near the graphene surface are converted into a **measurable electrical signal** in a graphene field-effect transistor (GFET).

The model is intentionally **low-order and physics-consistent**, focusing on interpretability rather than device-specific fabrication details.

---

## 1. Role of Electronics in the System

The GFET does **not detect molecules directly**.  
It detects **electrostatic perturbations** caused by charged biomolecules near the graphene surface.

In this project:
- Transport determines *when* antigens arrive
- Electronics determines *whether* arrival is detectable

Both must be considered jointly.

---

## 2. GFET Operating Regime

### 2.1 Biasing Assumptions
- **Low drain–source voltage (V_DS)**  
- Linear (ohmic) conduction regime  
- Quasi-static operation  

This allows the drain current to be approximated by:

$\[
I_{DS} = \frac{W}{L} \, q \, \mu \, n \, V_{DS}
\]$

Where:
- $\( W/L \)$ = channel width-to-length ratio  
- $\( q \)$ = elementary charge  
- $\( \mu \)$ = carrier mobility  
- $\( n \)$ = effective carrier density in graphene  

---

## 3. Signal Generation Mechanism

### 3.1 Antigen–Antibody Binding
- HER2 antigens bind to antibodies immobilized near the graphene surface
- Bound antigens introduce **effective surface charge**

This modifies the local electrostatic potential seen by the graphene channel.

### 3.2 Carrier Density Modulation
The surface charge induces a change in carrier density:

$\[
\Delta n \propto N_{bound}
\]$

Where $\( N_{bound} \)$ is the number (or surface density) of bound antigens.

---

## 4. Electrical Readout

### 4.1 Drain–Source Current Shift

The measurable signal is the change in drain current:

$\[
\Delta I_{DS} = \frac{W}{L} \, q \, \mu \, V_{DS} \, \Delta n
\]$

This relationship is linear under the stated assumptions.

### 4.2 Interpretation
- Larger $\( \Delta n \)$ → larger electrical signal
- Transport limits how quickly $\( \Delta n \)$ can increase
- Electronics limits how small $\( \Delta n \)$ can be resolved

---

## 5. Noise and Detectability

### 5.1 Noise Sources Considered
- Thermal noise (dominant baseline)
- Measurement floor of readout electronics

The minimum detectable current shift defines a **detection threshold**:

$\[
\Delta I_{DS}^{min}
\]$

### 5.2 Minimum Detectable Binding
Using the linear model:

$\[
\Delta n_{min} =
\frac{\Delta I_{DS}^{min}}{\frac{W}{L} q \mu V_{DS}}
\]$

This links **electrical sensitivity** to **molecular detectability**.

---

## 6. Coupling to Transport Model

The electronics model receives as input:
- Time-dependent antigen availability near the sensing surface
- Effective bound antigen count (or proxy)

The output is:
- Time-dependent electrical signal $\( \Delta I_{DS}(t) \)$

This enables direct comparison between:
- Transport-limited response
- Electronics-limited response

---

## 7. Design Insights

From the combined model:
- Increasing GFET sensitivity **does not** eliminate transport delays
- Sensor placement and tissue accessibility are critical
- There exists a regime where transport dominates response time regardless of electronics

These insights are central outcomes of the project.

---

## 8. Known Limitations

- No explicit Debye screening model
- No nonlinear Dirac-point effects
- No 1/f noise modeling

These effects are second-order for the project objectives and are excluded intentionally.

---

## 9. Related Pages
- **Models (COMSOL)** – transport physics  
- **Analysis & Results** – quantitative evaluation  
- **Reproducibility** – step-by-step execution  

---

## 10. Versioning
- Electronics model introduced in milestone **M3**
- Changes tracked via GitHub issues