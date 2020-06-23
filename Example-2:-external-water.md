This folder contains the input file for a test case with addition of external liquid water at the vent. The test case is taken from Koyaguchi and Woods [1996] (see Fig3).

&nbsp;

`&WATER_PARAMETERS`

 `RHO_LW=  1000.D0,`

 `RHO_ICE= 920.D0,`

 `ADDED_WATER_TEMP=  273.D0,`

 `ADDED_WATER_MASS_FRACTION= 0.03,`

&nbsp;

`ADDED_WATER_MASS_FRACTION` set the mass fraction of external liquid water with respect to the whole eruptive mixture. 

Mass flow rate of 5.7E6 kgs-1 (`MFR0=5.7E6`) and vent radius (`R0 = 50 m`) are fixed.

In order to reproduce the results of Koyaguchi and Woods, these values of external water can be tested:

`ADDED_WATER_MASS_FRACTION`
                         
`0`                         
`0.03`                       
`0.10`                      
`0.20`                      
`0.30`                     

To run the test case, please copy first (or link) the executable from the bin folder, and then run the model:

> ./PLUMEMoM

A Python script to plot the results is provided with the code in the folder UTILS. Copy the script in this folder and then run it:

> python plot_plume.py

In this plot a 3D view of the plume is shown. Dashed lines represent heights above the neutral buoyancy level.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE2/ext_water_plume.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

The next plot shows the mass fraction of the different phases modeled by PLUME-MoM-TSM.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE2/ext_water_mass_fraction.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

This plot shows the vertical profile of some plume variables: radius, velocity, mixture density and relative density (difference with atmospheric density). 

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE2/ext_water_profiles.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

The loss of mass particles from plume edges is controlled by the settling velocity, and thus depends on the particle size. This plot show the fraction of the initial mass lost during the rise for the different classes.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE2/ext_water_particles_fraction.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>


The script also create an animation showing how the particle size distribution of both original particles and aggregates (plotted with two different colors) changes with the rise. The bar plots show the grain size distribution at the neutral buoyancy level: within the plume (left panels) and released from the plume margins (right panels). The blue bars represent the amount of the particles released at the vent, while the maroon bars represent the amount of aggregates. The plot on the right represents the fraction of particles lost during the rise.

![Output sample](https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE2/ext_water_anim.gif)

****
- Reference
Koyaguchi, T., & Woods, A. W. (1996). On the formation of eruption columns following explosive mixing of magma and surface‐water. Journal of Geophysical Research: Solid Earth, 101(B3), 5561-5574.
****