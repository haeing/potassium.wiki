Thermal FEM simulation using **Gmsh** and **FEniCSx (DOLFINx)**.

## Prerequisites

- Linux
- Conda
- ParaView (optional, for visualization)


## Environment Setup

Create the environment:

```bash
conda create -n thermal-fem -c conda-forge \
    python=3.11 \
    fenics-dolfinx=0.11.0 \
    mpich \
    gmsh \
    python-gmsh
```

Activate it:

```bash
conda activate thermal-fem
```

## Run

The thermal simulation code is available in the
⁠[gas_target/temperature](https://github.com/haeing/potassium/tree/main/gas_target/temperature)
directory.

Generate the geometry and mesh:

```bash
python target_geometry.py
```

Run the thermal FEM calculation:

```bash
python thermal_analysis.py
```

## Physical Model

The steady-state heat conduction equation is solved:

$$
\nabla \\cdot \(k \\nabla T\) \= 0
$$

where

- $T$ is the temperature

- $k$ is the thermal conductivity of copper

The cold-head contact surface is fixed at

$$
T \= T\_\{\\mathrm\{cold\}\}\.
$$

All other external copper surfaces exchange heat with the surrounding

vacuum chamber by thermal radiation:

$$
q\_\{\\mathrm\{rad\}\}=\\epsilon \\sigma \\left\(T\^4 \- T\_\{\\mathrm\{env\}\}\^4\\right\)\,
$$

where

- $\epsilon$ is the copper surface emissivity

- $\sigma$ is the Stefan-Boltzmann constant

- $T\_\{\\mathrm\{env\}\}$ is the chamber/environment temperature

Gas conduction is neglected because the target is assumed to operate under vacuum.