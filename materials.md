---
layout: default
title: Materials
---
- [Stress \& Strain](#stress--strain)
  - [Definitions](#definitions)
  - [Engineering vs True Stress/Strain](#engineering-vs-true-stressstrain)
  - [Moduli](#moduli)
    - [Stress Strain Curves](#stress-strain-curves)
  - [Tensors](#tensors)
- [Material Classes](#material-classes)
  - [By Stress-Strain properties](#by-stress-strain-properties)
    - [Metals](#metals)
    - [Ceramics](#ceramics)
    - [Plastics](#plastics)
    - [Composites](#composites)
  - [By directional-property-depedence](#by-directional-property-depedence)
    - [Isotropic Materials](#isotropic-materials)
    - [Anisotropic Materials](#anisotropic-materials)
    - [Orthotropic Materials (Carbon Fiber)](#orthotropic-materials-carbon-fiber)

The study of why objects exhibit the structural properties they do spans an incredibly broad physical scale.  You can analyze the intermolecular forces between atoms of a material, or you can analyze the structural integrity of the entire Empire State building.  Without loss of practicality, engineers usually begin by analyzing structural properties at a scale large enough where inter/intramolecular forces of a particular material (purple) can be abstracted away, yet small enough such that the geometric shape of the material has not yet been considered (red), much less how a part assembles with other parts (the entire bridge). This is the scale this page is concerned with (orange).  For analysis on structural properties at the part or assembly scale, see the page on [solid mechanics]().  I do not cover molecular-level structural analysis. 

<figure align="center">
  <img src="/assets/images/structural_scale.jpg" width="600">
  <figcaption>a figure demonstrating the different scales of structural analysis, and at which point I give up</figcaption>
</figure>

Structural engineers see reality as a whole lot of play dough.  Some of the dough is harder or "stiffer" (like carbon steel), some of the dough is softer or "elastic" (like aluminum).  From here on out, whenever I say "material", it is useful just to generally picture a piece of dough (or more formally a "representative material element").  The study of material structural properties is simply a matter of finding out how a particular dough behaves under forces and torques. 

# Stress & Strain

Stress and strain are the cornerstones of the mechanics of materials.

## Definitions
Stress ($\sigma$) is best thought of as the load a material sees.  Stress can be caused by externally applied forces and torques, thermal expansion/contraction, and even moisture.  Stress is always measured as a force normalized by a unit area (example: N/m^2 = Pa, lbf/in^2 = psi). We normalize by area so that the concept of stress is agnostic to the scale of the representative material element we are examining.  

All stress results in a strain ($e ~\text{or}~ \epsilon$).  This is where you apply the mental model of a piece of dough to any material. When you pull dough, it lengthens and becomes thinner.  When you push, it flattens and becomes wider.  When you twist, the deformation is incredibly complex to qualitatively describe!  This deformation is what we call the strain.  Strain is unitless.  It is a measure of the relative change in length/angle of a material.  Once again, strain is so defined such that it is agnostic to the scale of the representative material element.  

From here on out, think of stress and strain as completely coupled.  One does not exist without the other. 

## Engineering vs True Stress/Strain

Let's examine a block of material.  Formally, we prescribe this material to be isotropic (elaborated below) and the load to be uniaxial tension (a simple 1-D pulling action). 

<figure align="center">
  <img src="/assets/images/uniaxial_stress_strain.jpg" width="600">
  <figcaption>Uniaxial stress on a representative material element of a generic isotropic material</figcaption>
</figure>

We see that initially, the block is a 1mm cube.  Thus, when a tensile load of 100 N is applied, by definition of stress our element is under an initial tensile stress of $\sigma_i = 100 ~\text{N/mm}^2$.  This stress results in a strain.  The final, deformed cube of this material is now 2 mm long (elongation in the direction of the principal stress). Thus, its final strain must be $\epsilon_f = \frac{L_i}{L_f} = 2$ right?  

Only partially.  It is critical to realize that stress/strain is a nonlinear calculus, and not simply an initial/final value problem. This is where we introduce the concept of engineering vs true stress and strain. 

What we calculated above using initial/final values are the engineering stress/strain values 

## Moduli

We have firmly established that stress and strain are coupled.  So what exactly IS the relationship between the two?  These relationships are fundamental material properties called moduli.  

**Young's Modulus** 

### Stress Strain Curves



## Tensors

# Material Classes

## By Stress-Strain properties

### Metals

### Ceramics

### Plastics

### Composites

## By directional-property-depedence

### Isotropic Materials

### Anisotropic Materials

### Orthotropic Materials (Carbon Fiber)
