# Dynamic Diffusion Method — Reproducibility Code

This repository contains the self-contained Python/Google Colab notebook
used to reproduce the numerical experiments reported in the manuscript

**Conditional Uniqueness and Optimal Energy-Norm Convergence of the
Dynamic Diffusion Finite Element Method**

by Isaac P. Santos - August/2026

## Executar no Google Colab

Clique no botão abaixo para abrir o notebook no Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/isaacpsantos/DD-Convergence-Analysis-2026/blob/main/DD_Convergence_Analysis_Reproducibility_2026.ipynb)

> Dica: para manter esta página aberta, abra o link em uma nova guia
> (Ctrl+clique ou botão direito → "Abrir em nova guia").


## Contents

The repository contains the notebook

`DD_Convergence_Analysis_Reproducibility_2026.ipynb`

which implements the Dynamic Diffusion (DD) finite element method and
reproduces the numerical experiments, convergence tables, and figures
reported in the manuscript.

The notebook is self-contained and does not require project-specific
Python modules.

## Numerical experiments

### Example 1 — Smooth manufactured solution

The first experiment studies the asymptotic convergence of the DD method
for a smooth manufactured solution on the unit square.

The computations use

- diffusion coefficient: `epsilon = 1e-2`;
- reaction coefficients: `sigma = 0` and `sigma = 1`;
- velocity field: `beta = (3,2)`;
- mesh sequence: `N = 12, 24, 48, 96`;
- DD length scale: `mu(h_T) = sqrt(|T|)`;
- relaxation parameter: `omega = 0.5`.

All meshes used in this experiment satisfy `Pe_T > 1`.

The notebook computes the L2 error, H1-seminorm error, energy-norm
error, nonlinear artificial dissipation, combined DD quantities, and
the corresponding experimental convergence rates.

The L2 results are reported only as numerical observations; no L2
convergence theorem is claimed in the manuscript.

### Example 2 — Strongly advection-dominated outflow layers

The second experiment considers a strongly convection-dominated problem
with

- `epsilon = 1e-5`;
- `sigma = 0`;
- `beta = (1,1)`;
- a structured `40 x 40` mesh (3200 triangular elements).

For this mesh, the local Péclet number is `Pe_T = 1250`, so the DD
operator is active throughout the mesh.

This experiment illustrates the behavior of the original DD formulation
when the physical outflow layers are severely under-resolved.

## Nonlinear iteration

The DD nonlinear problem is solved using the relaxed fixed-point
iteration implemented in the notebook.

For Example 1, the stopping criteria are

- `r_u < 1e-3`;
- `r_xi < 1e-3`;
- `r_FP < 1e-4`.

No freezing or continuation strategy is used in the final computations.

## Output

Running the notebook generates:

- numerical convergence tables;
- nonlinear iteration diagnostics;
- convergence plots;
- exact and DD solution plots for Example 2;
- the horizontal cut at `y = 0.5`.

Figures are displayed inline and saved as PDF files in the `figures/`
directory. Numerical tables are saved as CSV files in the `results/`
directory.

## Running the notebook

The notebook can be executed directly in Google Colab or in a local
Jupyter environment.

Run all cells sequentially from the beginning to reproduce the numerical
experiments.

## Reproducibility

The numerical parameters used in the manuscript are explicitly specified
in the notebook. The same DD coefficient scaling and nonlinear iteration
are used throughout the reported experiments.

Minor differences in the last digits may occur depending on the Python
environment and numerical linear algebra libraries.

## Citation

If you use this code, please cite:

I. P. Santos,
"Conditional Uniqueness and Optimal Energy-Norm Convergence of the
Dynamic Diffusion Finite Element Method",
submitted for publication.

Complete bibliographic information will be added after publication.
