---
layout: project
title: "Eyes Off The Road: Lane-Keeping Assist Model"
math: true
description: "MAE 3260 - System Dynamics"
technologies: "MATLAB, Simulink"
image: "/assets/images/lka-topdown.png"
imagealt: "Top-down diagram of the car in the lane"
---

*Top-down diagram of the vehicle in the lane: lateral offset $y$, heading $\theta$, wheel angle $\delta$, wheelbase $L$, speed $V$, road drift $d(t)$ and lane-edge clearance $g$.*

# Overview

For our MAE 3260 final project, my partner Hayden Bergschneider and I modeled a corrective lane-keeping assist system for a car traveling at constant speed. The system decides when to steer the car back toward the center of the lane, how much to correct, and when to stop. We compared three cases: an open-loop system, an always-on PD controller, and a PD controller that only activates near the lane edge. The outputs are wheel angle and distance to the edge of the lane.

I derived the ODEs and modeled the system with no controller input. Hayden built the Simulink model and designed the controller.

# Assumptions

- the car is a kinematic bicycle that rolls without slipping
- constant forward speed of 25 m/s on a straight road
- small angles
- no human steering input, only the wheel command
- road unevenness is modeled as the lateral velocity $d(t)$ it would produce, not as a force

# ODE Derivation

**Lateral position.** The rear axle moves at speed $V$ along heading $\theta$, so its velocity perpendicular to the lane is $V\sin\theta$. Adding the road drift:

$$\dot{y} = V\sin\theta + d(t)$$

**Heading.** The car rotates about a point on the line through the rear axle, and the geometry gives $\tan\delta = L/R$:

$$\dot{\theta} = \frac{V}{R} = \frac{V}{L}\tan\delta$$

**Steering.** The actuator can't reach the commanded angle instantly, so it's modeled as a first-order lag with $\tau = 0.08$ s:

$$\dot{\delta} = \frac{\delta_{cmd} - \delta}{\tau}$$

**Linearization.** Lane keeping is about staying close to straight driving, so we linearize around $\theta = \delta = 0$. From the Taylor series, the relative errors of $\sin\theta \approx \theta$ and $\tan\delta \approx \delta$ are about $\theta^2/6$ and $\delta^2/3$. At the steering limit that's under 0.05%, so the linear model holds:

$$\dot{y} = V\theta + d(t), \qquad \dot{\theta} = \frac{V}{L}\delta, \qquad \dot{\delta} = \frac{\delta_{cmd} - \delta}{\tau}$$

with $V = 25$ m/s, $L = 2.68$ m and $\tau = 0.08$ s.

**Outputs.** The outputs are the wheel angle $\delta$ and the clearance to the nearest lane edge. With a 3.7 m lane and a 1.85 m wide car:

$$g = \frac{w_{lane} - w_{car}}{2} - \lvert y \rvert = 0.925 - \lvert y \rvert$$

# State Space and Transfer Functions

With $x = [y \;\; \theta \;\; \delta]^T$ and $u = [\delta_{cmd} \;\; d]^T$:

$$
A = \begin{bmatrix} 0 & V & 0 \\ 0 & 0 & V/L \\ 0 & 0 & -1/\tau \end{bmatrix}, \qquad
B = \begin{bmatrix} 0 & 1 \\ 0 & 0 \\ 1/\tau & 0 \end{bmatrix}, \qquad
C = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad D = 0
$$

Taking the Laplace transform of each ODE with zero initial conditions and combining by superposition:

$$
Y(s) = \underbrace{\frac{V^2}{L}\cdot\frac{1}{s^2(\tau s + 1)}}_{G(s)}\,\Delta_{cmd}(s) + \frac{1}{s}D(s)
$$

![Open-loop block diagram]({{ "/assets/images/lka-block-diagram.png" | relative_url }}){: style="max-width:100%; width:750px; height:auto; display:block; margin:1em auto;"}

*Open-loop block diagram in the Laplace domain: expanded form (top) and simple form (bottom). There is no feedback from $Y(s)$ to $\Delta_{cmd}(s)$.*

# Open-Loop Poles

Since $A$ is upper triangular, the characteristic equation is just the product of its diagonal:

$$\det(sI - A) = s^2\left(s + \frac{1}{\tau}\right) = 0$$

That gives a double pole at $s = 0$ from the two integrations, and a pole at $-1/\tau = -12.5$ from the steering actuator lag. The double pole at the origin means the open-loop system is not asymptotically stable: nothing pulls the car back to center, so any drift stays as a permanent offset.

# Results

| | Open Loop | Always-On PD | Active PD |
|---|---|---|---|
| Max displacement (m) | 1.3 | 0.6 | 0.6 |
| Final displacement (m) | 0.7 | 0.0009 | 0.0049 |
| Max wheel angle (deg) | 0 | 0.297 | 0.482 |
| Active time (s) | 0 | 20 | 14 |
| Leaves lane | Yes | No | No |

With no controller, the car drifts out to 1.3 m from center, past the 0.925 m limit, and leaves the lane. Both controllers keep it in the lane. The always-on controller gives a smoother ride, but the active controller runs for less time, which is closer to what you want from lane assist: help when the car is leaving the lane, not a car that drives itself.

# My Role

- Derived the nonlinear and linearized ODEs from the vehicle geometry
- Built the state-space model, transfer functions and open-loop block diagrams
- Analyzed open-loop poles and stability
