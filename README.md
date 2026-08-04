# Hi, I'm danmuji354 — ECE & Control Systems

I build reproducible control software across nonlinear dynamics, state estimation, constrained optimization, electric drives, energy systems, and embedded software-in-the-loop validation.

## Featured control engineering portfolio

| Project | Control focus | Verified headline result | Stack |
|---|---|---|---|
| [Cart-Pole Robust Control Lab](https://github.com/danmuji354/cartpole-robust-control-lab) | Energy shaping, LQR, uncertainty | 100/100 plants stabilized at ±10% parameter variation | Python, SciPy |
| [Quadrotor LQG Fault Tolerance](https://github.com/danmuji354/quadrotor-lqg-fault-tolerance) | EKF, LQG, sensor faults | 0.0074m nominal position RMSE | Python, SciPy |
| [Vehicle Path Tracking MPC](https://github.com/danmuji354/vehicle-path-tracking-mpc) | Pure Pursuit, LQR, NMPC | 0.322m RMSE, 12.6ms median MPC solve | Python, SciPy |
| [PMSM Control Digital Twin](https://github.com/danmuji354/pmsm-control-digital-twin) | FOC, predictive current control | 4.08% speed RMSE, zero voltage violations | Python, NumPy |
| [DC Microgrid Robust MPC](https://github.com/danmuji354/dc-microgrid-robust-mpc) | Droop, nominal/robust MPC | Robust worst-case voltage IAE 0.0339V·s | Python, NumPy |
| [Embedded Control SIL Bench](https://github.com/danmuji354/embedded-control-sil-bench) | C++ control runtime, SIL | 1kHz, zero deadline misses, sanitizer clean | C++20, CMake |

## Engineering principles

- Derive and test the plant before tuning the controller.
- Compare controllers on matched, seeded scenarios.
- Keep physical constraints visible in code and metrics.
- Publish machine-readable results, not only plots.
- Separate reproducible software timing from hard real-time claims.

Every featured repository includes a short quick start, model notes, deterministic tests, GitHub Actions, generated benchmark artifacts, citations, third-party notices, and an MIT license for original code.

## Current interests

Model predictive control, robust and fault-tolerant control, autonomous systems, electric drives, state estimation, and embedded control software.

