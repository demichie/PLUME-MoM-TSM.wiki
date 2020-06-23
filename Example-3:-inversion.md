
In the INVERSION folder three inversion test case are included. If the flag `INVERSION_FLAG` is set to true ("T") in the namelist `CONTROL_PARAMETERS`, then the namelist `INVERSION_PARAMETERS` is read from the input file.

In the namelist, the desired plume height is given (`HEIGHT_OBJ`).

It is then possible to:
1. assign the initial radius and an interval for the velocity for the search of the optimal value.
2. assign the initial velocity and an interval for the radius for the search of the optimal value.
3. assign intervals for both velocity and radius, and the code will search for `N_VALUES` couples, with radius varying uniformly in a log scale between the minimum and maximum values prescribed.

Example of inversion namelist:


`&INVERSION_PARAMETERS`           
` HEIGHT_OBJ=               15000,`             
` R_MIN=                      10,`            
` R_MAX=                      200,`             
` N_VALUES=          20,`              
` W_MIN=                      40,`            
` W_MAX=                      200,`          
` /`         

In this case, intervals are prescribed for both radius and velocity, and there is no need to give initial values for the two parameters in the namelist `INITIAL_VALUES`

`&INITIAL_VALUES`        
` T_MIX0=  1053.0000000000000     ,`        
` INITIAL_NEUTRAL_DENSITY=F,`         
` WATER_MASS_FRACTION0=  0.05,`         
` VENT_HEIGHT=  1500.0000000000000     ,`         
` DS0=  0.10000000000000000     ,`               
` N_GAS=          0,`               
` /`

Three different test cases are presented, for the different inversions presented above.

To run the test case, please copy first (or link) the executable from the bin folder, and then run the model:

> ./PLUMEMoM

Here we can see the output which is printed on screen for the example _SEARCH_FOR_VELOCITY_AND_RADIUS_

```
 Inversion: Searching for velocity/radius
       radius (m)   velocity (m/s)  MER (kg/s)      plume height (m)  inversion  column regime
      10.00000000     250.00000000  2.71882613E+05         2009.44    F          1
      11.70779914     250.00000000  3.72676460E+05         2240.38    F          1
      13.70725606     250.00000000  5.10837167E+05         2495.07    F          1
      16.04818007     250.00000000  7.00217585E+05         2791.13    F          1
      18.78888688     250.00000000  9.59806174E+05         3176.27    F          1
      21.99765136     250.00000000  1.31563090E+06         3730.41    F          1
      25.75440836     250.00000000  1.80336896E+06         4497.24    F          1
      30.15274400     250.00000000  2.47192401E+06         5483.78    F          1
      35.30222702     250.00000000  3.38832954E+06         6692.34    F          1
      41.33113830     250.00000000  4.64447007E+06         8147.98    F          1
      48.38966654     250.00000000  6.36629405E+06        10092.41    F          1
      56.65364961     250.00000000  8.72644227E+06        12752.80    F          1
      66.32895500     250.00000000  1.19615579E+07        14643.45    F          1
      77.65660822     199.51744044  1.30851627E+07        15000.07    T          1
      90.91879707     145.56397637  1.30858730E+07        15000.05    T          1
     106.44590139     106.72494555  1.31511962E+07        15000.06    T          2
     124.62472324      78.81952637  1.33132369E+07        14999.92    T          2
     145.90812273      58.81357106  1.36168896E+07        14999.92    T          2
     170.82629934      44.90481075  1.42509482E+07        15000.07    T          2
     200.00000000      48.65847235  2.11670282E+07        16173.42    F          2
 Time taken by the code was   16.067649999999997      seconds
```