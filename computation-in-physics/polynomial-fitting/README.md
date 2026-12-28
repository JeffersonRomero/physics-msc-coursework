# Polynomial least squares with normal equations

Estimate polynomial coefficients from measurements using a design matrix and normal equations. Check the recovered coefficients against a synthetic polynomial.

## Notebooks

- [Fit the supplied data](polynomial-fit.ipynb)

- [Generate and fit a noisy polynomial](synthetic-polynomial.ipynb)

## Method and interpretation

The synthetic example sets both random seeds. Coefficients are displayed in ascending powers for comparison with the input polynomial.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.

## References to original course files

- Original random data generator (`Random_data_poly.py`)

- Submitted synthetic sample (`Polynomial_Data2.dat`)
