# Introduction
This wiki contains explanations of the parameters and functionalities used in the currently implemented energy system. In addition, the main sources of the model parameters are mentioned and motivated.

The repository has the following folder structure:
* `\.spinetoolbox`: the project files used by SpineToolbox.
* `\model-data`: contains all data imported by the model.
* `\plotting`: some basic functions for plotting the output of the exporter in SpineToolbox.

The focus of this wiki lies mainly on the data in `model-data`. It contains the following folders and files:
* `\demands`: the hourly demands of each region in 2018. Source: ENTSO-E
* `\global-energy-gis`: renewable energy data for 2018, created using [GlobalEnergyGIS.jl](https://github.com/niclasmattsson/GlobalEnergyGIS). The model currently uses the hourly data on _solar_, _offshore_ and _onshore wind availability_ (in %) as well as monthly data on _run-of-the-river hydroelectricity_ (in MWh).
* `\all_capacities.xlsx`: 
* `\gen_technology.xlsx`: 
* `\hydro_inflow.xlsx`: 
* `\model_parameters.xlsx`: 

SpineOpt uses several basic building blocks. Thereby, we distinguish between _model object classes_ and _system object classes_. In the following, we first introduce the _system object classes_ of our model, which consist of _nodes_ (balancing energy flows), _connections_ (transport flows between nodes), _units_ (e.g. power plants) and _commodities_ (e.g. electricity, water, etc.).