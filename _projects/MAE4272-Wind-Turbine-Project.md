---
layout: project
title: Wind Turbine Blade Design and Optimization
description: Computational optimization and experimental validation of a small-scale wind turbine blade.
technologies: [MATLAB, Fusion 360, Aerodynamics, Experimental Testing]
image: /assets/images/4272-tunnel.jpeg
---
<h2><u>Project Overview</u></h2>

As part of MAE 4272: Fluids and Heat Transfer Laboratory at Cornell University, my team was tasked with designing a small-scale wind turbine that maximizes power generation at a constant rotational speed under variable wind conditions. The design was required to satisfy geometric, structural, and operational constraints while improving upon an existing baseline blade.

<h2><u>Design Process</u></h2>

Our team developed a computational model using Blade Element Momentum (BEM) theory to predict the aerodynamic performance of different blade geometries. A differential evolution optimization algorithm was used to determine the chord length distribution, pitch distribution, and operating rotational speed. Structural analysis was also performed to evaluate the blade under aerodynamic, gravitational, and centrifugal loading. The resulting design was predicted to generate approximately twice the power of the baseline blade at a wind speed of 5 m/s.

<figure style="text-align: center;">
  <img src="{{ '/assets/images/4272-blade-CAD.png' | relative_url }}"
       alt="Optimized wind turbine blade CAD model"
       style="width: 75%;">
  <figcaption>
    Figure 1. CAD model of the optimized wind turbine blade.
  </figcaption>
</figure>

<h2><u>Experimental Testing and Results</u></h2>

The redesigned blades were manufactured using resin and tested in a wind tunnel at wind speeds of 4.0, 4.5, and 5.0 m/s. By varying the applied braking torque and measuring rotational speed, we generated power curves to evaluate turbine performance. Our design achieved a maximum measured power of 1.47 W and demonstrated a 158% increase in maximum measured power over the baseline blade at 4.5 m/s. Testing also revealed limitations in the available braking torque, highlighting the importance of incorporating experimental equipment capabilities into the design optimization process.

<figure style="text-align: center;">
  <img src="{{ '/assets/images/4272-power-curve.png' | relative_url }}"
       alt="Experimental power curve comparison"
       style="width: 90%;">
  <figcaption>
    Figure 2. Power curve comparison with Blade 7 at 4.5 m/s.
  </figcaption>
</figure>

<h2><u>My Contribution</u></h2>

I contributed to analyzing the experimental data and comparing the measured performance of our wind turbine with the predictions from our computational model. I also created the CAD model of our optimized blade in Fusion 360, translating the calculated chord length and pitch distributions into a three-dimensional geometry for manufacturing. Additionally, I helped identify discrepancies between the predicted and experimental results and evaluate potential improvements for a second design iteration.