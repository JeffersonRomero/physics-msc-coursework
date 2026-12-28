# Daily irradiance in two models

Compare hourly global, direct and diffuse irradiance from SSolarGOA and libRadtran on a common time axis.

## Notebook

- [Hourly component comparison](daily-irradiance.ipynb)

## Method and interpretation

The exercise converts the libRadtran outputs by dividing by 1,000. Two diagnostic curves project the same SSolarGOA beam using the zenith angles from each file. The revised legend identifies its source.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.
