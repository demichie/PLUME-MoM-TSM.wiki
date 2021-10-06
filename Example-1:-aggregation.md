The EXAMPLES/aggregation folder contains the input file for a test cases with aggregation. 



When aggregation is activated (`AGGREGATION_FLAG=T`), particles aggregates in the last family of particles. Here, there are two particle families (`N_PART=2`), the first for the original particles and the second for the aggregates, which in this case is initialized in the namelist `PARTICLES_PARAMETERS` with a small mass fraction:

`SOLID_PARTIAL_MASS_FRACTION= 0.999 0.001,`    

The properties (shape factors, densities) of the aggregates can be different from those of the original particles.

A constant aggregation kernel is used, with value beta=1.0E-9. 

`&AGGREGATION_PARAMETERS`

` AGGREGATION_MODEL = "constant",`

` PARTICLES_BETA0 = 1.D-9 ,`


To run the test case, please copy first (or link) the executable from the bin folder, and then run the model:

> ./PLUMEMoM

A Python script to plot the results is provided with the code in the folder UTILS. Copy the script in this folder and then run it:

> python plot_plume.py

In this plot a 3D view of the plume is shown. Dashed lines represent heights above the neutral buoyancy level.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE1/aggregation_plume.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>



The next plot shows the mass fraction of the different phases modeled by PLUME-MoM-TSM.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE1/aggregation_mass_fraction.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE1/aggregation_mass_fraction.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

This plot shows the vertical profile of some plume variables: radius, velocity, mixture density and relative density (difference with atmospheric density). 

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE1/aggregation_profiles.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>


The script also create an animation showing how the particle size distribution of both original particles and aggregates (plotted with two different colors) changes with the rise. The bar plots show the grain size distribution at the neutral buoyancy level: within the plume (left panels) and released from the plume margins (right panels). The blue bars represent the amount of the particles released at the vent, while the maroon bars represent the amount of aggregates. The plot on the right represents the fraction of particles lost during the rise.

![Output sample](https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE1/aggregation_anim.gif)
