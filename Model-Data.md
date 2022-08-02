All of the data used by the model is in the folder `model-data`. It contains the following folders and files.

## Demands
`\demands`: hourly electricity demands (MWh) of each region in 2018.

**Source**: [ENTSO-E](https://transparency.entsoe.eu/).

## Renewable energy
`\global-energy-gis`: renewable energy data for 2018, created using [GlobalEnergyGIS.jl](https://github.com/niclasmattsson/GlobalEnergyGIS). The model currently uses hourly data on _solar_, _offshore_ and _onshore wind availability_ (%) as well as monthly data on _run-of-the-river hydroelectricity_ (MWh).

## Capacities
`\all_capacities.xlsx`: total capacities (MW) of all power plants in given categories for each region.

**Sources**: [ENTSO-E](https://transparency.entsoe.eu/), adjustments for Sweden made using [this](https://www.scb.se/contentassets/6f9dcff961bf4b2981ea8b4058ad711f/en0105_2020a01_sm_en11sm2101.pdf).

## Generation Technologies
`\gen_technology.xlsx`: a variety of data on the different generation technologies, including costs, efficiency, emissions, etc.\
_Note:_ also contains separate sheets for hydro reservoirs and carbon tax.

**Main source**: [EconStor](https://www.econstor.eu/bitstream/10419/80348/1/757528015.pdf)\
**Additional sources**: [Aalto University](https://acris.aalto.fi/ws/portalfiles/portal/42817962/Kan_The_Cost.1_s2.0_S0360544220301225_main.pdf) (additional data),
[IPCC](https://www.ipcc.ch/site/assets/uploads/2018/02/ipcc_wg3_ar5_chapter7.pdf) (emissions, see page 539),
[Lappeenranta University](https://lutpub.lut.fi/bitstream/handle/10024/39685/isbn9789522145888.pdf;jsessionid=48E53C895029A442001B7F380BCC51BB?sequence=1) (peat), 
[EASAC](https://easac.eu/fileadmin/PDF_s/reports_statements/Study.pdf) (oil shale).

## Water Reservoirs
`\hydro_inflow.xlsx`: weekly data (averaged to hourly) on the energy equivalence of inflow of water to water reservoirs.

## General Model Parameters
`\model_parameters.xlsx`: general model parameters (model duration, resolution, etc.) and transmission data.
