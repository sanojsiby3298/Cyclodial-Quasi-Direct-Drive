# Cyclodial-Quasi-Direct-Drive
Quasi-Direct Drive with a cycloidial gearbox
<h1 align="center">Quasi-Direct-Drive Actuator — 8:1 Cycloidal Gearbox</h1>

<p align="center">
  A compact, high-torque QDD actuator built around a two-stage 8:1 cycloidal gearbox
  integrated directly into an 8110 frameless motor.
</p>

<!-- Hero image: a GIF of the actuator running closed-loop position control. -->
<p align="center">
  <img src="media/actuator-demo.gif" alt="QDD cycloidal actuator running closed-loop position control" width="620">
</p>

---

## What it is

A **quasi-direct-drive actuator** for legged-robot joints, where you want high torque
density, backdrivability, and low backlash in a package small enough to sit at a hip or
knee. I chose a **cycloidal reduction** over a planetary set for its shock tolerance and
near-zero backlash, and kept the ratio low at **8:1** so the joint stays backdrivable and
torque-transparent rather than feeling like a stiff geared servo.

Both reduction stages and the frameless motor share a **single rotor shaft**, which keeps
the axial stack short and the part count low.

## Specs

| | |
|---|---|
| **Reduction** | 8:1, two-stage cycloidal |
| **Motor** | 8110 frameless BLDC |
| **Controller** | ODrive S1 (field-oriented control) |
| **Feedback** | On-axis magnetic encoder, diametrically magnetized rotor magnet, absolute |
| **Control mode** | Closed-loop position |
| **Materials** | PLA, PETG (FDM) |
| **Peak torque** | `ADD VALUE` N·m |
| **Continuous torque** | `ADD VALUE` N·m |
| **Mass** | `ADD VALUE` g |

<!-- Fill in the torque and mass numbers. If you have measured backdrive torque or backlash, add those too, they are strong signals for a QDD design. -->

## Design

<!-- Image: exploded CAD render or a cross-section showing the two cycloidal stages. -->
<p align="center">
  <img src="media/exploded-cad.png" alt="Exploded CAD view of the two-stage cycloidal gearbox" width="620">
</p>

- **Integrated package:** fit a two-stage cycloidal gearbox and the 8110 frameless
  stator/rotor into one housing, with both stages riding a single rotor shaft
- **Gear sizing:** sized the cycloidal discs, eccentric, and ring-pin count for the 8:1
  target while keeping the assembly printable on an FDM machine
- **FEA:** ran a study in SolidWorks Simulation to find a von Mises stress concentration
  at the disc lobe roots, then iterated the disc geometry to bring the safety factor to an
  acceptable level under peak input torque

<!-- Optional but strong: add the von Mises FEA plot here. -->
<p align="center">
  <img src="media/fea-vonmises.png" alt="Von Mises stress plot of the cycloidal disc" width="500">
</p>

## Control and firmware

- Drove the motor with an **ODrive S1** running FOC
- Set up **absolute position sensing** using a diametrically magnetized magnet on the rotor
- Wrote **Python** to stream velocity, position, and current over USB, both for logging and
  for tuning the PID gains until the joint held closed-loop position cleanly

## Build and testing

Four prototype iterations, printed in **PLA** and **PETG** on a Bambu Lab printer. Each
round tightened the dimensional tolerances on the cycloidal discs and eccentric fits, then
went onto the bench to check torque under load and confirm the gearbox held up.

<!-- Image: a photo of the printed hardware, ideally the actuator opened up so the discs are visible. -->
<p align="center">
  <img src="media/printed-hardware.jpg" alt="Printed actuator hardware" width="620">
</p>

## Repo layout

```
/cad         SolidWorks and Fusion 360 files
/analysis    FEA studies and results
/firmware    ODrive config and Python logging/tuning scripts
/media       renders, photos, demo clips
```

<!-- Adjust to match your actual folders. -->

## Next steps

- Bench-measure backdrive torque and backlash to put real numbers on the QDD claims
- Move to a machined disc set to compare stiffness against the printed version

---

<p align="center">
  Built by Sanoj Siby ·
  <a href="https://www.linkedin.com/in/sanoj-siby/">LinkedIn</a> ·
  <a href="mailto:sanojsiby3298@gmail.com">Email</a>
</p>
