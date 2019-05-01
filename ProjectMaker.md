Project Maker 
=============
- [Introduction to the Project Maker module](#pmintro)
- [Quick GUIde to a project assessment](#pmquick)
  * [Prerequisites](#pmprereq)
  * [Main window set-up and run](#pmgui)
  * [Input: Variables and automatically generated files](#pminp1)
  * [Input: Project Area Polygon shapefile](#pminp2)
  * [Input: Delineate Plantings shapefile](#pminp3)
- [Cost quantity assessment and the cost master workbook](#pmcq)
  * [Terraforming](#pmterraf)
  * [Vegetation plantings and supporting features](#pmplants)
  * [Bioengineering features (other)](#pmbio2)
  * [Other civil engineering works](#pmciv)
  * [Other costs and remarks](#pmcadd)
- [Mapping of construction elements](#pmmaps)
- [Ecological benefit assessment (Calculate AUA)](#pmaua)
  * [Additional input and requirements](#pmadd)
  * [Run AUA calculation](#pmrunauan)
  * [Output](#pmout)

***

# Introduction to the Project Maker module<a name="pmintro"></a>

The *ProjectMaker* module guides through the half-automated assessment of cost-relevant quantities and ecological project benefits. A "restoration plan" or project proposal for a restoration plan herein designates an isolated restoration measure in a river *REACH* at a selected site. *version*s of a restoration plan may refer to [terraforming](River-design-features#featoverview) options or other planning *CONDITION*s (year). A project proposal is prepared for (preliminarily) definite *version*s of a restoration plan including relevant [soil bioengineering restoration features](River-design-features#bioeng) (i.e., [vegetation plantings](River-design-features#plants) and stabilizing features including the placement of [angular boulders](River-design-features#rocks) and [engineered log jams](River-design-features#elj)) and it evaluates cost-relevant quantities. A project cost table uses the cost-relevant quantities for a preliminary cost assessment. The habitat utility in terms of net gain in **A**nnually **U**sable habitat **A**rea (**AUA**) for target fish species determines the project return in *"US\$ per \[acre or m<sup>2</sup>\] of newly created AUA"*. This Wiki page is organized as follows:

 - [ProjectMaker GUI usage](#pmquick)
 - [Generate a project plan and run a cost-quantity assessment](#pmcq)
 - [Map final designs](#pmmaps)
 - [Calculate gain in AUA](#pmaua)


# Quick GUIde to a project assessment<a name="pmquick"></a>

## Prerequisites<a name="pmprereq"></a>

Ensure that the following steps were executed in order to generate the required geodata for creating a project proposal:

-   If terraforming applies:
    -   The *REACH\_SiteName* restoration terraforming plan was verified with 2D hydrodynamic modeling
    -   The *River Architect* package's [*ModifyTerrain*][5] module was applied to calculate excavation / fill volumes.
-   The [*LifespanDesign*][3] and [*MaxLifespan*][4] modules were executed for [plantings](River-design-features#plants) and [other bioengineering features](River-design-features#bioeng). Thus, the following directories should exist and contain plantings and other bioengineering rasters:
    -   [Plantings](River-design-features#plants):\
        `RiverArchitect/MaxLifespan/Products/Rasters/20XX_REACH_lyr20_plants/`
    -   [Other Bioengineering](River-design-features#bioeng):\
        `RiverArchitect/MaxLifespan/Products/Rasters/20XX_REACH_lyr20_[wood/boulders/bio]/`
-   The [*HabitatEvaluation*][6] module was applied to the pre-project (initial) condition and the "with implementation" condition.


## Main window set-up and run<a name="pmgui"></a>

The below figures shows the *ProjectMaker* GUI at startup.

![guipm](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start_pm.PNG)

The creation of a cost-benefit assessment requires the step-wise definition of variables and calculation beginning at the top of the GUI and moving forward to the bottom. The following sections provide details regarding input requirements and calculations of every step.

## Input: Variables and automatically generated files<a name="pminp1"></a>

The assessment uses the following parameters and formats, which can be entered in the GUI:

-   *version* (or *vii*) is a "*v*" + 2-digits (*ii*) version number (string), for example, `v10`

-   *CONDITION* is a 4-digits year indicator (int), for example, `2008`

-   *REACH* is a 3-char reach indicator (string), for example, `rrr`

-   *SiteName* is a site name string written in CamelCase, for example, `RavineConfluence`

-   *stn* is a 3-char short name string of the site name, for example, `rav`

Click on the `VALIDATE VARIABLES` button to verify that the variables entered are correct. A successful validation creates a copy of the template project structure (`RiverArchitect/ProjectMaker/.templates/REACH_stn_vii_TEMPLATE/`), which is typically saved as `RiverArchitect/ProjectMaker/PROJECT/REACH_stn_vii/`. The *variable validation*  opens an info-box, a project assessment workbook (`.xlsx`), and a mapping project (`.aprx` in *ArcPro*) that invites to create project specific files. The required actions include:

-   WORKBOOK (`PROJECT/REACH_stn_costs_version.xlsx`)\
    The workbook contains a spreadsheet named *costs*, where unit costs and quantities are evaluated. The *from\_geodata* spreadsheet will contain quantities such as area (in square meters or acres) of vegetation planting types. The numbers in the *from\_geodata* tab are generated by a subset of codes that use geodata, which require manual actions as described in the next steps.

-   MAPPING (`PROJECT/ProjectMaps.aprx`)\
    The copy of *ProjectMaker*'s template project structure contains an *ArcPro* project file (`PROJECT/ProjectMaps.aprx`) with predefined layouts and layers that may require updates to site-specific geofiles (shapefiles and rasters). Project-specific geofiles (shapefiles and rasters) need to be created as described in the following sections.

## Input: Project Area Polygon shapefile<a name="pminp2"></a>

To determine cost-relevant quantities for a site-related restoration plan, a manual delineation of the project site is necessary (e.g., by using the template layouts provided in `PROJECT/ProjectMaps.aprx`).

1.  Create a new polygon-shapefile in `PROJECT/Geodata/Shapefiles/` ([read more on arcgis.com](https://pro.arcgis.com/en/pro-app/help/editing/create-polygon-features.htm)), name it `ProjectArea`, and select the project *Coordinate System* (`Current Map`). Click on `Run`.

2.  Remove the newly created layer from layout's *Contents* tab, double-click on the existing `Project area` layer -> `Layer Properties` opens up -> go to the `Source` tab -> click on `Set Data Source ...` -> Select the newly created `/Shapefiles/ProjectArea.shp` file -> click `OK`.

3.  In the layout's `Contents` tab, right-click on the `ProjectArea` layer, then `Attribute Table`. In the `Attribute Table`, click on the top-left *Field:* `Add` button. Name the field `AreaCode`, select a `Text` in the *Data Type* column and `50` in the *Length* column. Click below the new field to and add another field (*Click here to add a new field* label) with the following properties: *Field Name* = `gridcode`, *Data Type* = `Short` data type, *Number Format* = `Numeric`, *Precision* = 0, and *Scale* = 0 field named `gridcode`. Go to *ArcPro*'s *Fields* ribbon (top of the window) and click `Save`. Close the *Fields: Project area (...)* tab (the one where the fields were previously added).

4.  Delineate project area
    1.  Optional: Import modified terrain to visualize boundaries of terraforming.
    2.  In *ArcPro*'s *Edit* ribbon (top of the window), click on `Create` (ensure that the `ProjectArea` layer is selected in the *Contents* tab) > A *Create Features* opens.
    3.  In the *Create Features* tab, click (highlight) on `ProjectArea`, then on `Polygon`.
    4.  Draw a polygon around the designated project area (finish with the `F2`-key).
    5.  Go to the `Attribute Table` tab and type *`Restoration zone`* in the `AreaCode` field and *`1`* in the `gridcode` field.
    6.  `Save` edits.

## Input: Delineate Plantings shapefile<a name="pminp3"></a>

The [*MaxLifespan*][4] module produces geofiles (i.e., rasters and shapefiles) of complete river reaches. In addition, terraforming may require clearing of existing vegetation in the project area. An overlay of the above created project area polygon over recent satellite image shows, where existing shrubs intersect with projected terraforming surfaces. A *PlantDelineation.shp* shapefile with polygons delineating these intersects needs to be created and drawn as follows in the `PROJECT/ProjectMaps.aprx`-file:

1.  In the Catalog tab, open the folder tree `PROJECT/Geodata/Shapefiles/` (double click on the folder to make it appear in the lower box).

2.  Create a new polygon-shapefile in `PROJECT/Geodata/Shapefiles/` ([read more on arcgis.com](https://pro.arcgis.com/en/pro-app/help/editing/create-polygon-features.htm)), name it `PlantDelineation`, and select the project *Coordinate System* (`Current Map`). Click on `Run`.

3.  Remove the newly created layer from layout's *Contents* tab, double-click on the existing `Clearing of Shrubs` layer -> `Layer Properties` opens up -> go to the `Source` tab -> click on `Set Data Source ...` -> Select the newly created `.../Shapefiles/PlantDelineation.shp` file -> click `OK`.

4.   In the layout's `Contents` tab, right-click on the `PlantDelineation` layer, then `Attribute Table`. In the `Attribute Table`, click on the top-left *Field:* `Add` button. Name the field `ActionType`, select a `Text` in the *Data Type* column and `50` in the *Length* column. Click below the new field to and add another field (*Click here to add a new field* label) with the following properties: *Field Name* = `gridcode`, *Data Type* = `Short` data type, *Number Format* = `Numeric`, *Precision* = 0, and *Scale* = 0 field named `gridcode`. Go to *ArcPro*'s *Fields* ribbon (top of the window) and click `Save`. Close the *Fields: Project area (...)* tab (the one where the fields were previously added).

5.  Delineate existing plantings area:
	1.  Ensure that a valid background image is linked to the `background` layer (`Properties` -> `Source` tab).
    2.  In *ArcPro*'s *Edit* ribbon (top of the window), click on `Create` (ensure that the `PlantDelineation` layer is selected in the *Contents* tab) > A *Create Features* opens.
    3.  In the *Create Features* tab, click (highlight) on `ProjectDelineation`, then on `Polygon`.
    4.  Draw polygons around existing plantings that are visible on the background (satellite image) project area, within the zone where the modified DEM rasters indicate terrain modification (finish polygons with the `F2`-key).\
        *When delineating existing plantings for clearing, remember that in stream restoration and habitat enhancement projects "clearing" should limit to the absolutely required minimum.*
    5.  Go to the `Attribute Table` tab and type `Clearing` (*text*) in the `ActionType` field and `1` (*short integer*) in the `gridcode` field.
    6.  Once all visible plantings within the terraforming project area are delineated, save the edits.

Save and close `PROJECT/ProjectMaps.aprx`.

# Cost quantity assessment and the cost master workbook<a name="pmcq"></a>

The `REACH_stn_costs_version.xlsx` is subsequently referred to as the **cost master workbook**. The workbook is automatically generated as a template-copy and it contains two `cost ...` tabs. **Important:** As a function of the unit system (U.S. Customary or SI metric), **only keep the relevant cost worksheet and delete the other one** (see below figure). **Rename the retained costs tab to `costs`**.

![pmdeltab](https://github.com/sschwindt/RiverArchitect/raw/master/images/deltab.PNG)

The prices contained in the cost master workbook are in US\$ and may be adapted to fit local construction costs. The following sections describe steps and requirements for the assessment of cost-relevant quantities with the cost master workbook.

## Terraforming<a name="pmterraf"></a>

The [*ModifyTerrain*][5] module evaluated terrain excavation and fill volumes. [*ModifyTerrain*](ModifyTerrain#mtoutput) created workbooks featuring terraforming volumes in cubic meters / yards in the directory `RiverArchitect/ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` (see [*ModifyTerrain Wiki page*][5]). Optionally, these workbooks can be copied to a *`CONDITION\_volumes.xlsx` spreadsheet in the project folder.\
Recall: *`CONDITION\_volumes.xlsx`* has to tabs: (1) *excavate\_YYYYMMDDHHhMM* and (2) *fill\_YYYYMMDDHHhMM*. Copy the terraforming volumes from either of these two spreadsheets to the cost master workbook's (*REACH\_stn\_costs\_vii.xlsx*) *terraforming\_volumes* spreadsheet (cells are highlighted, only values).\
The template's unit costs of US\$ 23.00 per cubic yard (or EUR 23.00 per m<sup>3</sup>) include short transport distances (\< 1 km) and material storage. It is hypothesized that the smaller value (i.e., either the *excavate* or the *fill* volume) is incorporated in the costs of the higher value because the smaller volume can be reused on-site. The costs for terraforming are evaluated in cell *G8* of the *cost()* tab of *CONDITION*\_volumes.xlsx, based on the excavate and fill volumes that need to be copied to the *terraforming\_volumes* tab of *CONDITION*\_volumes.xlsx. The following formula applies (*vol* refers to the *terraforming\_volumes* spreadsheet):

*costs!G8 = costs!D8 · max(vol!C5, vol!C6)*


## Vegetation plantings and supporting features<a name="pmplants"></a>

Before the most reasonable vegetation plantings are implemented into the project plan, the [LifespanDesign][3] and  [*MaxLifespan*][4] modules need to be run based on anew 2D simulations made with the terraformed DEM. The resulting maximum lifespan rasters should be available in the directory `RiverArchitect/MaxLifespan/Products/Rasters/CONDITION_reach_lyr20_plants/` and `RiverArchitect/MaxLifespan/Products/Rasters/CONDITION_reach_lyr20_[wood/boulders/bio]/`.

### Delineation of most suitable plantings based on maximum lifespan maps<a name="pmactm"></a>

The GUI's *Delineate plantings* button launches a python function that picks up these maximum lifespan rasters, limits there extents to the *ProjectDelineation* Polygon and evaluates relevant quantities for construction purposes. When the calculation has successfully finished, the function's log file (*logfile20.log*) automatically opens. Read the log file carefully and ensure that no error or warning messages occurred. If error messages occurred, check the geodata sources and error messages, ensure that the costs master file (*REACH\_stn\_costs\_vii.xlsx*) is closed and trace back error messages. Re-run *Delineate Plantings* and trace back error messages until no error messages occur anymore.\
After a successful run, *Delineate plantings* has written vegetation plantings areas to the cost master workbook's *from\_geodata* spreadsheet. The *costs* spreadsheet automatically evaluates plantings in the *Vegetation plantings* frame. Nevertheless, double-check assigned cell links to the *from\_geodata* spreadsheet and close the cost master workbook. *Delineate plantings* saves the cropped maximum lifespan rasters and shapefiles with area summaries in the `/Rasters/` and
`/Shapefiles/` subfolders. If the cell links in the automatically opened cost master workbook's *costs* spreadsheet are correct, save and close the workbook.

### Stabilize plantings with low expected lifespan<a name="pmbio1"></a>

Even though the vegetation plantings maximum lifespan maps identify the optimum [plant species](River-design-features#plants) according to the highest lifespans, the projected vegetation plantings may be associated with low lifespans. Therefore, supporting (stabilizing) features such as engineered log jams (here: single anchored logs or root wads) may be required. The GUI's `Stabilize plantings` button launches a python function that adds [stabilizing bioengineering features](River-design-features#bioeng) such as anchored wood logs to planting areas associated with the user defined "*Critical plantings lifespan*" variable. For example, if `Critical plantings lifespan` equals 2.5 years, all plantings that have an equal or smaller expected lifespan of 5 years get assigned the most suitable bioengineering feature. The *Stabilize plantings* function uses the following priorities of stabilizing features:

1.  [Large wood logs](River-design-features#elj) (diameters defined in `RiverArchitect/LifespanDesign/.templates/`*threshold\_values.xlsx*) if their lifespan is higher than the *Critical  plantings lifespan*.

2.  [Engineered (anchored) wood logs](River-design-features#elj), where maximum lifespan maps indicate convenient applicability.

3.  [Vegetation-based bioengineering features](River-design-features#bioeng) (pre-defined in cost master workbook: brush layers; alternatively, fascines or geotextile can be linked from *costs!F30:F33* to *from\_geodata!C16\*...*, where the depth to the groundwater does not exceed the threshold values defined in `RiverArchitect/LifespanDesign/.templates/`*threshold\_values.xlsx*.

4.  [Mineral-based bioengineering features (rock paving)](River-design-features#rocks), where the depth to the ground water table is insufficient for vegetative stabilization and where the terrain is steeper than the threshold values defined in `RiverArchitect/LifespanDesign/.templates/`*threshold\_values.xlsx*.

5.  [Angular boulders](River-design-features#rocks) where high dimensionless bed shear stress predictions prohibit the utilization of any above feature.

As before, a log file (*logfile\_21.log*) opens up at the end of the calculation for verification of the calculation process. *Stabilize plantings* writes construction-relevant numbers for vegetation planting stabilization to the cost master workbook's *from\_geodata* spreadsheet. The *costs* spreadsheet automatically evaluates stabilizing feature quantities in the *Toolbox stabilization* and *Bioengineering (other)* frames. Nevertheless, check the assigned cell links to the *from\_geodata* spreadsheet and adapt feature types if required. Moreover, *Stabilize plantings* creates a shapefile called (*Plant\_stab.shp*) in `PROJECT/Geodata/Shapefiles/`. After checking the cell links in the automatically opened cost master workbook's *costs* spreadsheet, save and close the workbook.

## Bioengineering features (other)<a name="pmbio2"></a>

Additional habitat can be created with [cover features](HabitatEvluation#hemakecovhsi) (i.e., engineered logs jams or root wads) at locations that result from an expert assessment. To implement cover features, open `PROJECT/Geodata/``PROJECT/ProjectMaps.aprx` in order to do the following:

1.  Create a new polygon-shapefile in `PROJECT/Geodata/Shapefiles/` and name it `StreamWood`.

2.  Remove the newly created `StreamWood` layer from layout's *Table of Contents*, double-click on the existing `ELJs (Cover habitat)` layer -> `Layer Properties` opens up -> go to the *Source* tab ->  click on *Set Data Source*... -> Select the newly created `PROJECT/Geodata/Shapefiles/StreamWood.shp` file -> click `OK`.

3.  `Start editing` the *`ELJs (Cover habitat)`* layer.

4.  Draw engineered log jams and root wads as 10 ft x 10 ft (3.1 m x 3.1 m) rectangles.\
    ***Design hints**:*\
    *[Engineered log jams](River-design-features#elj) and root wads must not be placed in side channels or anabranched sections of the rivers. However, these features can add "cover" habitat in backwater zones or reconnected ponds.*\
    *A save premise is to keep a distance of at least 100 ft (or approximately 30 m) between individual log jams or root wads. To respect the distances, draw a circle with a diameter of 2·100 ft (or approximately 2·30 m) and place single engineered log jams in the middle of the circles.*

5.  Save the edits and stop editing.

6.  Write the number of drawn streamwood elements to the cost master workbook's (*REACH\_stn\_costs\_vii.xlsx*) *costs* spreadsheet (*Bioengineering* frame).

## Other civil engineering works<a name="pmciv"></a>

Site access, terrain acquisition or culverts may be required and contribute to the project costs. Satellite images and GIS measurement tools help identifying the required length of new roads or roads that need to be developed.\
The length of new roads can be evaluated (e.g., by drawing paths transferring the path length in yd' \[length yard\] or m' \[length meter\] to the cost master workbook's (*REACH\_stn\_costs\_vii.xlsx*) *costs* spreadsheet; cf. *Civil engineering \& other* frame). For later revision, export the drawn paths to a newly created folder (e.g., `PROJECT/Geodata/Shapefiles/`) as polyline shapefile or *\*.kmz* file.\
The resulting costs need to be manually entered in the costs master workbook's (*REACH\_stn\_costs\_vii.xlsx*) *costs* spreadsheet (Civil engineering \& other frame).

## Markups, permitting, and other costs<a name="pmcadd"></a>

The final project costs include site mobilization and demobilization as well as unexpected costs. Moreover, permitting, markups (such as overhead, profit, and insurance) and engineering fees are added as percentages of costs for construction works at the bottom of the cost master workbook's (*REACH\_stn\_costs\_vii.xlsx*) *costs* spreadsheet. The total costs for the project proposal are summarized at the top of the *costs* spreadsheet (cell *G2*).

# Mapping of construction elements<a name="pmmaps"></a>

Open `PROJECT/ProjectMaps.aprx` and go to the `Catalog` tab (typically on the right). Click on `> Layouts` and double-click on `REACH_SiteName_vii`. In the layout's *Contents* tab (typically on the left), select `Layers Map Frame` and double-click on every layer to define the correct dataset source files (`Source` tab) that result from the above described cost assessment. *Note: Layer groups do not have a `Source` tab*. Relevant shapefiles are stored in `PROJECT/Geodata/Shapefiles/` and relevant rasters are stored in `PROJECT/Geodata/Rasters/`. Export the map (*ArcPro*s `Catalog` -> right-click on `Layouts/REACH_SiteName_vii` -> select `Export to File...` ) to the project folder and name it `REACH_SiteName_vii_lyr2x.pdf` (proposition for consistent file naming).

# Ecological benefit asessment (Calculate AUA)<a name="pmaua"></a>

The project costs are vetted against the net gain in annually usable habitat area for target fish species. The GUI's *Calculate Net **A**nnually **U**sable habitat **A**rea* routine calculates usable habitat from rasters that indicate where the composite Habitat Suitability Index (*cHSI*) is higher than a selected threshold value.

## Additional input and requirements<a name="pmadd"></a>

Every *cHSI* raster refers to a steady discharge within a flow duration curve. The expected flow exceedance duration per discharge bin multiplied with the usable habitat area is summed up to the [AUA](HabitatEvaluation#herunaua). The comparison of the existing (pre-project) and the "with implementation" (post-project) habitat suitability requires the following:

-   Both situations (pre- and post-project) were simulated in the 2D hydrodynamic model.
-   Flow duration curves for the project site were established (see [HabitatEvaluation Wiki page][6]):
    -   A workbook template for flow duration curves is available in `RiverArchitect/HabitatEvaluation/FlowDurationCurves/flow_duration_templates.xlsx`
    -   The [`Tools`][8] - folder contains the *`make_flow_duration.py`* script that analyses discharge series (mean daily discharge) of any length for producing the required format for AUA calculation. An example file of mean daily discharges for creating a flow duration curve with *make_flow_duration.py* is provided.
-   The *River Architect*'s [*HabitatEvaluation*][6] module was executed for both situations (pre- and post-project) to obtain [*cHSI* rasters](HabitatEvaluation#herunchsi).
-   Example:
    -   The pre-project terrain DEM dates from 2008 and terrain modifications were performed based on the 2008 DEM in a reach called `rea`.
    -   Both DEMs, original and modified correspond to pre- and post-project conditions, respectively.
    -   Both DEMs were simulated in the 2D hydrodynamic model with discharges of 100, 200, 500, 1000, 2000, and 5000 cfs (or m<sup>3</sup>/s).
    -   The corresponding modelling results (flow depth and velocity) were stored in the directories `RiverArchitect/01_Conditions/CONDITION/` and `RiverArchitect/01_Conditions/CONDITION_rea_lyr10/`, respectively. The string `lyr10` refers to  terraforming according to the code naming conventions.
    -   The *River Architect*'s [*HabitatEvaluation*][6] module applied to both situations with a *cHSI* threshold value of, for example, &theta; = 0.4. This threshold value means that all pixels with a *cHSI* value lower than 0.4 were considered as being non-habitat and the [*HabitatEvaluation*][6] module excludes these pixels from the *cHSI* rasters. Thus, the [*HabitatEvaluation*][6] module produced *cHSI* rasters that are stored in:
        -   `RiverArchitect/HabitatEvaluation/AUA/Rasters/CONDITION/` (existing / pre-project)
        -   `RiverArchitect/HabitatEvaluation/AUA/Rasters/CONDITION_rea_lyr10/` (with implementation / post-project)
    -   The [*HabitatEvaluation*][6] module associated (relative) discharge duration and usable habitat areas with the rasters. For example, if the target fish species was Chinook salmon, juvenile lifestage (naming convention chj), the [*HabitatEvaluation*][6] module wrote the usable habitat area and discharge duration to the following workbooks:
        -   `RiverArchitect/HabitatEvaluation/AUA/CONDITION_chj.xlsx`
        -   `RiverArchitect/HabitatEvaluation/AUA/CONDITION_rea_lyr10_chj.xlsx`

## Run AUA calculation<a name="pmrunaua"></a>

When the above requirements are fulfilled, the *Project Proposal* GUI can assess the difference in usable habitat area between both situations (pre- and post-project, i.e., the net gain in AUA). For starting the calculation, define the above-described input data and confirm the calculation:

-   Select a [fish species](HabitatEvaluation#hefish) corresponding to the one analyzed with the [*HabitatEvaluation*][6] module (e.g., *Chinook salmon*, *juvenile*). The `Select fish` button turns green after selecting a target *fish species* + *lifestage*.
-   Select an initial condition (pre-project) and confirm the selection (button turns green after selection).
-   Select a condition after terraforming (with implementation / post-project) and confirm the selection (button turns green after selection.
-   Click on the *Calculate Net gain in Annually Usable habitat Area (AUA)* button to start the assessment.

The program will run in the background and prompts the calculation progress in the console window.

## Output<a name="pmiout"></a>

After a successful run, a copy of the **cost master workbook** with the file name extension corresponding to the target fish automatically opens. For example, if the target fish was Chinook salmon -- juvenile, the copy of the workbook is ...`/REACH_stn_assessment_vii_chj.xlsx`.\

Moreover, the particular **usable areas associated with the available discharges were written** to `/Geodata/AUA_evaluation_chj.xlsx`.\

The discharge-related **shapefiles** with polygons of usable habitat area were saved as: `PROJECT/Geodata/Rasters/CONDITION/no_cover/NUM_aua_eval.shp`. `NUM` is an automated prefix added by the AUA evaluation routine. The association of the `NUM` shapefile with the corresponding discharge was logged to `PROJECT/Geodata/logfile_40.log`.\

The cells *G3* and *I2/3* in `REACH_stn_assessment_vii_fish.xlsx` state the net gain in AUA and the project return in units of US\$ per acre (or m<sup>2</sup> per EUR or any other currency defined) net gain in AUA (comparison of pre-and post-project condition), respectively.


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