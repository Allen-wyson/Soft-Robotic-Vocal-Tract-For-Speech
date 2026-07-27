# Soft Vocal Tract for Speech

A physical speech-production platform featuring a soft robotic tongue, silicone vocal folds, an anatomically inspired pharynx, and a controllable jaw mechanism.

This project investigates how tongue posture and vocal tract geometry influence acoustic output, particularly the first and second formant frequencies, F1 and F2.

## Overview

Physical vocal tract models provide a direct way to study the relationship between articulation and sound production.

Unlike purely computational speech models, physical platforms allow researchers to observe how the following factors interact:

- Vocal tract geometry
- Tongue deformation
- Vocal fold vibration
- Material properties
- Pneumatic and tendon-driven actuation
- Jaw and lip configuration

This project presents a redesigned soft vocal tract platform developed at the CREATE Lab, EPFL.

The main objective was to determine whether improvements to the vocal folds, pharynx, tongue mechanism, and system airtightness could produce a clearer relationship between tongue posture and acoustic output.

---

## Key Features

- Seven-degree-of-freedom soft robotic tongue
- Hybrid tendon–pneumatic actuation
- Two independently controlled pneumatic chambers
- Five tendon-driven motion degrees of freedom
- Silicone vocal folds based on the Waseda Talker WT-7RII
- Anatomically inspired TPU pharynx
- Servo-actuated jaw mechanism
- Integrated silicone lip–cheek structure
- Stepper-motor-driven syringe pressure control
- Arduino-based PID pressure regulation
- Modular magnetic lip attachment interface
- Acoustic analysis using Praat

---

## System Architecture

The platform consists of four main subsystems:

1. Vocal tract geometry
2. Vocal fold excitation source
3. Soft robotic tongue
4. Mechanical and electronic supporting system


### Main Components

| Component | Description |
|---|---|
| Oral cavity | PLA upper and lower jaw structures |
| Lip–cheek assembly | Continuous silicone structure for improved sealing |
| Pharynx | Anatomically inspired TPU structure with a volume of approximately 30 mL |
| Vocal folds | Elite Double 22 silicone vocal folds |
| Tongue chambers | Silicone pneumatic chambers |
| Tongue support | SLA resin and FDM-printed PLA components |
| Supporting frame | Acrylic sheets and aluminum extrusion profiles |
| Controller | Arduino Mega |
| Servo controller | PCA9685 PWM driver |
| Pressure acquisition | ADS1115 16-bit ADC |
| I2C communication | TCA9548A multiplexer |
| Pneumatic actuation | Two stepper-motor-driven syringes |
| Mechanical actuation | DSS-M15S and DSS-M15SEL servo motors |

---

## Soft Robotic Tongue

The tongue is divided into four anatomical regions:

- Tip
- Anterior
- Posterior
- Root

It combines tendon-driven motion with pneumatic deformation.


### Degrees of Freedom

The tongue provides seven controllable degrees of freedom:

#### Tendon-driven motion

- Upward curling
- Downward curling
- Elevation
- Depression
- Protrusion and retraction

#### Pneumatic deformation

- Anterior chamber inflation
- Posterior chamber inflation

The complete tongue assembly is encapsulated in a silicone envelope to improve airtightness, pressure retention, and surface smoothness.

Four compression springs are installed in the tongue root to improve protrusion and retraction.

---

## Tendon Mechanism

Seven tendons are used to generate the mechanical tongue motions.

| Tendon | Function |
|---|---|
| T1–T2 | Upward tongue curling |
| T3 | Downward tongue bending |
| T4–T5 | Tongue elevation |
| T6–T7 | Tongue depression |
| T4–T7 combined | Tongue protrusion and retraction |


The mechanism can generate:

- Protrusion
- Retraction
- Elevation
- Depression
- Upward curling
- Downward curling

---

## Vocal Fold Design

The vocal folds were redesigned using geometry inspired by the Waseda Talker WT-7RII.

They were injection molded using Elite Double 22 silicone and mounted below the pharyngeal structure.

### Performance Improvement

| Parameter | Previous Generation | Redesigned System |
|---|---:|---:|
| Fundamental frequency, F0 | Approximately 320 Hz | Approximately 255 Hz |
| Phonation threshold pressure | Approximately 4 bar | Below 1 bar |

The lower fundamental frequency increases the separation between F0 and F1, reducing source–filter interaction and improving the reliability of formant estimation.


---

## Jaw and Lip–Cheek Mechanism

The upper and lower jaw structures are connected by a continuous silicone lip–cheek assembly.

This design:

- Reduces air leakage
- Improves anatomical continuity
- Maintains flexibility during jaw movement
- Provides a modular interface for future lip designs

Two high-torque DSS-M15SEL servo motors actuate the lower jaw.

The maximum jaw-opening angle is approximately **23.4°**.

A ring of embedded magnets allows interchangeable lip geometries to be attached, including:

- Wide
- Neutral
- Rounded


---

## Pneumatic Pressure Control

The anterior and posterior tongue chambers are independently regulated using PID control.

Pressure is measured relative to a calibrated baseline:

\[
\Delta p = p - p_0
\]

where:

- \(p\) is the measured chamber pressure
- \(p_0\) is the calibrated baseline pressure
- \(\Delta p\) is the relative chamber pressure

Unlike the previous pump–valve architecture, this system uses stepper-motor-driven syringes.

### Advantages of the Syringe System

- More stable pressure regulation
- No continuously switching pneumatic valves
- Improved reliability
- Reduced pressure oscillation
- Precise bidirectional pressure adjustment

A deadband is included in the PID controller to reduce unnecessary stepper-motor movement.

---

## Control Electronics

The control system is centered around an Arduino Mega.

### Main Electronic Components

- Arduino Mega
- ADS1115 16-bit ADC
- PCA9685 PWM servo controller
- TCA9548A I2C multiplexer
- Two differential pressure sensors
- Two DM332T stepper motor drivers
- Two stepper motors
- Seven tongue-actuation servos
- Two jaw-actuation servos
- DC–DC power converter

The controller integrates three main functions:

### 1. Pneumatic subsystem

- Pressure sensing
- Sensor calibration
- PID pressure control
- Syringe displacement control

### 2. Mechanical actuation subsystem

- Tongue curling
- Tongue elevation and depression
- Tongue protrusion and retraction
- Jaw opening and closing

### 3. Serial command interface

- Set pressure targets
- Control tongue posture
- Control jaw opening
- Perform sensor calibration
- Monitor system status


---

## Experimental Method

The acoustic experiment was designed around the classical vowel quadrilateral.

Nine tongue configurations were tested using combinations of:

### Tongue height

- High
- Mid
- Low

### Tongue advancement

- Front
- Central
- Back

This produced the following experimental configurations:

| | Front | Central | Back |
|---|---|---|---|
| High | Front-High | Central-High | Back-High |
| Mid | Front-Mid | Central-Mid | Back-Mid |
| Low | Front-Low | Central-Low | Back-Low |


Five independent phonation trials were recorded for each configuration.

During the experiments:

- Lip configuration was fixed
- Jaw configuration was fixed
- Vocal fold excitation was maintained
- Acoustic recordings were analyzed using Praat
- F0, F1, and F2 were extracted

---

## Expected Acoustic Relationships

According to speech production theory:

### Tongue height and F1

- Higher tongue position → lower F1
- Lower tongue position → higher F1

### Tongue advancement and F2

- Front tongue position → higher F2
- Back tongue position → lower F2

---

## Results

The redesigned platform produced a clearer relationship between tongue height and F1 than the previous-generation system.

### Mean Acoustic Measurements

| Configuration | F0 (Hz) | F1 (Hz) | F2 (Hz) |
|---|---:|---:|---:|
| Front-High | 255.64 ± 0.22 | 509.13 ± 51.07 | 1020.80 ± 1.41 |
| Central-High | 255.38 ± 0.13 | 550.01 ± 42.64 | 1019.65 ± 4.81 |
| Back-High | 255.00 ± 0.07 | 561.13 ± 15.03 | 1012.70 ± 4.44 |
| Front-Mid | 254.96 ± 0.49 | 690.00 ± 64.08 | 927.17 ± 65.63 |
| Central-Mid | 255.22 ± 0.13 | 569.09 ± 9.41 | 1011.12 ± 3.99 |
| Back-Mid | 254.98 ± 0.11 | 582.66 ± 14.68 | 1002.58 ± 7.23 |
| Front-Low | 255.12 ± 0.30 | 726.51 ± 149.61 | 976.97 ± 40.72 |
| Central-Low | 255.24 ± 0.05 | 643.37 ± 76.10 | 979.56 ± 59.21 |
| Back-Low | 255.00 ± 0.12 | 638.90 ± 33.16 | 1026.40 ± 41.12 |

### Main Findings

- High tongue configurations generally produced lower F1 values.
- Low tongue configurations generally produced higher F1 values.
- The total F1 variation exceeded 150 Hz.
- The F1 trend was more consistent with speech production theory than in the previous-generation system.
- F0 remained stable at approximately 255 Hz.
- F2 showed weaker and less consistent front–back separation.
- Several configurations remained clustered in the F1–F2 space.


---

## Comparison with the Previous Generation

| Area | Previous Generation | Redesigned Platform |
|---|---|---|
| F0 | Approximately 320 Hz | Approximately 255 Hz |
| Phonation threshold | Approximately 4 bar | Below 1 bar |
| F1 variation | Mostly clustered around 330–400 Hz | Variation exceeding 150 Hz |
| Tongue DOF | Hybrid actuation with limited decoupling | Seven controllable DOF |
| Pneumatic system | Pump–valve architecture | Stepper-driven syringes |
| Tongue sealing | Limited pressure retention | Fully encapsulated silicone envelope |
| Pharynx | Less anatomically representative | Anatomically inspired TPU geometry |
| Lip and cheek sealing | Leakage between rigid sections | Continuous silicone structure |
| Tongue curling | Coupled with pneumatic chamber | Mechanically decoupled |

---

## Limitations

Although the system demonstrated improved acoustic controllability, several limitations remain:

- F1 variation is still smaller than the variation typically observed in human speech.
- F2 trends are not consistently correlated with front–back tongue position.
- Anterior–posterior tongue displacement remains limited.
- Active lip actuation has not yet been implemented.
- The current experiments use fixed lip and jaw configurations.
- Some tongue configurations show relatively high trial-to-trial variability.
- The platform does not yet generate a complete range of recognizable human vowels.

---

## Future Work

Future development will focus on:

- Increasing anterior–posterior tongue displacement
- Improving tongue-shape repeatability
- Adding active lip actuation
- Testing neutral and rounded lip geometries
- Investigating variable jaw configurations
- Further reducing the vocal fold fundamental frequency
- Adding tongue geometry or deformation sensing
- Developing closed-loop articulatory control
- Evaluating vowel intelligibility through perceptual experiments
- Expanding the system toward consonant production
- Improving the relationship between tongue advancement and F2
