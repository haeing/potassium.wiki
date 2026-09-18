# Ar Gas Target Thickness

`gas_target/target_thickness.cc` calculates the Ar gas density from temperature and absolute pressure using the ideal-gas equation, then uses the specified target length to calculate mass thickness and proton energy loss. The macro contains all constants and equations needed for the Ar density calculation.

The geometrical thickness `L` is an input. The calculated mass thickness is `ρL`, the mass per unit area along the beam path. The macro does not infer the geometrical thickness from a measured energy loss.

## Inputs and execution

| Parameter | Default | Unit or meaning |
| --- | --- | --- |
| `temperature_K` | 180 | K |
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
root -l -b -q 'gas_target/target_thickness.cc(180.0, 1.5)'
root -l -b -q 'gas_target/target_thickness.cc(180.0, 1.5, "data/SRIM_Argon_proton.root", 0.5, 0.001)'
```

## 1. Calculate the Ar density

The macro assumes ideal-gas behavior, $Z=1$, and calculates density directly from $PV=nRT$. It requires only the gas constant and Ar molar mass; no iterative equation-of-state solver is used.

| Constant | Value used in the macro | Reference |
| --- | --- | --- |
| Gas constant `R` | 8.31 J/(mol·K) | Numerical value used in the calculation |
| Molar mass `M` | 0.039948 kg/mol | https://doi.org/10.1007/s10765-025-03603-8 |

Convert absolute pressure from bar to Pa and calculate the mass density:

$$
P[\mathrm{Pa}]=10^5P[\mathrm{bar}],\qquad
\rho[\mathrm{g/cm^3}]=\frac{PM}{RT}\times10^{-3}.
$$

With the units listed above, $PM/(RT)$ is in kg/m³. The factor $10^{-3}$ converts it to g/cm³. At the default conditions, 180 K and 1.5 bar absolute pressure:

$$
\rho=\frac{150000\times0.039948}{8.31\times180}\times10^{-3}
\simeq0.004006017\ \mathrm{g/cm^3}.
$$

### Accuracy of the approximation

At low pressure, the departure from ideal-gas behavior can be estimated using the second virial coefficient:

$$
Z\approx1+\frac{B(T)P}{RT}.
$$

The [NIST Ar table](https://www.nist.gov/pml/sensor-science/fluid-metrology/database-thermophysical-properties-gases-used-semiconductor-2) gives $B(180\ \mathrm{K})=-59.95\ \mathrm{cm^3/mol}$ and $B(250\ \mathrm{K})=-27.69\ \mathrm{cm^3/mol}$. Converting these coefficients to m³/mol gives approximate $Z$ values of 0.9940 and 0.9980, respectively, at 1.5 bar. These estimates imply that the ideal-gas density is about 0.60% low at 180 K and 0.20% low at 250 K. Mass thickness has the same relative bias.

This approximation is adopted for a calculation accepting a density error of approximately 1% under these conditions. It should be reassessed at higher pressures, lower temperatures, or when sub-percent precision is required. The macro always assumes $Z=1$; it does not evaluate the virial correction or automatically determine whether Ar is in the gas phase.

## 2. Calculate mass thickness

The macro assumes uniform temperature, pressure, and density along the beam path. For path length $L$:

$$
t_m=\int_0^L\rho\,dx=\rho L.
$$

For the default length $L=0.5\ \mathrm{cm}$:

$$
t_m\simeq0.004006017\times0.5
=0.002003008\ \mathrm{g/cm^2}
=2.003008\ \mathrm{mg/cm^2}.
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

The following results use 180 K, 1.5 bar absolute pressure, a 5 mm target, and a 10 μm integration step. Energies are rounded to three decimal places, matching the console output.

| Incident energy (MeV) | Exit energy (MeV) | Energy loss (MeV) |
| ---: | ---: | ---: |
| 3.0 | 2.851 | 0.149 |
| 3.1 | 2.954 | 0.146 |
| 3.2 | 3.057 | 0.143 |
| 3.3 | 3.161 | 0.139 |
| 3.4 | 3.264 | 0.136 |
| 3.5 | 3.366 | 0.134 |
| 3.6 | 3.469 | 0.131 |
| 3.7 | 3.572 | 0.128 |
| 3.8 | 3.674 | 0.126 |
| 3.9 | 3.776 | 0.124 |
| 4.0 | 3.879 | 0.121 |

The macro prints the ideal-gas model assumption, density, mass thickness, and the energy scan to the console. It writes these PDFs beside the macro, replacing existing files with the same names:

- `gas_target/target_thickness.pdf`: total energy loss versus incident proton energy.
- `gas_target/energy_profile_3p5MeV.pdf`: proton energy versus depth for a 3.5 MeV incident proton.

The input SRIM ROOT file is read only. The macro does not write its calculated results to another ROOT file.

## Scope and numerical checks

- The density function requires finite, positive temperature in K and absolute pressure in bar. These checks validate numerical inputs, not the physical applicability of the ideal-gas approximation.
- Every integration energy, including the proposed next energy, must remain within the SRIM table range. If it falls below 2 MeV, the macro stops instead of extrapolating or clamping the energy to zero. A table extending to lower energies is needed for those conditions.
- The calculation assumes uniform Ar and the specified beam path length. It does not include window losses, scattering-induced path changes, or energy straggling.
- The source SRIM text file states that its table was transcribed from a supplied image. Input-data accuracy and equation-of-state model errors are separate from numerical integration error.
- For a 3.5 MeV proton under the default conditions, reducing the integration step from 10 μm to 5 μm changed the exit energy by less than 10⁻⁵ MeV. This check establishes integration-step consistency at those conditions, not overall physical accuracy.

## Source files

- [Target thickness macro](https://github.com/haeing/potassium/blob/HEAD/gas_target/target_thickness.cc)
- [SRIM text table](https://github.com/haeing/potassium/blob/HEAD/data/SRIM_Argon_proton.txt)
- [SRIM ROOT file](https://github.com/haeing/potassium/blob/HEAD/data/SRIM_Argon_proton.root)

The source links refer to the repository's default branch; local changes become visible there after they are committed and pushed.
