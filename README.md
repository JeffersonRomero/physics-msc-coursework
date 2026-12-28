# Physics MSc Coursework

**Jefferson Alexander Romero Márquez** · Atmospheric Physics and Climate, University of Valladolid.

Browse the coursework by subject. Each assignment links to the notebooks and data available in this repository and identifies the methods used. Some READMEs also record filenames from the original submissions.

| Course | Assignments |
| --- | --- |
| Radiative Transfer | [Solar zenith angle](radiative-transfer/solar-zenith-angle/) · [Daily irradiance in two models](radiative-transfer/01-daily-irradiance/) · [Spectral irradiance at three solar zenith angles](radiative-transfer/02-spectral-irradiance/) · [Diurnal irradiance comparison](radiative-transfer/03-alesund-diurnal-cycle/) |
| Remote Sensing | [Infrared channels and split-window temperature](remote-sensing/infrared-channel-response/) |
| Optical Methods | [Calibrating a spectrometer with a reference lamp](optical-methods/spectrometer-calibration/) |
| Scientific Methodology | [ENSO and climate in eastern El Salvador](scientific-methodology/enso-and-station-climate/) · [Radon time series at two monitoring sites](scientific-methodology/radon-time-series/) |
| Thermodynamics | [Temperature variability and a one-year forecast](thermodynamics/temperature-time-series/) |
| Big Data in Physics | [Four exercises with square matrices](big-data-in-physics/01-matrix-operations/) · [Background statistics in FITS images](big-data-in-physics/02-fits-image-statistics/) · [Galaxy catalogues and surface-brightness profiles](big-data-in-physics/03-galaxy-catalogues/) |
| Computation in Physics | [Polynomial least squares with normal equations](computation-in-physics/polynomial-fitting/) · [Fitting two Planck spectra with Nelder–Mead](computation-in-physics/planck-spectrum-fitting/) |
| Aerosol Characterization | [Aerosol retrieval from simulated measurements](aerosol-characterization/forward-and-inverse-modelling/) |

## Run the notebooks

From the repository root in a Miniforge terminal, run the following commands.

~~~sh
conda env create -f environment.yml
conda activate physics-msc-coursework
~~~

Open a notebook in VS Code, select the **physics-msc-coursework** Python environment as the kernel and choose **Run All**. Each notebook reads paths relative to its own folder. The aerosol assignment includes a saved-output comparison and a separate solver notebook requiring the GRASP course build.

## Related work

[Master’s thesis on aerosols in the European Arctic](https://github.com/JeffersonRomero/physics-msc-thesis) · [Personal website](https://jeffersonromero.github.io/#trabajos)
