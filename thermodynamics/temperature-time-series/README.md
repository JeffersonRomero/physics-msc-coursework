# Temperature variability and a one-year forecast

Aggregate temperature measurements, decompose the seasonal cycle and evaluate a monthly Holt–Winters forecast.

## Notebook

- [Temperature series and forecast](temperature-series.ipynb) · [Original submission](https://github.com/JeffersonRomero/Thermodynamics/blob/fee72a9652cdaa3d884d533657690c859489a031/SeriesTemporales.ipynb)

## Method and interpretation

The monthly model is fitted through December 2018 and evaluated on January–December 2019. The same month of the previous year provides a baseline. The earlier annual fitted-value metrics describe in-sample performance.

## Forecast score for 2019

| Method | MAE (°C) | RMSE (°C) |
| --- | ---: | ---: |
| Holt–Winters | 0.966 | 1.195 |
| Same month of the previous year | 1.467 | 1.748 |

These scores describe one held-out year.

## Inputs

The [data directory](data/) contains the original files used here.

## Reproduce

Open the notebook from this folder in VS Code, choose the kernel described in the [collection setup](../../README.md#run-the-notebooks) and run the cells in order.
