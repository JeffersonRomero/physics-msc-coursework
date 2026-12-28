# Infrared channels and split-window temperature

Estimate the equivalent bandwidth and central wavelength of three spectral channels, then combine brightness temperatures at 11 and 12 µm to recover surface temperature.

## Notebook

- [Channel response and split-window calculation](infrared-channels.ipynb) · [Original submission](https://github.com/JeffersonRomero/Remote_Sensing/blob/551d96d9e0c91d796f29b9ef9d423d1e7ee25bdc/Tarea_AlexRomero.ipynb)

## Method and interpretation

The four surface temperatures (290, 295, 300 and 305 K) serve both for calibration and for the final fit figure. Its residuals describe those four cases. The 3.7 µm figure title and a 305 K output label are corrected. The centered least-squares fit in NumPy reproduces the regression coefficients in the original submission at the displayed precision.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.
