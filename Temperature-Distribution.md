## Prerequisites

- Python 3.11
- DOLFINx 0.11.0
- Gmsh
- PETSc
- MPI (MPICH)
- ParaView (optional, for visualization)


## Environment Setup

### 1. Install Miniforge

```bash
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```

Restart the terminal, or activate Conda manually:

```bash
source ~/miniforge3/bin/activate
```

### 2. Create the Conda environment

```bash
conda create -n thermal-fem -c conda-forge \
    python=3.11 \
    fenics-dolfinx=0.11.0 \
    mpich \
    gmsh \
    python-gmsh
```

Activate the environment:
```bash
conda activate thermal-fem
```

## Run

Generate the geometry and mesh:

```bash
python target_geometry.py
```

Run the thermal FEM calculation:

```bash
python thermal_analysis.py
```