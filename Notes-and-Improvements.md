This page contains a few helpful notes as well as several approaches to improve and extend the model in the future.

## Investment Optimization

## Working with Hydro

An important note when working with **water reservoirs** is that the `fix_node_state` parameter should be adjusted to the _model start and end_. For this purpose, simply adjust the _reservoir content_ in `hydro_inflow.xlsx` for the respective times.
(_Note:_ this might lead to infeasibility, so set them to sensible values.)

Furthermore, **pumped-storage hydroelectricity** is currently implemented very inaccurately, since full capacity is available constantly and no energy is required for pumping. In the current model, pumped-storage hydroelectricity exists only in the Baltic States, representing a power plant in Lithuania ([Kruonis Pumped Storage Hydroelectric Plant (KPSHP)](https://ignitisgamyba.lt/en/our-activities/electricity-generation/kruonis-pumped-storage-hydroelectric-plant-the-kpshp/4188)). To model this more precisely, two nodes should be added for the upper and lower reservoir as well as a unit for the pump.