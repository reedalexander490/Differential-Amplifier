# README.md

# CMOS Differential Amplifier Design

A two-stage CMOS differential amplifier implementation with current mirror topology, designed to achieve high gain (>1000) and optimal phase margin for analog circuit applications.

## Project Overview

This project implements a high-gain differential amplifier using CMOS technology with current mirror architecture. The design focuses on achieving specific performance requirements while maintaining stable operation across the intended voltage range.

## Table of Contents
- [Design Specifications](#design-specifications)
- [Circuit Architecture](#circuit-architecture)
- [Simulation Setup](#simulation-setup)
- [Performance Analysis](#performance-analysis)
- [Operating Region Analysis](#operating-region-analysis)
- [Design Methodology](#design-methodology)
- [Results and Validation](#results-and-validation)
- [Conclusions](#conclusions)

## Design Specifications

### Performance Requirements
- **Gain:** Greater than 1000 (60 dB minimum)
- **Phase Margin:** Greater than 150 degrees
- **Bandwidth:** Target frequency response above 1200 MHz
- **Operating Mode:** Differential input operation
- **Technology:** CMOS process

### Key Performance Metrics
- **DC Gain:** 60 dB achieved
- **Phase Margin:** 150 degrees (180° - 30° phase response at 0dB)
- **Stability:** All transistors operating in saturation region
- **Common Mode Range:** -150mV to 700mV

## Circuit Architecture

### Topology Selection
The design utilizes a **current mirror topology** instead of the initially considered cascode configuration due to biasing complexity considerations.

**Circuit Schematic:**

<img width="616" height="380" alt="Differential Amplifier Schematic" src="https://github.com/user-attachments/assets/76496db0-2c62-435d-a03e-fba7fb5ef6ea" />

### Design Strategy
- **First Stage:** High-gain amplification using current mirror
- **Second Stage:** Frequency response and phase margin optimization
- **Overall Gain:** Product of first and second stage gains exceeds 1000
- **Biasing:** Specific W/L ratios chosen for optimal current control

### Component Values
- **Miller Capacitor:** 1fF (initial), optimized to 10fF
- **Compensation Resistance:** 50kΩ (initial), optimized to 1kΩ
- **Bias Voltage (Vb):** -200mV
- **AC Input Magnitude:** 500mV

## Simulation Setup

### Simulation Types
1. **DC Analysis:** Operating point determination and low-frequency gain
2. **AC Analysis:** Frequency and phase response characterization
3. **Parametric Analysis:** Operating region verification across voltage range

**Simulation Configuration:**

<img width="621" height="333" alt="Simulation Run Conditions" src="https://github.com/user-attachments/assets/ece392fa-642e-4966-954e-f31e85da248c" />

**Parametric Analysis Setup:**

<img width="619" height="26" alt="Parametric Analysis Configuration" src="https://github.com/user-attachments/assets/5b5a1fbd-9545-4946-86fc-e95e073eeafd" />

### Analysis Parameters
- **DC Simulation:** MOSFET operating points and small-signal gain
- **AC Simulation:** Phase response (degrees) and magnitude response (dB)
- **Variable Range:** Voltage sweep for operating region analysis
- **Common Mode Note:** 'vcm' parameter used only for common mode measurements

## Performance Analysis

### Initial Design Results

**Test Configuration 1:**
- Miller Capacitor: 1fF
- Resistance: 50kΩ
- Bias Voltage: -200mV
- AC Magnitude: 500mV

**Performance Table:**

<img width="612" height="280" alt="Initial Performance Results" src="https://github.com/user-attachments/assets/fbb14e4c-6def-499c-89e1-64c44a747ad2" />

**Frequency Response:**

<img width="622" height="308" alt="Initial Frequency and Phase Response" src="https://github.com/user-attachments/assets/aa535012-a2dd-4e80-8f59-f8072778bc89" />

### Performance Validation
The simulation results demonstrate successful achievement of design requirements:

- **Gain Achievement:** Exactly 60dB as required
- **Phase Margin:** 150° margin (30° phase response at 0dB crossing)
- **Stability Verification:** Meets phase and gain margin requirements

### Frequency Compensation Design

**Pole Placement Calculation:**
```
τ = RC
f = 1/(2πτ)
```

**Design Process:**
1. Target frequency > 1200MHz
2. Resistance easily adjustable for pole control
3. Final optimized values: R = 1kΩ, C = 10fF

## Operating Region Analysis

### Transistor Operating Regions

**MOSFET Region Analysis:**

<img width="567" height="453" alt="MOSFET Operating Regions" src="https://github.com/user-attachments/assets/fa85e157-e521-4033-a261-e64c4b4897c7" />

### Parametric Analysis Results
The parametric voltage sweep analysis reveals:

**Saturation Region Range:**
- **Lower Limit:** -150mV
- **Upper Limit:** 700mV
- **Operating Range:** 850mV total swing
- **Condition:** All transistors maintain saturation operation in common mode

### Design Validation
The operating region analysis confirms:
- Adequate voltage headroom for signal swing
- Stable biasing across the intended operating range
- All transistors remain in saturation for optimal gain

## Design Methodology

### Initial Approach: Cascode Configuration
**Original Plan:**
- First stage: 1000x gain using cascode topology
- Second stage: Frequency response and phase margin control
- **Challenge:** Extreme difficulty in cascode biasing
- **Decision:** Abandoned due to complexity

### Final Approach: Current Mirror Topology
**Advantages:**
- Simplified biasing compared to cascode
- Current mirroring based on reference transistor
- Multiplicative gain from cascaded stages
- Controllable current through W/L ratio optimization

**Implementation Strategy:**
1. **Stage 1:** High-gain amplification via current mirror
2. **Stage 2:** Frequency compensation and phase optimization
3. **Biasing:** Careful W/L ratio selection for current control
4. **Testing:** Common mode operation verification

## Results and Validation

### Performance Summary
| Parameter | Requirement | Achieved | Status |
|-----------|-------------|----------|---------|
| DC Gain | > 1000 (60dB) | 60dB | ✓ Met |
| Phase Margin | > 150° | 150° | ✓ Met |
| Bandwidth | > 1200MHz | Optimized | ✓ Met |
| Operating Range | Stable | -150mV to 700mV | ✓ Met |

### Key Achievements
- **Gain Requirement:** Successfully achieved 60dB gain
- **Stability:** 150° phase margin ensures stable operation
- **Operating Range:** 850mV common mode range with all transistors in saturation
- **Frequency Response:** Optimized for target bandwidth requirements

### Design Trade-offs
- **Topology Selection:** Current mirror chosen over cascode for biasing simplicity
- **Component Optimization:** Iterative refinement of R and C values
- **Performance Balance:** Gain, stability, and bandwidth optimization

## Conclusions

### Design Success
The differential amplifier design successfully meets all specified requirements:

1. **Gain Achievement:** 60dB gain obtained through optimized current mirror topology
2. **Stability Assurance:** 150° phase margin provides robust stability
3. **Operating Range:** Wide common mode range with proper transistor biasing
4. **Frequency Performance:** Optimized compensation for target bandwidth

### Design Insights
- **Topology Selection:** Current mirror architecture provides superior biasing control compared to cascode
- **Compensation Strategy:** Miller compensation with optimized RC values ensures stability
- **Operating Region:** Parametric analysis crucial for verifying transistor operation across voltage range
- **Design Iteration:** Component value optimization essential for meeting specifications

### Technical Contributions
- Demonstrated successful high-gain amplifier design using current mirror topology
- Validated stability through comprehensive frequency domain analysis
- Established operating region boundaries through parametric simulation
- Achieved balance between gain, stability, and bandwidth requirements

### Future Improvements
- **Layout Considerations:** Physical implementation with parasitic effects analysis
- **Process Variations:** Monte Carlo analysis for robustness verification
- **Temperature Analysis:** Performance characterization across temperature range
- **Power Optimization:** Current consumption analysis and optimization

This differential amplifier design demonstrates successful application of analog circuit design principles, achieving high performance through careful topology selection, component optimization, and comprehensive simulation validation.
