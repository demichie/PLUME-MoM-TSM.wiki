In this section we present the set of conservation equations describing
the steady rise ($d/dt=0$) of the volcanic mixture through the
atmosphere. As in [@bursik2001effect], the model assumes a homogeneous
mixture of different phases with thermal and mechanical equilibrium
between all of them. In this version of the model, in addition to air
and particles, we also explicitly model the presence of water, which can
be in gas, liquid or solid state, and the presence of additional
volcanic gases (transported as passive components). The equation set for
the plume rise model is solved in a 3-D coordinate system ($x$,$y$,$z$)
centered horizontally at the plume base location, and vertically at the
sea level. The plume is assumed with a circular section with radius $r$,
parallel to the horizontal plane ($x$,$y$) and orthogonal to the
vertical coordinate $z$.

In the ($x$,$y$,$z$) coordinate system, we denote with $u$, $v$ and $w$
the three components of plume velocity, and with
$U_{sc} = \sqrt{u^2 + v^2 + w^2}$ its magnitude. Furthermore, we define
$\phi$ as the angle between the axial direction and the horizontal
plane, for which it holds the following relationship
$$\tan \phi = \frac{w}{\sqrt{u^2+v^2}}.$$ We also consider the presence
of an horizontal atmospheric wind, with velocity components $u_a$, $v_a$
and magnitude $U_{atm}$. Because of the wind, the location of the
centers of the horizontal section, which defines the plume center-line,
can be bent.

The rising multiphase mixture is formed by different families of solid
particles (differing in shape, density, thermal properties), dry air,
water (which can be in vapour, liquid and ice form) and other volcanic
gases, such as CO$_2$ and SO$_2$. When more than one particle family is
considered, they are denoted with the subscript $i_p=1,\dots,n_p$; in
addition, if aggregation is considered, we use the first $n_p-1$ indexes
for the original particles and the last one for the aggregated
particles. With this notation, for the particles with mass $m$ of the
family $i_p$, we can write the following equation for the vertical mass
flux through an horizontal cross-section of the plume (see Figure
[\[fig:Fig\_plume\]](#fig:Fig_plume){reference-type="ref"
reference="fig:Fig_plume"}):

$$\label{EQ:cons_mass_flux_jth_fam}
\frac{d}{dz}\left( \eta_{i_p}(m,z) \pi r^2 w \right) = -2 \pi r p w_{i_p}(m)\cdot \eta_{i_p}(m,z)+S_{i_p},$$
where both the plume radius $r$ and the vertical component of the plume
axial velocity $w$ vary with the vertical coordinate $z$. Equation
([\[EQ:cons\_mass\_flux\_jth\_fam\]](#EQ:cons_mass_flux_jth_fam){reference-type="ref"
reference="EQ:cons_mass_flux_jth_fam"}) describes the variation with the
vertical coordinate $z$ of the mass flux of particles of size $m$, due
to fallout of pyroclasts (first term on the right-hand side) and
aggregation (second term on the right hand side). Here, $w_{i_p}(\cdot)$
is the particle settling velocity (see Appendix
[\[SECTION:settling\]](#SECTION:settling){reference-type="ref"
reference="SECTION:settling"}) and the coefficient $p$, which is a
function of the radial entrainment coefficient $\alpha$, expresses the
probability that an individual particle will fall out of the plume:

$$\label{EQ:prob}
p = \frac{\left(1 + \frac{6}{5}\alpha \right)^2 -1}{\left(1 + \frac{6}{5}\alpha \right)^2 +1}.$$

The last term on the right hand side of Eq.
([\[EQ:cons\_mass\_flux\_jth\_fam\]](#EQ:cons_mass_flux_jth_fam){reference-type="ref"
reference="EQ:cons_mass_flux_jth_fam"}) represents the aggregation term
which, following Von Smoluchowski, can be written as:
$$S_{i_p}(m,z) = - \pi r^2 \sum_{l_p=1}^{n_p}\left( \eta_{i_p}(m,z)\int_{0}^{+\infty} \beta(z,m,m') \eta_{l_p}(m',z) dm' \right) \qquad i_p=1,\dots,n_p-1$$

$$\begin{aligned}
\nonumber S_{n_p}(m,z) = \pi r^2 \sum_{l_p=1}^{n_p}\left( \sum_{k_p=1}^{n_p}  \frac{1}{2} \int_0^m \beta(z,m-m',m')  \eta_{l_p}(m-m',z) \eta_{k_p}(m',z) dm' \right. \\
\\
\nonumber \left. - \eta_{n_p}(m,z)\int_{0}^{+\infty} \beta(z,m,m') \eta_{l_p}(m',z) dm' \right) \end{aligned}$$
where $\beta(z,m,m')$ is the aggregation (or coagulation) kernel
describing the rate at which a particle of mass $m$ aggregate with a
particle of mass $m'$. The equations state that the aggregation of
particles of mass $m$ and $m'$, forming a particle of size $m+m'$, is
proportional to the number density of particles of such masses
($\eta(m)$ and $\eta(m')$) and to the aggregation kernel. The negative
term on the right hand side of the first equation represents the loss of
ash particles of the original families due to aggregation. The positive
term on the right hand side of second equation represents the increase
of particles of mass $m$ at the vertical coordinate $z$ due to
aggregation of smaller particles. The aggregation kernel is sometimes
defined as a product of two quantities: the \"collisions frequency\"
between particles of mass $m$ and $m'$ and the \"efficiency of
aggregation" (i.e., the probability of particles of mass $m$ coalescing
with particles of mass $m^\prime$ when colliding). In PLUME-MoM several
aggregation kernel are implemented, from simple constant kernels to more
complex formulations describing wet aggregation, where the collisions
frequency depends on particles properties (size, density) and the
efficiency of aggregation depends on the amount of water in the mixture
(see Appendix
[\[SECTION:aggregation\_kernel\]](#SECTION:aggregation_kernel){reference-type="ref"
reference="SECTION:aggregation_kernel"}).

Let us consider now a mass interval $\Omega$, which can be the whole ash
particle mass spectrum or a smaller subset, as the $k-$th section for
the family $i_p$, defined by $[m_{i_p,k-1};m_{i_p,k}]$. Multiplying Eq.
([\[EQ:cons\_mass\_flux\_jth\_fam\]](#EQ:cons_mass_flux_jth_fam){reference-type="ref"
reference="EQ:cons_mass_flux_jth_fam"}) for $m^i$ and integrating over
$\Omega$, we obtain the following differential equations for the
moments: $$\label{EQ:cons_mom}
\frac{d}{dz}\left( m_{i_p}^{(i)} w r^2 \right) = -2 r p w_{i_p}^{(i)}m_{i_p}^{(i)}+\hat{S}_{i_p}^{(i)}$$
where the last term is defined by:
$$\hat{S}^{(i)}_{i_p} = - \pi r^2 \sum_{l_p=1}^{n_p}\left( \int_{\Omega} m^i \eta_{i_p}(m,z)\int_{0}^{+\infty} \beta(z,m,m') \eta_{l_p}(m',z) dm' dm \right) \qquad i_p=1,\dots,n_p-1$$

$$\begin{aligned}
\hat{S}^{(i)}_{n_p} = \pi r^2 \sum_{l_p=1}^{n_p}\left( \sum_{k_p=1}^{n_p}  \frac{1}{2} \iint_{\bar{\Omega}} \left( m+m'\right)^i \beta(z,m,m')  \eta_{l_p}(m,z) \eta_{k_p}(m',z) dm dm' \right.\\
\nonumber\displaystyle \left. -  \int_{\Omega} m^i \eta_{n_p}(m,z)\int_{0}^{+\infty} \beta(z,m,m') \eta_{l_p}(m',z) dm' dm \right) \end{aligned}$$
with $\bar{\Omega}=\left\{(m,m')>0|(m+m')\in \Omega \right\}$. The set
$\bar{\Omega}$ represents the set of couples of particles which form,
when aggregating, particles with mass in the interval $\Omega$.

Let us consider now the $k-$th section for the family $i_p$, defined by
$[m_{i_p,k-1};m_{i_p,k}]$. For $i=0$ and $i=1$, Eq.
([\[EQ:cons\_mom\]](#EQ:cons_mom){reference-type="ref"
reference="EQ:cons_mom"}) gives the equations governing the evolution of
the number of particles and mass of particles of the family $i_p$ in the
$k-$th mass interval for unit volume of the mixture, respectively:
$$\begin{aligned}
\label{EQ:first}
\frac{d}{dz}\left( N_{i_p,k} w r^2 \right) = -2 r p w_{i_p}^{(0)}N_{i_p,k} + \hat{S}_{i_p,k}^{(0)} \\
\nonumber \\
\frac{d}{dz}\left( M_{i_p,k} w r^2 \right) = -2 r p w_{i_p}^{(1)}M_{i_p,k} + \hat{S}_{i_p,k}^{(1)}\end{aligned}$$

We remark that so far we have written a general form of the moment
equations, which are valid independently from the particular approach
used to solve them (QMOM or TSM). As previously stated, when the TSM
method is adopted, the integral terms on the right-hand side of the two
previous equations ($w_{i_p}^{(\cdot)}$ and $\hat{S}_{i_p,k}^{(\cdot)}$)
are calculated first by reconstructing the continuous mass distributions
in each section from the known moments (number and mass of ash particles
in the $k-$th section per unit volume of the mixture), and then
approximating the integrals with the Gauss-Legendre quadrature formulas.

We also observe that when the equations for the mass of particles are
added together (summed over the particles families and over the
sections), the aggregation terms cancel out, and the following transport
equation is obtained:
$$\frac{d}{dz}\left(\sum_{i_p=1}^{n_p}\sum_{k=1}^{n_s} M_{i_p,k} w r^2 \right) = -2 r p \sum_{i_p=1}^{n_p}\sum_{k=1}^{n_s}  w_{i_p,k}^{(1)}M_{i_p,k}$$
which gives the total mass of ash particles per unit volume of the
mixture lost because of particle sedimentation from the plume.

The right-hand side of the previous expression can be used in the mass
conservation equation for the volcanic mixture accounting for atmosphere
entrainment and particle sedimentation, which writes as:
$$\label{EQ:cons_total_mass}
\begin{array}{r}
\displaystyle\frac{d}{dz} \left(\rho_{mix}wr^2\right) = 2 r \rho_{atm} U_\epsilon -2 r p \sum_{i_p=1}^{n_p}\sum_{k=1}^{n_s}  w_{i_p,k}^{(1)}M_{i_p,k}, 
\end{array}$$ where $\rho_{atm}$ is the density of the atmosphere and
$U_{\epsilon}$ is the entrainment velocity defined as in
[@hewett1971laboratory]:
$$U_\epsilon = \alpha_\epsilon |U_{sc}-U_{atm}\cos \phi | + \gamma_\epsilon |U_{atm} \sin \phi |.$$
In the previous equation, $\alpha_\epsilon |U_{sc}-U_{atm}\cos \phi |$
is entrainment by radial inflow minus the amount swept tangentially
along the plume margin by the wind, and
$\gamma_\epsilon |U_{atm} \sin \phi |$ is entrainment from wind.
Equation
([\[EQ:cons\_total\_mass\]](#EQ:cons_total_mass){reference-type="ref"
reference="EQ:cons_total_mass"}) states that the variation of mass flux
along the plume axis (left-hand side term) is due to ingestion of
atmospheric air into the column (first right-hand side term) and loss of
particles from the column margins (second right-hand side term).

The horizontal and vertical components of the momentum balance are
derived from Newton's second law and the variation of mass flux as:
$$\label{EQ:cons_X_momentum}
\frac{d}{dz} \left( \rho_{mix} w r^2 u \right) = 2rU_{\epsilon}u_{e}\rho_{atm} - 2 u p r \sum_{i_p=1}^{n_p}\sum_{k=1}^{n_s}  w_{i_p,k}^{(1)}M_{i_p,k} ,$$

$$\label{EQ:cons_Y_momentum}
\frac{d}{dz} \left( \rho_{mix} w r^2 v \right) = 2rU_{\epsilon}v_{e}\rho_{atm} - 2 v p r \sum_{i_p=1}^{n_p}\sum_{k=1}^{n_s}  w_{i_p,k}^{(1)}M_{i_p,k} ,$$
and $$\label{EQ:cons_Z_momentum}
\frac{d}{dz} \left( \rho_{mix} w^2 r^2 \right) = g r^2 (\rho_{atm} - \rho_{mix}) - 2 w p r \sum_{i_p=1}^{n_p}\sum_{k=1}^{n_s}  w_{i_p,k}^{(1)}M_{i_p,k}  .$$
On the horizontal directions (Eqs.
[\[EQ:cons\_X\_momentum\]](#EQ:cons_X_momentum){reference-type="ref"
reference="EQ:cons_X_momentum"} and
[\[EQ:cons\_Y\_momentum\]](#EQ:cons_Y_momentum){reference-type="ref"
reference="EQ:cons_Y_momentum"}), the momentum of the eruptive mixture
varies due to the wind (first right-hand side term) and the loss of
particles (second right-hand side term), while on the vertical axis
(Eq.[\[EQ:cons\_Z\_momentum\]](#EQ:cons_Z_momentum){reference-type="ref"
reference="EQ:cons_Z_momentum"}) the momentum is affected by the
gravitational acceleration term and the fall-out of particles.

Mixture temperature varies when plume rises and in this version of
PLUME-MoM it is computed from the total specific energy of the mixture
$E$, defined as the sum of mixture specific entalphy, potential energy
and kinetic energy as: $$\label{EQ:energy}
\begin{array}{l}
\displaystyle E = H + g z + \frac{1}{2}  U_{sc}^2.
\displaystyle 
\end{array}$$ The specific enthalpy of the mixture $H$ is written as the
mass weighted average of its components: $$\label{EQ:enthalpy}
\begin{array}{l}
\displaystyle H = x_{da}C_{atm}T_{mix} + x_{s}C_{s}T_{mix} +x_{wv}\left(h_{wv0}+C_{wv}\left(T_{mix}-T_{ref}\right)\right)\\
\\
+x_{lw}\left(h_{lw0}+C_{lw}\left(T_{mix}-T_{ref}\right)\right)+x_{i}C_{i}T_{mix}+x_{vg}C_{vg}T_{mix}.
\displaystyle 
\end{array}$$ where the terms on the right-hand side express the
contributions to mixture enthalpy of dry air, solid particles, water
vapour, liquid water, ice and other volcanic gases, respectively. All
the mass fraction are denoted with the notation $x_{(\cdot)}$ and they
refer to the mass fraction of the phase $(\cdot)$ with respect to the
whole mixture.

The present version of PLUME-MoM solves the following conservation
equation for the total energy of the eruptive mixture:

$$\label{EQ:cons_energy_Folch2016}
\begin{array}{l}
\displaystyle\frac{d}{dz}  \left(\rho_{mix}wr^2 E \right) = 2 \pi r U_\epsilon \rho_{atm} \left(C_{atm} T_{atm} \left(1-w_{atm}\right) + w_{atm} \left(h_{wv0} - C_{wv} T_{atm}\right) + g z + \frac{1}{2} U_{atm}^2 \right) \\
\\
\displaystyle - 2  p r \sum_{i_p=1}^{n_p}\sum_{k=1}^{n_s}  \left(C_{s,i_p} T_{mix} +  \frac{1}{2} U_{sc}^2 \right) w_{i_p,k}^{(1)}M_{i_p,k}.
\displaystyle 
\end{array}$$

In the right-hand side of Eq.
([\[EQ:cons\_energy\_Folch2016\]](#EQ:cons_energy_Folch2016){reference-type="ref"
reference="EQ:cons_energy_Folch2016"}) the terms responsible for the
variation of mixture energy are listed. These terms include the
interaction of the eruptive mixture with the atmosphere (which is
assumed to contain water) and the loss of thermal and kinetic energy due
to the sedimentation of solid particles.

The transport of dry air through the column is modelled as:
$$\label{EQ:dry_air}
\begin{array}{r}
\displaystyle\frac{d}{dz} \left(\rho_{mix}x_{da}wr^2\right) = 2 r \rho_{atm} U_\epsilon (1 - w_{atm}).
\end{array}$$ Eq. ([\[EQ:dry\_air\]](#EQ:dry_air){reference-type="ref"
reference="EQ:dry_air"}) states that the entrainment of dry air into the
column is responsible for the variation of dry air mass flux.
Analogously, the transport of water is affected by the ingestion into
the the column of atmospheric water as: $$\label{EQ:water}
\begin{array}{r}
\displaystyle\frac{d}{dz} \left(\rho_{mix}x_{w}wr^2\right) = 2 r \rho_{atm} U_\epsilon w_{atm},
\end{array}$$ where $x_{w}$ is the mass fraction of water (which we
assume can be in vapour, liquid and ice form) in the mixture, while
$w_{atm}$ is the specific humidity of the atmosphere (mass of water
vapour in a unit mass of moist air, expressed here as kilograms of
vapour per kilogram of air).

Finally, the present version of PLUME-MoM accounts for the presence of
additional volcanic gases: $$\label{EQ:cons_volc_gas_flux}
\begin{array}{r}
\displaystyle\frac{d}{dz} \left(\sum\limits_{k}\rho_{mix}x_{k}wr^2\right) = 0.
\end{array}$$

From
Eq.[\[EQ:cons\_volc\_gas\_flux\]](#EQ:cons_volc_gas_flux){reference-type="ref"
reference="EQ:cons_volc_gas_flux"} we see that the volcanic gases mass
flux is assumed to be constant along the plume. We are thus assuming
that all volcanic gases reach the top of the plume (or the neutral
buoyancy level) where they are released into the atmosphere.

The system of Eqs. ([\[EQ:first\]](#EQ:first){reference-type="ref"
reference="EQ:first"}-[\[EQ:cons\_volc\_gas\_flux\]](#EQ:cons_volc_gas_flux){reference-type="ref"
reference="EQ:cons_volc_gas_flux"}), describing the steady dynamics of
volcanic plume rise in the atmosphere, is solved numerically by
PLUME-MoM. A 4-5th order Dormand-Prince Runge-Kutta method is adopted
for the numerical integration of the partial differential equation,
which automatically adapt the integration step to control the numerical
error.

Phase changes of water {#SECT:water}
----------------------

The present version of PLUME-MoM accounts for phase change of water as a
function of the pressure and temperature conditions. Water (in vapour,
liquid or ice phase) in the mixture can be either magmatic, added at the
vent as liquid, or incorporated through ingestion of moist atmospheric
air. Within the eruptive column, phase changes lead the water to be
partitioned into vapour, liquid and ice: $$\label{EQ:x_w}
\begin{array}{r}
\displaystyle\ x_{w} = x_{wv} + x_{lw} + x_{i} ,
\end{array}$$ where $x_{w}$ is the water mass fraction in the eruptive
mixture, while $x_{wv}$, $x_{lw}$ and $x_{i}$ are the mass fractions of
water vapour, liquid water and ice phases, respectively.

In the following, we will use the subscript $da$, $wv$ and $vg$ to refer
to dry air, water vapour and volcanic gases, respectively. With this
notation, assuming that the mixture of dry air, water vapour and
volcanic gases behaves as an ideal gas, we can write the following
relationships between atmospheric pressure $P_{atm}$, phases partial
pressures $P_{(\cdot)}$ and molar fractions $n_{(\cdot)}$:

$$\label{EQ:Pressure}
\begin{aligned}
& P_{atm} = P_{da} + P_{wv} + P_{vg},  \\
& P_{da} = n_{da} P_{atm}, \\
& P_{wv} = n_{wv} P_{atm}, \\
& P_{vg} = n_{vg} P_{atm}.
\end{aligned}$$

Molar fractions of water vapour ($n_{wv}$), volcanic gasses ($n_{vg}$)
and dry air ($n_{da}$) ($n_{wv} + n_{da} + n_{vg} = 1$) are given by:
$$\label{EQ:n_wv}
\begin{array}{r}
\displaystyle\ n_{wv} = \frac{\frac{x_{wv}}{mw_{wv}}}{\frac{x_{wv}}{mw_{wv}} + \frac{x_{vg}}{mw_{vg}}+ \frac{x_{da}}{mw_{da}}} ,
\end{array}$$

$$\label{EQ:n_vg}
\begin{array}{r}
\displaystyle\ n_{vg} = \frac{\frac{x_{vg}}{mw_{vg}}}{\frac{x_{wv}}{mw_{wv}} + \frac{x_{vg}}{mw_{vg}}+ \frac{x_{da}}{mw_{da}}} ,
\end{array}$$

$$\label{EQ:n_da}
\begin{array}{r}
\displaystyle\ n_{da} = \frac{\frac{x_{da}}{mw_{da}}}{\frac{x_{wv}}{mw_{wv}} + \frac{x_{vg}}{mw_{vg}}+ \frac{x_{da}}{mw_{da}} } ,
\end{array}$$ where ${mw_{wv}}$ = 0.018 kg/mole and ${mw_{da}}$ = 0.029
kg/mole are the molar weights of water vapour and dry air. The molar
weight of the additional volcanic gases ${mw_{vg}}$ is:
$$\label{EQ:mw_vg}
\begin{array}{r}
\displaystyle\ mw_{vg} = \frac{\sum\limits_{k}x_{k}}{\sum\limits_{k}\frac{x_{k}}{mw_{k}}} ,
\end{array}$$ where $x_{k}$ and $mw_{k}$ are the mass fraction with
respect to the mixture and the molar weight of the $k-$th volcanic gas.
For CO$_2$ and SO$_2$ (most abundant volcanic gases after water),
$mw_{k}$ are 0.044 kg/mole and 0.064 kg/mole respectively.

Once the conservation equation for the total energy (Eq.
[\[EQ:cons\_energy\_Folch2016\]](#EQ:cons_energy_Folch2016){reference-type="ref"
reference="EQ:cons_energy_Folch2016"}) is integrated, the specific
enthalpy of the eruptive mixture $H$ is computed from the total specific
energy. Then, mixture temperature ($T_{mix}$) and water mass fractions
($x_{wv}$, $x_{lw}$, $x_{i}$) are computed from the known value of $H$
by finding the values which satisfy
Eq.[\[EQ:enthalpy\]](#EQ:enthalpy){reference-type="ref"
reference="EQ:enthalpy"} and from
Eq.[\[EQ:x\_w\]](#EQ:x_w){reference-type="ref" reference="EQ:x_w"} to
Eq.[\[EQ:n\_da\]](#EQ:n_da){reference-type="ref" reference="EQ:n_da"}.
