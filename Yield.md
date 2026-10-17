# Nuclear Reaction Yield

This page calculates neutron production and detector counts for a proton beam incident on a $^{40}\mathrm{Ar}$ gas target through the $^{40}\mathrm{Ar}(p,n)^{40}\mathrm{K}$ reaction. We distinguish the **reaction probability per incident proton** $Y$, the **neutron production rate** $R_n$ [s⁻¹], and the **detected count rate** $R_{\mathrm{det}}$ [counts/s].

## Beam

The average proton beam current reaching the target is $I=1\ \mu\mathrm{A}$. Since each proton carries charge $+e$, the incident particle rate is

$$
\dot N_p=\frac{I}{e}
=\frac{1.0\times10^{-6}\ \mathrm{C/s}}{1.602176634\times10^{-19}\ \mathrm{C}}
=6.2415\times10^{12}\ \mathrm{protons/s}.
$$

For a constant current over an irradiation time $t$,

$$
N_p=\frac{It}{e},\qquad
N_p(1\ \mathrm{hour})=2.247\times10^{16}\ \mathrm{protons}.
$$

For a time-dependent current, use the integrated charge $Q=\int I(t)dt$ and $N_p=Q/e$. The current above is the current actually incident on the target; a current measured upstream must be corrected for beam transport losses.

### Entrance-window energy loss

The proton laboratory kinetic energy **before the entrance window** is $E_0=4.0\ \mathrm{MeV}$. The beam passes through a **10 μm Havar foil** before entering the gas. Assume normal incidence, an uncoated foil, and no additional material between the foil and gas.

With Havar density $\rho_H=8.3\ \mathrm{g/cm^3}$, the foil mass thickness is

$$
\tau_H=\rho_H d_H
=(8.3\ \mathrm{g/cm^3})(10^{-3}\ \mathrm{cm})
=0.0083\ \mathrm{g/cm^2}
=8.3\ \mathrm{mg/cm^2}.
$$

The density is consistent with the [Goodfellow Havar material specification](https://www.goodfellow.com/eu/havar-disc-group). For an incidence angle $\theta$ relative to the foil normal, replace $\tau_H$ by $\tau_H/\cos\theta$.

The energy at the gas entrance, $E_{\mathrm{gas,in}}$, is determined by the energy-dependent Havar mass stopping power $S_H(E)$:

$$
\frac{dE}{d\tau}=-S_H(E),\qquad
\int_{E_{\mathrm{gas,in}}}^{4.0\ \mathrm{MeV}}\frac{dE}{S_H(E)}=\tau_H,
\qquad
\Delta E_H=E_0-E_{\mathrm{gas,in}}.
$$

**Preliminary numerical estimate.** No Havar stopping-power table is stored in this repository. For an initial estimate, use the leading Bethe electronic stopping formula from the [PDG review](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-passage-particles-matter.pdf):

$$
S_H(E)=K\frac{\langle Z/A\rangle}{\beta^2}
\left[\frac{1}{2}\ln\left(\frac{2m_ec^2\beta^2\gamma^2 T_{\max}}{I_H^2}\right)-\beta^2\right],
$$

$$
\gamma=1+\frac{E}{m_pc^2},\qquad
\beta^2=1-\gamma^{-2},\qquad
T_{\max}=\frac{2m_ec^2\beta^2\gamma^2}{1+2\gamma m_e/m_p+(m_e/m_p)^2}.
$$

Use $K=0.307075\ \mathrm{MeV\,cm^2/mol}$, $m_pc^2=938.2721\ \mathrm{MeV}$, and $m_ec^2=0.510999\ \mathrm{MeV}$. Adopt $I_H=299.3\ \mathrm{eV}$ from [Porter, Rauhala and Räisänen (1994)](https://doi.org/10.1103/PhysRevB.49.11543). The nominal mass fractions below, also specified in this [Havar target-window patent](https://patents.google.com/patent/US10522261B2/en), give $\langle Z/A\rangle=\sum_i w_i Z_i/A_i\simeq0.46072\ \mathrm{mol/g}$ using natural-element molar masses $A_i$:

| Element | Mass fraction $w_i$ |
| --- | --- |
| Co | 0.420 |
| Cr | 0.195 |
| Ni | 0.127 |
| W | 0.027 |
| Mo | 0.022 |
| Mn | 0.016 |
| C | 0.002 |
| Fe (balance) | 0.191 |

This model gives $S_H(4.0\ \mathrm{MeV})\simeq56.2\ \mathrm{MeV\,cm^2/g}$, increasing to approximately $61.5\ \mathrm{MeV\,cm^2/g}$ at the foil exit. Numerical integration through the foil gives

$$
\boxed{\Delta E_H\approx0.49\ \mathrm{MeV}},\qquad
\boxed{E_{\mathrm{gas,in}}\approx3.51\ \mathrm{MeV}\quad\text{(lab)}}.
$$

These are approximate model results, not SRIM output or measured energies. The estimate omits shell, Barkas, Bloch, density-effect and nuclear-stopping corrections, and does not calculate energy straggling or multiple scattering. The quoted $I_H$ comes from a corrected stopping-power analysis; using it in the leading formula does not reproduce that full analysis. Replace this estimate with an integrated SRIM table for protons in the actual Havar composition, or a validated experimental stopping-power dataset, for a quantitative yield prediction. The displayed digits do not define an uncertainty.

### Laboratory and center-of-mass energies

For a stationary $^{40}\mathrm{Ar}$ target, nonrelativistic kinematics gives

$$
E_{\mathrm{cm}}=\frac{m_{\mathrm{Ar}}}{m_p+m_{\mathrm{Ar}}}E_{p,\mathrm{lab}}.
$$

Using the mass-number approximation $m_p:m_{\mathrm{Ar}}\simeq1:40$ and the estimated energy **after Havar**,

$$
E_{\mathrm{cm,in}}\simeq\frac{40}{41}(E_0-\Delta E_H)
\approx\frac{40}{41}\times3.51
\simeq\boxed{3.43\ \mathrm{MeV}}.
$$

The calculation uses the unrounded estimated gas-entry energy before rounding the final result. Here $E_{\mathrm{cm}}$ is the initial relative kinetic energy, excluding rest masses and the reaction Q value. As the proton slows inside the gas, use the local laboratory energy $E_{p,\mathrm{lab}}(x)$, starting from $E_{p,\mathrm{lab}}(0)=E_{\mathrm{gas,in}}\approx3.51\ \mathrm{MeV}$, and convert it with the same mass factor. Evaluate cross-section data in the energy frame in which those data are tabulated.

## Target

| Parameter | Reference value |
| --- | --- |
| Target | Pure $^{40}\mathrm{Ar}$ gas |
| Pressure $P$ | 1.5 bar **absolute** = $1.5\times10^5$ Pa |
| Temperature $T$ | 100 K |
| Beam path length $L$ | 5 mm = 0.5 cm |
| Density model | Uniform ideal gas, $Z=1$ |

### 1. Volume and areal number densities

Ar is monatomic, so the ideal-gas equation gives

$$
n_V=\frac{P}{k_B T}
=\frac{1.5\times10^5}{(1.380649\times10^{-23})(100)}
=1.0864\times10^{26}\ \mathrm{atoms/m^3}
=1.0864\times10^{20}\ \mathrm{atoms/cm^3}.
$$

The target areal number density integrated along the beam path is

$$
N_t=\int_0^L n_V(x)dx=n_VL
=\boxed{5.4322\times10^{19}\ \mathrm{atoms/cm^2}}.
$$

For other conditions within the ideal-gas approximation,

$$
N_t=5.4322\times10^{19}
\left(\frac{P}{1.5\ \mathrm{bar}}\right)
\left(\frac{100\ \mathrm{K}}{T}\right)
\left(\frac{L}{5\ \mathrm{mm}}\right)
\quad[\mathrm{atoms/cm^2}].
$$

Including the real-gas compressibility factor $Z$ gives $n_V=P/(Zk_BT)$. The values here are initial estimates without a real-gas correction at 100 K. For a nonuniform temperature, integrate $P/[Z(x)k_BT(x)]$ along the beam path. If the atomic fraction of $^{40}\mathrm{Ar}$ is $f_{40}<1$, use $f_{40}N_t$ as the reacting isotope areal density.

Related calculations: [Target Number Density](Target-Number-Density), [Target Thickness](Target-Thickness).

### 2. Reaction probability and neutron production rate

If the entire beam traverses the target, beam attenuation is negligible, and the cross section $\sigma$ is nearly constant throughout the target,

$$
Y\simeq N_t\sigma,\qquad
R_n=\dot N_pY=\frac{I}{e}N_t\sigma.
$$

Here $\sigma$ is the angle-integrated $(p,n)$ reaction cross section, with one neutron produced per reaction. Using $1\ \mathrm{mb}=10^{-27}\ \mathrm{cm^2}$,

$$
Y=5.4322\times10^{-8}\left(\frac{\sigma}{1\ \mathrm{mb}}\right),
$$

$$
\boxed{R_n=3.3905\times10^5\left(\frac{\sigma}{1\ \mathrm{mb}}\right)\ \mathrm{neutrons/s}}.
$$

| Assumed cross section | Neutron production rate | Neutrons produced in 1 hour |
| --- | --- | --- |
| 1 mb | $3.39\times10^5$ s⁻¹ | $1.22\times10^9$ |
| 10 mb | $3.39\times10^6$ s⁻¹ | $1.22\times10^{10}$ |
| 100 mb | $3.39\times10^7$ s⁻¹ | $1.22\times10^{11}$ |

**The cross sections in this table are illustrative, not adopted physical cross sections.** The actual production rate requires $\sigma(E_p)$ at the relevant beam energy.

### 3. Estimate using the supplied total cross section

The supplied approximate total cross section for $^{40}\mathrm{Ar}(p,n)^{40}\mathrm{K}$ is

$$
\sigma_{\mathrm{ref}}=123.3\ \mathrm{mb}
=1.233\times10^{-25}\ \mathrm{cm^2}
\quad\text{at }E_{\mathrm{cm,ref}}=3.463\ \mathrm{MeV}.
$$

This is a user-supplied data point; its experimental reference and uncertainty have not yet been specified. Here “total” is taken to mean the angle-integrated neutron-production cross section for the $(p,n)$ channel, summed over final states.

Using this value as a constant cross section throughout the gas gives

$$
Y\simeq N_t\sigma_{\mathrm{ref}}
=(5.4322\times10^{19})(1.233\times10^{-25})
=\boxed{6.70\times10^{-6}\ \mathrm{reactions/proton}},
$$

$$
R_n=\frac{I}{e}Y
=(6.2415\times10^{12})(6.6979\times10^{-6})
\simeq\boxed{4.18\times10^7\ \mathrm{neutrons/s}},
$$

$$
N_n(1\ \mathrm{hour})=R_n\times3600
\simeq\boxed{1.50\times10^{11}\ \mathrm{neutrons}}.
$$

**Energy matching:** the supplied point at 3.463 MeV corresponds to $E_{p,\mathrm{lab}}\simeq(41/40)\times3.463=3.5496$ MeV. It lies about 36 keV above the unrounded Havar-based gas-entry estimate $E_{\mathrm{cm,in}}\simeq3.427$ MeV. The proton loses further energy inside the gas. Therefore, the result above is a constant-cross-section estimate using the supplied reference point, rather than a calculation with an energy-matched cross section over the actual target. A single point does not establish the cross section at lower energies or its target average.

### 4. Energy-dependent yield

If the cross section changes as the proton loses energy in the gas, use

$$
R_n=\frac{I}{e}\int_0^L n_V(x)\sigma[E_p(x)]dx
=\frac{I}{e}N_t\langle\sigma\rangle,
\qquad
\langle\sigma\rangle=\frac{1}{N_t}\int_0^L n_V(x)\sigma[E_p(x)]dx.
$$

Replace $\sigma$ in the table and formulas above with $\langle\sigma\rangle$. Here $E_p(x)$ denotes the local laboratory energy; convert to the center-of-mass frame if required by the cross-section data. Calculate $E_p(x)$ using the stopping-power integration in [Target Thickness](Target-Thickness), starting from the Havar-corrected gas-entry energy above. Check the constant-cross-section approximation especially near reaction thresholds or resonances.

## Neutron detector

### 1. From production rate to detected count rate

If neutron emission is isotropic in the laboratory frame and a representative efficiency can be used,

$$
R_{\mathrm{det}}=R_n\frac{\Omega}{4\pi}\epsilon_n\mathcal T_n f_{\mathrm{live}},
\qquad
N_{\mathrm{det}}=R_{\mathrm{det}}t.
$$

| Symbol | Meaning |
| --- | --- |
| $\Omega$ | Detector solid angle viewed from the target [sr] |
| $\epsilon_n$ | Detection efficiency for neutrons incident on the detector; depends on energy and analysis cuts |
| $\mathcal T_n$ | Neutron transmission through the target, windows, and intervening materials to the detector |
| $f_{\mathrm{live}}$ | DAQ live-time fraction |
| $t$ | Elapsed measurement time [s] |

For a detector far from the target relative to the target size, with detector area small compared with the squared distance, use $\Omega\simeq A\cos\alpha/r^2$, where $A$ is the detector area, $r$ is the distance, and $\alpha$ is the angle between the detector normal and the neutron incidence direction. For a nearby detector and an extended target, average the solid angle over reaction positions.

For the current reference conditions, this simplified model gives

$$
\boxed{R_{\mathrm{det}}=3.3905\times10^5
\left(\frac{\langle\sigma\rangle}{1\ \mathrm{mb}}\right)
\frac{\Omega}{4\pi}\epsilon_n\mathcal T_n f_{\mathrm{live}}
\quad[\mathrm{counts/s}]}.
$$

With the constant-cross-section estimate $\langle\sigma\rangle\approx123.3$ mb above,

$$
\boxed{R_{\mathrm{det}}\approx4.18\times10^7
\frac{\Omega}{4\pi}\epsilon_n\mathcal T_n f_{\mathrm{live}}
\quad[\mathrm{counts/s}]}.
$$

### 2. A 40 cm × 40 cm detector at 2 m

Assume a flat, fully active square detector centered on the line of sight to the target, with its surface normal pointing toward the target. The distance from the target center to the detector face center is $r=2.0$ m. Treat the target as a point source for this geometry.

| Parameter | Value |
| --- | --- |
| Active face dimensions | 40 cm × 40 cm |
| Active face area $A$ | 0.16 m² |
| Half-widths $a,b$ | 0.20 m each |
| Perpendicular distance $r$ | 2.0 m |

The exact solid angle of a centered rectangular face is

$$
\Omega = 4\arctan\left[\frac{ab}{r\sqrt{r^2+a^2+b^2}}\right]
$$

Substituting $a=b=0.20$ m and $r=2.0$ m gives

$$
\Omega = 4\arctan\left[\frac{0.20\times0.20}{2.0\sqrt{2.0^2+0.20^2+0.20^2}}\right]
= 0.039605\ \mathrm{sr}.
$$

For isotropic emission in the laboratory frame, the geometrical acceptance is

$$
f_{\Omega}=\frac{\Omega}{4\pi}=0.0031516
$$

This corresponds to approximately **0.3152%** of isotropically emitted neutrons.

The small-area approximation $\Omega\simeq A/r^2=0.040$ sr would overestimate the acceptance by about 1%, so the exact rectangular expression is used here.

With the constant-cross-section production estimate $R_n\simeq4.18\times10^7$ neutrons/s, the geometrical rate directed toward the active face, before attenuation, is

$$
R_{\mathrm{face,geom}}=R_n f_\Omega
\simeq\boxed{1.32\times10^5\ \mathrm{neutrons/s}}.
$$

The detected signal count rate is therefore

$$
\boxed{R_{\mathrm{det}}\simeq1.32\times10^5\,
\epsilon_n\mathcal T_n f_{\mathrm{live}}
\quad[\mathrm{counts/s}]},
$$

$$
N_{\mathrm{det}}(1\ \mathrm{hour})\simeq4.74\times10^8\,
\epsilon_n\mathcal T_n f_{\mathrm{live}}.
$$

For example, if $\epsilon_n=0.10$, $\mathcal T_n=1$ and $f_{\mathrm{live}}=1$, the expected signal rate is $1.32\times10^4$ counts/s. This efficiency is illustrative; the detector material, thickness, threshold and response have not yet been specified.

These values assume laboratory-frame isotropic emission and the constant 123.3 mb cross section. The detector's polar angle relative to the proton beam is not specified; an anisotropic angular distribution requires that angle and the differential cross section, as described below.

### 3. Including angular and energy dependence

When isotropic emission cannot be assumed, integrate the laboratory-frame differential cross section and detector response:

$$
R_{\mathrm{det}}=\frac{I}{e}f_{\mathrm{live}}
\int_0^L n_V(x)dx
\int_{\Omega_{\mathrm{det}}(x)}d\Omega\int dE_n\,
\frac{d^2\sigma[E_p(x)]}{d\Omega\,dE_n}
\epsilon_n(E_n,\Omega)\mathcal T_n(E_n,x,\Omega).
$$

This is the expected signal count rate, excluding background counts.

To refine the count-rate prediction, the remaining inputs are the reaction cross section over the energy interval traversed in the gas, the neutron angular distribution and detector polar angle relative to the beam, neutron-energy-dependent detection efficiency, neutron transmission, and DAQ live time.

### References

- [NIST SI constants](https://www.nist.gov/pml/special-publication-330/sp-330-section-2): $e=1.602176634\times10^{-19}$ C, $k_B=1.380649\times10^{-23}$ J/K (exact values defined in SI).
- [Study of the $^{40}\mathrm{Ar}(p,n)^{40}\mathrm{K}$ reaction](https://arxiv.org/abs/2001.11600): Experimental study of the reaction and neutron angular distributions.
