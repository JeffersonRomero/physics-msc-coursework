# Daily irradiance in two models

Compare hourly global, direct and diffuse irradiance from SSolarGOA and libRadtran on a common time axis.

## Notebook

- [Hourly component comparison](daily-irradiance.ipynb) · [Original submission](https://github.com/JeffersonRomero/Radiative_Transfer/blob/ba75378413cb99483bd009bc02fee8d24664e795/Pr%C3%A1ctica_1.ipynb)

## Method and interpretation

The exercise converts the libRadtran outputs by dividing by 1,000. Two diagnostic curves project the same SSolarGOA beam using the zenith angles from each file. The revised legend identifies its source.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.
