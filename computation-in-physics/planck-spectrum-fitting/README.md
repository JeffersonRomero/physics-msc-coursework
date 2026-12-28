# Fitting two Planck spectra with Nelder–Mead

Estimate two weights and two temperatures from intensity versus frequency. Compare the student implementation with SciPy and repeat the fit on noisy data.

## Notebooks

- [Student implementation](nelder-mead.ipynb)

- [SciPy with noise-free data](scipy-noise-free.ipynb)

- [SciPy with noisy data](scipy-noisy.ipynb)

## Method and interpretation

When comparing the fitted parameters with Solutions_Planckian.txt, compare each temperature together with its weight. The two components can exchange labels.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.
