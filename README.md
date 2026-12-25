# GIGATL

## What is it?

![image info](./Figures/gigatl1_1h_tides_surf_uv38160_dpi100.png)

GIGATL is a set of Atlantic Ocean numerical simulations performed with the Coastal and Regional Ocean COmmunity model ([CROCO](https://www.croco-ocean.org/)), which is built upon the Regional Oceanic Modeling System (ROMS).


## Contributors

Main contributors for the setup of the configuration, production of the simulations, management of the output data, and design of the post-processing tools:

 - Jonathan Gula (LOPS/UBO)
 - Sébastien Theetten (LOPS/Ifremer)
 - Gildas Cambon (LOPS/IRD)
 - Guillaume Roullet (LOPS/UBO)

With help from Patrick Marchesiello (LEGOS/IRD) for implementing new options in CROCO, and many others to come for the exploitation and validation of the model data.

We acknowledge PRACE and GENCI for awarding us access to HPC resources Joliot-Curie Rome and SKL from GENCI-TGCC (Grants 2020-A0090112051, 2019gch0401 and PRACE project 2018194735) and HPC facilities DATARMOR of “Pôle de Calcul Intensif pour la Mer” at Ifremer Brest France. 


## List of the main experiments

The simulation domain covers the Atlantic Ocean. Simulations are available in several resolutions:

 - **GIGATL1** =  < 1 km in the horizontal with 100 "topography-following" vertical levels
 - **GIGATL3** = 3 km in the horizontal with 100 "topography-following" vertical levels
 - **GIGATL6** = 6 km in the horizontal with 50 "topography-following" vertical levels
 - **GIGATL24** = 24 km in the horizontal with 50 "topography-following" vertical levels

with different types of forcings (including tides or not, hourly winds or daily winds), in particular:


 - GIGATL1_1h: *hourly winds*
 - GIGATL1_1h\_tides: *hourly winds and tides*
 - GIGATL3_1h: *hourly winds*
 - GIGATL3_1h\_tides: *hourly winds and tides*
 - GIGATL6_1h: *hourly winds*
 - GIGATL6_1h\_tides: *hourly winds and tides*


## Model Configuration

The simulations use the Coastal and Regional Ocean COmmunity model (CROCO, [https://www.croco-ocean.org/][croco]), which is based on the Regional Ocean Modeling System (ROMS).

  [croco]: https://www.croco-ocean.org/
  
The GIGATL24, GIGATL6, and GIGATL3 simulations are initialized in January 2004. The initial and boundary conditions are supplied by the Simple Ocean Data Assimilation (SODA). 

The GIGATL1 simulations are initialized in July 2007 using outputs from the GIGATL3 simulations. The boundary conditions are supplied by SODA. 

All simulations are forced by hourly atmospheric forcings from the Climate Forecast System Reanalysis (CFSR) using a bulk formulation with relative winds.

Each simulation has been run in two versions including tides or not. Simulations with tides include barotropic tidal forcing at the boundaries and tidal potential and self attraction that are taken respectively from TPXO7.2 and GOT99.2b. 

The bathymetry is taken from the SRTM30plus dataset. 

The k-epsilon turbulence closure scheme is used to parameterize vertical mixing, and the Canuto A stability function formulation is applied. There is no explicit lateral diffusivity in the simulation. 

The effect of bottom friction is parameterized through a logarithmic law of the wall with a roughness length <img src="https://latex.codecogs.com/gif.latex?Z_0 = 0.01 \text { m } " />.

### Source code:

 - [GIGATL1_1h][sc00]
 - [GIGATL1_1h\_tides][sc01]
 
  [sc00]: ./Code/GIGATL1_1h
  [sc01]: ./Code/GIGATL1_1h_tides
  

 
## Description of outputs

### Periods:

GIGATL1 (no tides) = From 2007-07-12  to 2009-09-06       = 2.2 years

GIGATL1 ( &nbsp; &nbsp; tides) = From 2007-07-02  to 2009-09-05       = 2.2 years

GIGATL3 (no tides) = From 2004-01-01 to 2013-08-09         = 9.5 years

GIGATL3 ( &nbsp; &nbsp; tides) = From 2007-03-25 to 2012-08-19         = 5.5 years

GIGATL6 (many versions) = From 2004-01-01 to 2014-01-01 = 10 years


### Variables: 



## Data availability

Data are currently stored on the TGCC supercomputing center and/or at the Datarmor supercomputing center at Ifremer in Plouzané, France.

Regional extractions are available upon request (gula [ at ] univ-brest [ dot ] fr)

## Post-processing tools


GIGATL3/6 outputs and GIGATL1 regional extractions can be analyzed using standard matlab or python ROMS/CROCO routines. See for example [croco_visu][tools0]

  [tools0]: https://croco-ocean.gitlabpages.inria.fr/croco_doc/tutos/tutos.14.visu.python.html#
  
Example notebooks for the use of xarray/dask/xgcm are available for [Surface data][notebook_0] or [3D data][notebook_1].


  [notebook_0]: ./notebooks/croco_surf_example_xgcm.ipynb
  [notebook_1]: ./notebooks/croco_3d_example_xgcm.ipynb

Specific python tools are developed for the (massively parallel) analysis of GIGATL1 outputs on HPC clusters: [paragridded][tools1]

  [tools1]: https://github.com/pvthinker/paragridded

[//]: # (Validation and diagnostics)


## Publications using GIGATL data


- Tedesco, P., J. Gula: The instability-, tidal-, and wind-driven energy routes in the subtropical North Atlantic Ocean, submitted.

- Schifano, N., C. Vic, R. Schubert & J. Gula:  Diapycnal upwelling and downslope flow in the deep ocean from buoyancy budgets and tracer release experiments, submitted.
 
- Galea, A., P. Rivière, J. Collin & X. Carton : Oceanic front reconstruction in a turbulent environment: application to the Northeastern Atlantic Ocean, submitted.

- Capo, E., E., J.C. McWilliams, J. Gula, & K. Sheen : Three-Dimensional Submesoscale Structure of the Brazil–Malvinas Current System, submitted.

- Galea, A., P. Rivière, G. Lapeyre, J. Gula, J. Collin & X. Carton, **2026**: Lagrangian reconstruction of SST at submesoscale, Geophysical Research Letters, in press.

- Mokuenko, V., J. Gula & X. Carton, **2026**: Cyclone Anticyclone Asymmetry of Submesoscale Coherent Vortices Near the Mid-Atlantic Ridge, J. Geophys. Res. Oceans, 131, e2026JC024693. https://doi.org/10.1029/2026JC024693

- Huang, Y., A. Bracco, K. Polzin & J. Gula, **2026**: Diapycnal Mixing in Submesoscale Permitting Simulations of the Deep Brazil Basin, Ocean Sci., 22, 3415–3433, https://doi.org/10.5194/os-22-3415-2026.

- Tuerena, R. E., Mahaffey, C., Vic, C., Lough, A. J. M., Davis, C. E., Lohan, M., A. Tagliabue, R. Mather, J. Sharples, **2026**: Hydrothermal contributions to elevated dissolved organic carbon concentrations and cycling along the Mid-Atlantic Ridge. Geophysical Research Letters, 53, e2026GL123719. https://doi.org/10.1029/2026GL123719

- Napolitano, D., J. Gula, S. Coadou-Chaventon, S. Speich, C. B. Rocha, J. C. McWilliams, D. Zhang & X.Carton, **2026**: Thermohaline gradients and frontal regimes in the northwestern Tropical Atlantic, Ocean Sci., 22, 2425–2447, https://doi.org/10.5194/os-22-2425-2026.

- Liu, Q., D. Napolitano, J. Gula, M. Wang, Y. Liu, L. Gao, & X. Li, **2026**: Detection of Surface Submesoscale Fronts in the Atlantic Ocean Ocean Model., 102787, https://doi.org/10.1016/j.ocemod.2026.102787.

- Escobar, M.G., M. Huret, C. Vic, T. Gorgues, J. Gula & C. Cathalot, **2026**: Spreading of a deep-ocean tracer in a suite of Eulerian and Lagrangian simulations, J. Geophys. Res. Oceans,  131, e2025JC023925, https://doi.org/10.1029/2025JC023925.

- Oladejo, H.O., G. Alory, R.B. Adesina, D. Bernstein & J. Gula, **2026**: A Risk-Informed Multicriteria Framework for Ocean Current Energy Site Selection for Small Island Developing States, Scientific Reports, https://doi.org/10.1038/s41598-026-56952-1.

- de Marez, C., Bendinger, A., and Dilmahamod, A. F., **2026**: High-latitude eddy statistics from SWOT compared with in situ observations, Ocean Sci., 22, 1515–1528, https://doi.org/10.5194/os-22-1515-2026.

- Buijsman, M. C., and Coauthors, **2026**: A Multiagency Experiment on Internal Wave Energy, Mixing, and Interactions and Their Representation in Global Ocean Models and Operational Forecasts. Bull. Amer. Meteor. Soc., 107, E158–E182, https://doi.org/10.1175/BAMS-D-24-0174.1.

- Santos, D.M.C., T.C. Bilo, D.C. Napolitano, R.C. Perez, P.S. Polito, J. Gula, S. Dong, E.J.D. Campos, O.T. Sato, **2026**: AABW Contraction Drives Abyssal Ocean Warming Along SAMBA-West Line in the Argentine Basin, Deep Dea Res, 227, 104627. https://doi.org/10.1016/j.dsr.2025.104627

- Schifano, N., C. Vic, J. Gula, M.J. Molemaker, & J.C. McWilliams, **2025**: Diapycnal mixing and tracer dispersion in a terrain-following coordinate model. Journal of Advances in Modeling Earth Systems, 17, e2024MS004768. https://doi.org/10.1029/2024MS004768.

- de Marez, C., A. Ruiz-Angulo, & J. Gula, **2025**: Mesoscale induced vertical fluxes over the Iceland-Faroe Ridge, Geophys. Res. Lett, 52, e2025GL115520. https://doi.org/10.1029/2025GL115520.

- de Marez, C., Vives, C. R., Portela, E., & Ruiz-Angulo, A. **2025**: Mesoscale ocean processes: The critical role of stratification in the Icelandic region. Journal of Geophysical Research: Oceans, 130, e2025JC022664. https://doi.org/10.1029/2025JC022664

- Schubert, R., J. Gula, E. Capo, P. Damien, M.J. Molemaker, C. Vic, & J.C. McWilliams, **2025**:
The ocean moves downhill near the seafloor and recirculates upward above, Nat. Commun., 16, 5873. https://doi.org/10.1038/s41467-025-61027-2.

- Ménesguen, C., Ducousso, N., Vic, C., & Le Gentil, S., **2025**: Exploring baroclinic instability of the computational kind (BICK) in numerical simulations of the ocean. Journal of Advances in Modeling Earth Systems, 17, e2024MS004600. https://doi.org/10.1029/2024MS004600

- Picard, T., J. Gula, C. Vic & L. Memery, **2024** : Seasonal tracer subduction in the Subpolar North Atlantic driven by submesoscales, J. Geophys. Res. Oceans, 129, e2023JC020782, https://doi.org/10.1029/2023JC020782.

- Mashayek, A., J. Gula, L. Baker, A. Naveira Garabato, L. Cimoli, J. Riley & C. de Lavergne, **2024** : Mountains to climb : on the role of seamounts in upwelling deep-ocean waters through turbulent mixing, Proceedings of the National Academy of Sciences. https://doi.org/10.1073/pnas.2322163121

- Napolitano, D., X. Carton, & J. Gula, **2024** : Vertical interaction between NBC rings and its implications for South Atlantic Water export, J. Geophys. Res. Ocean., 129, e2023JC020741. https://doi.org/10.1029/2023JC020741

- Schubert, R., O. Vergara, & J. Gula, **2023** : The open ocean kinetic energy cascade is strongest in late winter and spring, Communications Earth & Environment, 4, 450, https://doi.org/10.1038/s43247-023-01111-x

- Tagliabue, A., A. Lough, C. Vic, V. Roussenov, J. Gula, M. Lohan, J. Resing, & R. Williams, **2022** : Mechanisms driving the dispersal of hydrothermal iron from the northern Mid Atlantic Ridge, Geophys. Res. Lett., https://doi.org/10.1002/essoar.10512044.1

- Uchida, T., J. Le Sommer, C. Stern, R.P. Abernathey, C. Holdgraf, A. Albert, L. Brodeau, E. Chassignet, X. Xu, J. Gula, G. Roullet, Q. Wang, N. Koldunov, S. Danilov, D. Menemenlis, C. Bricaud, B. Arbic, A. Biastoch, R. Schubert, F. Qiao, B, Xiao, B. Fox-Kemper, & W.K. Dewar, **2022** : Cloud-based framework for inter-comparing submesoscale permitting realistic ocean models, Geosci. Model Dev., https://doi.org/10.5194/gmd-2022-27. 

- Vic, C., S. Hascoet, J. Gula, T. Huck, & C. Maes, **2022** : Oceanic mesoscale cyclones cluster surface Lagrangian material, Geophys. Res. Lett.,  https://doi.org/10.1029/2021GL097488.

- Ruan, X., J. Wenegrat & J. Gula, **2021** : Slippery bottom boundary layers and the loss of energy from the general circulation by the bottom drag, Geophys. Res. Lett., https://doi.org/10.1029/2021GL094434

- Barkan, R., K. Srinivasan, L. Yang, J.C. McWilliams, J. Gula & C. Vic, **2021** : Oceanic mesoscale eddy depletion catalyzed by internal waves, Geophys. Res. Lett., https ://doi.org/10.1029/2021GL094376

- Qu L., L.N. Thomas & J. Gula, **2021** : Bottom mixing enhanced by storm-generated near-inertial waves in Straits of Florida, Geophys. Res. Lett., 48, e2021GL093773.

## DOI

The latest release has been archived on zenodo:

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.4948523.svg)](https://doi.org/10.5281/zenodo.4948523)



## License

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](http://creativecommons.org/licenses/by-nc-sa/4.0/)
