---
layout: project
title: "Torque Wrench Design & FEM Analysis"
math: true
description: "MAE 3270 - Mechanics of Engineering Materials"
technologies: "---"
image: "/assets/images/brslogo.png"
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

*One or two sentences: what the project is (designing a torque wrench and checking it with hand calcs and FEM), and what the design had to meet.*

# The Baseline Design

## Results

### Hand Calculation

*Short description of the base geometry, material, applied load and the assumptions used (e.g. cantilever beam, linear elastic, small deflections).*

Maximum normal stress:

$$
\sigma_{max} = \frac{M c}{I} = \text{[value]}
$$

Load point deflection:

$$
\delta = \frac{P L^3}{3 E I} = \text{[value]}
$$

*Add the intermediate steps or a picture of the hand calcs here.*

### FEM Calculation

*Software, mesh and boundary conditions used for the baseline model.*

*[Image: FEM stress contour, baseline]*

| Quantity | Hand Calc | FEM | % Difference |
|---|---|---|---|
| Max normal stress | --- | --- | --- |
| Load point deflection | --- | --- | --- |

## Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

*Answer here.*

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

*Answer here.*

# My Design

## Results

### CAD Model

*[Image(s): CAD model with all key dimensions shown]*

*Short description of the design choices.*

### Material

*Material chosen and why.*

| Property | Value |
|---|---|
| Material | --- |
| Young's modulus, $E$ | --- |
| Yield strength, $\sigma_y$ | --- |
| Ultimate strength, $\sigma_u$ | --- |
| Density, $\rho$ | --- |

### Loads & Boundary Conditions

*[Image: diagram showing where the load is applied and how the model is fixed]*

*Short description of how the loads and boundary conditions were applied in the FEM model.*

### FEM Stress Contour

*[Image: contour plot of maximum normal stress]*

### FEM Results Summary

| Quantity | Value |
|---|---|
| Max normal stress | --- |
| Load point deflection | --- |
| Factor of safety (if used) | --- |

### Weight, Cost & Material Considerations

| Metric | Value |
|---|---|
| Weight | --- lb |
| Cost | \$--- |

- **Recyclability:** *---*
- **Machinability:** *---*
- **Corrosion resistance:** *---*

## Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

*A few lines.*

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

*A few lines.*

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

*A few lines.*

**4. Why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

*A few lines.*