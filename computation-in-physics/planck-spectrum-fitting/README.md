# Fitting two Planck spectra with Nelder–Mead

Estimate two weights and two temperatures from intensity versus frequency. Compare the student implementation with SciPy and repeat the fit on noisy data.

## Notebooks

- [Student implementation](nelder-mead.ipynb) · [Original submission](https://github.com/JeffersonRomero/Computation_in_Physics/blob/ba34b01d68a30c45e0788c8606deda06ad0a0df6/Amoeba_No_Noise.ipynb)

- [SciPy with noise-free data](scipy-noise-free.ipynb) · [Original submission](https://github.com/JeffersonRomero/Computation_in_Physics/blob/ba34b01d68a30c45e0788c8606deda06ad0a0df6/Amoeba_No_Noise_scipy.ipynb)

- [SciPy with noisy data](scipy-noisy.ipynb) · [Original submission](https://github.com/JeffersonRomero/Computation_in_Physics/blob/ba34b01d68a30c45e0788c8606deda06ad0a0df6/Amoeba_scipy.ipynb)

## Method and interpretation

When comparing the fitted parameters with Solutions_Planckian.txt, compare each temperature together with its weight. The two components can exchange labels.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.
