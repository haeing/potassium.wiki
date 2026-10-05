# Ar Gas Target Thickness

`gas_target/thickness/target_thickness.cc` calculates the Ar gas density from temperature and absolute pressure using the ideal-gas equation, then uses the specified target length to calculate mass thickness and proton energy loss. The macro contains all constants and equations needed for the Ar density calculation.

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
| Gas constant `R` | 8.31 J/(mol·K) | NIST CODATA |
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
t_m=\int_0^L\rho dx=\rho L.
$$

For the default length $L=0.5\ \mathrm{cm}$:

$$
t_m\simeq0.004006017\times0.5
=0.002003008\ \mathrm{g/cm^2}.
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

The current SRIM data describe the energy loss and stopping range of **protons passing through Argon**.

For other incident particles, such as **alpha particles in Argon**, SRIM can be downloaded from the official SRIM website:

- [SRIM - The Stopping and Range of Ions in Matter](https://www.srim.org/)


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

The energy loss $\Delta E$ is the **target thickness in MeV** for the selected incident proton energy. The macro prints it as `Energy thickness` in MeV and keV; this value depends on the incident energy.
