In this section we present the set of conservation equations describing
the steady rise (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/cda085681c8091f7ea07f453797629ff.svg?invert_in_darkmode" align=middle width=61.40407349999999pt height=24.65753399999998pt/>) of the volcanic mixture through the
atmosphere. As in [@bursik2001effect], the model assumes a homogeneous
mixture of different phases with thermal and mechanical equilibrium
between all of them. In this version of the model, in addition to air
and particles, we also explicitly model the presence of water, which can
be in gas, liquid or solid state, and the presence of additional
volcanic gases (transported as passive components). The equation set for
the plume rise model is solved in a 3-D coordinate system (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.39498779999999pt height=14.15524440000002pt/>,<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.649225749999989pt height=14.15524440000002pt/>,<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f93ce33e511096ed626b4719d50f17d2.svg?invert_in_darkmode" align=middle width=8.367621899999993pt height=14.15524440000002pt/>)
centered horizontally at the plume base location, and vertically at the
sea level. The plume is assumed with a circular section with radius <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/89f2e0d2d24bcf44db73aab8fc03252c.svg?invert_in_darkmode" align=middle width=7.87295519999999pt height=14.15524440000002pt/>,
parallel to the horizontal plane (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.39498779999999pt height=14.15524440000002pt/>,<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.649225749999989pt height=14.15524440000002pt/>) and orthogonal to the
vertical coordinate <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f93ce33e511096ed626b4719d50f17d2.svg?invert_in_darkmode" align=middle width=8.367621899999993pt height=14.15524440000002pt/>.

In the (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.39498779999999pt height=14.15524440000002pt/>,<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.649225749999989pt height=14.15524440000002pt/>,<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f93ce33e511096ed626b4719d50f17d2.svg?invert_in_darkmode" align=middle width=8.367621899999993pt height=14.15524440000002pt/>) coordinate system, we denote with <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/6dbb78540bd76da3f1625782d42d6d16.svg?invert_in_darkmode" align=middle width=9.41027339999999pt height=14.15524440000002pt/>, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/6c4adbc36120d62b98deef2a20d5d303.svg?invert_in_darkmode" align=middle width=8.55786029999999pt height=14.15524440000002pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/31fae8b8b78ebe01cbfbe2fe53832624.svg?invert_in_darkmode" align=middle width=12.210846449999991pt height=14.15524440000002pt/>
the three components of plume velocity, and with
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/63755bf3aec706c18852f9244b3dab7d.svg?invert_in_darkmode" align=middle width=152.2256406pt height=28.712280299999996pt/> its magnitude. Furthermore, we define
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f50853d41be7d55874e952eb0d80c53e.svg?invert_in_darkmode" align=middle width=9.794543549999991pt height=22.831056599999986pt/> as the angle between the axial direction and the horizontal
plane, for which it holds the following relationship
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0539d4c286cb0012aa01093b4e5e049f.svg?invert_in_darkmode" align=middle width=133.21448415pt height=33.4857765pt/></p> We also consider the presence
of an horizontal atmospheric wind, with velocity components <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/5f1af0d5b91366e21bb256c36278b36a.svg?invert_in_darkmode" align=middle width=16.54065599999999pt height=14.15524440000002pt/>, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/4cde4ee8b98d8da807085ec94cad3c2b.svg?invert_in_darkmode" align=middle width=15.09844874999999pt height=14.15524440000002pt/>
and magnitude <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/cdc655cf3239de8365233a97e2aa3d95.svg?invert_in_darkmode" align=middle width=34.98476189999999pt height=22.465723500000017pt/>. Because of the wind, the location of the
centers of the horizontal section, which defines the plume center-line,
can be bent.

The rising multiphase mixture is formed by different families of solid
particles (differing in shape, density, thermal properties), dry air,
water (which can be in vapour, liquid and ice form) and other volcanic
gases, such as CO<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/10f8f9bf55a697fc978ffe2990e3209d.svg?invert_in_darkmode" align=middle width=6.5525476499999895pt height=14.15524440000002pt/> and SO<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/10f8f9bf55a697fc978ffe2990e3209d.svg?invert_in_darkmode" align=middle width=6.5525476499999895pt height=14.15524440000002pt/>. When more than one particle family is
considered, they are denoted with the subscript <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0885d68cbcbc5aa8d98b6dee2220d6b7.svg?invert_in_darkmode" align=middle width=96.57121154999999pt height=21.68300969999999pt/>; in
addition, if aggregation is considered, we use the first <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f002413cdf3348163cfaee2e8bd09dad.svg?invert_in_darkmode" align=middle width=45.77565299999999pt height=21.18721440000001pt/> indexes
for the original particles and the last one for the aggregated
particles. With this notation, for the particles with mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0e51a2dede42189d77627c4d742822c3.svg?invert_in_darkmode" align=middle width=14.433101099999991pt height=14.15524440000002pt/> of the
family <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/8a73787559bba64234052aa47628c7d6.svg?invert_in_darkmode" align=middle width=12.439704749999992pt height=21.68300969999999pt/>, we can write the following equation for the vertical mass
flux through an horizontal cross-section of the plume (see Figure
[\[fig:Fig\_plume\]](#fig:Fig_plume){reference-type="ref"
reference="fig:Fig_plume"}):

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0f732ad29f9bd0d570c7e4f6012bce58.svg?invert_in_darkmode" align=middle width=380.35138515pt height=33.81208709999999pt/></p>
where both the plume radius <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/89f2e0d2d24bcf44db73aab8fc03252c.svg?invert_in_darkmode" align=middle width=7.87295519999999pt height=14.15524440000002pt/> and the vertical component of the plume
axial velocity <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/31fae8b8b78ebe01cbfbe2fe53832624.svg?invert_in_darkmode" align=middle width=12.210846449999991pt height=14.15524440000002pt/> vary with the vertical coordinate <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f93ce33e511096ed626b4719d50f17d2.svg?invert_in_darkmode" align=middle width=8.367621899999993pt height=14.15524440000002pt/>. Equation
([\[EQ:cons\_mass\_flux\_jth\_fam\]](#EQ:cons_mass_flux_jth_fam){reference-type="ref"
reference="EQ:cons_mass_flux_jth_fam"}) describes the variation with the
vertical coordinate <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f93ce33e511096ed626b4719d50f17d2.svg?invert_in_darkmode" align=middle width=8.367621899999993pt height=14.15524440000002pt/> of the mass flux of particles of size <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0e51a2dede42189d77627c4d742822c3.svg?invert_in_darkmode" align=middle width=14.433101099999991pt height=14.15524440000002pt/>, due
to fallout of pyroclasts (first term on the right-hand side) and
aggregation (second term on the right hand side). Here, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/5a3793c0a22c7416834c0a418ab2bc77.svg?invert_in_darkmode" align=middle width=41.49468344999999pt height=24.65753399999998pt/>
is the particle settling velocity (see Appendix
[\[SECTION:settling\]](#SECTION:settling){reference-type="ref"
reference="SECTION:settling"}) and the coefficient <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/2ec6e630f199f589a2402fdf3e0289d5.svg?invert_in_darkmode" align=middle width=8.270567249999992pt height=14.15524440000002pt/>, which is a
function of the radial entrainment coefficient <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/c745b9b57c145ec5577b82542b2df546.svg?invert_in_darkmode" align=middle width=10.57650494999999pt height=14.15524440000002pt/>, expresses the
probability that an individual particle will fall out of the plume:

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/173a24702d650a31dd89d3339c2711f9.svg?invert_in_darkmode" align=middle width=138.83766435pt height=50.75817615pt/></p>

The last term on the right hand side of Eq.
([\[EQ:cons\_mass\_flux\_jth\_fam\]](#EQ:cons_mass_flux_jth_fam){reference-type="ref"
reference="EQ:cons_mass_flux_jth_fam"}) represents the aggregation term
which, following Von Smoluchowski, can be written as:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/bcf63d3a442ec1e86a7a03af5d3b69e8.svg?invert_in_darkmode" align=middle width=627.8809812pt height=50.296966499999996pt/></p>

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/3f6affd990c5642204b85e89f7709bd5.svg?invert_in_darkmode" align=middle width=563.92203615pt height=133.1060379pt/></p>
where <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/8da0e85b23517f7317d56daa9f2578cd.svg?invert_in_darkmode" align=middle width=79.40842799999999pt height=24.7161288pt/> is the aggregation (or coagulation) kernel
describing the rate at which a particle of mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0e51a2dede42189d77627c4d742822c3.svg?invert_in_darkmode" align=middle width=14.433101099999991pt height=14.15524440000002pt/> aggregate with a
particle of mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/6a0d5b419381f23bef964dd9f443238f.svg?invert_in_darkmode" align=middle width=18.223061999999988pt height=24.7161288pt/>. The equations state that the aggregation of
particles of mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0e51a2dede42189d77627c4d742822c3.svg?invert_in_darkmode" align=middle width=14.433101099999991pt height=14.15524440000002pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/6a0d5b419381f23bef964dd9f443238f.svg?invert_in_darkmode" align=middle width=18.223061999999988pt height=24.7161288pt/>, forming a particle of size <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/b77a15eb82f21dcbbfaec401fa3271ec.svg?invert_in_darkmode" align=middle width=52.74735344999999pt height=24.7161288pt/>, is
proportional to the number density of particles of such masses
(<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/476dada476c54c403cc1de17bc9e0d1e.svg?invert_in_darkmode" align=middle width=35.97047024999999pt height=24.65753399999998pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/d81fee7defc0e83d8e7f775904ac9c70.svg?invert_in_darkmode" align=middle width=40.582345649999986pt height=24.7161288pt/>) and to the aggregation kernel. The negative
term on the right hand side of the first equation represents the loss of
ash particles of the original families due to aggregation. The positive
term on the right hand side of second equation represents the increase
of particles of mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0e51a2dede42189d77627c4d742822c3.svg?invert_in_darkmode" align=middle width=14.433101099999991pt height=14.15524440000002pt/> at the vertical coordinate <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f93ce33e511096ed626b4719d50f17d2.svg?invert_in_darkmode" align=middle width=8.367621899999993pt height=14.15524440000002pt/> due to
aggregation of smaller particles. The aggregation kernel is sometimes
defined as a product of two quantities: the \"collisions frequency\"
between particles of mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0e51a2dede42189d77627c4d742822c3.svg?invert_in_darkmode" align=middle width=14.433101099999991pt height=14.15524440000002pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/6a0d5b419381f23bef964dd9f443238f.svg?invert_in_darkmode" align=middle width=18.223061999999988pt height=24.7161288pt/> and the \"efficiency of
aggregation" (i.e., the probability of particles of mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0e51a2dede42189d77627c4d742822c3.svg?invert_in_darkmode" align=middle width=14.433101099999991pt height=14.15524440000002pt/> coalescing
with particles of mass <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/416671d7dad44c3397be5d1e1561eb9d.svg?invert_in_darkmode" align=middle width=18.223061999999988pt height=24.7161288pt/> when colliding). In PLUME-MoM several
aggregation kernel are implemented, from simple constant kernels to more
complex formulations describing wet aggregation, where the collisions
frequency depends on particles properties (size, density) and the
efficiency of aggregation depends on the amount of water in the mixture
(see Appendix
[\[SECTION:aggregation\_kernel\]](#SECTION:aggregation_kernel){reference-type="ref"
reference="SECTION:aggregation_kernel"}).

Let us consider now a mass interval <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/9432d83304c1eb0dcb05f092d30a767f.svg?invert_in_darkmode" align=middle width=11.87217899999999pt height=22.465723500000017pt/>, which can be the whole ash
particle mass spectrum or a smaller subset, as the <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/b88ebf9d2a1b8160d3ecf2ed3e310d1b.svg?invert_in_darkmode" align=middle width=21.860795549999988pt height=22.831056599999986pt/>th section for
the family <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/8a73787559bba64234052aa47628c7d6.svg?invert_in_darkmode" align=middle width=12.439704749999992pt height=21.68300969999999pt/>, defined by <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0159477b6b5b0b9a4bfe160f4ef3bf08.svg?invert_in_darkmode" align=middle width=109.22038049999999pt height=24.65753399999998pt/>. Multiplying Eq.
([\[EQ:cons\_mass\_flux\_jth\_fam\]](#EQ:cons_mass_flux_jth_fam){reference-type="ref"
reference="EQ:cons_mass_flux_jth_fam"}) for <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/12fb2d64b0d6b34d75946de2060ffecc.svg?invert_in_darkmode" align=middle width=19.083998999999988pt height=27.15900329999998pt/> and integrating over
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/9432d83304c1eb0dcb05f092d30a767f.svg?invert_in_darkmode" align=middle width=11.87217899999999pt height=22.465723500000017pt/>, we obtain the following differential equations for the
moments: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/416e65575e3f8ea580d0f2c7c72df24f.svg?invert_in_darkmode" align=middle width=262.15556895pt height=33.81208709999999pt/></p>
where the last term is defined by:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/25f6f6f0a9004ae17c57979288343984.svg?invert_in_darkmode" align=middle width=654.2812518pt height=50.296966499999996pt/></p>

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/7210cfa7455a588997d0ddd35506b423.svg?invert_in_darkmode" align=middle width=542.5303983pt height=106.80466665pt/></p>
with <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/c93fe931c934992ee8e2252274433515.svg?invert_in_darkmode" align=middle width=236.81867385pt height=26.97711060000001pt/>. The set
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/124d6e72071d7c20349d3c53a5760982.svg?invert_in_darkmode" align=middle width=11.87217899999999pt height=26.97711060000001pt/> represents the set of couples of particles which form,
when aggregating, particles with mass in the interval <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/9432d83304c1eb0dcb05f092d30a767f.svg?invert_in_darkmode" align=middle width=11.87217899999999pt height=22.465723500000017pt/>.

Let us consider now the <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/b88ebf9d2a1b8160d3ecf2ed3e310d1b.svg?invert_in_darkmode" align=middle width=21.860795549999988pt height=22.831056599999986pt/>th section for the family <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/8a73787559bba64234052aa47628c7d6.svg?invert_in_darkmode" align=middle width=12.439704749999992pt height=21.68300969999999pt/>, defined by
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/0159477b6b5b0b9a4bfe160f4ef3bf08.svg?invert_in_darkmode" align=middle width=109.22038049999999pt height=24.65753399999998pt/>. For <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/60931310d3828bd99080883e02a873f4.svg?invert_in_darkmode" align=middle width=35.80006649999999pt height=21.68300969999999pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/081b3265e50f611c00daeffa91931873.svg?invert_in_darkmode" align=middle width=35.80006649999999pt height=21.68300969999999pt/>, Eq.
([\[EQ:cons\_mom\]](#EQ:cons_mom){reference-type="ref"
reference="EQ:cons_mom"}) gives the equations governing the evolution of
the number of particles and mass of particles of the family <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/8a73787559bba64234052aa47628c7d6.svg?invert_in_darkmode" align=middle width=12.439704749999992pt height=21.68300969999999pt/> in the
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/b88ebf9d2a1b8160d3ecf2ed3e310d1b.svg?invert_in_darkmode" align=middle width=21.860795549999988pt height=22.831056599999986pt/>th mass interval for unit volume of the mixture, respectively:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/213eb1f13c6ecc459e63b7f3db37c2e6.svg?invert_in_darkmode" align=middle width=284.96598075pt height=100.50090435pt/></p>

We remark that so far we have written a general form of the moment
equations, which are valid independently from the particular approach
used to solve them (QMOM or TSM). As previously stated, when the TSM
method is adopted, the integral terms on the right-hand side of the two
previous equations (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f064e692e5f3ce88de72c026a64bf909.svg?invert_in_darkmode" align=middle width=26.389010999999986pt height=34.337843099999986pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/eb26c0940dabba1339ee593b47bd3b44.svg?invert_in_darkmode" align=middle width=32.80270784999999pt height=34.337843099999986pt/>)
are calculated first by reconstructing the continuous mass distributions
in each section from the known moments (number and mass of ash particles
in the <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/b88ebf9d2a1b8160d3ecf2ed3e310d1b.svg?invert_in_darkmode" align=middle width=21.860795549999988pt height=22.831056599999986pt/>th section per unit volume of the mixture), and then
approximating the integrals with the Gauss-Legendre quadrature formulas.

We also observe that when the equations for the mass of particles are
added together (summed over the particles families and over the
sections), the aggregation terms cancel out, and the following transport
equation is obtained:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/46a8138088e6be2d0c2537bd557e9b75.svg?invert_in_darkmode" align=middle width=368.31382169999995pt height=59.1786591pt/></p>
which gives the total mass of ash particles per unit volume of the
mixture lost because of particle sedimentation from the plume.

The right-hand side of the previous expression can be used in the mass
conservation equation for the volcanic mixture accounting for atmosphere
entrainment and particle sedimentation, which writes as:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/a3f087eb8496af44c1edbebbea65d874.svg?invert_in_darkmode" align=middle width=370.0205289pt height=49.92024675pt/></p> where <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/1a9b75eb75ad3dba3645bdeb7321c07b.svg?invert_in_darkmode" align=middle width=32.25990899999999pt height=14.15524440000002pt/> is the density of the atmosphere and
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/2601985d672a42f7e3af777eb3d3ef04.svg?invert_in_darkmode" align=middle width=16.702652999999987pt height=22.465723500000017pt/> is the entrainment velocity defined as in
[@hewett1971laboratory]:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/3a9dec0f6aea4d155011685ad83ff848.svg?invert_in_darkmode" align=middle width=302.56112535pt height=16.438356pt/></p>
In the previous equation, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/31325f288105a4b98f614fdaaf7009c4.svg?invert_in_darkmode" align=middle width=143.25443219999997pt height=24.65753399999998pt/>
is entrainment by radial inflow minus the amount swept tangentially
along the plume margin by the wind, and
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/f439be96844570ff0ab8676864c455c1.svg?invert_in_darkmode" align=middle width=95.20709879999998pt height=24.65753399999998pt/> is entrainment from wind.
Equation
([\[EQ:cons\_total\_mass\]](#EQ:cons_total_mass){reference-type="ref"
reference="EQ:cons_total_mass"}) states that the variation of mass flux
along the plume axis (left-hand side term) is due to ingestion of
atmospheric air into the column (first right-hand side term) and loss of
particles from the column margins (second right-hand side term).

The horizontal and vertical components of the momentum balance are
derived from Newton's second law and the variation of mass flux as:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/5f63a51c2f534c5509c5fccbef502ecd.svg?invert_in_darkmode" align=middle width=405.31015634999994pt height=49.92024675pt/></p>

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/8e42333ba5e8d2cf703766d8ae73cf93.svg?invert_in_darkmode" align=middle width=402.16307505pt height=49.92024675pt/></p>
and <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/e0939d1539c6b0f0a1e9b3aece4290a6.svg?invert_in_darkmode" align=middle width=445.6343958pt height=49.92024675pt/></p>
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
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/84df98c65d88c6adf15d4645ffa25e47.svg?invert_in_darkmode" align=middle width=13.08219659999999pt height=22.465723500000017pt/>, defined as the sum of mixture specific entalphy, potential energy
and kinetic energy as: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/bdbcf70e6b5a1815577e4f7378d011cf.svg?invert_in_darkmode" align=middle width=147.83542949999998pt height=32.990165999999995pt/></p> The specific enthalpy of the mixture <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/7b9a0316a2fcd7f01cfd556eedf72e96.svg?invert_in_darkmode" align=middle width=14.99998994999999pt height=22.465723500000017pt/> is written as the
mass weighted average of its components: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/99bfe2e1cd2a084f446eae05f71c9ae5.svg?invert_in_darkmode" align=middle width=467.52372314999997pt height=56.48399625pt/></p> where the terms on the right-hand side express the
contributions to mixture enthalpy of dry air, solid particles, water
vapour, liquid water, ice and other volcanic gases, respectively. All
the mass fraction are denoted with the notation <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/63997edb1a1bb60a1354dac8e65e3104.svg?invert_in_darkmode" align=middle width=23.573153999999988pt height=14.15524440000002pt/> and they
refer to the mass fraction of the phase <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/481d52d6708307a78db830e52defb15d.svg?invert_in_darkmode" align=middle width=17.35165739999999pt height=24.65753399999998pt/> with respect to the
whole mixture.

The present version of PLUME-MoM solves the following conservation
equation for the total energy of the eruptive mixture:

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/c0e19bed726e2ca833e3febe1e388b8f.svg?invert_in_darkmode" align=middle width=682.7636805pt height=110.74255665pt/></p>

In the right-hand side of Eq.
([\[EQ:cons\_energy\_Folch2016\]](#EQ:cons_energy_Folch2016){reference-type="ref"
reference="EQ:cons_energy_Folch2016"}) the terms responsible for the
variation of mixture energy are listed. These terms include the
interaction of the eruptive mixture with the atmosphere (which is
assumed to contain water) and the loss of thermal and kinetic energy due
to the sedimentation of solid particles.

The transport of dry air through the column is modelled as:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/7ddbc839de86f36cdebb1c590b94d9ce.svg?invert_in_darkmode" align=middle width=292.0734432pt height=33.81208709999999pt/></p> Eq. ([\[EQ:dry\_air\]](#EQ:dry_air){reference-type="ref"
reference="EQ:dry_air"}) states that the entrainment of dry air into the
column is responsible for the variation of dry air mass flux.
Analogously, the transport of water is affected by the ingestion into
the the column of atmospheric water as: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/c87dd3057d3781354eb3e8ee8c61bded.svg?invert_in_darkmode" align=middle width=246.82344719999998pt height=33.81208709999999pt/></p> where <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/55819c2b604b6c6eac6f1fc0b10e08c8.svg?invert_in_darkmode" align=middle width=19.214311049999992pt height=14.15524440000002pt/> is the mass fraction of water (which we
assume can be in vapour, liquid and ice form) in the mixture, while
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/a6905a6b9b14ba00594e36e3c524d89c.svg?invert_in_darkmode" align=middle width=35.52953249999999pt height=14.15524440000002pt/> is the specific humidity of the atmosphere (mass of water
vapour in a unit mass of moist air, expressed here as kilograms of
vapour per kilogram of air).

Finally, the present version of PLUME-MoM accounts for the presence of
additional volcanic gases: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/cdb028e88f31571b378d0a2843443ee3.svg?invert_in_darkmode" align=middle width=186.88234455pt height=49.315569599999996pt/></p>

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
partitioned into vapour, liquid and ice: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/62b238deae48f41304f25b6acd384e73.svg?invert_in_darkmode" align=middle width=152.85464535pt height=12.785402849999999pt/></p> where <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/55819c2b604b6c6eac6f1fc0b10e08c8.svg?invert_in_darkmode" align=middle width=19.214311049999992pt height=14.15524440000002pt/> is the water mass fraction in the eruptive
mixture, while <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/3a45af2e8d7db428185d2b3e7bc44fe0.svg?invert_in_darkmode" align=middle width=26.20254779999999pt height=14.15524440000002pt/>, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/fe8d6a1481630ac1bfbaf68345fb0278.svg?invert_in_darkmode" align=middle width=23.43809654999999pt height=14.15524440000002pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/dc80c8df8d6a3120a158fb62653b1321.svg?invert_in_darkmode" align=middle width=14.045887349999989pt height=14.15524440000002pt/> are the mass fractions of
water vapour, liquid water and ice phases, respectively.

In the following, we will use the subscript <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/e46fe84fa2350a2b46bb249f20833da3.svg?invert_in_darkmode" align=middle width=17.24511689999999pt height=22.831056599999986pt/>, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/7a507246a489fe31572eca597e3fc407.svg?invert_in_darkmode" align=middle width=20.76870674999999pt height=14.15524440000002pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/b3603d58a005af880c4f2db5ad5c424a.svg?invert_in_darkmode" align=middle width=16.98821849999999pt height=14.15524440000002pt/> to refer
to dry air, water vapour and volcanic gases, respectively. With this
notation, assuming that the mixture of dry air, water vapour and
volcanic gases behaves as an ideal gas, we can write the following
relationships between atmospheric pressure <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/6d5828594408a0cf8e2c881aaed4ba8c.svg?invert_in_darkmode" align=middle width=34.31467214999999pt height=22.465723500000017pt/>, phases partial
pressures <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/ffcc1cd73e6ece4e8aad5ce8e9491e6c.svg?invert_in_darkmode" align=middle width=24.73181204999999pt height=22.465723500000017pt/> and molar fractions <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/05a0c15ee29f030eb80ae242757ac231.svg?invert_in_darkmode" align=middle width=24.04504244999999pt height=14.15524440000002pt/>:

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/ec1d6aa0629da42e6d1c4683c33fee7d.svg?invert_in_darkmode" align=middle width=180.52470315pt height=89.9086386pt/></p>

Molar fractions of water vapour (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/d22de70c8ea6ec992ba2db89b0e87a41.svg?invert_in_darkmode" align=middle width=26.67443624999999pt height=14.15524440000002pt/>), volcanic gasses (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/c6c7a45ad13e920accb7165e3f4114ce.svg?invert_in_darkmode" align=middle width=23.68110524999999pt height=14.15524440000002pt/>)
and dry air (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/3dba45aab4fc50473e3a6742a6ae2dbf.svg?invert_in_darkmode" align=middle width=23.84033684999999pt height=14.15524440000002pt/>) (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/3fad0963182d9abcd0868fccc42d0808.svg?invert_in_darkmode" align=middle width=146.98081694999996pt height=21.18721440000001pt/>) are given by:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/4fac273d09f4e504098e23427b8cad25.svg?invert_in_darkmode" align=middle width=215.4069093pt height=45.8117616pt/></p>

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/cf105496839a177c19c4aaa0088157fc.svg?invert_in_darkmode" align=middle width=212.41356179999997pt height=49.008080549999995pt/></p>

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/a56838ab2df3c27c8c2e6f7d9fe1d4d8.svg?invert_in_darkmode" align=middle width=212.57281319999998pt height=46.01267549999999pt/></p> where <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/734b829dc46b255a8c88b3b0e100c31d.svg?invert_in_darkmode" align=middle width=43.00916894999999pt height=14.15524440000002pt/> = 0.018 kg/mole and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/216f5c3915bd0ba1ed980b93a4d99655.svg?invert_in_darkmode" align=middle width=40.17506954999999pt height=14.15524440000002pt/> = 0.029
kg/mole are the molar weights of water vapour and dry air. The molar
weight of the additional volcanic gases <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/284161d82256faebd79359e97b418e3c.svg?invert_in_darkmode" align=middle width=40.01583794999999pt height=14.15524440000002pt/> is:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/5132dd91a10f0a51f284ae3400cc5c04.svg?invert_in_darkmode" align=middle width=123.66394095pt height=61.3399314pt/></p> where <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/c34d63da9854e1c53ba51c021bdf1fa4.svg?invert_in_darkmode" align=middle width=16.66101689999999pt height=14.15524440000002pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/2885d9b315386ff5f2ebf45fc2de0fd6.svg?invert_in_darkmode" align=middle width=33.467638049999984pt height=14.15524440000002pt/> are the mass fraction with
respect to the mixture and the molar weight of the <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/b88ebf9d2a1b8160d3ecf2ed3e310d1b.svg?invert_in_darkmode" align=middle width=21.860795549999988pt height=22.831056599999986pt/>th volcanic gas.
For CO<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/10f8f9bf55a697fc978ffe2990e3209d.svg?invert_in_darkmode" align=middle width=6.5525476499999895pt height=14.15524440000002pt/> and SO<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/10f8f9bf55a697fc978ffe2990e3209d.svg?invert_in_darkmode" align=middle width=6.5525476499999895pt height=14.15524440000002pt/> (most abundant volcanic gases after water),
<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/2885d9b315386ff5f2ebf45fc2de0fd6.svg?invert_in_darkmode" align=middle width=33.467638049999984pt height=14.15524440000002pt/> are 0.044 kg/mole and 0.064 kg/mole respectively.

Once the conservation equation for the total energy (Eq.
[\[EQ:cons\_energy\_Folch2016\]](#EQ:cons_energy_Folch2016){reference-type="ref"
reference="EQ:cons_energy_Folch2016"}) is integrated, the specific
enthalpy of the eruptive mixture <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/7b9a0316a2fcd7f01cfd556eedf72e96.svg?invert_in_darkmode" align=middle width=14.99998994999999pt height=22.465723500000017pt/> is computed from the total specific
energy. Then, mixture temperature (<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/5730da89c5372c80811ef1535872dde2.svg?invert_in_darkmode" align=middle width=33.37630889999999pt height=22.465723500000017pt/>) and water mass fractions
(<img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/3a45af2e8d7db428185d2b3e7bc44fe0.svg?invert_in_darkmode" align=middle width=26.20254779999999pt height=14.15524440000002pt/>, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/fe8d6a1481630ac1bfbaf68345fb0278.svg?invert_in_darkmode" align=middle width=23.43809654999999pt height=14.15524440000002pt/>, <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/dc80c8df8d6a3120a158fb62653b1321.svg?invert_in_darkmode" align=middle width=14.045887349999989pt height=14.15524440000002pt/>) are computed from the known value of <img src="https://cdn.rawgit.com/wiki/demichie/PLUME-MoM-TSM/svgs/7b9a0316a2fcd7f01cfd556eedf72e96.svg?invert_in_darkmode" align=middle width=14.99998994999999pt height=22.465723500000017pt/>
by finding the values which satisfy
Eq.[\[EQ:enthalpy\]](#EQ:enthalpy){reference-type="ref"
reference="EQ:enthalpy"} and from
Eq.[\[EQ:x\_w\]](#EQ:x_w){reference-type="ref" reference="EQ:x_w"} to
Eq.[\[EQ:n\_da\]](#EQ:n_da){reference-type="ref" reference="EQ:n_da"}.
