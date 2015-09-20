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
More proportional symbol data - categorized by year

### Properties
* `BldgLossUS`
* `BldgDmgPct`
* `OBJECTID`

### databyID.json
Same data as `allYearData.json`/`dataByYear.json`, categorized by ID

### Properties
* `BldgLossUS`
* `BldgDmgPct`
* `OBJECTID`

### fullList.json
Non-categorized proportional symbol data

### Properties
* `BldgLossUS`
* `BldgDmgPct`
* `OBJECTID`

# Leftover Toledo Files?

## CurrentLandUse.json	
Current land use polygons

### Properties
* Format: topoJSON
* `Lu_Sum` "Commercial" or "Green Space",
* `FID` id

## CLU_Reduced.json	
Current land use, reduced more?

## futureLandUse_topo.json	

### Properties
* Format: topoJSON
* `CLASSUSE_D` : Land use type

## FLU_Reduced.json 
Reduced futureLandUse

## ditches.json
Ditches.

### Properties
* Format: topoJSON

## drains.json	
Drains.

### Properties
* Format: topoJSON

## silverCreekWatershed_topo.json
Watershed outline