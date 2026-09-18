# Ar Target Number Density

`gas_target/target_number_density.cc` calculates the volume number density and areal target number density of Ar using the ideal-gas equation. It uses the same temperature, absolute-pressure units, gas constant, molar mass, and default target length as [Target Thickness](Target-Thickness).

Volume number density counts Ar atoms per cm³. Areal target number density counts Ar atoms per cm² integrated along the beam path; it is distinct from mass thickness in mg/cm².

## Inputs and execution

| Argument | Default | Unit or meaning |
| --- | --- | --- |
| `temperature_K` | 180 | K |
| `pressure_bar` | 1.5 | bar, absolute pressure |
| `L_target` | 0.5 | cm = 5 mm along the beam path |

From the project root:

```bash
root -l -b -q 'gas_target/target_number_density.cc()'
root -l -b -q 'gas_target/target_number_density.cc(180.0, 1.5, 0.5)'
```

## Constants and units

| Constant | Value used |
| --- | --- |
| Gas constant $R$ | 8.31 J/(mol·K)|
| Ar molar mass $M$ | 0.039948 kg/mol = 39.948 g/mol |
| Avogadro constant $N_A$ | 6.02214076 × 10²³ mol⁻¹ |

Pressure is converted to SI units:

$$
P[\mathrm{Pa}]=10^5P[\mathrm{bar}].
$$

## 1. Volume number density

For the ideal-gas equation $PV=n_{\mathrm{mol}}RT$, the molar density is

$$
c=\frac{n_{\mathrm{mol}}}{V}=\frac{P}{RT}\quad[\mathrm{mol/m^3}].
$$

Ar is monatomic, so multiplying by $N_A$ gives the number of Ar atoms per unit volume. Convert m⁻³ to cm⁻³ with a factor of $10^{-6}$:

$$
n_V=\frac{PN_A}{RT}\times10^{-6}\quad[\mathrm{atoms/cm^3}].
$$

At 180 K and 1.5 bar:

$$
n_V=\frac{150000\times6.02214076\times10^{23}}{8.31\times180}\times10^{-6}
\simeq6.039050\times10^{19}\ \mathrm{atoms/cm^3}.
$$

## 2. Areal target number density

For uniform gas and beam path length $L$ in cm:

$$
N_t=\int_0^L n_V dx=n_VL\quad[\mathrm{atoms/cm^2}].
$$

At the default length of 0.5 cm:

$$
N_t\simeq6.039050\times10^{19}\times0.5
=3.019525\times10^{19}\ \mathrm{atoms/cm^2}.
$$


## 3. Consistency with mass thickness

The macro also prints mass density and mass thickness using the same ideal-gas model as `target_thickness.cc`:

$$
\rho=\frac{PM}{RT}\times10^{-3}\quad[\mathrm{g/cm^3}],\qquad
 t_m=\rho L\quad[\mathrm{g/cm^2}].
$$

The factor $10^{-3}$ converts kg/m³ to g/cm³ when $M$ is in kg/mol. Multiplying $t_m$ by 1,000 gives mg/cm².

Using molar mass in g/mol, the mass and atom-count expressions are related by

$$
n_V=\frac{\rho}{39.948}N_A,\qquad
N_t=\frac{t_m}{39.948}N_A.
$$


## Default results

For 180 K, 1.5 bar absolute pressure, and a 5 mm beam path:

| Quantity | Result |
| --- | --- |
| Mass density | 0.004006017 g/cm³ |
| Mass thickness | 2.003008 mg/cm² |
| Volume number density | 6.039050 × 10¹⁹ atoms/cm³ |
| Areal target number density | 3.019525 × 10¹⁹ atoms/cm² |
