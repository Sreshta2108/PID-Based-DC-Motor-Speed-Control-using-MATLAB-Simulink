# DC Motor Speed Control using PID Controller

**Tools & Technologies:** MATLAB, Simulink, SimPowerSystems, Control System Toolbox

---

## Overview

A closed-loop PID speed control system for a DC motor, simulated in MATLAB Simulink. The controller maintains the motor at a reference speed of 1500 RPM under varying load conditions, with near-zero overshoot and fast settling — applicable to drive systems in solar trackers, industrial actuators, and servo applications.

---

## System Architecture

```
Reference (1500 RPM) ──► [Summing Junction] ──► [PID Controller] ──► [Voltage Source] ──► [DC Motor]
                                 ▲                                                              │
                                 └──────────────── [Speed Feedback: rad/s → RPM] ◄─────────────┘
```

---

## Simulink Model

![Simulink Model](images/model.png)

The final model includes:
- **Reference block** — constant 1500 RPM setpoint
- **Summing junction** — computes error (reference − measured speed)
- **PID(s) block** — controller with tuned gains applied
- **Controlled Voltage Source** — converts PID output to armature voltage
- **DC Motor (SimPowerSystems)** — with field voltage = 12V constant
- **−K gain block** — converts motor speed from rad/s to RPM (K = 60/2π = 9.549)
- **out.speed / out.t** — workspace logging blocks for `stepinfo()` analysis
- **Scope1** — monitors armature current
- **Scope2** — monitors motor speed (RPM)

---

## PID Tuning

### Before Tuning — Default Gains (Kp=1, Ki=1, Kd=0)

![Before Tuning](images/before_pid.png)

With default gains, the motor overshoots to ~2000 RPM (33% overshoot), oscillates near the setpoint, and takes ~3.5 seconds to settle. This unstable, sluggish response motivated systematic tuning.

### Tuning Process — MATLAB Control System Toolbox

Gains were computed using MATLAB's PID Tuner (`pidtune`), which linearizes the motor plant model and computes optimal Kp, Ki, Kd values for a target bandwidth and stability margin.

### Controller Parameters

![PID Parameters](images/parameters.png)

| Parameter | Before (Default) | After (Tuned) |
|-----------|-----------------|---------------|
| Kp | 1 | 0.14942 |
| Ki | 1 | 2.4867 |
| Kd | 0 | 0.0020143 |
| Rise time | 14.7 ms | 61.5 ms |
| Settling time | 1.2 s | 0.201 s |
| Overshoot | 34.1% | 6.8% |
| Phase margin | 31.1° | 69° |

The tuned gains trade a marginally slower rise time for dramatically improved stability — overshoot reduced from 34% to 6.8% and phase margin improved from 31° to 69°, well within the stable zone.

### Before vs After — PID Tuner Step Plot

![Before vs After Tuning](images/result.png)

The dashed line shows the default block response (34% overshoot, 1.2s settling). The solid line shows the tuned response (6.8% overshoot, 0.2s settling). Both settle to the same final value — the difference is entirely in transient behavior.

### Tuned Response (Zoomed)

![Tuned Response Zoomed](images/after_pid.png)

Zoomed view of the tuned response over 0.35 seconds. Rise time is clearly visible at ~60 ms, with a small controlled overshoot peaking at ~0.12s and settling cleanly by ~0.25s. No oscillation after settling.

---

## Simulation Results

### Step Response — After Tuning (Simulink Scope)

![Step Response](images/after.png)

The tuned controller running in the full nonlinear Simulink simulation confirms the PID Tuner predictions. Motor speed reaches 1500 RPM with minimal overshoot and holds steady — validating that the linearized tuning translates correctly to the actual simulation.

### Disturbance Rejection Test

![Disturbance Test](images/present.png)

A step load torque was applied at the TL (load torque) port at t = 5s to simulate a sudden mechanical load on the motor shaft. The speed briefly dips below 1500 RPM but the controller detects the error and increases armature voltage, recovering to 1500 RPM within ~0.5s. This confirms the controller is robust under real operating conditions, not just at startup.

### Armature Current (Scope 1)

![Armature Current](images/current.png)

The armature current starts at ~200A at t = 0 (inrush current) as the motor accelerates from rest against full voltage. As the motor speeds up, back-EMF increases and reduces the effective voltage across the armature, causing current to drop rapidly. Steady-state running current settles at ~30A. This behavior is physically correct and consistent with DC motor theory.

---

## Final Performance Metrics

| Metric | Value |
|--------|-------|
| Reference speed | 1500 RPM |
| Rise time | ~60 ms |
| Settling time | ~90 ms |
| Overshoot | ~0.009% (Simulink scope) |
| Steady-state error | ~0 RPM |
| Disturbance recovery | ~0.5s after step load at t=5s |

---

## How to Run

1. Open MATLAB (R2020a or later recommended)
2. Ensure the following toolboxes are installed:
   - Simulink
   - Simscape Electrical (SimPowerSystems)
   - Control System Toolbox
3. Open `dc_motor_pid.slx`
4. Click **Run** in the Simulink toolbar
5. Open Scope2 to view speed response, Scope1 for armature current

To extract performance metrics after running:
```matlab
info = stepinfo(out.speed.signals.values, out.t, 1500)
```

---

## Key Learnings

- Built and debugged a SimPowerSystems DC motor model including armature circuit, field winding supply, and mechanical load port
- Understood the physical role of each PID term: P for proportional response speed, I for eliminating steady-state error, D for damping transient oscillations
- Used `pidtune` (Control System Toolbox) to compute optimal gains from the linearized plant model, then validated the result against the full nonlinear Simulink simulation
- Tested controller robustness through both reference tracking (startup) and disturbance rejection (step load torque), which are the two standard validation tests for any speed controller
- Extracted and interpreted quantitative performance metrics using `stepinfo()` — rise time, settling time, overshoot, and steady-state error

---

## Applications

- Solar tracker azimuth/elevation drive motor control
- Industrial conveyor and pump speed regulation  
- Servo positioning systems
- Any DC drive application requiring precise speed regulation under variable mechanical load

---

## Author

Kakanooru Sai Sreshta — B.Tech Electrical & Electronics Engineering, NIT Warangal
