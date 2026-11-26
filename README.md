# LQR-Controlled Quadrotor for Industrial Inspection

> **Status:** Work in Progress (Independent Control Engineering Project)

## Overview
An independent control engineering project focused on modeling and simulating a **quadrotor UAV** controlled by an **LQR (Linear Quadratic Regulator)** controller for industrial inspection applications, exploring modern optimal control strategies beyond classical approaches.

## Planned Scope & Roadmap
- [ ] Quadrotor nonlinear flight dynamics formulation and hover-point linearization
- [ ] State-space representation (A, B, C, D matrices) and controllability/observability analysis
- [ ] LQR flight controller design and Q, R weighting matrix tuning
- [ ] Simulation testing for trajectory tracking and disturbance rejection during inspection tasks
- [ ] Performance analysis and final code release

## Planned Repository Structure
- `modeling/` — Quadrotor mathematical derivation and state-space models
- `control/` — LQR gain computation scripts and Simulink flight control models
- `results/` — Attitude/position response, tracking error, and stability plots
- `docs/` — Technical notes and control analysis summary

## Tools & Technologies
MATLAB | Simulink | Control System Toolbox
