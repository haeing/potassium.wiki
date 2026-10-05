## Prerequisites

- Linux
- Conda
- ParaView (optional, for visualization)

A Conda distribution such as Miniforge, Miniconda, or Anaconda can be used.
Miniforge is recommended because the required packages are available
through conda-forge.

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