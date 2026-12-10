---
layout: project
title: "Torque Wrench Design & FEM Analysis"
math: true
description: "MAE 3270 - Mechanics of Engineering Materials"
technologies: "MATLAB, Autodesk Fusion, ANSYS Static Structural, Ansys Granta"
image: "/assets/images/wrench.png"
fontsize: 11pt
geometry: margin=1in
papersize: letter
pagestyle: empty
header-includes:
 - '\pagenumbering{gobble}'
 - '\usepackage{url}'
 - '\usepackage{enumitem}'
 - '\usepackage{graphicx}'
 - '\def\UrlBreaks{\do\/\do-\do\.\do\&\do\_\do?\do\#\do\=\do\%\do\~}'
 - '\makeatletter'
 - '\renewcommand{\section}{\@startsection{section}{1}{0pt}{2pt}{1pt}{\normalfont\Large\bfseries}}'
 - '\renewcommand{\subsection}{\@startsection{subsection}{2}{0pt}{1.5pt}{0.5pt}{\normalfont\large\bfseries}}'
 - '\makeatother'
---

# Overview

The goal was to design a non-ratcheting, 3/8 in drive torque wrench rated for 600 in-lbf that deflects at least 1 in laterally at the handle, while meeting safety factors of 2.0 on strength, 2.0 on fracture and 1.5 on fatigue. We checked a given M42 steel baseline with hand calcs and FEM, then sized, modeled and analyzed our own titanium design.

# My Role vs. Team

I worked on this with Hayden Bergschneider. I handled the analytical side: I wrote the MATLAB script that checks the baseline, works out the allowable stress from the yield, crack-growth and fatigue limits, and sizes the handle cross-section to hit the deflection target. I also ran the safety factor, weight and cost numbers. Hayden turned those dimensions into the Autodesk Fusion model and ran the ANSYS FEM on both the baseline and our design.

# The Baseline Design

## Results

### Hand Calculation

The baseline is an M42 steel wrench with a 16 in moment arm, a 0.45 in bending width ($h$), a 0.50 in thickness ($b$) and $E = 32$ Msi. I modeled it as a uniform, linear-elastic cantilever beam under small deflections, fixed at the drive and loaded at the handle end. At the rated torque:

$$
P = \frac{T}{L} = \frac{600\ \text{in-lbf}}{16\ \text{in}} = 37.5\ \text{lbf}
\qquad
I = \frac{b h^3}{12} = \frac{(0.50)(0.45)^3}{12} = 3.797 \times 10^{-3}\ \text{in}^4
$$

Maximum normal stress:

$$
\sigma_{max} = \frac{M c}{I} = \frac{(600)(0.225)}{3.797 \times 10^{-3}} = 35.56\ \text{ksi}
$$

Load point deflection:

$$
\delta = \frac{P L^3}{3 E I} = \frac{(37.5)(16)^3}{3(32 \times 10^6)(3.797 \times 10^{-3})} = 0.421\ \text{in}
$$

### FEM Calculation

The baseline FEM results came from the archived ANSYS model, which was run at 523.2 in-lbf rather than 600 in-lbf. The model is linear elastic, so the last column scales those results up to 600 in-lbf for a direct comparison.

![Baseline longitudinal normal stress (Z axis)]({{ "/assets/images/wrench-baseline-stress.png" | relative_url }}){: style="max-width:100%; width:750px; height:auto; display:block; margin:1em auto;"}

![Baseline directional deformation (X axis)]({{ "/assets/images/wrench-baseline-deformation.png" | relative_url }}){: style="max-width:100%; width:750px; height:auto; display:block; margin:1em auto;"}

| Quantity | Hand Calc (600 in-lbf) | FEM (523.2 in-lbf) | FEM scaled to 600 in-lbf | % Difference |
|---|---|---|---|---|
| Max normal stress | 35.56 ksi | 135.70 ksi | 155.6 ksi | +338% |
| Load point deflection | 0.421 in | 0.408 in | 0.468 in | +11% |

## Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

They differ by a lot. The FEM peak is about 4× the hand calc. Beam theory treats the wrench as a uniform cantilever, so it only predicts the nominal bending stress in the handle. The FEM captures the real drive geometry, including the sharp corners and the fixed support at the square drive, and the peak shows up right at the base of the drive, where those stress concentrations stack up. Peaks at sharp corners like that are also sensitive to mesh refinement, and the FEM fixture doesn't exactly match the ideal clamped end in the hand calc.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

They're much closer, within about 11% once both are at the same load. Deflection depends on the stiffness of the whole beam rather than one local peak, so the corner effects that blow up the stress barely affect it. What's left mostly comes from differences between the real geometry and boundary conditions and the idealized uniform beam.

# My Design

## Results

### CAD Model

![Improved torque wrench modeled in Autodesk Fusion]({{ "/assets/images/wrench-cad.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:1em auto;"}

| Dimension | Value | Dimension | Value |
|---|---|---|---|
| Overall length | 18.00 in | Moment arm | 16.00 in |
| Handle width ($h$) | 0.35 in | Handle thickness ($b$) | 0.60 in |
| Head width | 1.00 in | Square drive | 0.375 × 0.375 in |
| Drive height | 0.50 in | Clamped drive height | 0.40 in |

The narrower handle makes the wrench more flexible, which drives up the deflection. The wider head and a tapered transition avoid sudden changes in cross-section near the drive, and fillets smooth out the sharp edges that caused the stress peaks in the baseline.

To size the handle, I first found the allowable stress as the lowest of the three limits, using an assumed 0.04 in edge crack:

$$
\sigma_{allow} = \min\left(\frac{\sigma_y}{X_o},\ \frac{K_{IC}}{X_K \cdot 1.12\sqrt{\pi a}},\ \frac{\sigma_{f}}{X_S}\right) = \min(80.0,\ 86.0,\ 51.6) = 51.6\ \text{ksi}
$$

Then I aimed for 1.2 in of deflection to leave margin over the 1 in requirement. That gave a maximum bending width of $h \le 2\sigma_{allow}L^2 / (3E\delta)$. I chose $h = 0.35$ in and sized the thickness from the stress limit, $b \ge 6M/(\sigma_{allow}h^2)$, rounded up to 0.60 in.

### Material

I used Ansys Granta to screen the metals. The key metric is allowable stress divided by Young's modulus, because a material that can take more elastic strain lets the wrench deflect more without failing.

![Granta screening chart: yield strength / Young's modulus vs. price]({{ "/assets/images/wrench-granta-chart.png" | relative_url }}){: style="max-width:100%; width:700px; height:auto; display:block; margin:1em auto;"}

| Material | Yield limit (ksi) | Crack limit (ksi) | Fatigue limit (ksi) | Allowable (ksi) | Allowable / E |
|---|---|---|---|---|---|
| NIMONIC 942 | 69.0 | 69.3 | 60.3 | 60.3 | 2.08 × 10⁻³ |
| Al 2297-T87 | 26.2 | 32.1 | 8.0 | 8.0 | 0.69 × 10⁻³ |
| **Ti-13V-11Cr-3Al** | **80.0** | **86.0** | **51.6** | **51.6** | **3.17 × 10⁻³** |

We picked **Ti-13V-11Cr-3Al (beta titanium, solution treated and aged)** because it had the highest allowable-to-modulus ratio of the three. It costs more than the other two, but it machines faster than NIMONIC 942.

| Property | Value |
|---|---|
| Material | Ti-13V-11Cr-3Al, solution treated & aged |
| Young's modulus, $E$ | 16.3 Msi |
| Yield strength, $\sigma_y$ | 160 ksi |
| Fracture toughness, $K_{IC}$ | 68.3 ksi√in |
| Fatigue strength, $\sigma_f$ ($10^5$ cycles) | 77.4 ksi |
| Poisson's ratio, $\nu$ | 0.3165 |
| Density, $\rho$ | 0.174 lb/in³ |

### Loads & Boundary Conditions

We imported the Fusion model into ANSYS Static Structural. The upper 0.4 in of the 3/8 in square drive was fixed, which represents the drive seated in a socket. A 37.5 lbf lateral force was applied to the end face 16 in from the drive center, which is 600 in-lbf. In this model, longitudinal normal stress is along X and lateral deflection is along Y.

### FEM Stress Contour

![Improved design longitudinal normal stress (X axis)]({{ "/assets/images/wrench-improved-stress.png" | relative_url }}){: style="max-width:100%; width:750px; height:auto; display:block; margin:1em auto;"}

Longitudinal normal stress: maximum 53.38 ksi, minimum −53.40 ksi.

![Improved design maximum principal stress]({{ "/assets/images/wrench-improved-principal.png" | relative_url }}){: style="max-width:100%; width:750px; height:auto; display:block; margin:1em auto;"}

Maximum principal stress: peak tensile stress of 54.66 ksi.

### FEM Results Summary

| Quantity | Hand Calc | FEM | Requirement |
|---|---|---|---|
| Max normal stress | 48.98 ksi | 53.38 ksi | --- |
| Load point deflection | 1.465 in | 1.169 in | ≥ 1.00 in |
| Strength safety factor | 3.27 | 2.45 | ≥ 2.00 |
| Fracture safety factor | 3.51 | 3.15 | ≥ 2.00 |
| Fatigue safety factor | 1.58 | 1.45 | ≥ 1.50 |

The design clears the deflection, strength and fracture targets with room to spare. On fatigue, the hand calc meets the target at 1.58, but the FEM result of 1.45 falls 0.05 short. That FEM number comes from the local peak stress, and we think the gap is mostly a meshing effect. A finer mesh or a slightly thicker handle would be the next thing to check.

### Weight, Cost & Material Considerations

| Metric | Value |
|---|---|
| CAD volume | 5.078 in³ |
| Weight | 0.884 lb |
| Cost (raw material) | \$11.93 |

- **Recyclability:** Yes (Granta)
- **Machinability:** 22 sfm machining speed, so titanium is slow to cut. Machining the wider head also takes more stock, which adds time and waste.
- **Corrosion resistance:** Excellent in fresh water (Granta)

The titanium wrench costs more in raw material than the baseline estimate (\$6.26), but it's lighter and much more sensitive. The \$11.93 covers material only. It isn't a retail price or a full manufacturing cost.

<details markdown="1">
<summary><strong>MATLAB hand calc script</strong></summary>

```matlab
% MAE 3270 - Torque wrench design project
% hand calcs for the baseline and our design
clear; clc;

%% baseline design (M42 steel)
base.name = 'M42 Steel';
base.M = 600;      % max torque (in-lbf)
base.L = 16;       % drive to load point (in)
base.h = 0.45;     % width, in plane of bending (in)
base.b = 0.5;      % thickness (in)
base.E = 32e6;     % psi
base.su = 370e3;   % psi
base.KIC = 15e3;   % psi*sqrt(in)
base.sf = 150e3;   % fatigue strength, 1e5 cycles, R=-1 (psi)
base.rho = 0.29;   % lb/in^3
base.cost = 6;     % $/lb
wrench_calc(base);

%% our design (Granta properties)
des.name = 'Titanium, beta alloy, Ti-13V-11Cr-3Al, solution treated & aged';
des.M = 600;
des.L = 16;
des.E = 16.3e6;
des.su = 160e3;    % yield since it's ductile
des.KIC = 68.3e3;
des.sf = 77.4e3;
des.rho = 0.174;
des.cost = 13.5;

a = 0.04;          % assumed crack depth (in)
Xo = 2; XK = 2; XS = 1.5;
d_target = 1.2;    % margin over 1 in

% max usable stress = lowest of the 3 limits
s_yield = des.su/Xo;
s_crack = des.KIC/(XK*1.12*sqrt(pi*a));
s_fat   = des.sf/XS;
s_allow = min([s_yield s_crack s_fat]);
fprintf('allowable stress = %.1f ksi (yield %.1f, crack %.1f, fatigue %.1f)\n', ...
    s_allow/1e3, s_yield/1e3, s_crack/1e3, s_fat/1e3);

% delta = 2*sigma*L^2/(3*E*h) -> biggest h that still hits the target
h_max = 2*s_allow*des.L^2/(3*des.E*d_target);
fprintf('h needs to be <= %.3f in\n\n', h_max);

% pick h, then size b off the stress and round up
des.h = 0.35;
b_min = 6*des.M/(s_allow*des.h^2);
des.b = ceil(b_min/0.05)*0.05;
fprintf('b min = %.3f in, using b = %.2f in\n', b_min, des.b);
wrench_calc(des);

function wrench_calc(w)
    a = 0.04;
    F = w.M/w.L;
    I = w.b*w.h^3/12;
    sig = w.M*(w.h/2)/I;
    defl = F*w.L^3/(3*w.E*I);
    K = 1.12*sig*sqrt(pi*a);
    SF_strength = w.su/sig;
    SF_crack = w.KIC/K;
    SF_fatigue = w.sf/sig;
    wt = w.rho*w.b*w.h*w.L;
    c = wt*w.cost;
    fprintf('\n---- %s ----\n', w.name);
    fprintf('h = %.3f in, b = %.3f in, L = %.1f in\n', w.h, w.b, w.L);
    fprintf('load point deflection = %.3f in\n', defl);
    fprintf('max normal stress = %.2f ksi\n', sig/1e3);
    fprintf('SF strength = %.2f\n', SF_strength);
    fprintf('SF crack growth = %.2f\n', SF_crack);
    fprintf('SF fatigue = %.2f\n', SF_fatigue);
    fprintf('weight = %.2f lb\n', wt);
    fprintf('material cost = $%.2f\n', c);
    if defl < 1, fprintf(' fails deflection\n'); end
    if SF_strength < 2, fprintf(' fails strength\n'); end
    if SF_crack < 2, fprintf(' fails crack growth\n'); end
    if SF_fatigue < 1.5, fprintf(' fails fatigue\n'); end
end
```

</details>

## Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

A torque wrench is only useful if the people that use it can trust it, which means that safety and accuracy are very important. Beyond that, I think the wrench should be ergonomic and easy to use. This means that it should have an ergonomic grip, the reading should be clear, and it should stand out in terms of aesthetics. The material cost was probably the smallest part of the design. Since our titanium machines at only 22 sfm, labor and machine time would probably cost more than the raw material. A design for the public should be easy to machine and easy to reproduce and iterate on at a large scale.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

The project we worked on focused on sizing the wrench, not pricing it. We would need real material quotes at very large volumes and a better understanding of how to machine titanium. We would also need knowledge on the process that would make the part, like what tools to use and how to use them. We'd also have to learn how production works within the company. On the market side, it would be helpful to get input from consumers and engineers on what they want from a torque wrench and a clear picture of the market competition. A design can pass FEM but fail if it ends up losing money.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

I'd go to people with more experience. Professors, upperclassmen and staff at Cornell, as well as senior engineers at companies, have solved these problems before and can give their unique input, like why a certain part cracks or what's a good tolerance. I'd back that up with books, since handbooks explain why something works, not just the steps you need to take. Learning with this method is how I'd build real experience and competence.

**4. Why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Since engineering is built on new discoveries, the field will look different every set span of years. The methods, software and materials I'll use in 5 years will be different from those I'll use in 30 years. Even in this project, the hand calcs and the FEM disagreed by around 4x on the baseline stress, and understanding why that happened took more than just a simple formula. So, keeping up with new discoveries and using them is what lets an engineer produce high quality, efficient, and safe work. I plan to implement learning as part of my job and not something that stops when I graduate from Cornell.
