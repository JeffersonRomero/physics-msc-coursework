# Spectral irradiance at three solar zenith angles

Radiative Transfer · Assignment 2 · Jefferson Alexander Romero Márquez

How do SSolarGOA and libRadtran spectra compare as the solar zenith angle increases from 30° to 60° and 80°? The [notebook](espectros.ipynb) uses six model output files to compare global, direct horizontal and diffuse spectral irradiance.

![Global, direct horizontal and diffuse irradiance spectra for two models at three solar zenith angles](figuras/comparacion-espectral.png)

## A comparison at 550 nm

| Solar zenith angle | SSolarGOA global irradiance (W m⁻² nm⁻¹) | libRadtran global irradiance (W m⁻² nm⁻¹) |
| --- | ---: | ---: |
| 30° | 1.42142 | 1.49549 |
| 60° | 0.76280 | 0.78972 |
| 80° | 0.19609 | 0.19597 |

At this wavelength, both models give lower global irradiance at larger zenith angles. Their global values nearly coincide at 80°. The direct and diffuse panels let the reader inspect the contributions separately. Evaluating either model against the atmosphere would require independent measurements.

## Data and calculation

The [data directory](datos/) contains the six model outputs used in the original submission.

| Solar zenith angle | SSolarGOA file | libRadtran file |
| --- | --- | --- |
| 30° | `ssolar_goa30.txt` | `output30.txt` |
| 60° | `solargoa_60.txt` | `output60.txt` |
| 80° | `ssolar_goa80.txt` | `output80.txt` |

The notebook projects SSolarGOA direct irradiance onto a horizontal plane by multiplying it by the cosine of the solar zenith angle. It divides the five libRadtran irradiance columns by 1,000, following the original calculation. Each spectrum is plotted on its own wavelength grid.

## Reproduce in VS Code

1. Open the collection folder and the [notebook](espectros.ipynb).
2. Select a Python kernel with the packages in [environment.yml](../../environment.yml). To create the environment, run `conda env create -f environment.yml` from the repository root in a Miniforge terminal.
3. Choose **Run All**. The notebook reads the six files relative to its directory and saves the main figure to `figuras/comparacion-espectral.png`.

## Original work

The revised notebook groups repeated file reads and names the libRadtran columns. It retains the three irradiance components, all three angles and the separate global comparisons at 30° and 80°. The 550 nm table provides a numerical reference point. [Original assignment notebook](https://github.com/JeffersonRomero/Radiative_Transfer/blob/ba75378413cb99483bd009bc02fee8d24664e795/Pr%C3%A1ctica_2.ipynb)
