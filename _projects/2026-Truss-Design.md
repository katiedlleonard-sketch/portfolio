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
---
Bridge Span: 12 m
Truss Height: 2.0-3.0 m
Bridge Width: 2.0 m
Maximum Vertical Load (uniformly distrubted) due to Pedestrians: 30 kN
Minimum Factor of Safety: 2.0
Maximum Allowable Vertical Deflection: 25 mm
Support Conditions: Pin and Roller
Structural Configurations: Planar, Pin-jointed truss
---
- Loading must also be transferred symmetrically to the two longitudinal trusses
- The self-weight of the truss members must also be considered
- Design must be rigid, constructed from straight members connected by idealized pin joints, and be symmetrical about the centerline of the bridge.

The Final Design: 
![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}
Material: Structural Steel
Cross-Section: 

The Process
Initial Sketches:
![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}
I decided to limit the height of each truss to 2 m, as that would help limit the amount of material used. I decided on a structure very similar to a Warren truss, except each of the triangles was not exactly equilateral. I considered a couple of other truss structures, but decided this one would be optimal for limiting material while still providing a strong support base. 

Member Analysis:
For this design, I created free-body diagrams to determine the forces acting on each member, as well as the reaction forces at the supports. I calculated these forces in terms of each other, the reaction forces, and the load.
![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}

Then, I picked a couple of different beam cross-sections and compared them. I simplified the truss into a beam structure to approximate the vertical deflection as 5wL^4/(384EI), where w is the load, L is the beam length, E is the Modulus of Elasticity, and I is the Moment of Inertia. I also used this to approximate the maximum moment as wL^2/8.

I selected Structural Steel as my material, which has the following material properties:
Modulus of Elasticity = 200 Gpa
Density = 77091 N/m^3
Yield Strength (Tension) = 248 MPa


Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
