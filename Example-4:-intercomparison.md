The _TEST_CASES_ folder contains the input files to reproduce the two test cases presented in Costa et al. (2016) for strong and weak plumes.

### Strong plume

Parameters for strong plume test are:
        
* Vent elevation: 1500 m 
* Mass Flow Rate: 1.5x10^9 kg/s
* Exit Velocity: 275 m/s
* Exit Temperature: 1053 K
* Exit Water Fraction: 5.0 wt%
* Particle size distribution: coarse class at Φ=1 with ρ=2500 kg/m^3;
                            fine class at Φ=6 with ρ=2700 kg/m^3


To run the test case, please copy first (or link) the executable from the bin folder, and then run the model:

> ./PLUMEMoM

A Python script to plot the results is provided with the code in the folder UTILS. Copy the script in this folder and then run it:

> python plot_plume.py

In this plot a 3D view of the plume is shown. Dashed lines represent heights above the neutral buoyancy level.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE4/strong_plume.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

The next plot shows the mass fraction of the different phases modeled by PLUME-MoM-TSM.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE4/strong_mass_fraction.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

This plot shows the vertical profile of some plume variables: radius, velocity, mixture density and relative density (difference with atmospheric density). 

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE4/strong_profiles.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>


### Weak plume

Parameters for weak plume test are:
        
* Vent elevation: 1500 m 
* Mass Flow Rate: 1.5x10^6 kg/s
* Exit Velocity: 135 m/s
* Exit Temperature: 1273 K
* Exit Water Fraction: 3.0 wt%
* Particle size distribution: coarse class at Φ=0 with ρ=2200 kg/m^3;
                            fine class at Φ=4 with ρ=2700 kg/m^3

To run the test case, please copy first (or link) the executable from the bin folder, and then run the model:

> ./PLUMEMoM

A Python script to plot the results is provided with the code in the folder UTILS. Copy the script in this folder and then run it:

> python plot_plume.py

In this plot a 3D view of the plume is shown. Dashed lines represent heights above the neutral buoyancy level.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE4/weak_plume.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

The next plot shows the mass fraction of the different phases modeled by PLUME-MoM-TSM.

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE4/weak_mass_fraction.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>

This plot shows the vertical profile of some plume variables: radius, velocity, mixture density and relative density (difference with atmospheric density). 

<p align="center">
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/EXAMPLE4/weak_profiles.svg?invert_in_darkmode" align=middle width=600.0pt />
</p>



### _Reference_

Costa, A., Suzuki, Y., Cerminara, M., Devenish, B., Esposti, O. T., Herzog, M., Van, E. A., et al. (2016). 
Results of the eruptive column model inter-comparison study. Journal of Volcanology and Geothermal Research, 
326 2-25. https://doi.org/10.1016/j.jvolgeores.2016.01.017 

