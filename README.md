# Particle Swarm Optimization for Maximum Power Point Tracking

![Research](https://img.shields.io/badge/Research-Experimental-blue?style=for-the-badge)
![Convergence Time Reduction](https://img.shields.io/badge/Convergence_Time_Reduction-55.1%25-success?style=for-the-badge)
![Shading Patterns](https://img.shields.io/badge/Shading_Patterns-15-blue?style=for-the-badge)
![Strategies Compared](https://img.shields.io/badge/Strategies_Compared-4-orange?style=for-the-badge)
![Hardware Validation](https://img.shields.io/badge/Hardware-Validated-success?style=for-the-badge)
![Conference](https://img.shields.io/badge/IEEE-PESTSE_2018-00629B?style=for-the-badge)

## Overview

An experimental research project investigating Particle Swarm Optimization (PSO)-based Maximum Power Point Tracking (MPPT) in photovoltaic systems operating under partial shading conditions.

The study evaluates four inertia weight strategies to improve convergence speed while tracking the global maximum power point.

The proposed approach was evaluated through MATLAB Simulink simulations and validated through hardware implementation.

> [!IMPORTANT]
> The proposed Modified Global-Local Best Inertia Weight (MGLbestIW) strategy achieved a **55.1% reduction in average convergence time** compared with the constant inertia weight strategy and demonstrated the fastest convergence across **all 15 evaluated shading patterns**.

---

## Research Highlights

| Metric | Result |
|---|---:|
| Optimization strategies evaluated | 4 |
| Partial shading patterns tested | 15 |
| Average baseline convergence time | 3.665 seconds |
| Average proposed strategy convergence time | 1.645 seconds |
| Reduction in average convergence time | **55.1%** |
| Fastest convergence across tested patterns | **15/15** |
| Simulation validation | Completed |
| Hardware validation | Completed |
| Conference presentation | IEEE PESTSE 2018 |

---

## Research Background

Under uniform solar irradiance, photovoltaic (PV) arrays typically exhibit a single maximum power point.

However, under partial shading conditions (PSC), the power-voltage characteristics become multimodal, resulting in multiple local peaks and a global maximum power point.

Conventional MPPT techniques may converge to a local maximum rather than identifying the global maximum, limiting the power extracted from the photovoltaic array.

Particle Swarm Optimization provides a global search mechanism inspired by the collective behavior of biological populations.

This research investigates how different inertia weight strategies influence the convergence behavior and tracking performance of PSO-based MPPT.

## Research Objectives

- Apply Particle Swarm Optimization to maximum power point tracking.
- Investigate the effect of inertia weight on algorithm convergence.
- Compare constant and dynamic inertia weight strategies.
- Evaluate performance across multiple partial shading conditions.
- Improve global maximum power point tracking speed.
- Validate simulation observations through hardware implementation.

---

## Optimization Strategies

Four inertia weight strategies were evaluated.

| Strategy | Abbreviation | Description |
|---|---|---|
| Constant Inertia Weight | CIW | Maintains a fixed inertia weight throughout optimization |
| Simulated Annealing Inertia Weight | SAIW | Gradually reduces inertia weight based on iteration progression |
| Global-Local Best Inertia Weight | GLbestIW | Adjusts inertia weight using global and personal best values |
| Modified Global-Local Best Inertia Weight | MGLbestIW | Proposed dynamic strategy based on the relationship between personal best and global best |

### Proposed Approach

The Modified Global-Local Best Inertia Weight strategy dynamically adjusts inertia weight based on the relationship between a particle's personal best and the swarm's global best.

Unlike iteration-dependent strategies, the proposed approach adapts according to the current optimization state.

The objective is to maintain effective global exploration while improving convergence as particles approach the maximum power point.

---

## Research Methodology

```mermaid
flowchart TD
    A[Research Problem] --> B[Literature Review]
    B --> C[PSO-Based MPPT Design]
    C --> D[Four Inertia Weight Strategies]
    D --> E[MATLAB Simulink Implementation]
    E --> F[Evaluation Across 15 Shading Patterns]
    F --> G[Comparative Performance Analysis]
    G --> H[Hardware Implementation]
    H --> I[Experimental Validation]
    I --> J[Results and Conclusions]
```

### Experimental Evaluation

The research methodology involved:

1. Reviewing existing maximum power point tracking techniques.
2. Implementing Particle Swarm Optimization for partially shaded photovoltaic arrays.
3. Implementing four alternative inertia weight strategies.
4. Simulating the approaches under 15 different shading patterns.
5. Measuring and comparing convergence times.
6. Validating comparative performance through hardware implementation.

---

## System Architecture

```mermaid
flowchart LR
    A[Photovoltaic Array] --> B[DC-DC Boost Converter]
    B --> C[Electrical Load]
    A --> D[Voltage and Current Measurements]
    B --> E[Output Voltage Measurement]
    D --> F[PSO-Based MPPT Controller]
    E --> F
    F --> G[Reference Voltage and Duty Cycle]
    G --> H[PWM Control Signal]
    H --> B
```

The MPPT controller uses voltage and current measurements to evaluate photovoltaic power output and determine the operating point.

Particle Swarm Optimization updates candidate reference voltages, while the converter adjusts the operating voltage of the photovoltaic array.

---

## Experimental Setup

### Simulation Environment

| Component | Specification |
|---|---|
| Simulation software | MATLAB R2016b |
| Modeling environment | Simulink |
| Photovoltaic array | 3 x 1 PV array |
| Optimization algorithm | Particle Swarm Optimization |
| Number of particles | 4 |
| Inertia weight strategies | 4 |
| Shading patterns | 15 |
| Power converter | DC-DC boost converter |
| Evaluation metric | Convergence time |

### Hardware Implementation

- Arduino UNO-based MPPT controller
- 100 kHz DC-DC boost converter
- Input voltage and current measurements
- Output voltage measurement
- MOSFET driver circuit
- Pulse-width modulation
- Experimental validation of optimization strategies

---

## Results and Performance Evaluation

### Average Convergence Time

The following results represent the average convergence time across all 15 shading patterns evaluated in the original study.

| Inertia Weight Strategy | Average Time (seconds) | Reduction vs. CIW |
|---|---:|---:|
| CIW (Baseline) | 3.665 | — |
| SAIW | 3.020 | 17.6% |
| GLbestIW | 2.563 | 30.1% |
| **MGLbestIW (Proposed)** | **1.645** | **55.1%** |

### Performance Comparison

```text
CIW        ██████████████████  3.665 s
SAIW       ███████████████     3.020 s
GLbestIW   █████████████       2.563 s
MGLbestIW  ████████            1.645 s
```

Lower convergence time indicates better tracking speed.

### Detailed Experimental Results

Convergence time in seconds for each shading pattern:

| Shading Pattern | CIW | SAIW | GLbestIW | MGLbestIW |
|---:|---:|---:|---:|---:|
| 1 | 3.52 | 2.92 | 2.16 | **1.90** |
| 2 | 4.06 | 3.56 | 2.66 | **1.86** |
| 3 | 3.05 | 2.86 | 2.28 | **1.94** |
| 4 | 3.96 | 2.92 | 2.91 | **2.00** |
| 5 | 3.30 | 3.05 | 2.85 | **1.63** |
| 6 | 4.05 | 2.87 | 2.64 | **1.29** |
| 7 | 3.27 | 2.75 | 2.32 | **1.35** |
| 8 | 3.95 | 3.21 | 2.58 | **1.40** |
| 9 | 3.60 | 2.85 | 2.25 | **0.98** |
| 10 | 3.70 | 3.12 | 2.73 | **2.05** |
| 11 | 4.10 | 3.15 | 2.82 | **2.23** |
| 12 | 2.80 | 2.55 | 2.20 | **1.50** |
| 13 | 3.40 | 2.92 | 2.70 | **1.10** |
| 14 | 4.15 | 3.45 | 2.60 | **1.60** |
| 15 | 4.06 | 3.12 | 2.75 | **1.85** |
| **Average** | **3.665** | **3.020** | **2.563** | **1.645** |

Source: Table 1 of the original research paper.

### Key Findings

- The proposed MGLbestIW strategy achieved the fastest convergence across all 15 evaluated shading patterns.
- Average convergence time was reduced by approximately 55.1% compared with the constant inertia weight strategy.
- The shortest recorded convergence time for the proposed strategy was 0.98 seconds.
- Inertia weight selection significantly influenced the observed convergence behavior of PSO.
- The proposed dynamic strategy was independent of the iteration number.
- Hardware implementation supported the comparative performance observations.

---

## Research Contributions

- Application of swarm intelligence to photovoltaic power optimization.
- Comparative evaluation of four inertia weight strategies.
- Investigation of dynamic inertia weight selection.
- Development and evaluation of a modified global-local best inertia weight strategy.
- Simulation-based performance measurement.
- Experimental hardware validation.
- Collaborative academic research and conference presentation.

## Research Limitations

The findings are based on the photovoltaic array configuration, algorithm parameters, and shading patterns evaluated in the original study.

Performance under other photovoltaic configurations, environmental conditions, and optimization parameters may differ.

The comparative results should therefore be interpreted within the experimental conditions of the research.

---

## Technologies and Research Methods

| Category | Technologies and Methods |
|---|---|
| Artificial Intelligence | Swarm Intelligence |
| Optimization | Particle Swarm Optimization |
| Scientific Computing | MATLAB, Simulink |
| Mathematical Methods | Numerical Optimization |
| Research Methods | Experimental Design, Comparative Analysis |
| Performance Evaluation | Convergence Time Measurement |
| Engineering | Control Systems, Power Electronics |
| Embedded Systems | Arduino UNO |
| Validation | Simulation and Hardware Implementation |

## Areas of Application

- Applied Artificial Intelligence
- Optimization Algorithms
- Swarm Intelligence
- Renewable Energy Systems
- Photovoltaic Systems
- Control Systems
- Experimental Research
- Engineering Performance Evaluation

---

## Conference Paper

**A Particle Swarm Optimization Based Maximum Power Point Tracking Scheme Employing Dynamic Inertia Weight Strategies**

**Authors:** Suraj Joshi, Vaishnavi Shetty, and R. Subha.

**Conference:** 2018 IEEE Biennial International Conference on Power and Energy Systems: Towards Sustainable Energy (PESTSE 2018).

**Institution:** Department of Electrical and Electronics Engineering, Sir M. Visvesvaraya Institute of Technology, Bengaluru, India.

**Conference Presentation:** January 2018.

### Citation

```bibtex
@conference{joshi2018pso,
  author    = {Suraj Joshi and Vaishnavi Shetty and R. Subha},
  title     = {A Particle Swarm Optimization Based Maximum
               Power Point Tracking Scheme Employing Dynamic
               Inertia Weight Strategies},
  booktitle = {2018 IEEE Biennial International Conference
               on Power and Energy Systems:
               Towards Sustainable Energy (PESTSE)},
  year      = {2018}
}
```

---

## Project Status

Completed undergraduate experimental research project.

- Literature review — Completed
- Algorithm implementation — Completed
- MATLAB Simulink simulations — Completed
- Comparative performance evaluation — Completed
- Hardware validation — Completed
- Conference presentation — Completed

This repository currently documents the research background, methodology, experimental setup, and reported results.

Original simulation files and hardware implementation files are not currently included.

---

## Acknowledgments

This research was conducted collaboratively with Suraj Joshi and R. Subha, with support from the Department of Electrical and Electronics Engineering at Sir M. Visvesvaraya Institute of Technology.

## Researcher

**Vaishnavi Prasanna Shetty**

Co-author and undergraduate research team member.

Data Engineer | Analytics & Applied AI | Information Systems

MS in Computer Science, Illinois Institute of Technology

[LinkedIn](https://www.linkedin.com/in/vaishnavi-shetty-csgrad/) |
[GitHub](https://github.com/VaishDataRepo)
