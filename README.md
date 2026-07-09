# Cycloidal Quasi-Direct-Drive Actuator - In Progress Project

<h1 align="center">Quasi-Direct-Drive Actuator — 8:1 Cycloidal Gearbox</h1>

<p align="center">
  A compact, high-torque QDD actuator built around a single-stage 8:1 cycloidal
  reduction nested inside an 8110 frameless motor.
</p>

<!-- Hero image: a GIF of the actuator running closed-loop position control. -->
<p align="center">
  <img src="media/actuator-demo.gif" alt="QDD cycloidal actuator running closed-loop position control" width="620">
</p>

---

## Overview

A **quasi-direct-drive (QDD) actuator** for legged-robot joints, where the joint needs high
torque density, backdrivability, and low backlash in a package small enough to sit at a hip
or knee. The reducer is a **single-stage cycloidal drive** with two discs clocked 180° apart,
and the ratio is kept low at **8:1** so the joint stays backdrivable and torque-transparent
instead of behaving like a stiff geared servo.

The cycloidal discs, eccentric, and the frameless stator/rotor share a single housing, with
the reduction living inside the motor's hollow bore rather than hanging off the end. That keeps
the axial stack short and the part count low.

## Specs

| | |
|---|---|
| **Reduction** | 8:1, single-stage cycloidal (dual disc) |
| **Motor** | 8110 frameless BLDC |
| **Controller** | ODrive S1 (field-oriented control) |
| **Feedback** | On-axis magnetic encoder, AndyMark 4mm diametrically magnetized magnet, absolute |
| **Control mode** | Closed-loop position |
| **Materials** | PLA, PETG (FDM) |
| **Peak torque** | TESTING |
| **Continuous torque** | TESTING |
| **Backdrive torque** | TESTING |

<!-- Backdrive torque and backlash are the numbers that actually sell a QDD design. Measure and fill these before sharing widely. -->

---

## Background and motivation

Dynamic legged robots need actuators that can take a hard ground-impact and still sense and
react to external force. The parts that do this well are mostly proprietary and expensive,
which is what pushed me to build one from first principles and document it openly.

My earlier joint builds used hobby servos and small drone motors. Those hit a ceiling fast:
the servos have too much backlash and no torque feedback, and a small-diameter drone motor
can't produce meaningful torque at a low gear ratio. This project is the response to those
limits, following the design direction MIT set with the Mini Cheetah [1]: a large-diameter
motor paired with a low reduction, tuned for impact tolerance and proprioceptive control
rather than raw gear ratio.

---

## Why quasi-direct drive

Conventional robot joints use high reductions (100:1 and up) to multiply torque cheaply. That
works for position-controlled arms, but it hurts on a dynamic leg for two reasons.

The first is friction. A high-ratio gear train has a lot of it, so the joint resists being
pushed and can't feel an external load through motor current.

The second, and the bigger one, is reflected inertia. The motor's rotor inertia shows up at
the output scaled by the **square** of the gear ratio, so a 100:1 stage reflects roughly 100×
more apparent inertia than a 10:1 stage. That makes the joint slow to respond and turns every
ground impact into a shock the gears absorb instead of the motor riding out compliantly.

A QDD architecture sidesteps both. By keeping the ratio in the 3:1 to 10:1 range, it sits
between direct drive and a high-ratio geartrain and keeps most of the transparency of a direct
drive while still getting useful torque multiplication. At **8:1**, this actuator stays
backdrivable and can estimate output torque from phase current through FOC, with no separate
torque sensor [1].

---

## Motor sizing

For a QDD system the motor has to carry most of the torque burden, since the gearbox isn't
doing much multiplying. Continuous torque for a BLDC motor scales roughly as

$$\tau \propto \sigma \, l_{st} \, r_g^{2}$$

where $\sigma$ is the shear stress at the air gap, $l_{st}$ is the stack length, and $r_g$ is
the air-gap radius [1]. Torque grows linearly with stack length but with the **square** of the
air-gap radius, so a wide, flat motor buys more torque than a long, narrow one of the same
volume.

That's why this build uses an **8110-size frameless motor**: the large air-gap radius gives
the torque density a QDD needs at a low ratio, and the wide hollow center leaves room to drop
the cycloidal reducer straight into the bore. Using a frameless motor rather than a housed one
means the rotor and stator integrate directly into the actuator structure, which is what keeps
the stack short.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5f2f50cf-bf55-4be5-8ea2-65cdcf170937" alt="8110 frameless stator with hollow bore" width="440">
  <br><em>The 8110 frameless stator. The large air-gap radius carries the torque; the open bore is where the reducer sits.</em>
</p>

---

## Why a cycloidal reducer

A dynamic leg loads the gearbox with repeated ground-impact spikes, so shock tolerance drives
the choice of reduction more than precision does.

**Harmonic drives** give zero backlash, but the flex spline is thin and fails under shock, and
the mechanism doesn't suit low ratios well in the first place.

**Planetary gears** are fine in machined metal, but they concentrate load on a few small teeth
at a time. Printed in plastic, those teeth become the failure point under a sudden load.

A **cycloidal drive** spreads the load across many lobes at once instead of one tooth pair.
That load-sharing is what gives it much better shock resistance than involute or harmonic
transmissions, and it's the main reason it was the right pick for a fully printed
gearbox, where part strength is the limiting factor.

<table align="center">
  <tr>
    <td><img src="https://github.com/user-attachments/assets/3427d7ff-6d62-4150-8396-03290c644527" alt="Cycloidal disc riding inside the ring pins" width="320"></td>
    <td><img src="https://github.com/user-attachments/assets/ed8c1dd6-e501-4d9f-bda8-5c244e1a9077" alt="Output carrier and eccentric" width="320"></td>
  </tr>
  <tr>
    <td align="center"><em>Disc lobes meshing against the ring pins</em></td>
    <td align="center"><em>Output carrier riding on the eccentric</em></td>
  </tr>
</table>

---

## Mechanical design

<p align="center">
  <img src="https://github.com/user-attachments/assets/cc2871f0-fd72-4cb6-aa0e-ca7556af3b57" alt="Cross-section of the integrated actuator" width="260">
  <br><em>Cross-section: reducer nested inside the motor bore.</em>
</p>

- **Dual-disc layout:** two cycloidal discs run on the eccentric 180° out of phase, so the
  radial force from one disc cancels the other. That kills the vibration and net radial load a
  single disc would throw into the bearings, without adding a second reduction stage.
- **Integrated package:** the cycloidal set and the 8110 frameless stator/rotor share one
  housing, with the reduction nested in the motor bore.
- **Gear sizing:** sized the disc lobe profile, eccentricity, and ring-pin count for the 8:1
  target while keeping every part printable on an FDM machine.

<table align="center">
  <tr>
    <td><img src="https://github.com/user-attachments/assets/29da32d6-3f60-42ae-a14f-9cabca97b6c0" alt="Assembled actuator, output side" width="320"></td>
    <td><img src="https://github.com/user-attachments/assets/bb3d7208-207f-44c7-bfb9-ac5c1b53ed01" alt="Assembled actuator, carrier side" width="320"></td>
  </tr>
  <tr>
    <td align="center"><em>Output side, reducer nested in the stator</em></td>
    <td align="center"><em>Carrier and housing structure</em></td>
  </tr>
</table>

---

## Control and firmware

- Drove the motor with an **ODrive S1** running FOC.
- Set up **absolute position sensing** with an on-axis, diametrically magnetized magnet on the
  rotor, so the joint knows its angle at power-on with no homing move.
- Wrote **Python** to stream velocity, position, and current over USB for logging and for
  tuning the PID gains until the joint held closed-loop position cleanly.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a80acc29-436b-4bd5-b20f-e4a90f0ee4c4" alt="Actuator with ODrive S1 mounted on the rear" width="380">
  <br><em>ODrive S1 mounted on the rear of the actuator.</em>
</p>

---

## Build and testing

Several prototype iterations, printed in **PLA** and **PETG** on a Bambu Lab printer. Each
round tightened the fits on the cycloidal discs and eccentric and checked the camshaft for
rigidity under the motor's radial pull.

<!-- Image: a photo of the printed hardware, ideally opened up so the discs are visible. -->
<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/42040d2e-9d6a-45c4-a4d8-2aacac0162fc" />
<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/f79973cb-5dfd-4d64-ae78-8548ebd753e0" />


---

## Limitations and next steps

- **No measured torque yet.** The QDD claims (backdrivability, torque transparency) need bench
  numbers behind them. Measuring peak, continuous, and backdrive torque plus backlash is the
  immediate next step.
- **Printed-part stiffness.** PLA and PETG flex under the motor's radial magnetic pull, which
  can walk the air gap. A machined disc and shaft set is the planned comparison to quantify how
  much stiffness the printed version gives up.
- **Leg integration.** The end goal is dropping this actuator into a quadruped joint and
  validating it under real locomotion loads.

---



## References

[1] P. M. Wensing, A. Wang, S. Seok, D. Otten, J. Lang, and S. Kim, "Proprioceptive Actuator
Design in the MIT Cheetah: Impact Mitigation and High-Bandwidth Physical Interaction for
Dynamic Legged Robots," *IEEE Trans. Robotics*, vol. 33, no. 3, pp. 509–522, 2017.

---

<p align="center">
  Built by Sanoj Siby ·
  <a href="https://www.linkedin.com/in/sanoj-siby/">LinkedIn</a> ·
  <a href="mailto:sanojsiby3298@gmail.com">Email</a>
</p>
