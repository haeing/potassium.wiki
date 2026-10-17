## Beam

The average proton beam current reaching the target is $I=1\ \mu\mathrm{A}$. Since each proton carries charge $+e$, the incident particle rate is

$$
\dot N_p=\frac{I}{e}
=\frac{1.0\times10^{-6}\ \mathrm{C/s}}{1.602176634\times10^{-19}\ \mathrm{C}}
=6.2415\times10^{12}\ \mathrm{protons/s}.
$$

This means that about **6.24 trillion protons reach the target every second**. Use the current actually reaching the gas target in this calculation.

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

**Energy matching:** the supplied point at 3.463 MeV corresponds to $E_{p,\mathrm{lab}}\simeq(41/40)\times3.463=3.5496$ MeV. It lies about 36 keV above the unrounded Havar-based gas-entry estimate $E_{\mathrm{cm,in}}\simeq3.427$ MeV. The proton loses further energy inside the gas. Therefore, the result above is a constant-cross-section estimate using the supplied reference point, rather than a calculation with an energy-matched cross section over the actual target. A single point does not establish the cross section at lower energies or its target average.

### 4. Energy-dependent yield

If the cross section changes as the proton loses energy in the gas, use

$$
R_n=\frac{I}{e}\int_0^L n_V(x)\sigma[E_p(x)]dx
=\frac{I}{e}N_t\langle\sigma\rangle,
\qquad
\langle\sigma\rangle=\frac{1}{N_t}\int_0^L n_V(x)\sigma[E_p(x)]dx.
$$

Replace $\sigma$ in the formulas above with $\langle\sigma\rangle$. Here $E_p(x)$ denotes the local laboratory energy; convert to the center-of-mass frame if required by the cross-section data. Calculate $E_p(x)$ using the stopping-power integration in [Target Thickness](Target-Thickness), starting from the Havar-corrected gas-entry energy above. Check the constant-cross-section approximation especially near reaction thresholds or resonances.

## Neutron detector

The calculation has two steps: find how many neutrons reach the detector each second, then multiply by the detector efficiency to find how many are counted each second.

Assume neutrons are emitted equally in all directions in the laboratory frame (**isotropic emission**). For this introductory estimate, use only the detector solid angle and detection efficiency:

$$
R_{\mathrm{det}}=R_n\frac{\Omega}{4\pi}\epsilon_n.
$$

| Symbol | Meaning |
| --- | --- |
| $R_n$ | Neutrons produced in the target per second [neutrons/s] |
| $\Omega$ | Solid angle covered by the detector, viewed from the target [sr] |
| $\Omega/(4\pi)$ | Fraction of emitted neutrons that travel toward the detector |
| $\epsilon_n$ | Fraction of neutrons reaching the detector that produce a recorded count |
| $R_{\mathrm{det}}$ | Recorded neutron signal rate [counts/s] |

A full sphere covers $4\pi$ sr. Dividing the detector solid angle by $4\pi$ therefore gives the fraction of all directions covered by the detector. An efficiency of 0.10 means that, on average, 10 out of every 100 neutrons reaching the detector are counted.

### 1. Detector solid angle at 2 m

Use a **40 cm × 40 cm active face at 2 m** from the target. The detector faces the target directly, and the distance is measured from the target center to the center of the detector face. Treat the target as a point source.

| Parameter | Value |
| --- | --- |
| Active face dimensions | 40 cm × 40 cm |
| Active face area $A$ | 0.16 m² |
| Half-widths $a,b$ | 0.20 m each |
| Distance $r$ | 2.0 m |

A quick estimate is $\Omega\approx A/r^2=0.040$ sr. The exact expression for this rectangular face is

$$
\Omega=4\arctan\left[\frac{ab}{r\sqrt{r^2+a^2+b^2}}\right].
$$

Substituting the dimensions gives

$$
\Omega=4\arctan\left[\frac{0.20\times0.20}{2.0\sqrt{2.0^2+0.20^2+0.20^2}}\right]
=0.039605\ \mathrm{sr}.
$$

For isotropic emission in the laboratory frame, the fraction reaching the detector is

$$
\frac{\Omega}{4\pi}=\frac{0.039605}{4\pi}=0.0031516.
$$

The detector therefore covers approximately **0.3152%** of the emitted neutrons.

### 2. Neutrons reaching the detector per second

Using the production rate calculated with the constant 123.3 mb cross section,

$$
R_n\simeq4.18\times10^7\ \mathrm{neutrons/s},
$$

$$
R_{\mathrm{incident}}=R_n\frac{\Omega}{4\pi}
=(4.18\times10^7)(0.0031516)
\simeq1.32\times10^5\ \mathrm{neutrons/s}.
$$

About **132,000 neutrons per second reach the detector face** in this simplified model.

### 3. Detected counts per second

Multiply the incident neutron rate by the detector efficiency:

$$
R_{\mathrm{det}}=R_{\mathrm{incident}}\epsilon_n
\simeq1.32\times10^5\epsilon_n\ \mathrm{counts/s}.
$$

The efficiency has not yet been specified. The following values illustrate its effect:

| Assumed efficiency | Detected signal rate [counts/s] |
| --- | --- |
| 0.01 (1%) | $1.32\times10^3$ |
| 0.10 (10%) | $1.32\times10^4$ |
| 0.50 (50%) | $6.59\times10^4$ |

The calculation follows one chain:

$$
\underbrace{\frac{I}{e}N_t\sigma}_{\text{neutrons produced per second}}
\times\underbrace{\frac{\Omega}{4\pi}}_{\text{fraction reaching the detector}}
\times\underbrace{\epsilon_n}_{\text{fraction counted}}
=R_{\mathrm{det}}.
$$

This introductory model assumes a constant cross section and isotropic emission, and neglects neutron losses between the target and detector and counting-system dead time. A nonuniform neutron angular distribution would change the fraction reaching the detector.

### References

- [NIST SI constants](https://www.nist.gov/pml/special-publication-330/sp-330-section-2): $e=1.602176634\times10^{-19}$ C, $k_B=1.380649\times10^{-23}$ J/K (exact values defined in SI).
- [Study of the $^{40}\mathrm{Ar}(p,n)^{40}\mathrm{K}$ reaction](https://arxiv.org/abs/2001.11600): Experimental study of the reaction and neutron angular distributions.
