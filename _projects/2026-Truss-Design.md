---
layout: project
title: Truss Design
description: Truss design for a pedestrian bridge
technologies:
  
featured: true   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

Executive Summary + Design Objectives

The Ithaca community plans to build a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction. 

Design Requirements: 

|Feature | Value|
|---|---|
|Bridge Span | 12 m |
|Truss Height| 2.0-3.0 m |
|Bridge Width | 2.0 m|
|Maximum Vertical Load (uniformly distributed) due to Pedestrians | 30 kN |
|Minimum Factor of Safety | 2.0 |
|Maximum Allowable Vertical Deflection | 25 mm |
|Support Conditions | Pin and Roller |
|Structural Configurations | Planar, Pin-jointed truss |


- Loading must also be transferred symmetrically to the two longitudinal trusses
- The self-weight of the truss members must also be considered
- The design must be rigid, constructed from straight members connected by idealized pin joints, and be symmetrical about the centerline of the bridge.

The Final Design: 
![Shaded rendering of earlier version]({{ "/assets/images/Initial Design" | relative_url }}){: .inline-image-r style="width: 200px"}
- Material: Structural Steel
- Cross-Section: W 14 x 53
- Total Mass of Trusses: 6492 kg

The Process
Initial Sketches:
![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}

I decided to limit each truss's height to 2 m, as that would reduce the amount of material used. I chose a structure very similar to a Warren truss, except the triangles were not exactly equilateral. I considered a couple of other truss structures, but decided this one would be optimal for limiting material while still providing a strong support base. 


Truss Analysis:
For this design, I created free-body diagrams to determine the forces acting on each member, as well as the reaction forces at the supports. I calculated these forces in terms of each other, the reaction forces, and the load.
![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}

Then, I picked a couple of different beam cross-sections and compared them. I ultimately chose the W 14 x 53 cross-section.

Properties of W 14 x 53
- Cross-Sectional Area = $\ 15.6 in^2 = 0.01106 m^2 $
- Moment of Inertia, $\ x = 541 in^4  = 2.25 * 10^-4 m^4 $
- Moment of Inertia, $\ y = 57.7 in^4 = 2.40 * 10^-5 m^4 $
- S_x = $\ 541 in^4 = 0.00126 m^4$


I simplified the truss into a beam structure to approximate the maximum vertical deflection as $\ 5wL^4/(384EI)$, where w is the load, L is the beam length, E is the Modulus of Elasticity, and I is the Moment of Inertia.

I selected Structural Steel as my material, which has the following material properties:

- Modulus of Elasticity = 200 GPa
- Density = 7866 kg/m^3
- Yield Strength (Tension) = 248 MPa


As shown in the design, each truss has 41 m of beam. To calculate the total mass of beams used to build both trusses, I did $\ 41 m * 0.01006 m^2 * 7866 kg/m^3 * 2 = 6492 kg$. (One truss = 3246 kg)

This means w, the weight uniformly distributed across the truss, is $\(15,000 N + 3426 kg * 9.8 m/s^2)/(12 m) = 3901 N/m$. Using the equations provided above, the maximum vertical deflection is 23.4 mm, which is less than the maximum of 25 mm. 


The forces on each beam are calculated using the relations calculated in the Free-Body Diagrams and are listed below:
|Member |	Loads (N)| Compression/Tension|
|---|---|---|
|$/ F_(AB), F_(HI) $| 21943 |C|
|F_(AC), F_(GI)| 13166 |T|
|F_(BC), F_(HG)| 21943 |T|
F_(BD), F_(FH) | 26331 | C
F_(CD), F_(FG) | 7314 | C
F_(CE), F_(EG) | 30720 | T
F_(DE), F_(FE) | 7314 | T
F_(DF) | 35108 | C

This gives a stress in each beam of:
Member | Stress N/m^2 (Pa)
|---|---|
F_(AB), F_(HI) | 2180216
F_(AC), F_(GI) | 1308127
F_(BC), F_(HG) | 2180212
F_BD, F_FH | 2616254
F_CD, F_FG | 726737
F_CE, F_EG | 3052296
F_DE, F_FE | 726737
F_DF | 3488339

The Yield Strength (Tension) of Structural Steel is 248 MPa. The largest stress value here is 3.49 MPa, which gives a factor of safety well over 2.0.


Buckling is also an important consideration. Because each beam is pinned-pinned, the L_eq is L. So, the $\ P_cr = pi^2EI/(L^2)$. This design has two different beam lengths: 2.5 m and 3 m. Here, for the I value, I used the I about the y-axis, because it is smaller and therefore more prone to buckling. For the 2.5 m, the $\ P_cr = 7.58E+06$. For the 3 m, the $\ P_cr = 5.27E+06$




neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
