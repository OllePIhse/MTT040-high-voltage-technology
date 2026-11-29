# MTT040 High Voltage Technology – course work

Course work from **MTT040 High Voltage Technology** (7.5 credits), Chalmers University of Technology, study period 1, autumn 2026. Olle Pettersson Ihse, MSc student in Electrical Engineering.

The course covers electric field calculation and grading, breakdown mechanisms in gases, liquids and solids, conduction and polarization in dielectrics, AC and DC insulation systems, and insulation diagnostics. This repository collects my modelling work and lab work from the course:

| Work | What it shows | Tools |
|---|---|---|
| [HVDC cable simulation](#1-hvdc-cable--transient-electro-thermal-simulation) | Coupled electro-thermal FEM model of a 150 kV XLPE cable: temperature, space charge and **field inversion** over 50 h | COMSOL Multiphysics (Heat Transfer, Electric Currents, Electromagnetic Heating) |
| [Dielectric response workshop](#2-dielectric-response--measurements-and-modelling) | Equivalent-circuit identification from measured complex capacitance, and FEM modelling of **Maxwell–Wagner polarization** in oil/pressboard insulation | COMSOL Multiphysics (frequency-domain Electric Currents), data analysis |
| [Lab 1 – breakdown in air](#lab-1--electrical-discharges-and-breakdown-in-air) | Breakdown and corona inception of sphere, rod and needle gaps up to about 95 kV: **uniform vs non-uniform fields and the polarity effect**, compared with calculation and simulation | High-voltage test lab, COMSOL electrostatics, MATLAB |
| [Lab 2 – PD and tan δ](#lab-2--partial-discharge-and-tan-δ-diagnostics) | **Partial discharge and dielectric loss measurements** on XLPE cable samples with built-in defects (healthy, surface discharge, cavity) | PD measuring system, tan δ bridge |

**Skills demonstrated:** finite element modelling of high-voltage insulation · nonlinear, temperature- and field-dependent material models · transient multiphysics studies and mesh convergence · dielectric spectroscopy (ε′, ε″, tan δ) · equivalent-circuit parameter extraction · high-voltage laboratory testing (breakdown, partial discharge, tan δ) and lab safety · insulation diagnostics · technical report writing in a team.

---

## 1. HVDC cable – transient electro-thermal simulation

*Group project (5 students), report submitted October 2026.* Full report: [`reports/HVDC_cable_project_report.pdf`](reports/HVDC_cable_project_report.pdf)

### Problem
In an HVDC cable the field in the insulation is set by the **conductivity**, not only the permittivity. The conductivity of XLPE depends strongly on temperature and field strength. When the conductor heats up, a temperature gradient forms across the insulation, space charge builds up, and the maximum field can move from the conductor to the outer screen. This is called field inversion, and it matters for insulation ageing and breakdown.

The aim was to simulate the cable from the moment the DC voltage is applied, and to find out:
- how temperature, space charge and electric field develop over time
- whether and when thermal equilibrium is reached
- how long field inversion takes

### Model
| Parameter | Value |
|---|---|
| Conductor | Copper, Ø 38 mm, ohmic losses 100 W/m |
| Insulation | XLPE, 12 mm thick, εr = 2.3 |
| Applied voltage | 150 kV DC step on the conductor, outer screen grounded |
| Ambient / outer surface | 20 °C (293.15 K) |
| XLPE conductivity | $\sigma(E,T)=\sigma_0\left(\frac{E}{E_0}\right)^{\nu}\exp[\alpha(T-T_0)]$, with σ0 = 10⁻¹⁷ S/m, E0 = 13 MV/m, α = 0.2 K⁻¹, ν = 1.6 |
| Thermal data | k = 0.3 W/(m·K), ρ = 920 kg/m³, cp = 1900 J/(kg·K) |

Physics: Heat Transfer in Solids + Electric Currents, coupled through Electromagnetic Heating. Time-dependent solver from 0 to 600 min, with 0.5 s steps for the first 30 s and 1 min steps after that. A second run covered 0–50 h. The mesh is refined to 0.2 mm at the insulation boundaries, where space charge builds up, and to 0.5 mm in the bulk. Element size was chosen by refining until the results were smooth.

The space charge follows from Gauss's law and current continuity:

$$\rho = -\frac{\varepsilon_0\varepsilon_r}{\sigma}\frac{\partial\rho}{\partial t} + \mathbf{J}\cdot\nabla\!\left(\frac{\varepsilon_0\varepsilon_r}{\sigma}\right)$$

So charge builds up wherever the conductivity varies in space. The dielectric time constant τ = ε0εr/σ sets how fast the field moves from a capacitive to a resistive distribution.

<p align="center">
  <img src="figures/hvdc-cable/cable_cross_section.png" width="260" alt="Cable cross-section">
  <img src="figures/hvdc-cable/mesh.png" width="420" alt="Mesh">
</p>

### Results
- **Thermal equilibrium after about 100–150 min.** The conductor surface settles at about 46 °C and the outer surface stays at 20 °C, so a permanent temperature gradient remains across the insulation.
- **The temperature gradient gives a conductivity gradient**, and space charge builds up first near the conductor. The charge peak then moves outward through the XLPE over tens of hours.
- **Field inversion:** at first the field is capacitive, with about 16 MV/m at the conductor. After 10 h the maximum has moved about 7 mm into the insulation. After 50 h the highest stress is at the outer screen (about 18.5 MV/m), while the field at the conductor has dropped to about 4.5 MV/m.
- **Electrical transients are much slower than thermal ones.** Temperature settles within about 2.5 h, but the field and charge distributions keep evolving for days.

<p align="center">
  <img src="figures/hvdc-cable/temperature_profiles.png" width="420" alt="Temperature across the insulation at different times">
  <img src="figures/hvdc-cable/temperature_vs_time.png" width="420" alt="Temperature vs time at three radial points">
</p>
<p align="center">
  <img src="figures/hvdc-cable/space_charge_0-50h.png" width="420" alt="Space charge density 0-50 h">
  <img src="figures/hvdc-cable/electric_field_0-50h.png" width="420" alt="Electric field 0-50 h, showing field inversion">
</p>

**Why it matters:** an HVDC cable designed only from the capacitive field at the conductor can end up with its highest stress at the outer screen once it is loaded. Insulation design has to account for operating temperature and load.

---

## 2. Dielectric response – measurements and modelling

*Workshop/demonstration report (8 students), October 2026.* Full report: [`reports/Dielectric_response_workshop_report.pdf`](reports/Dielectric_response_workshop_report.pdf)

### Part A – identifying unknown samples from their frequency response
We were given measured complex capacitance C* = C′ − jC″ for two "black boxes". We identified an equivalent circuit for each from the shape of C′(f) and C″(f), then extracted the component values:

| Sample | Behaviour | Model | Extracted values |
|---|---|---|---|
| Box 3 | C′ constant at low f, falls at high f | **Series RC** | C = 219.3 pF, R = 821.5 MΩ |
| Box 4 | C′ flat, C″ ∝ 1/f | **Parallel RC** | C ≈ 1.50 nF, R ≈ 1.37 GΩ (1.05–2.11 GΩ depending on frequency point, so not an ideal RC) |

<p align="center">
  <img src="figures/dielectric-response/box3_frequency_response.png" width="420" alt="Box 3 frequency response">
  <img src="figures/dielectric-response/box4_frequency_response.png" width="420" alt="Box 4 frequency response">
</p>

### Part B – Maxwell–Wagner polarization in oil-impregnated pressboard
COMSOL 2D model of a capacitor: a pressboard matrix with four circular oil inclusions, 1 V applied, frequency sweep from 10⁻⁵ to 10³ Hz (100 points per decade, extremely fine mesh). From the solution we calculated the effective complex permittivity and the loss factor.

- **Effective ε′ steps from about 7.1 to about 3.05** around 0.02 Hz. Below that, charge has time to build up at the oil/pressboard interfaces (interfacial polarization).
- **ε″ peaks at about 2.0 at 0.0186 Hz**, which gives the relaxation frequency. Below about 4·10⁻⁴ Hz, ε″ rises again as 1/f because DC conduction takes over.
- **tan δ reaches 0.43 at about 0.029 Hz** and drops below 0.03 above 1 Hz.
- **The field distribution changes from resistive to capacitive:** at 10⁻⁵ Hz the field is concentrated in the low-conductivity pressboard. At 1 kHz it is concentrated in the low-permittivity oil.

<p align="center">
  <img src="figures/dielectric-response/model_geometry.png" width="280" alt="Model geometry">
  <img src="figures/dielectric-response/permittivity_sweep.png" width="300" alt="epsilon' and epsilon'' vs frequency">
  <img src="figures/dielectric-response/loss_factor_sweep.png" width="300" alt="tan delta vs frequency">
</p>
<p align="center">
  <img src="figures/dielectric-response/field_1e-5Hz.png" width="280" alt="Field at 1e-5 Hz">
  <img src="figures/dielectric-response/field_0.0186Hz.png" width="280" alt="Field at 0.0186 Hz">
  <img src="figures/dielectric-response/field_1000Hz.png" width="280" alt="Field at 1000 Hz">
</p>
<p align="center"><em>Electric field at 10⁻⁵ Hz (resistive), 0.0186 Hz (relaxation) and 1 kHz (capacitive)</em></p>

---

## 3. Laboratory work – Chalmers High Voltage Laboratory

Both labs were done hands-on in the Chalmers high-voltage laboratory, after the course's mandatory safety training and quiz.

### Lab 1 – Electrical discharges and breakdown in air
*Lab report (8 students).* Full report: [`reports/Lab1_electric_breakdown_in_air.pdf`](reports/Lab1_electric_breakdown_in_air.pdf)

We measured breakdown voltage, three shots per point, for gaps of 1–6 cm with three electrode geometries and both polarities. We also recorded corona inception for the non-uniform gaps. The results were compared with an analytical breakdown criterion for the sphere gap, corrected for air density (δ = 0.975 at 746 mmHg and 21.8 °C), and with COMSOL electrostatic simulations of inception voltage.

| Gap | Field | Key result |
|---|---|---|
| Sphere–sphere (r = 10 cm) | Uniform | Measured breakdown 28.3 / 58.0 / 83.0 kV at 1 / 2 / 3 cm, within about 6 % of the calculated 30.2 / 58.2 / 84.9 kV. Inception and breakdown coincide. |
| Rod–sphere | Moderately non-uniform | Polarity effect starts to show: at 6 cm, 45.7 kV (+) vs 85.7 kV (−) |
| Needle–sphere | Strongly non-uniform | Corona starts at only 8–18 kV, well before breakdown. Strong polarity effect: at 6 cm, 39.0 kV (+) vs 93.7 kV (−). Simulated inception matches measurements well. |

**Physics:** with a positive needle, the positive space charge left by electron avalanches pushes the high-field region out into the gap, which helps streamers propagate and lowers the breakdown voltage. With a negative needle, electrons attach to O₂ and form a negative space charge that shields the gap, so the breakdown voltage is higher. The electrostatic model cannot capture this space-charge effect, so it gives the same inception voltage for both polarities. This is the main reason it deviates from the measurements for the rod gap.

<p align="center">
  <img src="figures/lab1-breakdown/sphere-sphere.png" width="300" alt="Sphere-sphere gap: voltage vs distance">
  <img src="figures/lab1-breakdown/rod-sphere.png" width="300" alt="Rod-sphere gap: voltage vs distance">
  <img src="figures/lab1-breakdown/needle-sphere.png" width="300" alt="Needle-sphere gap: voltage vs distance">
</p>

### Lab 2 – Partial discharge and tan δ diagnostics
*Lab report, lab group C (7 students), 30 September 2026.* Full report: [`reports/Lab2_partial_discharge_and_tan_delta.pdf`](reports/Lab2_partial_discharge_and_tan_delta.pdf)

We tested three XLPE cable samples with partial discharge (PD) and dielectric loss (tan δ) measurements, and used the results to identify the type of defect in each:

| Sample | PD result | tan δ result | Diagnosis |
|---|---|---|---|
| 1 | No PD up to 20 kV | Low and almost flat | Healthy insulation with proper terminations |
| 2 | Inception at about 9.2 kV, rising to about 3.3 nC at 12 kV | Rises steeply with voltage, highest of the three | Surface discharge at an unshielded screen termination |
| 3 | Inception at about 11 kV, steady at about 1.6–2.3 nC | Rises with voltage, but less than sample 2 | Internal cavity defect, where the discharge is confined to the void |

The report also derives the theory behind the measurements:
- **Apparent charge from the a-b-c model:** why the measured charge is not the real charge in the cavity, and why the coupling capacitor should be much larger than the test object.
- **Series and parallel equivalent circuits for tan δ.**
- **tan δ split into conduction and polarization losses**, tan δ = κ/(ωε₀ε′) + ε″/ε′. *I did this derivation, together with Oscar Nyström.*

<p align="center">
  <img src="figures/lab2-pd-tan-delta/pd_level_vs_voltage.png" width="420" alt="PD level vs voltage">
  <img src="figures/lab2-pd-tan-delta/tan_delta_vs_voltage.png" width="380" alt="tan delta vs voltage">
</p>
<p align="center">
  <img src="figures/lab2-pd-tan-delta/tan_delta_derivation_Q5.png" width="420" alt="Derivation of tan delta from complex permittivity (my part)">
</p>
<p align="center"><em>My part of the report: phasor diagram and tan δ from complex permittivity</em></p>

---

## Course content in brief
- Electric fields in practical insulation, capacitive/resistive field grading, FEM field calculation
- Breakdown in gases (streamers, corona, arcs), liquids and solids (treeing, partial discharges)
- Conduction, polarization and dielectric response; AC vs DC insulation systems
- Insulation diagnostics: dielectric response, Schering bridge, partial discharge measurement
- Lab work in the Chalmers high-voltage laboratory: discharges and breakdown in air, insulation diagnostics
- Study visit to Nexans' HV cable factory; guest lectures from ABB, Hitachi Energy and Nexans

Literature: A. Küchler, *High Voltage Engineering: Fundamentals, Technology, Applications*, Springer, 2018.

## Credits
Both reports are group work.
- **HVDC cable project:** Anton Gunnarsson, Olle Pettersson Ihse, Anton Rosvall, Albert Schuitema
- **Dielectric response workshop:** Viggo Karlsson, Eric Schroderus, Oscar Nyström, Olle Pettersson Ihse, Jakob Lindberg, Olivia Sandberg, Joel Johansson, Anton Gunnarsson
- **Lab 1:** Joel Johansson, Jakob Lindberg, Viggo Karlsson, Olivia Sandberg, Olle Pettersson Ihse, Oscar Nyström, Anton Gunnarsson, Eric Schroderus
- **Lab 2:** Meera Anilkumar, Joel Johansson, Jakob Lindberg, Saru Nepal, Oscar Nyström, Olle Pettersson Ihse, Olivia Sandberg. My part was Q5, complex permittivity and dielectric losses, written with Oscar Nyström.

Course examiner: Yuriy Serdyuk, Department of Electrical Engineering, Chalmers.
