# Aerosol retrieval from simulated measurements

Run a forward calculation at a 75° solar zenith angle, invert the simulated measurements and inspect the effect of perturbing the inputs.

## Notebook

- [Original GRASP calculation](grasp-inversion.ipynb) · [Original submission](https://github.com/JeffersonRomero/Aerosol_Characterization/blob/d4a59467d043711030f3f7a9879dce00c956b2ce/Ejercicio1.ipynb)

## Method and interpretation

The original calculation uses the course build of GRASP with pygrasp and grasp.plot. Settings, geometry and archived solver reports accompany the notebook. The saved-output comparison reads the normalized size distributions directly.

## Reproduce

Run [the saved-output comparison](saved-output.ipynb) with the [collection environment](../../README.md#run-the-notebooks). The forward and inverse calculations require the course GRASP environment and its Python bindings. The saved-output notebook was executed with the collection environment. The solver notebook still needs a build of GRASP to be tested end to end.

## Related course material

- [Original build notebook](https://github.com/JeffersonRomero/Aerosol_Characterization/blob/d4a59467d043711030f3f7a9879dce00c956b2ce/Compilar_generic.ipynb)

- [GRASP command and lidar examples](https://github.com/JeffersonRomero/Aerosol_Characterization/blob/d4a59467d043711030f3f7a9879dce00c956b2ce/OrdenesBasicas.ipynb)

- [Course build configuration](https://github.com/JeffersonRomero/Aerosol_Characterization/blob/d4a59467d043711030f3f7a9879dce00c956b2ce/grasp-manager.yml)
