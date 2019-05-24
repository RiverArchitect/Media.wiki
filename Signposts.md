***

- [Get Started and Create Conditions](#getstarted)
- [Geofile name conventions](Signposts#terms)
- [Input file preparation](Signposts#inputs)
- [Define River Reaches](Signposts#introsetreaches)

***
# Get Started<a name="getstarted"></a><a name="conditions"></a>

*River Architect*'s  first tab invites the user for the creation of *Conditions*.

![ragui](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start.PNG)

Basically, a *Condition* is a folder filled with Rasters that represent a temporal snapshot (situation) of a river. *Conditions* are stored in `RiverArchitect/01_Conditions/`. For example, if the goal is to assess feature lifespans based on the situation in the year 2008, the condition folder name may be `2008` and the Raster input folder is `RiverArchitect/01_Conditions/2008/`.
The *Condition* name may NOT include any SPACE character and good practice is that the first 4 characters are a 4-digit year.
All other modules build on the data provided in `RiverArchitect/01_Conditions/` and the modules create output folders beginning with the defined *Condition* name and ending with specifiers such as [feature layer](River-design-features), [reach](ModifyTerrain#mtsetreaches), or fish ([see bottom of HHSI output descriptions](https://github.com/sschwindt/RiverArchitect/wiki/HabitatEvaluation#hemakehsi)) information.

The *Get Started*-tab buttons invite the user to create conditions from scratch, populate (new) conditions, and make spatial subsets. Every button opens up a new window with the following options:

- Create New *Condition*: Create a new *Condition* from scratch
- Populate *Condition*: Add Morphological Unit, Depth to Groundwater, and Detrended DEM Rasters to an existing (or newly created) *Condition*
- Create a spatial subset of a *Condition*: Define a boundary Raster that delineates a spatial frame for creating a subset of an existing *Condition* (useful for comparing project alternatives at different sites).

## Create New Condition
The creation of a new *Condition* requires that a 2D hydrodynamic model was previously run to obtain spatially explicit flow depth and velocity data. Moreover, grain size data (spatially explicit )and a digital terrain elevation model need to be available.
A new popup window inquires following inputs for generating a new *Condition* from scratch:

- A name for the new *Condition*
- A folder containing flow velocity Rasters (any Raster type is permitted) corresponding to multiple discharges ([read more on discharge definitions](#inputs)). A *Raster string* may be defined to select only Rasters that contain certain letters in their name from the defined folder (e.g., enter `u`).
- A folder containing flow depth Rasters (any Raster type is permitted) corresponding to multiple discharges ([read more on discharge definitions](#inputs)).  A *Raster string* may be defined to select only Rasters that contain certain letters in their name from the defined folder (e.g., enter `h`).
- A *DEM* (Digital Elevation Model) or *DTM* (Digital Terrain elevation Model) of the terrain covered by the flow depth and velocity Rasters.
- A *Grain Size* Raster (U.S. customary: in feet or SI metric: in meters).
- An optional *Scour* Raster (U.S. customary: in feet or SI metric: in meters) containing annual scour rates, which may result from terrain change detection analyses ([Pasternack and Wyrick 2017](http://dx.doi.org/10.1002/esp.4064)) or hydro-morphodynamic modeling (tricky).
- An optional *Fill* Raster (U.S. customary: in feet or SI metric: in meters) containing annual fill rates, which may result from terrain change detection analyses ([Pasternack and Wyrick 2017](http://dx.doi.org/10.1002/esp.4064)) or hydro-morphodynamic modeling (tricky).
- A background Raster.

*Note that the optional inputs are highly recommended to make the subsequent analyses robust.*

Once the input is defined, clicking on the `CREATE CONDITION` button will create the new *Condition* as `RiverArchitect/01_Conditions/`*NEW\_CONDITION* with the following contents:

- `back.tif` is a background Raster that may be used for limiting lifespan analyses ([[LifespanDesign]]) extents and all subsequent analyses. Moreover, the background Raster enables consistent mapping.

- `dem.tif` is a DEM Raster indirectly required by the [[lifespanDesign]], [[ModifyTerrain]], [[EcoMorphology]], [[ProjectMaker]] and [[MaxLifespan]] modules.

- `dmean.tif` is a grain size Raster indirectly required by the [[lifespanDesign]], [[HabitatEvaluation]], [[EcoMorphology]], [[ProjectMaker]] and [[MaxLifespan]] modules.

- `fill.tif` is topographic change Raster indicating annual sediment deposition rates, which are required by the [[lifespanDesign]], and indirectly, the [[MaxLifespan]] and [[ProjectMaker]] modules.

- `hQQQQQQ.tif` are flow depth rasters required by the [[lifespanDesign]], [[HabitatEvaluation]], [[EcoMorphology]], and (indirectly) the [[ProjectMaker]] and [[MaxLifespan]] modules. [Read more about file name conventions.](#terms)

- `uQQQQQQ.tif` are flow velocity rasters required by the [[lifespanDesign]], [[HabitatEvaluation]], [[EcoMorphology]], and (indirectly) the [[ProjectMaker]] and [[MaxLifespan]] modules. [Read more about file name conventions.](#terms)

- `scour.tif` is topographic change Raster indicating annual terrain erosion rates, which are required by the [[lifespanDesign]], and indirectly, the [[MaxLifespan]] and [[ProjectMaker]] modules.


The flow depth and velocity Rasters may require manual renaming to adapt to the [Raster name conventions](#terms). Subsequently, populating the created *Condition* is strongly recommended

## Populate Condition

*Condition* - wise Morphological Unit, Depth to Groundwater, and Detrended DEM Rasters add consistence to the analyses of all modules. The `Populate Condition` popup window invites the user to define a *Condition* to be populated, and subsequently to created the following Rasters:

- Morphological Unit, 
- Depth to Groundwater, and 
- Detrended DEM.


### Make Morphological Unit Rasters

Instream morphological unit Rasters according to [Wyrick and Pasternack (2014)][wyrick14] enable the correct allocation of [river design features](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features).  For this purpose, the following inputs are needed:

 -  A flow velocity raster corresponding to [baseflow](https://en.wikipedia.org/wiki/Baseflow) conditions;
 -  A flow depth raster corresponding to [baseflow](https://en.wikipedia.org/wiki/Baseflow) conditions.
 
*Note: The current code uses U.S. customary units for MU delineation according to [Wyrick and Pasternack (2014)](https://www.sciencedirect.com/science/article/pii/S0169555X14000099). If required, manual changes of the delineation functions can be made in `GetStarted/cMorphUnits.py` (`calculate_mu_baseflow` function approximately from line 75 onward). We are working on improving the Morphological Unit generator.


### Make Depth to Groundwater Rasters
The depth to the groundwater is primarily required for identifying relevant regions for target indigenous [plant species](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#plants). For this purpose, the following input Rasters are required.

 -  A terrain DEM (or DTM) is automatically assigned from the selected *Condition* folder.
 -  A low-level flow depth Raster (in arid regions) based on the assumption that the groundwater table in the vicinity of the river corresponds to at least this water level, which marks the moment of highest water stress for plants.

### Make Detrended DEM Rasters

Automation of [grading](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#grading) or the relevance of [widening and berm setbacks](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#berms) build on the relative elevation of the terrain over the river water surface elevation. For this purpose, the following input Rasters are required.

 -  A terrain DEM (or DTM) is automatically assigned from the selected *Condition* folder.
 -  A flow depth Raster (in arid regions) marks the level for relative elevations. Designers may have different reasons for choosing the relevant flow depth Raster (low flows for habitat enhancement or high flows for flood protection), and therefore, no recommendation is made here.


## Create a spatial subset of a Condition

An Integer boundary Raster with On-values (Integer 1) and Off-values (Integer 0) values can be used to create a subset of an existing condition. This function is particularly interesting for comparing different project sites for analyses with [[ProjectMaker]]. Instructions for the creation of a boundary Raster can be found in the [Project Area Polygon preparation](ProjectMaker#pminp2) descriptions, or within the [[HabitatEvaluation]] pages.


# Geofile (Raster) conventions<a name="terms"></a>
The input Rasters need to be in **GeoTIFF** (*.tif*) format, notably, a `raster_name.tif` file. _Note that River Architect is designed to also handle Esri's GRID format, but the primary raster file type should be GeoTIFF_. Depth Raster names must start with `h` and velocity Raster names must start with `u`, followed by a six digit discharge `QQQQQQ`, which is independent of the unit system. For example, a flow depth Raster associated with a discharge of 55 m³/s needs to be called `h000055.tif` and a velocity Raster associated with a discharge of 11000 m³/s needs to be called `u011000.tif`. Likewise, a flow depth Raster associated with a discharge of 55 cfs needs to be called `h000055.tif`. The Raster names ignore discharge value digits after the decimal point. Moreover, every flow depth Raster requires a matching velocity Raster and vice verse (e.g., `h000055.tif` requires a Raster called `u000055.tif`).\
**Note the importance of `back.tif` for calculation extents.**

# Input file preparation<a name="inputs"></a>
The package does not consider pixels with `noData` values and *River Architect* has its own routines to handle `noData` during the calculation. To ensure computation stability and pertinence, the hydraulic input Rasters (flow depth and flow velocity) need to be fitted manually to assign zero values to `noData` pixels, even in the absence of water. This can be achieved with the following formula either in python using the `arcpy.sa` package or in *ArcPro* using the `Raster Calculator`:\

```python
Con((IsNull(”hQQQQQQ.tif”)== 1), (IsNull(”hQQQQQQ.tif”)∗ 0), Float(”hQQQQQQ.tif”)) for flow depth and Con((IsNull(”uQQQQQQ.tif”)== 1), (IsNull(”uQQQQQQ.tif”)∗ 0), Float(”uQQQQQQ.tif”))
```

The `QQQQQQ` strings indicate that the formulae need to be applied to all `h` and `u` Rasters.\
Relevant Raster names for calculation are defined in an input file ([`.inp`](LifespanDesign-input-files)) of the [*LifespanDesign*][3] module (input section see for details and definitions). More Rasters indicating morphological units (e.g., [Wyrick and Pasternack 2014][wyrick14]) or topographic change (e.g., [Carley et al. 2012][carley12]) as well as a detrended digital elevation model (DEM), surface grain size estimate and a depth to groundwater Raster are (optionally) required. The input preparation [*Tools*][8] `maked2w.py`, `makedet.py` and `makemu.py` can be used to generate depth to groundwater, detrended DEM and morpholoical units Rasters, respectively.\
A sample case is provided with the *River Architect* installation files. The input files of the sample case (defined in the [*.inp* files](LifespanDesign-input-files)) represent a patch of a Californian gravel-cobble bed river in 20XX. The sample case includes a set of Rasters for flood scenarios corresponding to flood return periods of <1.0, 1.0, 1.1, 1.4, 2.0, 5.0, 10.0, 15.0, 20.0, 30.0, 40.0, and 50.0 years, as well as a couple of annual discharges for habitat assessments. The below listed Rasters are available in GeoTIFF format in `01_Conditions/20XX_sample/` for the sample case `condition` = `20XX_sample`. *Italic font* indicates *optional* Rasters, which are, however, recommended to use because they significantly increase the pertinence of lifespan maps; Rasters written in **bold font** font are **required** for *River Architect* to work. The Raster names correspond to the above-described naming conventions.

| **Flow velocity** (in fps or m/s):  |           |                                             | **Flow depth** (in ft or m):       |               |                                                                          |
|---------------------------------|-----------|---------------------------------------------|--------------------------------|---------------|--------------------------------------------------------------------------|
| -                               |  u000530     | for habitat evaluation                      | -                              |  h000530         | for habitat evaluation                                                   |
| -                               |  u000622     | for habitat evaluation                      | -                              |  h000620         | for habitat evaluation                                                   |
| -                               |  u......     | ...                      | -                              |  h......          | ...                                                   |
| -                               |  u166954    | highest | -                              |  h166954        | highest                            |
| *Topographic change* (in ft):     |           |                                             | **Depth two water table** (in ft): |               |                                                                          |
| -                               |  dodfill  | 6-years deposition heights                  | -                              | d2w           | referring to a baseflow of  15 m³/s (530 cfs)                            |
| -                               |  dodscour | 6-years scour depths                        |                                |               |                                                                          |
| **Background:**   |       |       |         |               |                                                                   |
| -     |  background       | determines [[LifespanDesign]]'s calculation extents   | |   |  |
| **Morphological Units (string):**   |           |                                             | **D mean** valley (in ft):         |               |                                                                          |
| -                               |  mu       | generated with make mu.py                   | -                              |  dmean\_ft     | mean valley grain size                                                   |
| DEM (in ft a.s.l.):             |           |                                             | **DEM detrended** (in ft):         |               |                                                                          |
| -                               |  dem      | *Digital Elevation Model*                     | -                              |  dem\_detrend  | generated with make det.py                                               |
| *Side channel*                    |           |                                             | *Wildcard*                       |               |                                                                          |
| -                               |  sidech   | *Side channel delineation*                    | -                              |  wild         | 0/nodata (= off) and 1 (= on) values for any purpose to confine analyses |

Some parameters, such as the dimensionless bed shear stress or the mobile grain size, can be directly computed from the flow velocity, depth, and present grain size. Additional input Rasters could be used for every parameter to shorten calculation duration, but this approach required large storage capacity on the hard disk and it is less flexible regarding computation methods. Therefore, the *River Architect* uses its own routines for calculating parameters such as the dimensionless bed shear stress or mobile grain sizes.

# <a name="define"></a>River Reach Definitions<a name="introsetreaches">

Particular rivers or reaches for the analysis can be defined from the [*LifespanDesign*][3] and [*ModifyTerrain*][5] GUIs, referring to:\
`ModifyTerrain/.templates/computationextents.xlsx`\
The [*ModifyTerrain*][5] and [*LifespanDesign*][3] modules provide options for reach differentiation and limit calculations to defined particular reaches. These limitations are automatically used by the other modules.
This subdivision of the computation domain enables the analysis of up to eight reaches per copy of *River Architect*. The below figure illustrates the workbook spreadsheet for reach delineation.
![reache](https://github.com/sschwindt/RiverArchitect/raw/master/images/computation_extents_illu.jpg)
Changes can be effected by clicking on the `Reaches` dropdown menu and then `DEFINE REACHES`, or directly in the folder `ModifyTerrain/.templates/`.

If the workbook is accidentally deleted or irreparable, incorrect modifications were made, there is an offline backup copy available:\
`ModifyTerrain/.templates/computatio_nextents - Copy.xlsx`


[1]: https://github.com/sschwindt/RiverArchitect/wiki/Installation
[2]: https://github.com/sschwindt/RiverArchitect/wiki/Signposts
[3]: https://github.com/sschwindt/RiverArchitect/wiki/LifespanDesign
[4]: https://github.com/sschwindt/RiverArchitect/wiki/MaxLifespan
[5]: https://github.com/sschwindt/RiverArchitect/wiki/ModifyTerrain
[6]: https://github.com/sschwindt/RiverArchitect/wiki/HabitatEvaluation
[7]: https://github.com/sschwindt/RiverArchitect/wiki/ProjectMaker
[8]: https://github.com/sschwindt/RiverArchitect/wiki/Tools
[9]: https://github.com/sschwindt/RiverArchitect/wiki/FAQ
[10]: https://github.com/sschwindt/RiverArchitect/wiki/Troubleshooting
[carley12]: https://www.sciencedirect.com/science/article/pii/S0169555X12003819
[wyrick14]: https://www.sciencedirect.com/science/article/pii/S0169555X14000099