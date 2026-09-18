# Ar Gas Target Thickness

`gas_target/target_thickness.cc` calculates the Ar gas density from temperature and absolute pressure, then uses the specified target length to calculate mass thickness and proton energy loss. It includes the Ar constants and density equations from `gas_target/cal_density.cc`; loading that macro separately is unnecessary.

The geometrical thickness `L` is an input. The calculated mass thickness is `ρL`, the mass per unit area along the beam path. The macro does not infer the geometrical thickness from a measured energy loss.

## Inputs and execution

| Parameter | Default | Unit or meaning |
| --- | --- | --- |
| `temperature_K` | 250 | K |
| `pressure_bar` | 1.5 | bar, absolute pressure |
| `L_target` | 0.5 | cm = 5 mm |
| `dx` | 0.001 | cm = 10 μm |
| Incident energy scan | 3.0–4.0 | MeV, in 0.1 MeV steps |
| Incident energy for the depth profile | 3.5 | MeV |
| SRIM input | `data/SRIM_Argon_proton.root` | `srim` TTree |

Run from the project root:

```bash
root -l -b -q 'gas_target/target_thickness.cc()'
```

To specify temperature and pressure explicitly, or supply all arguments:

```bash
root -l -b -q 'gas_target/target_thickness.cc(250.0, 1.5)'
root -l -b -q 'gas_target/target_thickness.cc(250.0, 1.5, "data/SRIM_Argon_proton.root", 0.5, 0.001)'
```

From the `gas_target` directory:

```bash
root -l -b -q 'target_thickness.cc(250.0, 1.5)'
```

An omitted or empty third argument selects the default ROOT file relative to the macro location. An explicitly supplied relative path is resolved from the current working directory. The energy scan and profile energy are controlled by `E_min`, `E_max`, `E_step`, and `E0` inside the macro.

## 1. Calculate the Ar density

The calculation proceeds through reduced temperature and pressure, a Redlich–Kwong initial estimate, a Lee–Kesler compressibility correction, and conversion to mass density. The equations and constants below describe the current implementation inherited from `cal_density.cc`.

### Constants and unit conversion

| Constant | Value used in the macro |
| --- | --- |
| Gas constant `R` | 8.31 J/(mol·K) |
| Critical temperature `Tc` | 151.111 K |
| Critical pressure `Pc` | 4,905,619.87669 Pa |
| Molar mass `M` | 0.039948 kg/mol |
| Ar acentric factor `ω` | −0.004 |
| Reference-fluid acentric factor `ωref` | 0.3978 |

Convert the input pressure from bar to Pa and calculate the reduced variables:

$$
P[\mathrm{Pa}]=10^5P[\mathrm{bar}],\qquad
T_r=\frac{T}{T_c},\qquad P_r=\frac{P}{P_c}.
$$

The Torr conversion used for the plots in `cal_density.cc` is not used for this macro's pressure input.

### Redlich–Kwong initial estimate

The original density macro provides the following expressions for the initial compressibility estimate:

$$
A=0.08664\frac{P_r}{T_r},\quad
B=\frac{4.9340}{T_r^{3/2}},\quad
C=A^2+A-AB,
$$

$$
D=-\frac{C}{3}-\frac19,\qquad
F=\frac{C}{6}+\frac{A^2B}{2}+\frac1{27},\qquad
q=D^3+F^2.
$$

Here, $F$ denotes `E_RK` in the code, to distinguish it from proton energy. For $q\geq0$:

$$
Z_{RK}=\sqrt[3]{F+\sqrt q}+\sqrt[3]{F-\sqrt q}+\frac13.
$$

For $q<0$:

$$
Z_{RK}=2\sqrt{-D}\cos\left[-\frac13\arccos\left(\frac{F}{\sqrt{-D^3}}\right)\right]+\frac13.
$$

The implementation clamps the `acos` argument to the interval [−1, 1] to accommodate rounding. The initial reduced volume for the Lee–Kesler solver is

$$
V_{r,\mathrm{initial}}=Z_{RK}\frac{T_r}{P_r}.
$$

### Lee–Kesler correction

For both the simple and reference fluids, calculate the following coefficients. These $B,C,D$ are separate from the Redlich–Kwong coefficients above.

$$
B=b_1-\frac{b_2}{T_r}-\frac{b_3}{T_r^2}-\frac{b_4}{T_r^3},\quad
C=c_1-\frac{c_2}{T_r}+\frac{c_3}{T_r^3},\quad
D=d_1+\frac{d_2}{T_r}.
$$

Solve the reduced-volume equation:

$$
f(V_r)=1-\frac{P_rV_r}{T_r}+\frac{B}{V_r}+\frac{C}{V_r^2}
+\frac{D}{V_r^5}
+\frac{c_4}{T_r^3V_r^2}\left(\beta+\frac{\gamma}{V_r^2}\right)
\exp\left(-\frac{\gamma}{V_r^2}\right)=0.
$$

| Coefficient | Simple fluid | Reference fluid |
| --- | ---: | ---: |
| b1 | 0.1181193 | 0.2026579 |
| b2 | 0.265728 | 0.331511 |
| b3 | 0.154790 | 0.027655 |
| b4 | 0.030323 | 0.203488 |
| c1 | 0.0236744 | 0.0313385 |
| c2 | 0.0186984 | 0.0503618 |
| c3 | 0 | 0.016901 |
| c4 | 0.042724 | 0.041577 |
| d1 | 0.155488 × 10⁻⁴ | 0.48736 × 10⁻⁴ |
| d2 | 0.623689 × 10⁻⁴ | 0.0740366 × 10⁻⁴ |
| β | 0.65392 | 1.226 |
| γ | 0.060167 | 0.03754 |

`reduced_volume()` uses Newton–Raphson iteration with the analytical derivative implemented in `f_Vr(1, ...)`:

$$
V_{r,n+1}=V_{r,n}-\lambda\frac{f(V_{r,n})}{f'(V_{r,n})}.
$$

The step scale starts at $\lambda=1$ and is halved until the proposed volume is positive and finite and the absolute residual decreases. Convergence requires $|f|<10^{-10}$, with a maximum of 1,000 iterations. This is tighter than the original `cal_density.cc` residual tolerance of 0.001. Failure to converge stops the calculation.

The two solutions give

$$
Z_0=\frac{P_rV_{r,0}}{T_r},\qquad
Z_{\mathrm{ref}}=\frac{P_rV_{r,\mathrm{ref}}}{T_r},
$$

and the Ar compressibility factor is

$$
Z=Z_0+\frac{\omega}{\omega_{\mathrm{ref}}}(Z_{\mathrm{ref}}-Z_0).
$$

### Mass density

The density is calculated as

$$
\rho[\mathrm{g/cm^3}]=\frac{PM}{RTZ}\times10^{-3}.
$$

With the units listed above, $PM/(RTZ)$ is in kg/m³. The factor $10^{-3}$ converts it to g/cm³. At 250 K and 1.5 bar absolute pressure:

$$
Z\simeq0.998038,\qquad
\rho\simeq0.002890\ \mathrm{g/cm^3}.
$$

## 2. Calculate mass thickness

The macro assumes uniform temperature, pressure, and density along the beam path. For path length $L$:

$$
t_m=\int_0^L\rho\,dx=\rho L.
$$

For the default length $L=0.5\ \mathrm{cm}$:

$$
t_m\simeq0.002890\times0.5
=0.001445\ \mathrm{g/cm^2}
=1.445\ \mathrm{mg/cm^2}.
$$

`L_target` represents the distance traveled through Ar. Entrance and exit windows or other materials are not included.

## 3. Read the SRIM ROOT data

The macro reads three branches from the `srim` TTree in `data/SRIM_Argon_proton.root`:

| Branch | Quantity | Unit |
| --- | --- | --- |
| `Energy_MeV` | Proton energy | MeV |
| `dEdx_Elec` | Electronic mass stopping power | keV/(mg/cm²) |
| `dEdx_Nuclear` | Nuclear mass stopping power | keV/(mg/cm²) |

The total mass stopping power is

$$
S(E)=S_{\mathrm{elec}}(E)+S_{\mathrm{nuclear}}(E).
$$

The SRIM units are numerically equivalent to the units needed for integration:

$$
1\ \frac{\mathrm{keV}}{\mathrm{mg/cm^2}}
=1\ \frac{\mathrm{MeV\,cm^2}}{\mathrm{g}}.
$$

No numerical scale factor is needed when interpreting the branch values as MeV·cm²/g. `TGraph::Eval(E)` provides linear interpolation between energy points. The current input contains 18 points spanning 2–10 MeV. The macro checks that energies are strictly increasing and that stopping powers are finite and nonnegative.

The projected-range and straggling branches and the stored TGraph objects are not used in this calculation. The stopping-power graph is constructed from the three branches above.

## 4. Integrate the energy loss

As a proton loses energy, its stopping power changes. The macro therefore evaluates the stopping power at the current energy at each integration step:

$$
\frac{dE}{dx}=-\rho S(E).
$$

The implementation uses the forward Euler method:

$$
h_n=\min(dx,L-x_n),\qquad
E_{n+1}=E_n-\rho S(E_n)h_n,\qquad
x_{n+1}=x_n+h_n.
$$

The units of each energy decrement are

$$
(\mathrm{MeV\,cm^2/g})(\mathrm{g/cm^3})(\mathrm{cm})=\mathrm{MeV}.
$$

The default step is 10 μm; the final step is shortened as needed to reach the target boundary. The exit energy and total loss are

$$
E_{\mathrm{out}}=E(L),\qquad
\Delta E=E_{\mathrm{in}}-E_{\mathrm{out}}.
$$

Both the incident-energy scan and the 3.5 MeV depth profile use the same `propagate()` function. Positions in the depth profile are converted from cm to mm.

## Default results and outputs

The following results use 250 K, 1.5 bar absolute pressure, a 5 mm target, and a 10 μm integration step. Energies are rounded to three decimal places, matching the console output.

| Incident energy (MeV) | Exit energy (MeV) | Energy loss (MeV) |
| ---: | ---: | ---: |
| 3.0 | 2.893 | 0.107 |
| 3.1 | 2.995 | 0.105 |
| 3.2 | 3.098 | 0.102 |
| 3.3 | 3.200 | 0.100 |
| 3.4 | 3.302 | 0.098 |
| 3.5 | 3.404 | 0.096 |
| 3.6 | 3.506 | 0.094 |
| 3.7 | 3.608 | 0.092 |
| 3.8 | 3.710 | 0.090 |
| 3.9 | 3.811 | 0.089 |
| 4.0 | 3.913 | 0.087 |

The macro prints density, compressibility, mass thickness, and the energy scan to the console. It writes these PDFs beside the macro, replacing existing files with the same names:

- `gas_target/target_thickness.pdf`: total energy loss versus incident proton energy.
- `gas_target/energy_profile_3p5MeV.pdf`: proton energy versus depth for a 3.5 MeV incident proton.

The input SRIM ROOT file is read only. The macro does not write its calculated results to another ROOT file.

## Scope and numerical checks

- The density function requires `T > 151.111 K` and positive absolute pressure. Phase selection at or below the critical temperature is not implemented.
- Every integration energy, including the proposed next energy, must remain within the SRIM table range. If it falls below 2 MeV, the macro stops instead of extrapolating or clamping the energy to zero. A table extending to lower energies is needed for those conditions.
- The calculation assumes uniform Ar and the specified beam path length. It does not include window losses, scattering-induced path changes, or energy straggling.
- The source SRIM text file states that its table was transcribed from a supplied image. Input-data accuracy and equation-of-state model errors are separate from numerical integration error.
- Implementation checks compared the density with the original equations at all nine combinations of 200/250/300 K and 0.1/1.5/5 bar, finding relative differences below 0.2%. For a 3.5 MeV proton under the default conditions, reducing the integration step from 10 μm to 5 μm changed the exit energy by less than 10⁻⁵ MeV. These checks establish numerical consistency at those conditions, not overall physical accuracy.

## Source files

- [Target thickness macro](https://github.com/haeing/potassium/blob/HEAD/gas_target/target_thickness.cc)
- [Original density macro](https://github.com/haeing/potassium/blob/HEAD/gas_target/cal_density.cc)
- [SRIM text table](https://github.com/haeing/potassium/blob/HEAD/data/SRIM_Argon_proton.txt)
- [SRIM ROOT file](https://github.com/haeing/potassium/blob/HEAD/data/SRIM_Argon_proton.root)

The source links refer to the repository's default branch; local changes become visible there after they are committed and pushed.
