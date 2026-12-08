---
layout: project
title: "Fluid Mechanical Dissection - Grass Trimmer"
math: true
description: "MAE 3230 - Fluid Mechanics"
technologies: "---"
image: "/assets/images/trimmer.jpg"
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

# FMD Video

<div style="position:relative; padding-bottom:56.25%; height:0; overflow:hidden; max-width:100%; margin:1em 0;">
  <iframe src="https://www.youtube-nocookie.com/embed/FpWZRgsAMmM" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" allowfullscreen></iframe>
</div>

# Additional Video

<div style="position:relative; padding-bottom:56.25%; height:0; overflow:hidden; max-width:100%; margin:1em 0;">
  <iframe src="https://www.youtube-nocookie.com/embed/_yzMNhmpTUE" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;" allow="autoplay; encrypted-media; picture-in-picture; fullscreen" allowfullscreen></iframe>
</div>

# My Role vs. Team

Our team dissected a Honda 4-stroke trimmer and analyzed the fluid mechanics of how the system works. I had the first discussion section on Monday, so I was the first to start working on the teardown. I also had the task of deciding whether to start with the engine or the head, ultimately deciding on the head. I dissassembled it on my own, which required learning how to use the tools efficiently (with the help of Prof. Kirby). I also had to work around the size of the trimmer itself, as it was bulky and uncomfortable to work with in the early stages. Since our team worked relatively fast, the dissection was mostly done by the first week. I was also able to help on the second Monday by assisting in taking apart the Venturi and identifying where it was. On the analysis side of things, I calculated the speed of sound to show that the incompressible flow assumption held, I found the density of the fuel-air mix, showed that the viscosity of the mix and of the air are roughly the same due to the small relative presence of fuel in the mix, and calculated the air-to-fuel ratio (AFR). My teammates handled most of the engine teardown, showing how the trimmer worked as a unified system, and diving deep into the other technical aspects of the Venturi I didn't touch on during my parts.

# Project Overview and What I Learned

The goal of the project was to dissect a fluid-mechanical machine and explain how it worked. My favorite part was our main focus: the Venturi. My biggest takeaway was from a discussion I had with Prof. Kirby during the last day of our teardown. Textbook Venturis are drawn with exaggerated tapers (similar to a rocket nozzle), but are much more subtle in real life. Seeing the gap between theory and real life showed me that it doesn't necessarily take massive designs or design changes to create an efficient machine. Also being able to look at the Venturi from a Reynolds number perspective was especially useful. The turbulence at the throat helps break the fuel into small droplets, which aids its mixing with air. This sets the air-to-fuel ratio. Overall, the project helped me connect the concepts we've learned throughout the semester and see how those assumptions made in the textbook hold up in real life (or don't). A specific example was testing whether the incompressibility assumption (M \< 0.3) applies in real life, and working out the numbers from real, in-lab measurements rather than a spec sheet.
