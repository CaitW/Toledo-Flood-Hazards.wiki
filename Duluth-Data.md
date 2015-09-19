# Files Modified for Duluth
## allYearData.json 
Used to create the colored proportional symbols on map load. 
### Properties
* `BldgLossUS`: Monetary Damages
* `BldgDmgPct`: Percent Damage
* `OBJECTID`: ID

## appdata.json	
Populates data in primary app view

### Properties

* `floods` describes different possible flood events that the user can select to simulate damage
    * `value`
    * `floodEvent` Year event, i.e. "200-year flood"
    * `annualChance` Chance of this type of flood occurring in a year
    * `defaultValue` If `true`, this event type is pre-selected
* `scenarios` Simulates different current / future situations with improved and unimproved infrastructure
    * `value` 
    * `width`
    * `dg`
    * `compare`
    * `compare-landuse`
    * `compare-climate`
    * `compare-opposite`
    * `udf`
    * `text` description
* `basemaps` tile basemap layers
* `scales` different data distribution / classification methods
* `layers` map layers
* `floodAttributes` units of measurement in which to display data
* `compareTypes`

### dataByYear.json	
### databyID.json
### fullList.json

# Leftover Toledo Files?

### CLU_Reduced.json	
### CurrentLandUse.json	
### FLU_Reduced.json	
### ditches.json
### drains.json	
### futureLandUse_topo.json	
### silverCreekWatershed_topo.json