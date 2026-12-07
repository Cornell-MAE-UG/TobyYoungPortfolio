---
layout: project
title: Aircraft Pitch Control
description: Building a state-space model of aircraft pitch with actuator, sensor, and turbulence dynamics
image: 
---

## Overview

For the MAE 3260 final group project, our group studied aircraft pitch control: how to keep a fixed-wing aircraft in straight, level flight when turbulence pushes on it. My part was the **state-space model**, the single model that the rest of the group's work plugs into. It combines the aircraft's pitch dynamics, an elevator actuator, a pitch-rate sensor with noise, and a turbulence (gust) disturbance into one set of equations, $$\dot{x} = Ax + Bu$$ and $$y = Cx + Du$$.

![Full state-space model, color-coded by subsystem](/assets/images/state_space_model.png)
<!-- TODO: move state_space_model.png into your assets folder and fix the path above -->

## Assumptions

1. **Short-period, linearized.** The model describes small perturbations about steady, level flight at constant airspeed and altitude. Pitch decouples from lateral motion and reduces to three states: angle of attack $$\alpha$$, pitch rate $$q$$, and pitch angle $$\theta$$.
2. **Baseline aircraft.** The aircraft block is the University of Michigan CTMS pitch model, based on Boeing commercial aircraft data.
3. **First-order actuator and sensor.** Time constants $$\tau_a = 0.05$$ s and $$\tau_s = 0.015$$ s.
4. **Gust enters through angle of attack.** A vertical gust $$w_g$$ changes the effective angle of attack by $$w_g / V$$, where $$V$$ is airspeed.

## Derivation

### Aircraft

The Michigan model is already in state-variable form, with states $$[\alpha, q, \theta]$$, elevator deflection $$\delta$$ as the input, and $$\theta$$ as the output:

$$
\begin{aligned}
\dot{\alpha} &= -0.313\,\alpha + 56.7\,q + 0.232\,\delta \\
\dot{q} &= -0.0139\,\alpha - 0.426\,q + 0.0203\,\delta \\
\dot{\theta} &= 56.7\,q
\end{aligned}
$$

### Actuator

The elevator cannot move instantly, so $$\delta$$ becomes a state driven by the command $$\delta_{cmd}$$. In matrix form, the $$\delta$$ column moves from $$B$$ into $$A$$:

$$
\dot{\delta} = -\frac{1}{\tau_a}\,\delta + \frac{1}{\tau_a}\,\delta_{cmd}
$$

### Pitch-rate sensor

The sensor reads pitch rate through a first-order lag and adds noise $$n$$. Michigan scales $$q$$ by 56.7, so the true pitch rate is $$56.7\,q$$:

$$
\dot{q}_m = \frac{56.7}{\tau_s}\,q - \frac{1}{\tau_s}\,q_m, \qquad y_q = q_m + n
$$

Because $$n$$ adds directly to the measurement, it enters through $$D$$, not $$B$$.

### Gust disturbance

White noise $$w$$ drives a third-order von Kármán gust filter. Karen Chen derived its constants from the von Kármán turbulence model (see her section of the project). I wrote it in controllable canonical form (Ogata, Eq. 9-3) so it fits the state-space structure:

$$
H_g(s) = \frac{b_2 s^2 + b_1 s + b_0}{s^3 + a_2 s^2 + a_1 s + a_0}
$$

$$
\begin{aligned}
\dot{x}_{g1} &= x_{g2} \\
\dot{x}_{g2} &= x_{g3} \\
\dot{x}_{g3} &= -a_0\,x_{g1} - a_1\,x_{g2} - a_2\,x_{g3} + w \\
w_g &= b_0\,x_{g1} + b_1\,x_{g2} + b_2\,x_{g3}
\end{aligned}
$$

The gust shifts the effective angle of attack to $$\alpha + w_g/V$$. Since $$\alpha$$ appears in the $$\dot{\alpha}$$ and $$\dot{q}$$ equations, the gust adds one term to each:

$$
\begin{aligned}
\dot{\alpha} &= -0.313\,\alpha + 56.7\,q + 0.232\,\delta + k_\alpha\,w_g \\
\dot{q} &= -0.0139\,\alpha - 0.426\,q + 0.0203\,\delta + k_q\,w_g
\end{aligned}
\qquad k_\alpha = -\frac{0.313}{V},\quad k_q = -\frac{0.0139}{V}
$$

Substituting $$w_g = b_0 x_{g1} + b_1 x_{g2} + b_2 x_{g3}$$ puts these terms in the first two rows of $$A$$.

### Assembly

The full model has state $$x = [\alpha,\, q,\, \theta,\, \delta,\, q_m,\, x_{g1},\, x_{g2},\, x_{g3}]^T$$, input $$u = [\delta_{cmd},\, w,\, n]^T$$, and output $$y = [\theta,\, y_q]^T$$.

The actuator and gust states drive the aircraft, and the sensor reads it, but the aircraft never drives the actuator or the gust filter, and the sensor drives nothing. This makes $$A$$ block-triangular, so the poles of the full model are just the poles of each block together, and adding the actuator, sensor, and gust does not move the aircraft's own poles.

## The full model

$$
x = \begin{bmatrix} \alpha \\ q \\ \theta \\ \delta \\ q_m \\ x_{g1} \\ x_{g2} \\ x_{g3} \end{bmatrix}, \quad
u = \begin{bmatrix} \delta_{cmd} \\ w \\ n \end{bmatrix}, \quad
y = \begin{bmatrix} \theta \\ y_q \end{bmatrix}
$$

$$
A = \begin{bmatrix}
-0.313 & 56.7 & 0 & 0.232 & 0 & k_\alpha b_0 & k_\alpha b_1 & k_\alpha b_2 \\
-0.0139 & -0.426 & 0 & 0.0203 & 0 & k_q b_0 & k_q b_1 & k_q b_2 \\
0 & 56.7 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & -\frac{1}{\tau_a} & 0 & 0 & 0 & 0 \\
0 & \frac{56.7}{\tau_s} & 0 & 0 & -\frac{1}{\tau_s} & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0 & -a_0 & -a_1 & -a_2
\end{bmatrix}
$$

$$
B = \begin{bmatrix}
0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \\ \frac{1}{\tau_a} & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 1 & 0
\end{bmatrix}, \quad
C = \begin{bmatrix}
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 & 0 & 0
\end{bmatrix}, \quad
D = \begin{bmatrix}
0 & 0 & 0 \\ 0 & 0 & 1
\end{bmatrix}
$$

With the group's final constants ($$\tau_a = 0.05$$ s, $$\tau_s = 0.015$$ s, $$V = 236$$ m/s, and the gust coefficients from Karen's model), the numerical $$A$$ matrix is:

$$
A = \begin{bmatrix}
-0.313 & 56.7 & 0 & 0.232 & 0 & -4.96\times10^{-4} & -4.401\times10^{-3} & -1.758\times10^{-3} \\
-0.0139 & -0.426 & 0 & 0.0203 & 0 & -2.20\times10^{-5} & -1.955\times10^{-4} & -7.81\times10^{-5} \\
0 & 56.7 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & -20 & 0 & 0 & 0 & 0 \\
0 & 3780 & 0 & 0 & -66.67 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 & 0 & -0.0977 & -0.9937 & -2.482
\end{bmatrix}
$$

and $$B$$ has $$1/\tau_a = 20$$ in its fourth row. The gust constants are $$a = [0.0977,\; 0.9937,\; 2.482]$$ and $$b = [0.3740,\; 3.318,\; 1.326]$$, with $$k_\alpha = -1.326\times10^{-3}$$ and $$k_q = -5.890\times10^{-5}$$.

## Verification

I checked the model's structure and behavior with the final constants:

| Check | Result |
|---|---|
| Poles (`eig(A)`) | 8 poles: $$0$$ and $$-0.37 \pm 0.89j$$ (aircraft short period, $$\omega_n \approx 0.96$$ rad/s, $$\zeta \approx 0.39$$), $$-20$$ (actuator), $$-66.7$$ (sensor), and $$-2.01$$, $$-0.316$$, $$-0.154$$ (gust filter). Only the integrator at 0 ($$\theta$$) is not asymptotically stable. |
| Transfer function | $$\delta_{cmd} \to \theta$$ matches Michigan's $$\frac{1.151s + 0.1774}{s^3 + 0.739s^2 + 0.921s}$$ times the actuator factor $$\frac{1}{\tau_a s + 1}$$. |
| Controllability | With $$\delta_{cmd}$$ alone, the three gust modes are uncontrollable, as expected because $$w$$ drives them. With $$[\delta_{cmd},\, w]$$ all 8 modes are controllable. |
| Observability | With $$y = [\theta,\, y_q]$$ all 8 modes are observable, though the gust modes only weakly because the gust coupling is small. With pitch rate alone, the $$\theta$$ integrator is unobservable. |

## What I learned and limitations

- **State-space as a common interface.** Writing the model so that each subsystem is a separate block let my teammates' work drop in without changing the aircraft equations. The block structure also made the model easy to verify, since the poles of each block can be checked on their own.
- **Pitch rate alone is not enough.** Because $$\theta$$ feeds no other state, a pitch-rate gyro cannot reconstruct pitch angle. A realistic controller needs an attitude measurement or an observer. My output $$\theta$$ is ideal, so a controller built on this model should account for that.
- **Linearization limits.** The model is valid only for small motions around steady, level flight, and it neglects the slow phugoid mode. Large maneuvers or very different flight conditions would need a nonlinear model.

## How this fits the group's project

- **Requirements:** Gurjot Gill defined the pitch-tracking requirements (overshoot, settling time, steady-state error) that a controller on this model is evaluated against. [Gurjot's portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-Gurjot-Gill/projects/aircraft-pitch/)
- **Actuator and sensor:** Mateo Garces provided the actuator and sensor time constants and the sensor noise level used in my model.
- **Turbulence and simulation:** Karen Chen derived the von Kármán gust constants used in the gust filter and is building the combined MATLAB simulation.

<!-- TODO: add a link to Karen's and Mateo's portfolio pages once they are published -->