# MESSO Wiki

## Introduction
This wiki contains explanations of the parameters and functionalities used in the currently implemented energy system. In addition, the main sources of the model parameters are mentioned and motivated.

SpineOpt uses several basic building blocks. Thereby we distinguish between _model object classes_ and _system object classes_. In the following, we first introduce the _system object classes_ of our model, which consist of _nodes_ (balancing energy flows), _connections_ (transport flows between nodes), _units_ (e.g. power plants) and _commodities_ (e.g. electricity, water, etc.).

## Energy System
The energy system consists of the following _system object classes_.
### Nodes
The model currently consists of five **nodes** representing the following regions:
* **BAL**: the Baltic countries, including Estonia, Latvia and Lithuania
* **DEN**: Denmark
* **FIN**: Finland
* **NOR**: Norway
* **SWE**: Sweden

For each _regional node_, there is a corresponding _emissions node_ that represents the emissions of the respective region in tons of CO<sub>2</sub>. 

Furthermore, there is a general node for fuel, which provides unlimited fuel for almost all units. Only the fuel price differs between different units.

The only exception are water reservoirs (currently implemented only for Norway and Sweden). These are modeled with a node that has its own state and inflow (in the form of a negative demand).

### Connections
The **connections** between the regional nodes are as follows:
* BAL - DEN: 1095 km
* BAL - FIN: 695 km
* BAL - SWE: 1120 km
* DEN - NOR: 834 km
* DEN - SWE: 908 km
* FIN - NOR: 1044 km
* FIN - SWE: 746 km
* NOR - SWE: 326 km

The distances were roughly estimated based on the geographic centers of the regions.

### Units
The **units** in the model represent a collection of the capacities of all power plants of a certain category. The categories were chosen as follows:
* Biomass
* Fossil Brown coal/Lignite
* Fossil Coal-derived gas
* Fossil Gas
* Fossil Hard coal
* Fossil Oil
* Fossil Oil shale
* Fossil Peat
* Geothermal
* Hydro Pumped Storage
* Hydro Water Reservoir
* Hydro Run-of-river and poundage
* Marine
* Nuclear
* Other
* Other renewable
* Solar
* Waste
* Wind Offshore
* Wind Onshore

### Commodities
The **commodities** in the model are _electricity_, _fuel_ and _water_. However, they are currently not being used. Commodities are usually employed as a tradable good for energy flows. Accordingly, one should divide fuel more precisely into oil, gas, etc., if the use of these is required.





