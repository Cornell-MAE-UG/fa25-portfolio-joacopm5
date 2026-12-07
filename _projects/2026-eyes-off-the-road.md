---
layout: project
title: "Eyes Off The Road: Lane-Keeping Assist Model"
math: true
description: "MAE 3260 - System Dynamics"
technologies: "MATLAB, Simulink"
image: "/assets/images/lka-topdown.png"
imagealt: "Top-down diagram of the vehicle in the lane"
---

*Top-down diagram of vehicle in lane showing lateral offset y, heading angle θ, wheel angle δ, wheelbase L, forward speed V, road drift d(t), car width, lane width, and lane-edge clearance g.*

# Abstract

Our group studied corrective lane assist in a car traveling at a constant forward speed. The system takes two inputs: the car’s lateral position in the lane and a disturbance from an uneven road. We modeled how the system decides when to apply corrective steering to pull the car back toward the center of the lane. We also studied how the system decides how much to pull and when to stop pulling so it returns to the middle of the lane. We compared an open-loop system, a PD controller, and a threshold-activated PD controller. Our outputs are wheel angle and distance to the edge of the lane.

My part was the ODE derivation and modeling the system with no controller input. My partner Hayden Bergschneider did the Simulink modeling and the system with controller input.

# Vehicle Model and ODE Derivation

## System description and assumptions

The vehicle is modeled as four wheels turned into two. Both front wheels steer at the same time, and the back wheels are considered to be fixed. They are both separated by a wheelbase of length L. The reference point for the vehicle is the center of the back axle. We assume that the lane is straight, y is the lateral displacement of the vehicle from the center of the lane, θ is the heading of the vehicle relative to the direction of the lane, and δ is the angle of the front wheel relative to the body of the vehicle. The positive of all these parameters point towards the same side of the lane.

Assumptions:

1. Straight road, no curvature
2. Wheels roll without slip
3. There is no human steering input (only wheel input)
4. Small angle assumption
5. Constant forward speed of 25 m/s
6. The unevenness of the road isn't simulated by a force, but by the equivalent lateral velocity that force would produce

## Lateral Position

Assuming roll without slip, the rear axle of the vehicle moves with a heading θ at speed V. The velocity component perpendicular to the lane is Vsinθ. Adding the contribution of the road unevenness d(t), we get:

$$\dot{y} = V\sin\theta + d(t)$$

## Heading

Again, assuming roll without slip, we can see that the vehicle rotates about a center on the line through the rear axle. Moreover, from the geometry, we can calculate that the turning radius R satisfies tan(δ) = L/R. So, we get a formula for $\dot{\theta}$:

$$\dot{\theta} = \frac{V}{R} = \frac{V}{L}\tan\delta$$

## Steering

The steering cannot actuate the reference angle instantly. We model it as a first-order system with time constant τ = 0.08 s:

$$\tau\dot{\delta} + \delta = \delta_{cmd}$$

$$\dot{\delta} = \frac{\delta_{cmd} - \delta}{\tau}$$

## Linearization

The purpose of lane-keeping is to keep the car as close to straight driving as possible. Using this information, we linearize the model assuming θ = 0, δ = 0, sin(θ) = θ, tan(δ) = δ. We can also use the Taylor-series approximation of sine and tangent to calculate that the relative error of the approximation is roughly θ²/6 and δ²/3, respectively. Plugging in the steering limit, the error is below 0.05%, so we can say that the linear model is accurate. Now compiling all of the previously derived ODE's and applying the linearization:

$$\dot{y} = V\theta + d(t)$$

$$\dot{\theta} = \frac{V}{L}\delta$$

$$\dot{\delta} = \frac{\delta_{cmd} - \delta}{\tau}$$

With V = 25 m/s, L = 2.68 m, and τ = 0.08 s.

## Outputs

The outputs of this system are the wheel angle δ and the distance to the closest edge of the lane g:

$$g = \frac{w_{lane} - w_{car}}{2} - \lvert y \rvert$$

w<sub>lane</sub> and w<sub>car</sub> are constants, so g is simply:

$$g = 0.925 - \lvert y \rvert$$

# Modeling the system with no controller input

## State-space form

We can write our three linearized ODEs in state-space form with $\dot{x} = Ax + Bu$ and $y = Cx + Du$.

$$
\begin{bmatrix} \dot{y} \\ \dot{\theta} \\ \dot{\delta} \end{bmatrix} =
\begin{bmatrix} 0 & V & 0 \\ 0 & 0 & V/L \\ 0 & 0 & -1/\tau \end{bmatrix}
\begin{bmatrix} y \\ \theta \\ \delta \end{bmatrix} +
\begin{bmatrix} 0 & 1 \\ 0 & 0 \\ 1/\tau & 0 \end{bmatrix}
\begin{bmatrix} \delta_{cmd} \\ d \end{bmatrix}
$$

$$
\begin{bmatrix} y \\ \delta \end{bmatrix} =
\begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}
\begin{bmatrix} y \\ \theta \\ \delta \end{bmatrix} +
\begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix}
\begin{bmatrix} \delta_{cmd} \\ d \end{bmatrix}
$$

## Laplace Transform

Taking the Laplace transform of each ODE, considering zero initial conditions, we get that:

$$sY(s) = V\Theta(s) + D(s)$$

$$s\Theta(s) = \frac{V}{L}\Delta(s)$$

$$s\Delta(s) = \frac{\Delta_{cmd}(s) - \Delta(s)}{\tau}$$

We can solve these equations by first rearranging the third equation and solving it for the transfer functions:

$$\frac{\Delta(s)}{\Delta_{cmd}(s)} = \frac{1}{\tau s + 1}, \qquad \Theta(s) = \frac{V}{Ls}\Delta(s), \qquad Y(s) = \frac{V}{s}\Theta(s) + \frac{D(s)}{s}$$

By superposition:

$$G(s) = \frac{Y(s)}{\Delta_{cmd}(s)} = \left(\frac{V^2}{L}\right)\cdot\frac{1}{s^2(\tau s + 1)}, \qquad \frac{Y(s)}{D(s)} = \frac{1}{s}$$

## Open-loop poles

The characteristic equation is det(sI - A) = 0. Since A is upper triangular, its determinant is the product of the diagonal terms:

$$\det(sI - A) = s \cdot s \cdot \left(s + \frac{1}{\tau}\right) = 0$$

$$s^2\left(s + \frac{1}{\tau}\right) = 0$$

The open loop poles of the system are a double pole at s = 0, and a pole at -1/τ. These match the denominator of G(s) and the eigenvalues of A on the diagonal.

The double pole at 0 comes from the two integrations, and the pole at -12.5 represents the lag of the steering actuator, which depends on τ. Since τ = 0.08 s, it is relatively fast. Since the drift is only integrated once, Y/D is 1/s.

![Open-loop block diagram]({{ "/assets/images/lka-block-diagram.png" | relative_url }}){: style="max-width:100%; width:750px; height:auto; display:block; margin:1em auto;"}

*Open-loop block diagram of the lane-keeping system in the Laplace domain. Expanded form (top) and simple form (bottom), with no feedback from Y(s) to Δcmd(s).*

# Final Results

We plugged our controller and conditions into the MATLAB simulations and modeled the system three times. One with an open loop. One with a constant closed loop. And one with a closed loop that would activate and deactivate based on the parameters above. We found that keeping our system on always seemed to provide a smoother ride, and the maximum wheel angle it implemented was less than that of the active controller. However, the active controller ran for less time. This is probably ideal because if it was always correct, the person would be fighting the controller to drive the car. We do not want an autonomous car but one that helps when you are leaving the lane.

| Data | Open Loop | Always On Loop | Active Loop |
|---|---|---|---|
| Max Displacement (m) | 1.3 | 0.6 | 0.6 |
| Final Displacement (m) | 0.7 | 0.0009 | 0.0049 |
| Max Wheel Angle (deg) | 0 | 0.297 | 0.482 |
| Active Time (s) | 0 | 20 | 14 |
| Leaves Lane | Yes | No | No |
