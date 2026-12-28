# Diurnal irradiance comparison

Reuse the data-loading and plotting functions for the course case identified as Alesund in the input files.

## Notebook

- [Hourly model comparison](alesund-diurnal-cycle.ipynb) · [Original submission](https://github.com/JeffersonRomero/Radiative_Transfer/blob/ba75378413cb99483bd009bc02fee8d24664e795/Pr%C3%A1ctica_3.ipynb)

## Method and interpretation

The revised join checks that each day and hour has a unique match. The SSolarGOA overview projects its direct beam with its own zenith angle. A separate diagnostic uses the zenith angle from libRadtran.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.
