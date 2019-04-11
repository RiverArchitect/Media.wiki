Feature lifespan and design assessment
======================================

- [Feature lifespan and design assessment](#feature-lifespan-and-design-assessment)
- [Introduction to lifespan and design mapping <a name="lfintro"></a>](#introduction-to-lifespan-and-design-mapping--a-name--lfintro----a-)
- [Quick GUIde to lifespan and design maps<a name="lfgui"></a>](#quick-guide-to-lifespan-and-design-maps-a-name--lfgui----a-)
  * [Interface and choice of features](#interface-and-choice-of-features)
  * [Input: Condition and preparation of rasters<a name="inpras"></a>](#input--condition-and-preparation-of-rasters-a-name--inpras----a-)
  * [Input: Modify threshold values<a name="modthresh"></a>](#input--modify-threshold-values-a-name--modthresh----a-)
  * [Input: Optional arguments](#input--optional-arguments)
  * [Run](#run)
  * [Alternative run options<a name="lfrun"></a>](#alternative-run-options-a-name--lfrun----a-)
  * [Output<a name="output"></a>](#output-a-name--output----a-)
    + [Rasters](#rasters)
    + [Layouts and Maps<a name="outmaps"></a>](#layouts-and-maps-a-name--outmaps----a-)
    + [Interpretation](#interpretation)
    + [Quit module and logfiles](#quit-module-and-logfiles)
- [Parameter hypothesis<a name="par"></a>](#parameter-hypothesis-a-name--par----a-)
- [Feature hypothesis<a name="feat"></a>](#feature-hypothesis-a-name--feat----a-)
  * [Backwater<a name="backwtr"></a>](#backwater-a-name--backwtr----a-)
  * [Bioengineering<a name="bioeng"></a>](#bioengineering-a-name--bioeng----a-)
  * [Berm Setback / Widen<a name="berms"></a>](#berm-setback---widen-a-name--berms----a-)
  * [Streamwood and Engineered Log Jams<a name="elj"></a>](#streamwood-and-engineered-log-jams-a-name--elj----a-)
  * [Fine sediment<a name="finesed"></a>](#fine-sediment-a-name--finesed----a-)
  * [Grading<a name="grading"></a>](#grading-a-name--grading----a-)
  * [Plantings<a name="plants"></a>](#plantings-a-name--plants----a-)
  * [Angular boulders (rocks) and grain mobility<a name="rocks"></a>](#angular-boulders--rocks--and-grain-mobility-a-name--rocks----a-)
  * [Sediment replenishment / gravel augmentation<a name="gravel"></a>](#sediment-replenishment---gravel-augmentation-a-name--gravel----a-)
  * [Side cavities<a name="sidecav"></a>](#side-cavities-a-name--sidecav----a-)
  * [Side channels / anabranches<a name="sidechnl"></a>](#side-channels---anabranches-a-name--sidechnl----a-)
- [Input definition files<a name="inp"></a>](#input-definition-files-a-name--inp----a-)
  * [Raster data <a name="inpfile"></a>](#raster-data--a-name--inpfile----a-)
  * [Mapping<a name="inmaps"></a>](#mapping-a-name--inmaps----a-)
- [Code extension and modification<a name="code"></a>](#code-extension-and-modification-a-name--code----a-)
  * [Conventions](#conventions)
  * [Order of analysis and temp (.cache) raster names<a name="order"></a>](#order-of-analysis-and-temp--cache--raster-names-a-name--order----a-)
  * [Add parameters<a name="addpar"></a>](#add-parameters-a-name--addpar----a-)
  * [Add analysis<a name="addana"></a>](#add-analysis-a-name--addana----a-)
  * [Extend features<a name="addfeat"></a>](#extend-features-a-name--addfeat----a-)



# Introduction to lifespan and design mapping <a name="lfintro"></a>

Survival thresholds applied to a sequence of habitat enhancement features, can be spatially compared with hydraulic and sediment data as a result of 2D numerical modeling. Modeled discharges can be associated with flood return periods that determine feature lifespans. The resulting lifespan maps indicate the temporal stability of particular stream design features and techniques. Areas with particularly low or high lifespans help planners optimize the design and positioning of
features. Moreover, discharges related to specific flood-return periods enable probabilistic estimates of the longevity of particular features. Following these procedures described by [Schwindt et al. (2019)][schwindt19], the *LifespanDesign* module creates `raster`s, `mxd`-layouts and `pdf`-maps of the following types:

-   **Lifespan maps** qualitatively indicate areas where features make
    sense and the associated feature lifetime estimate in years.

-   **Design maps** indicate dimensional requirements for achieving the
    success of a feature, e.g., the minimum required block (grain) sizes
    for angular boulders (rocks) stability.

This Wiki page explains the usage of the *LifespanDesign* module and it is structured as follows:\

 * A [Quick Guide](#lfgui) to the application of the code using GUI with descriptions of required input rasters and alternative launch options.\
 * [Physical explanations of relevant parameters](#par).\
 * [Explanations of hypotheses in the design of river modification and restoration features](#feat).\
 * [Detailed explanation of input file usage](#inp).\
 * [Coding conventions with descriptions of extension possibilities](#code).\


# Quick GUIde to lifespan and design maps<a name="lfgui"></a>

## Interface and choice of features

The [Installation][1] and [Signposts][2] pages explain required modifications of the module batch launcher (`LAUNCH_Windows_x64.bat`) environment. The batchfile opens the following GUI:\
![lfgui](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start_lf.PNG)

To begin with lifespan/design mapping, click on the drop-down menu "Add Features" and select relevant features. Multiple selection is possible and will extend the "Selected features" list. The *LifespanDesign* module enables the selection of the feature groups "terraforming" (framework), "vegetation plantings", "other (soil) bioengineering" and "maintenance" according to the descriptions in the [Signposts][2] pages. Soil bioengineering considers slope stability in the [*MaxLifespan*][4] and
[*ModifyTerrain*][5] modules.



## Input: Condition and preparation of rasters<a name="inpras"></a>

The names of input raster files are defined in a proper file format (*.inp*), which can be changed directly from the GUI button "Modify raster input". The *.inp* files indicates where it requires single rasters only (`STRING`) or lists of rasters (min. two rasters, `LIST`). _The extension **.tif** is not required for in the raster names._\
The maximum number of rasters is unlimited, but it is recommended to use less than ten rasters to limit the calculation duration. The lifespans related to the hydraulic rasters are defined in the *.inp* file.
Modifications of [map extents](#inpmaps) can be made by clicking on the "Modify map extent" button.\
The [input file section](#inpfile) provides more information on setting up the input file.

## Input: Modify threshold values<a name="modthresh"></a>

The "Modify survival threshold values" button opens a spreadsheet (location: `RiverArchitect/Lifespan Design/.templates/thresholdvalues.xlsx`), where threshold values and survival identifiers can be modified:
![thresholds](https://github.com/sschwindt/RiverArchitect/raw/master/images/threshold_values_illu.png)

Any modification beyond the "INPUT"-highlighted cells may corrupt the results or cause errors and program crashes. Valid changes limit to the `thresholds` sheet, while the `.templates` sheet must not be modified.\
The "Topographic change: inverse relevance" threshold applies when the feature relevance refers to regions where the scour and fill rates below the specific threshold values are relevant. By default, features such as angular boulders (rocks) are relevant where the topographic change rate (scour or fill) exceeds the angular boulders (rocks) threshold value for
scour rate. However, features such as grading or side cavities, are relevant where the scour or fill rates do not exceed the threshold rates because these areas are presumably disconnected from the river. Thus, "Topographic change: inverse relevance" is `TRUE` for the grading, side cavity, and side channel features.\
The unit system (U.S. customary or SI metric) in the threshold values spreadsheet are independent of the GUI settings but they need to be coherent with the input raster files.

More on information on threshold values is provided in the [Features](#feat) section, which discusses the identifiers and threshold value of the sample case scenario (lower Yuba River in 2008).

## Input: Optional arguments

The checkbox "Include layout creation in raster analysis" provides the optional automated preparation of `.mxd` files for [mapping the results](#outmaps).\
The checkbox "Apply wildcard raster to spatially confine analysis" can be checked to use the `wild` raster for spatial limitation of the results. This application makes sense for example if the wildcard raster contains particular land parcels, where the owner wants to foster habitat enhancement.\
The checkbox "Apply habitat matching" provides the option of habitat matching to regions where the habitat suitability index is low (<0.4, see explanations in the [HabitatEvaluation][6] module.\
Switching between unit systems (U.S. customary or SI -- metric) is possible via the drop-down menu "Units"; please note that the unit system needs to be consistent with all input raster files.\
[Manning\'s *n*][manningsn] (in s/m<sup>1/3</sup>) is used in the [grain mobility analysis](#rocks) to determine shear velocity that acts on grains. The default value is 0.0473934 s/m<sup>1/3</sup> (the GUI only shows the first three decimal places), which corresponds to a global optimum in the sample case (gravel-cobble bed river). Even if the unit system is set to U.S. customary, Manning's *n* is defined in the GUI in SI -- metric units (an internal conversion factor of *k* = 1.49, i.e., *n* / *k* is automatically applied for U.S. customary unit settings). The logfiles (produced during the program execution) will state the applied Manning's *n* value if used.

## Run

Once all inputs are defined, click on "Run" and "Verify settings" to ensure the consistency of the chosen settings (the window will freeze for some seconds). After successful verification, the selected options change to green font.\
Three "Run" drop-down menu provides the following routines:

-   prepares lifespan and design rasters in the directory `Output/Rasters/condition/`

-   prepares `.mxd` layouts in the directory `Output/Mapping/condition/Layouts`;\
    by default the layout maker applies on the rasters stored in `Output/Rasters/condition/` but it also accepts other raster input directories as an optional argument when the module is used without GUI (see [Alternative Run options](#lfrun)).

-   prepares map assemblies (`pdf`s) in the directory `Output/Mapping/condition/`;\
    by default the maps are created based on the layouts stored in `Output/Mapping/condition/` but the method also accepts other layout input directories as an optional argument when the module is used without GUI (see [Alternative Run options](#lfrun)).

Either "Run" option causes a run confirmation window popping up and clicking "OK" calls the analysis, which will run in the background python window and it freezes the GUI windows. Running the Raster Maker takes 1 to 10 hours, depending on the feature set and habitat matching. The Layout Maker requires that rasters exist in the `Output/Rasters/condition/` directory. After the Layout creation, manual intervention is required to run [Map Maker](#outmaps).\
After the analysis, the GUI unfreezes and a red button will appear, which invites reading the logfiles with information, error and warning messages that occurred during the analysis.\
See the [Input](#input) section for more input settings.\
The directory `Output/Mapping/.ReferenceLayouts` is essential for the `class Mapper()` (see [mapping section](#inpmaps) for layout and pdf map generation).\

## Alternative run options<a name="lfrun"></a>

The three run options of the GUI call the following methods:

1.  Raster Maker calls for the preparation of rasters in the directory `Output/Rasters/condition/`

2.  Layout Maker calls for the preparation of `.mxd` layouts in the directory `Out put/Mapping/condition/Layouts`; this method applies to rasters stored in `Output/Rasters/con dition/` by default but it also accepts other raster input directories as an optional argument

3.  Map maker calls for the preparation of maps assembled in `pdf`s in the directory `Output/Mapping/condition/`; by default the layouts stored in `Output/Mapping/condition/` underlie the `pdf` creation but the method also accepts other layout input directories as an optional argument. *Please note that directories always need to be **absolute**; relative paths will result in errors.*

The alternative run options are relevant, e.g., for the batch processing of several conditions. Moreover, the alternatives enable running the Layout Maker or Map Maker in another folder than `Output/Rasters/condition/`. The first alternative is importing the module *LifespanDesign* in the ArcGIS Python **x64** interpreter as follows:

1.  Prepare input in `.../01_Conditions/condition/` folder

2.  Go to ArcGIS Python folder\
    Example: `C:/Python27/ArcGISx64XX.X`

3.  Launch `python.exe`

4.  Enter `import os`

5.  Navigate to the Script direction using the command `os.chdir("ScriptDirectory")`\
    Example: `os.chdir("D:/Python/ RiverArchitect /LifespanDesign/")`

6.  Import the module: `import feature_analysis as fa`

Once the module is imported three methods are available and their use is intended in the following order:

1.  `fa.raster_maker("condition", ∗args)` for raster (GeoTIFF) creation

2.  `fa.layout_maker("condition", ∗args)` for layout (`.mxd`) creation

3.  `fa.map_maker("condition", ∗args)` for map (`pdf`) creation

The following steps illustrate the application for creating rasters.

-   Basic execution: `fa.raster_maker("condition")`, for example: `fa.raster_maker("2008_rrr")`

-   The code is now running (this takes two to four hours) and it will prompt its activities.

-   Alternatively, the analysis can be limited to some features only (count 2 to 60 minutes per feature for input raster sizes of 5MB and 1GB, respectively). `fa.raster_maker("condition", ∗args)` accepts optional arguments that are `feature_list`, which enables the analysis of any feature listed in the [Features](#features) section, and , which calls the layout (`mxd`) creation. Some examples for particular applications:\
    -> Example 1: `fa.raster_maker("condition", ["Plantings"])` analyzes plantings only.\
    -> Example 2: `fa.raster_maker("condition", ["Plantings", "Boulders/rocks"], True)`analyses plantings and angular boulders     (rocks) only with an optional argument that activates the creation of layouts for plantings and angular boulders (rocks).\
    -> Example 3: `fa.raster_maker("2008_rrr")`analyses all available [features](#features).

-   The complete list of optional arguments of is as follows:\
    *Hint: Respecting the order of optional arguments is crucial to ensure proper application of the desired analysis options.*

    - `args[0] = feature_list` as above described.

    - `args[1] = mapping`, which can be `True` or `False` (default).

    - `args[2] = habitat_analysis`, which can be `True` or `False` (default) for activating or deactivating
        habitat delineation (limitation) of restoration features to zones with low habitat suitability (e.g., `cHSI` = 0.0 to 0.4).

    - `args[3] = habitat_radius` is a `float` number determining in what distance to low habitat suitability zones restoration features should be applied (default = 400.0 m or ft).

    - `args[4] = feature_list` is either `us` (default) or `si`.

    - `args[5] = feature_list`is either `True` or `False` (default).

The code creates a temp folder called `.cache` where it stores temp variables, databases, and rasters. Avoid accessing `.cache` while the code is running and ensure its (manual) deletion in the case that the code crashed.\

`fa.layout_maker("condition", ∗args)` creates layout files (`.mxd`) and it can be used as follows.

-   With prior creation of rasters (see above Example 2):\
    `fa.raster_maker("condition", ["Featurename"])`, `True` or `fa.raster_maker("condition", [], True)`; please note that `True` needs to be given at third place and the default is `False` (layout creation deactivated).

-   Creating layouts only (requires that rasters exist):\
    Option 1: `fa.layout_maker("condition")` uses the raster input folder `.../Output/Rasters/condition/` or\
    Option 2: `fa.layout_maker("condition", "D:/any/directory/")` uses an alternative raster input folder (must be an
    absolute path); ensure finishing the path with `/` or `\\`

`fa.map_maker("condition", ∗args)` for creating `pdf` map assemblies requires layout files `.mxd` prepared 
with either `fa.raster_maker("condition", ["Featurename"], True)` or `fa.layout_maker("condition", ∗args)`. After either method has created layout files `.mxd`, manual intervention is required because of an `arcpy` deficiency: called outside of *ArcMap Desktop*, `arcpy` works as a background process that cannot actively change layer symbology. The module has an own
`ServerStyle` file stored in `.../Output/Mapping/.ReferenceLayouts`, which defines the legend style. Currently *ArcGIS* can apply the styles of any `.ServerStyle` to the legend only but not to layers, even though the styles are contained in the file. For more information, follow the discussion on [GeoNet](https://community.esri.com/thread/210442-how-do-i-apply-arcpymappingupdatelayer-to-a-mapdocument-in-a-background-process).\
In the meanwhile, manual intervention is required as explained in the [Output section](#output). Also `fa.map_maker("condition", ∗args)` accepts an optional argument defining an alternative layout input path:

-   Option 1: `fa.map_maker("condition")` uses the layout input folder `.../Output/Mapping/condition/`

-   Option 2: `fa.map_maker("condition", "D:/anyother/directory/")` uses an alternative layout input folder (must be an
    absolute path); ensure finishing the path with `/` or `\\`

The second alternative is running the module as standalone script (`featureanalysis.py`) from the system command line:

1.  Launch terminal (Start -> type *cmd*)

2.  Navigate to the place where *ArcGIS* `python.exe` is stored:\
    For example: `C:\Python27\ArcGISx64XX.X\` and pay attention using the 64-bit version.\

3.  Run as script: `python.exe DriveLetter:\...\ LifespanDesign\ feature analysis "condition" ["Featurename"]` 

4.  The code asks for a condition, which needs to be typed case-sensitive and without any apostrophes:\
    For example: `Enter the condition (shape: >> XXXX (e.g., >> 2008))>> 2008`

5.  Next, the code asks for a , which is and optional argument (simply hitting enter will work, too); the feature list must be typed as list (in brackets): `Enter the condition (no mandatory; do not forget brackets − example: >> ["Featurename1", "Featurename2] >> ["Sidecavity", "Bermsetback"]`

6.  The code is now running - this takes time - and it will prompt when it finished.

Calling the module as `.py` script may cause in errors because of differences between path interpretation methods and it is limited to the creation of rasters only. Therefore, the fastest and most consistent way for using the `feature_analysis` module is to import it as above described.

## Output<a name="output"></a>

### Rasters

The output rasters are either of the types lifespan (`lfshortname`) or design (`dsshortname`) and they are created in
`.../Output/Rasters/condition/`. The usage of `shortname`s (see list in [Signposts][2]) is necessary because `arcpy` cannot
handle rasters with names longer than 13 characters when the GRID format is used (even though the standard raster type is GeoTIFF). The analysis automatically shortens too long raster names on the basis of shortnames and it creates the condition-output directory if it does not yet exist. Existing files in the `Output/Rasters/condition/` folder are overwritten (the code enforces overwriting and tries to delete any existing content  (i.e., ensure that the output folder does not contain any important files).

### Layouts and Maps<a name="outmaps"></a>

The module provides a half-automated routine for mapping the rasters in `pdf`s. Full automation is not possible because when `arcpy` is called outside of an *ArcMap-Desktop* application, it runs as a background process, which cannot transfer the symbology from any layer or feature to another layer or feature (see above comments in the [Run](#lfrun) section). The
following workflow can be used to obtain `pdf` maps of all rasters from `Output/Rasters/condition/`.

1.  Prepare layouts

    1.  GUI: Either check button before launching "Run: Raster Maker" or directly by clicking on "Run: Layout Maker" from the "Run" menu.

    2.  Alternative `python` console. Either use `fa.raster_maker(condition , 1)` or `fa.layout_maker(condition , 1)`:

        -   Calling the `raster_maker` with the optional argument "1"; for example, `fa.raster_maker("2008" , 1)` calls the function `fa.layout_maker` based on prepared layouts for lifespan and design maps.

        -   Directly call `fa.layout_maker("condition")` for creating layouts only.

        -   Directly call `fa.layout_maker("condition", "D:/any/directory")` for creating layouts from a directory that             differs from `Output/Rasters/condition/`.

2.  Python now prepares layout files (`.mxd`) in the folder `Output/Mapping/condition/Layouts/` corresponding to the raster
    names in `Output/Rasters/condition/`.

3.  Open each layout file (`lf_ ... .mxd` and `ds_ ... .mxd`) in     *ArcMap-Desktop* and use the following procedure to apply the symbology (see below illustration):

    1.  In the Table of Contents, double-click on the gray-scaled `temp` layer for accessing the *Properties* window.

    2.  Go to the *Symbology* tab and click on "Classified" (computing histograms is required, if queried). Click on the "Import\..." button (folder symbol in the top-right corner) and select `lf_sym` (for lifespan maps) or `ds_syms` (for design maps).\ *Hint: Some layouts contain on/off ("NoData+/1) values only. In these cases, "Unique Values" apply instead of "Classified".*

    3.  Click OK and the gray layer should adapt its colors.

    4.  Save and exit the `.mxd` file.
    
![adoptsym](https://github.com/sschwindt/RiverArchitect/raw/master/images/make_layouts.png)

4.  Run: Map Maker

    1.  GUI: Click on "Run" and "Run: Map Maker".

    2.  Alternative `python` console: type and run `fa.make_maps("condition")`, which produces a `pdf` catalog of each layout.

5.  Find the maps in the `Output/Rasters/condition/Layouts/` directory.


The module uses layouts that are placed in the directory `.../Output/Mapping/.ReferenceLayouts/`, which should not be changed
unless the `pdf` style requires adaptations. The map extents, scales and focus can be changed in the [`mapping.inp` file](#inpmaps).

### Interpretation

The success of features corresponds to their ecological sustainability and physical stability, which may positively correlate (i.e., high stability corresponds to high ecological sustainability). However, features such as gravel augmentation or grading have an inverse relationship between ecological sustainability and physical stability. For example, frequently mobile gravel injections create valuable habitat but are, by definition, unstable. In such cases, the lifespan maps need to be considered in the opposite way: Optimum areas for application correspond to regions with low lifespans (see more in [Schwindt et al. 2019][schwindt19]).

### Quit module and logfiles

The GUI can be closed via the `Close` dropdown menu if no background processes are going on (see terminal messages). The GUI flashes and rings a system bell when it completed a run task. If layout creation and/or mapping were successfully applied, the target folder automatically opens. After execution of either run task, the GUI disables functionalities, which would overwrite the results and it changes button functionality to open logfiles and quit the program. Logfiles are stored in the `RiverArchitect/LifespanDesign/` folder with names `logfile.log` (Raster Maker) and `mapper.log` (Layout/Map_Maker). Logfiles from the previous runs are overwritten.

# Parameter hypothesis<a name="par"></a>

Combinations of recurring parameters determine the lifespans of features. The code analyses the following parameters, where the application order (hierarchy) differs from the alphabetic order for reasons of map integrity (see coding conventions in
the [Signposts][2]).

-   `chsi` composite Habitat Suitability Index (dimensionless value between 0 and 1)

-   `d2w` is the surface depth to the groundwater table (length units)

-   `det` is the detrended DEM (length units)

-   `Dcr` are mobile or stable grain sizes that are entrained by (non-frequent) discharges that occur according to a defined return period (see [angular boulders](#rocks))

-   `fill` corresponds to annual sediment deposition rates (length units; see also [Wyrick and Pasternack 2016][wyrick16])

-   `Fr` is the Froude number (dimensionless hydraulic variable) corresponding to `u`/(`h` *g*), where *g* denotes gravity acceleration 

-   `h` is the flow depth (length units)

-   `mu` are the morphological units (strings; see also [Wyrick and Pasternack 2014][wyrick14])

-   `Se` is the energy slope (dimensionless hydraulic vraible; cf. [angular boulders](#rocks) and [side channels](#sidechnl))

-   `scour` corresponds to annual erosion rates (length units, see also[Wyrick and Pasternack 2016][wyrick16])

-   `sidech` delineation of priority regions for side channels ([Van Denderen et al. 2017][vandenderen17])

-   `taux` (or *\tau<sub>\*</sub>*) is the dimensionless bed shear stress and its critical value *\tau<sub>\*, cr</sub>* (--)

-   `tcd` combines `scour` and `fill` analysis

-   `u` is the flow velocity (length per time: fps or m/s)

-   `wild` wildcard parameter that can only take on/off values (noData, 0 or 1)

The code uses the `mu` raster to identify feature-adequate morphological units that are stored a `feature.mu_good` list and feature-inadequate units that are stored in a `feature.mu_bad` list. Thus, two approaches are possible: an inclusive approach that limits relevant areas using the `feature.mu_good` list and an exclusive approach that excludes non-relevant areas using the `feature.mu_bad` list. The following morphological units are considered [Wyrick and Pasternack 2014][wyrick14]:\

|Morphological Units |  |
|:-------------------|:-|
|agriplain|bank|
|bedrock|chute|
|cutbank|fast glide|
|flood runner|floodplain|
|high floodplain|hillside|
|island high floodplain|island-floodplain|
|lateral bar|levee|
|medial bar|mining pit|
|point bar|pond|
|pool|riffle|
|riffle transition|run|
|slackwater|slow glide|
|spur dike|swale|
|tailings|terrace|
|tributary channel|tributary delta|
|in-channel bar (all within-bankfull bars)	||


# Feature hypothesis<a name="feat"></a>

The *River Architect* package applies the following hypothesis to habitat enhancement features referring to a sample case at the lower Yuba River in its 2008 condition. For the topographic change, scour and fill rates are considered over a six-year observation period (2008 to 2014, see [Weber and Pasternack 2017][weber17]). The base case stores the below stated threshold
parameters in `RiverArchitect/LifespanDesign/.templates/thresholdvalues.xlsx`.

## Backwater<a name="backwtr"></a>

The creation of artificial backwaters and swales, or more generally calm water zones, makes sense where the stream power is low and the observed topographic changes are small. The following parameters identify relevant areas for backwater creation:

-   `u` with a threshold of 0.1 fps (0.03 m/s).

-   `mobile_grains` with frequency threshold of 4.7 years (in the sample case) and *\tau<sub>\*,cr</sub>* threshold of 0.047.

-   `tcd` with scour and fill thresholds of *>= 0.1 ft\*6 years* (in the sample case).

-   `mu` using the inclusive method with `mu_good = ["agriplain", "backswamp", "mining pit", "pond", "pool", "slackwater", "swale"].`

## Bioengineering<a name="bioeng"></a>

Areas with a 1.0-year lifespan require bioengineering features that are independent of the depth to the groundwater table because plantings likely will not have sufficient water to survive. Such features typically imply the placement of angular boulders (see [angular boulders](#rocks)).

In the context of river engineering, soil-bioengineering applies living materials (plants) to stabilize terrain and enhance habitat. Alas, dry conditions in arid and semi-arid (Mediterranean) climate zones limits the possibilities of application. The *LifespanDesign* module maps potential bioengineering areas, as a function of:

-   `d2w` the maximum depth to groundwater distance indicates where vegetation plantings-based bioengineering applies.

-   `dem` is used to compute the percentwise terrain slope `S0`, where modified terrain with slopes of more than a certain percentage is considered to require reinforcement (set `S0` threshold in `RiverArchitect/Lifespan Design/.templates/thresholdvalues.xlsx`, see [threshold modification section](#modthresh))

The lifespan maps of bioengineering features can take three values:

-   `20.0` years (or maximum value as defined in the [input definitions file](#inpras), if the terrain slope is greater than
    defined in the thresholds workbook and the depth to groundwater is lower than defined in the [thresholds workbook](#modthresh);

-   `1.0` year, if the terrain slope is greater than defined in the thresholds workbook and the depth to groundwater is greater than defined in the thresholds workbook;

-   `NoData`, if the terrain slope is lower than defined in the thresholds workbook.

## Berm Setback / Widen<a name="berms"></a>

Berms are artificial lateral confinements that are represented by man-made bars and dikes. Also, levees represent a lateral confinement but their flood protection-function should not be deleted, and therefore, levees are not considered for setback action. The code replaces the keyword "Bermsetback" with "Widen" because the removal of lateral confinements represents a river widening.

-   `mu` using the inclusive method with `mu_good = [”bank”, ” floodplain ”, ”high floodplain”, ”island floodplain ”, ”island high floodplain ”, ” lateral bar”, ”levee”, ”spur dike”, ”terrace”]`.

-   `det` detrended DEM with a lower limit of 17 ft (5.18 m) and an upper limit of 25 ft (7.62 m).

The complete detrended DEM range of the morphological unit covers values between -1.24 ft (0.38 m) to 29.5 ft (9.0 m) and the morphological unit covers `det`-values between 1.9 ft (0.58 m) to 25.9 ft (7.89 m) in the sample case. The other morphological units are in similar ranges. However, the detrended DEM limits the application of berm setback and widening to economically reasonable extents. The `det` limits in the code refer to empiric values.

## Streamwood and Engineered Log Jams<a name="elj"></a>

Lifespan maps and design maps are created for streamwood placement and engineered log jams (ELJs), where the following parameters apply:

**Lifespan Maps**

-   `h` with mobility threshold of 1.7 multiplied with the log diameter of 2 ft (0.6 m) (see details in [Lange and Bezzola 2006][lange06].

-   `Fr` with a threshold of 1 (critical flow conditions).

-   `mu` excluding tributary sections (see below descriptions).

**Design maps**

-   `h` is used to computed the minimum required log diameter to avoid
    motion for a 20-years flood.

Regarding morphological units, riffle-pool and plane bed morphologies are favorable for streamwood placement, where side channel and tributary systems are not convenient for wood placement. Streamwood inclusive list is defined as\
`mu_good = [”riffle”, ”riffle transition ”, ”pool”, ” floodplain ”, ”island floodplain ”, ” lateral bar”, ”medial bar”, "run"]`\
and the exclusive list is defined as\
`mu_bad = [”tributary channel”, ” tributary delta”]`.\
For streamwood, the exclusive approach based on `mu_bad` applies (see [parameters](#par)).\
The design maps for the minimum required log diameter *D_w* result from [Ruiz-Villanueva et al. (2016)][ruiz16b]'s interpolation curve as a function of the flow depth. The module applies on the single-thread formula because it returns larger values for the log diameter than the multi-thread formula when the probability of motion is set to zero: `Dw` = 0.32 / 0.18 *\** `h`. The output map limits to regions where `Dw` is smaller than 300 in (7.6 m).

## Fine sediment<a name="finesed"></a>

Artificially introduced fine sediment facilitates root growth of new plantings but the flow may easily entrain artificially placed fine sediment. Moreover, spontaneous percolation of fine sediment into the voids of the coarser existing sediment may occur. Therefore, plantings-specific parameters apply to the introduction of fine sediment, as well as filter criteria. The analysis considers fine sediment with a maximum grain diameter of 0.08 in (2 mm sand). The module uses the following raster criteria:

 **Lifespan Maps**

-   `taux` with a threshold of *\tau<sub>\*,cr</sub></sub>* = 0.030.

-   `Dcf` is the maximum admissible size of fine sediment including the (*D<sub>max, fine</sub> < \* 0.08 in \[ or 2 mm\]) that results from [grain mobility](#rocks).

-   `tcd` with the scour threshold of White Alder (largest for plantings) of 1 ft (0.308 m) multiplied with 6 years (sample case) and the fill threshold of Cottonwood (highest for plantings) of 0.8*\**0.2*\**7 ft \[2.13 m\]*\**6 years (in the sample case)

-   `d2w` with a lower limit of 1 ft and an upper limit of 10 ft (3.1 m) corresponding to plantings limits.

**Design Maps**

-   `filter` criteria resulting in a design map according to the [USACE (2000)][usace00]:\
    *D<sub>15, fine</sub> > D<sub>15, coarse</sub>* / 20;\
    *D<sub>85, fine</sub> > D<sub>15, coarse</sub>* / 5;\
    *D<sub>max, fine</sub>* must be finer than sand (i.e., *<* 0.08 in (2 mm)), to satisfy its "fine" character.

The topographic change and depth to water table thresholds correspond to the largest values that any plantings type (cf.
[Vegetation Plantings](#plants)) supports because only these areas are of interest for the incorporation of fine sediment in soils.

## Grading<a name="grading"></a>

Grading aims at the reconnection of high floodplains and isolated islands by means of floodplain terracing and bar lowering. Grading is from an interest in areas where potential plantings cannot reach the groundwater table or where even high discharges cannot rework the channel. Low dimensionless shear stress, infrequent grain mobilization or low scour rates indicate relevant sites. The following parameter Rasters and hypothesis apply to lifespan maps for grading measures (no design maps).

-   `mobile_grains` with frequency threshold of 12.7 years (in the sample case) and *\tau<sub>\*,cr</sub>* threshold of 0.047.

-   `taux` with mobility threshold of *\tau<sub>\*,cr</sub>* equal to 0.047.

-   `scour` with a threshold value of 0.1 ft (0.03 m) multiplied with 6 years (in the sample case) and the `inverse` argument (i.e., areas of interest correspond to regions where the scour threshold is not exceeded).

-   `d2w` with a lower limit of 7 ft (2.13 m) and an upper limit of 10 ft (3.08 m) according to the sample case.

Further aspects may be considered in addition to the implemented parameters:

-   Depth to groundwater\
 	Enable new [Vegetation Plantings](#plants) in Mediterranean climates to achieve depths to groundwater between 7 (2.13 m) and 10 ft (3.05 m).

-   Morphological Units\
    Currently not applied in the sample case, but can be optionally enabled.

## Plantings<a name="plants"></a>

The survival analysis of plantings assumes a general cutting length of min. 7 ft (2.13 m), where approximately 80 *\%* of the cuttings are planted in the ground and 20 *\%* protrude above the ground. The lifespan maps for plantings vary among four indigenous species, which have previously been determined to be relevant for habitat enhancement at lower Yuba River. No design maps are created because the lifespan maps already contain all relevant information.

-   Box Elder\
    Parameters as used in the sample case (extracted from [Friedman and Auble 1999][friedman99] and [Kui and Stella 2016][kui16a]): `h` (exclude all
    submerged regions for more than 1'000 cfs), `taux` (threshold of 0.047) and `d2w` (lower threshold is 3 ft (1 m) and upper threshold is 6 ft (2 m));\
    The maximum submergence duration supported by Box Elder cuttings is 85 days per year. The *LifespanDesign* module uses the  the discharge that is exceeded during 85 days per year to limit Box Elder plantings to regions that are not inundated at that discharge ()85-days submergence criterion).

-   Cottonwood\
    Parameters as used in the sample case (extracted from [Stromberg et al. 1993][stromberg93]; [Polzin and Rood 2006][polzin06]; [Wilcox and Shafroth 2013][wilcox13]; [Bywater-Reyes 2015][bywater15]; [Kui and Stella][kui16a]): `hyd` (*h >=* 1.5*\**0.2*\**7 ft \[2.13 m\] and *u >=* 3.0 fps), `tcd` (scour*>=* 0.1*\**0.8*\**7 ft \[2.13 m\] *\**6 years and fill *>=* 0.8*\**0.2*\**7 ft*\**6 years) and `d2w` (lower threshold is 5 ft and upper threshold is 10 ft);\
    Uses thresholds for combined hydraulics analysis (velocity and depth), scour and fill (tcd) and depth to water table. Given the minimum cutting length of 7 ft (2.13 m), cottonwood plantings have a of 0.1*\**0.8*\**7 ft*\**6 years (2008 to 2014) and a of 0.8*\**0.2*\**7 ft*\**6 years (in the sample case).

-   White Alder\
    Parameters: `taux` (threshold of 0.047), `scour` *>=* 1 ft*\**6 years in the sample case (extracted from [Jablkowski et al. 2017][jablkowski17]) and `d2w` (lower threshold is 1 ft (0.3 m) and upper threshold is 5 ft (1.5 m));\
    In addition to the scour maps, potential scour resulting from a grain mobility frequency analysis provide information on the lifespans of White Alder plantings. is 1 ft*\**6 years (in the sample case).

-   Willow\
    Parameters as used in the sample case ([Stromberg et al. 1993][stromberg93]; [Pasquale et al. 2011, 2012, 2014][pasquale14]): `h` (*h >=* 0.7 ft + 0.2*\**7 ft (2.15 m)), `taux` (threshold of 0.1), `scour` (*>=* 0.1*\**0.8*\**7 ft*\**6 years) and `d2w` (lower threshold is 3 ft (0.3 m) and upper threshold is 5 ft (1.5 m));\
    Willow cuttings have a maximum submergence survival that defines the as 0.7 ft + 0.2*\**7 ft and maximum scour survival of  0.1*\**0.8*\**7 ft*\**6 years (in the sample case).


## Angular boulders (rocks) and grain mobility<a name="rocks"></a>

The punctual placing of boulders and comprehensive rock cover is referred to as "angular boulders" for stabilizing banks or erosion-prone surfaces (e.g., [Maynord and Neill 2008][maynord08]). The mobility of the present terrain refers to the present grain size and indicates the necessity of boulder placement on the basis of lifespan maps. The required minimum diameter for boulders or mobile grains results from the spatial evaluation of *D<sub>cr</sub>* on mobile grain design maps, where the following parameters apply:

 **Lifespan Maps**

-   `taux` with mobility threshold of *\tau<sub>\*,cr</sub>* equal to 0.047.

-   `scour` with a threshold value of 1 ft (0.3 m) multiplied with 6 years (in the sample case).

**Design Maps**

-   `stable_grains` for design maps (see below formulae), with a frequency threshold of 20.0 years (sample case) and *\tau<sub>\*,cr</sub>* threshold of     0.047.

The minimum required grain sizes are determined in a two-way analysis (i.e., two minimum angular boulders (rocks) size maps are produced based on the highest discharge where hydraulic data is available):

1.  `ds_rocks_Dcr` is a derivative of the Gauckler-Manning-Strickler formula using [Manning\'s *n*][manningsn]:\
    *D<sub>cr</sub>* =  *SF* *\* u<sup>2</sup> \* n<sup>2</sup>* / *\[(s - 1) \* h<sup>1/3</sup> \* \tau<sub>\*,cr</sub> \]*

2.  `ds_rocks_Dcr` is a derivative of the Chézy formula using the energy slope:\
    *D<sub>cr</sub>* = *SF* *\* h \* S<sub>e</sub>* / *\[(s - 1) \* \tau<sub>\*,cr</sub> ]*

where:

- *D<sub>cr</sub>* is the minimum required angular boulders (rocks) size (in inches or m);

- *h* is the flow depth (pixel-wise, in ft);

- *n* is [Manning\'s *n*][manningsn] can be changed in the GUI (in s/ft<sup>1/3</sup> or s/m<sup>1/3</sup> -- an internal conversion factor of k = 1.49 applies in the case of the US customary system);

- *s* is the dimensionless relative grain density (ratio of sediment and water density, equal to 2.68);

- *S<sub>e</sub>* is the energy slope (derived from 's "Slope" function, dimensionless);

- *SF* is a safety factor equal to 1.3 (dimensionless);

- *u* is the flow velocity (pixel-wise, in fps or m/s);

- *\tau<sub>\*,cr</sub>* is the threshold value of dimensionless bed shear stress for incipient grain motion, equal to 0.047.

The energy slope maps result from computing the theoretic energy height maps as `ras_energy` = `dem.raster` + `h.raster` + `u.raster`<sup>2</sup>/(2 *g*), where *g* denotes gravitational acceleration and the hydraulic rasters correspond to the highest modeled discharge.

## Sediment replenishment / gravel augmentation<a name="gravel"></a>

Large dams tend to retain the nearby-totality of the catchment sediment supply. The missing sediment causes channel incision and the morphological depletion of rivers in the long term. Regular artificial gravel injections can antagonize this artificial sediment scarcity (e.g., [Pasternack et al. 2010][pasternack10a]). Other authors ([Gaeuman 2008][gaeuman08] and [Ock et al. 2013][ock13]) distinguish replenishment techniques inside and outside of the main channel. According to this differentiation, two types of gravel augmentation are considered in the *LifespanDesign* module:

1.  Gravel stockpiles on the floodplain and river banks; and

2.  Gravel injections or stockpiles directly in the main channel.

Gravel deposits on floodplains should be erodible by frequent floods, i.e., stockpiles make sense where only larger floods entrain grains. In contrast, gravel injections in the main channel aim at the immediate creation of spawning habitat that should not wash out with the next minor flood event. However, gravel injections with low longevity in the main channel can also serve for an urgent equilibrium of river sediment budget. Therefore, the lifespan maps for gravel replenishment require
two different interpretations inside and outside of the main channel: High lifespans are desirable in the main channel for immediate habitat creation and low lifespans are desirable for equilibrating the sediment budget.

-   In-channel gravel injections

     **Lifespan Maps**

    -   `mobile_grains` analysis with a minimum frequency of 1.0 year and *\tau<sub>\*,cr</sub>* threshold of 0.047 (see [grain mobility formulae](#rocks)).

    -   `mu` uses the inclusive method with `mu_good = [”chute”, ”fast glide”, ”flood runner”, ”bedrock”, ”lateral bar”, ”medial bar”, ”pool”, ”riffle”, ”riffle transition”, ”run”, ”slackwater”, ”slow glide”, ”swale”, ” tailings”]`

    **Design Maps**

    -   `stable_grains` for design maps (see grain mobility formulae in the [angular boulders](#rocks) section), with of 1.0 years and *\tau<sub>\*,cr</sub>*--threshold of 0.047.

-   Floodplain / overbank gravel stockpiles

     **Lifespan Maps**

    -   `mobile_grains` analysis with a minimum frequency of 1.0 year and *\tau<sub>\*,cr</sub>* threshold of 0.047 (see grain mobility formulae in the [angular boulders](#rocks) section).

    -   `scour` with a threshold value of 1 ft (0.3 m) per year.

    -   `mu` uses the inclusive method with `mu_good = [”agriplain”, ”backswamp”, ”bank”, ”cutbank”, ”flood runner”, ”floodplain”, ”high floodplain”, ” hillside”, ”island high floodplain”, ”island floodplain”, ”lateral bar”, ”levee”, ”medial bar”, ”mining pit”, ”point bar”, ”pond”, ”spur dike”, ”tailings ”, ”terrace”]`

    **Design Maps**

    -   `stable_grains` for design maps (see grain mobility formulae in the [angular boulders](#rocks) section), with of 1.0 years and *\tau<sub>\*,cr</sub>*--threshold of 0.047.

## Side cavities<a name="sidecav"></a>

From a parametric point of view, side cavities make sense at channel banks to create preservable habitat and/or endorse protection to prevent bank collapses. In the latter case, groin cavities are an adequate protection measure that can additionally improve habitat conditions. The code analyses relevant sites based on the morphological units and important scour rates at banks. It excludes fill zones where artificial side cavities are prone to sedimentation making the measure ecologically inefficient.

-   `tcd` with a fill threshold value of 1 ft (0.3 m) multiplied with 6 years (in the sample case) and a scour threshold of 100 ft (30.5 m) leads to the exclusion of fill-prone sites.

-   `mu` using the inclusive method with `mu_good = [”bank”, ”cutbank”, ”lateral bar”, ”spur dike”, ”tailings”]`.

 
## Side channels / anabranches<a name="sidechnl"></a>

Any discrete parameters exist for assessing design or lifespan maps for side channels, anabranches, anastomosed or multithread channels. The identification of splays and bank rigidity requires manual and visual proof.\
An initial decision support on the basis of design maps was contemplated by comparing the minimum energy slope *S<sub>e,min</sub>* with the terrain slope*S<sub>0</sub>*. In the 1D-theory, the minimum energy slope results from the
*H*-*h* diagram ([Glenn 2015][glenn15]), based on the assumption that the minimum energy per unit force and pixel *H<sub>min</sub>* corresponds to the Froude number *Fr* = 1 with the critical flow velocity *u<sub>c</sub>* and flow
depth *h<sub>c</sub>*. The pixel unitary discharge results from *q* = *u \* h*, where *u* and *h* are pixel values from the `u` and `h` rasters. Thus, the following system of equations can be used:

  *Fr = 1 <-> 1 = u<sub>c</sub> / (g \* h<sub>c</sub>)<sup>0.5</sup> <-> u<sub>c</sub> = (g \* h<sub>c</sub>)<sup>0.5</sup>*\

  *h<sub>c</sub> = (q<sup>2</sup> / g)<sup>1/3</sup>*\

  *q = u\*h*\

*-> H<sub>min</sub> = h<sub>c</sub> + u<sub>c</sub><sup>2</sup> / (2g) = 1.5\*(q<sup>2</sup> / g)<sup>1/3</sup>*\


Thus, the available discharges and related flow velocity `u` / depth `h` rasters could be used for the following calculation (python script sample):\

```python
S0 = Slope(dem.raster, "PERCENT_RISE", 1.0))/100
for h.ras in h.rasters and u.ras in u.rasters:
          # compute energetic level
          energy_level[discharge] = dem.raster + 1.5 * Power(Square(h.ras[discharge] * u.ras[discharge]) / g, 1/3)})
          # compute energy slope Se,min
          Se[discharge] = Slope(energy_level[discharge], "PERCENT_RISE", 1.0))/100
          # result = compare Se and S0 (Se / S0)
          Se_S0[discharge] = Se[discharge] / S0)})

```

This sample function uses `arcpy.sa`'s `Slope` function with the arguments `PERCENTRISE` for obtaining percent values instead of degrees and `zFactor` = 1.0 because the x-y-grid units are the same as in z-direction. `g` denotes gravity acceleration (SI metric: 9.81 m/s<sup>2</sup> or U.S. customary: 32.2 ft/s*<sup>2</sup>*).\
However, the underlying 2D numerical model uses the critical flow depth as an iteration criterion for stability, which causes that *S<sub>e,min</sub>* approximately equals *S<sub>0</sub>*. Thus, the *S<sub>e,min</sub>* / *S<sub>0</sub>* ratio is approximately unity and not meaningful. Otherwise, the ratio *S<sub>e,min</sub>* / *S<sub>0</sub>* indicates pixels with excess energy (*S<sub>e,min</sub>* / *S <sub>0</sub> >* 1) allegedly cause erosion. Pixels with energy shortage  (*S<sub>e,min</sub>* / *S <sub>0</sub> <* 1) allegedly result in sediment deposition. Minor topographic change would be expected where the *S<sub>e,min</sub>* / *S <sub>0</sub>*-ratio is close to unity.\
Unless this problem is not solved, the package indicates the adequacy of side channel construction on lifespan maps using the following criteria:

-   `fill` the fill rate does not exceed the threshold value defined in the [thresholds spreadsheet](#modthresh)

-   `taux` the critical dimensionless bed shear stress should be smaller than in the threshold values defined in the [thresholds workbook](#modthresh)

-   `sidech` needs to be a manually created *GeoTIFF* (or GRID) raster in the `01_Conditions/condition/` directory. The delineation is typically made in a shape file, which is then converted into a raster file. The delineation criteria are [Van Denderen et al. 2017][vandenderen17]:

    -   Side channel intakes are situated at the outer bank, downstream of outer bends or at the inner bank, inside mild inner bends;

    -   A side channel should be longer than the main channel to avoid cutting off the main channel;

    -   Structures should be placed in the side channel to control the flow re-partitioning and to avoid flow separation in the main channel.



# Input definition files<a name="inp"></a>

## Raster data <a name="inpfile"></a>


The file `input_definitions.inp` is stored on the directory `/.templates/`. `input_definitions.inp` contains information about lifespan duration and raster names, which link to Rasters containing spatial information as described in the [Parameters](#par) section. The order of definitions and lines must not be changed to ensure the proper functioning of the module. Enter or change information in the corresponding lines, only between the "=" and the "*\#*" signs (the input routines uses these signs as start and end identifiers for relevant information). The following definitions apply line by line:\

|Line No.| [Par.](#par) | Description|
|:-------|:-------------|:-----------|
| Lines 1-3 | None |Do not change|
| Line  4 | Return periods | Comma-separated list of flood discharge return periods corresponding to the hydraulic rasters; i.e., the first entry after ``='' corresponds to the return period of the first velocity and flow depth raster (Lines 11 and 12, respectively)|
| Lines 5-7 | None |Do not change|
| Line  8 | CHSI | One raster name of spatial composite Habitat Suitability Indexes |
| Line  9 | DoD  | Comma-separated list of two (first = scour, second = fill) DEM of Differences rasters; if one raster is missing, replace it by double quotation marks, for example scour is missing: `... = "", dodFill # ...`|
| Line 10 | det  | One raster name defining the detrended DEM raster|
| Line 11 | u	| Comma-separated list defining flow velocity rasters corresponding to discharge return periods (Line4); replace missing rasters by double quotation marks, for example, when `u` rasters of a return period list of five entries are not available for entries 2 and 4, `... = u001k, "", u003k, "", u005k # ...`. However, ensure that at least two `u` rasters are defined. The `00xk` identifier relates to the underlying discharge in thousand cfs or m<sup>3</sup>/s. Smaller discharges are written without `k`. For example, a velocity raster related to a discharge of 110423 cfs (or m<sup>3</sup>/s) is named `u110k`, and a velocity raster related to a discharge of 544.4 cfs (or m<sup>3</sup>/s) is named `u544`.|
| Line 12 | h	| Comma-separated list defining flow depth rasters corresponding to discharge return periods (Line 4); replace missing rasters by double quotation marks, for example, when `h` rasters of a return period list of six entries are not available for entries 2, 3 and 5, type `... = h001k, "", "", h004k, "", h006k # ...`. Ensure that at least two `h` rasters are defined. The `00xk` identifier relates to the underlying discharge in thousand cfs or m<sup>3</sup>/s. Smaller discharges are written without `u`. For example, a flow depth raster related to a discharge of 110423 cfs (or m<sup>3</sup>/s) is named `h110k`, and a flow depth raster related to a discharge of 544.4 cfs (or m<sup>3</sup>/s) is named `h544`.|
| Line 13 | Grains| One raster name defining the raster containing mean grain diameters (pay attention on raster units: use feet for U.S. customary and m for S.I.)|
| Line 14 | mu  | One raster name de| Lineating morphological units according to the definitions in Sec. \ref{sec:par}|
| Line 15 | d2w | One raster name defining the depth to groundwater table|
| Line 16 | DEM | One raster name defining the digital elevation model|
| Line 17 | sidech | One raster name de| Lineating appropriate sites for side channels|
| Line 18 | wild | One raster name for the spatial confinement of the feature analysis of 0/nodata (= off) and 1 (= on) values for any purpose (wildcard raster)|

The module produces results based on the available information only, where any raster name can be substituted with double quotation marks. However, this lack of information reduces the accuracy of final lifespan and design maps. No maps are produced for a feature where the information is insufficient for the analysis. The required information for every feature corresponds to the definitions in the input file.

## Mapping<a name="inmaps"></a>

The file `mapping.inp` defines map center points, extents (*dx* and *dy* in ft or m) and scales (scale has no effect currently). `mapping.inp` is stored on the directory `/.templates/` and directly accessible from the code directory via the link `MapLayouts.lnk`.\
The extent of the map determines the map scale, where the corresponding *dx* and *dy* values define the map width and height in ft or m, respectively. The layout templates (`.mxd` in the directory `.../Output/Mapping/.Reference Layouts/` define the paper size, which is by default "ANSI E landscape" (width = 44 inches, height = 34 inches).\
The map focus is defined page-wise in `mapping.inp` from Line 8 onward. Existing pages can be removed by simply deleting the line. Additional pages can be added by inserting or appending a new line below Line 8, which needs to begin with the keyword "`Page`" and *x* and *y* need to be stated in brackets, separated by a comma without any white space ().\
Good practice for changing the map layouts starts with opening the `find_center_points.mxd` layout from `.../Output/Mapping/.ReferenceLayouts/`. Zoom to new focus point using, for example, *ArcGIS* `Go To XY` function from the `Tools` toolbar or freehand to any convenient extent. Use *ArcGIS* `Info` cursor and click in the center of the reticule to obtain the current center point. Write new center point coordinates for the desired page number in `mapping.inp`.\
For retrieving the extent, in *ArcGIS* Desktop, go to the `View` menu, click on `Data Frame Properties...` and go to the `Data Frame` tab. In the `Extent` box, click on the scroll-down menu and choose `Fixed Extent`. Subtracting the `Right` value from the `Left` value defines *dx* (Line 3 in `mapping.inp`) and subtracting the `Top` value from the `Bottom` value defines *dy* (Line 4 in `mapping.inp`).\
The function uses these definitions for zooming to each point defined below Line 8 in `mapping.inp`, cropping the map to the defined extents and exporting each page to a `PDF` map bundle containing as many pages as there are defined in `mapping.inp`.\
The program uses the reference coordinate system and projection defined in the layout templates (`.mxd`) (i.e., coordinate definitions in `mapping.inp` and `.mxd` files need to refer to the same coordinate system and projection).

# Code extension and modification<a name="code"></a>

The code can be extended with new parameters (e.g., direct shear stress output from the numerical model), new analyses (e.g., a new shear stress law), and features (e.g., another plant species or block ramps).

## Conventions

The rasters creation results from and functions that are stored in `cLifespanDesignAnalysis.py`. functions create rasters with lifespan data (0 to 20 years in the sample case) and functions create rasters with design parameters such as the required stables grain size of angular boulders (rocks).\
Class names start with an upper case letter and do not contain any special characters, also excluding dash or underscore signs. Instantiations of classes are all lower case letters. Features, Parameters and Analysis classes are stored in separate files called `cFeatureLifespan.py`, `cParameters.py` and `cLifespanDesignAnalysis.py`, respectively. In addition, Feature classes may inherit subfeature classes from files names `cSubfeature.py`, for example `cPlants.py`.\
Function names consist of lower case letters only and the underscore sign "\_" separates words.\
All class names, variable names and function names are in alphabetic order (a = up, z = down), except the s, which determine the run hierarchy (see [Signposts][2] pages).

## Order of analysis and temp (.cache) raster names<a name="order"></a>

The best position of restoration features and their lifespans depend on multiple parameters in most cases. The output rasters (lifespan maps) are computed in by batch-processing every parameter (i.e., one parameter map is processed after another). This batch processing strictly follows the below-listed hierarchy:

1.  Flow depth rasters (dimensional) starting with the lowest discharge to the highest discharge\
    Internal raster name: `ras_hXXXk`

2.  Flow velocity rasters (dimensional) starting with the lowest discharge to the highest discharge\
    Internal raster name: `ras_uXXXk`

3.  Hydraulic rasters (dimensionless)\
    Internal raster name: `ras_taux` (dimensionless bed shear stress) or `ras_Fr` (Froude number); if needed: the hierarchy among the dimensionless hydraulic numbers is not important

4.  Mobile bed, fine sediment and stable grain size raster analysis\
    Internal raster name: `ras_Dcr` (mobile or stable grain size)

5.  Topographic change rasters\
    Internal raster names: `ras_fill` (fill raster only), `ras_scour` (scour only) or `ras_tcd` (combined fill and scour)

6.  Detrended DEM raster analysis\
    Internal raster name: `ras_det` (relevant, e.g., for berm setback)

7.  Morphological Unit rasters\
    Internal raster name: `ras_mu`

8.  Side channel delineation\
    Internal raster name: `ras_sch`

9.  Depth to water table\
    Internal raster name: `ras_d2w` (relevant, e.g., for plantings and terrain grading)

The dimensional hydraulic maps need to be invoked before any other analysis is performed because the *u* and *h* maps are the only ones that entirely cover the area of interest, without "`noData`" pixels.\
Every `feature` has a `feature.parameter_list` attribute containing a list of parameters that determine the feature lifespan and applicability space. The parameters are ordered in the `feature.parameter_list` according to the hierarchy. Once the last element of `feature.parameter_list` is processed and stored in the cache folder, the code exits the loop and copies the last `ras_parameter` to the `Output/Rasters/condition/` folder. This copy is renamed `lfshortname`, where the usage of shortnames (see list in the [Signposts][2] pages) is necessary because `arcpy` cannot save or copy raster with names exceeding 13 characters when GRID rasters are used.

## Add parameters<a name="addpar"></a>

The currently implemented parameters are listed in Sec. [3](#par){reference-type="ref" reference="sec:par"</sub>. New
parameters require new input rasters in addition to the list in the [Signposts][2] pages. The rasters need to be saved in the folder `01_Conditions/condition/` using the *GeoTIFF* (or *Esri GRID*) format. Other raster formats will result in errors when the code attempts to save the final rasters. The template for creating a new parameter class is shown in the box. Use the following workflow to implement a new parameter in the code:

1.  Create *GeoTIFF* parameter rasters in the folder `01_Conditions/condition/`.

2.  Add a new parameter class in the file `cParameters.py` (cf. below explanations).

3.  Add a new function called `analyse_parameter` to the `ArcPyAnalysis` class in the file (see the [add-analysis](#addana) section ) or change existing analysis for using the new parameter.

**Add new parameter class to `cParameters.py`**
  - Replace `EXPRESSIONS` as indicated
  - Write function in alphabetic order in `cParameters.py`; e.g., the class `Mypar` should be placed below the existing classes `GrainSizes` and `WaterTable`
  - Coding convention: the class name begins with a Capital letter (use CamelCase), where an instance of the class would begin with a small letter

```python
class PARAMETERNAME():
  def __init__(self, condition):
    self.condition=condition  # [str] planning situation, .e.g., "2008"
    self.raster_path='YOUR PATH/01_Conditions/'
    self.raster_names=['RASTER1', 'RASTER2', ..., 'RASTERi', ..., 'RASTERn']
    self.RAS1=arcpy.Raster(self.raster_path+self.condition+'/'+self.raster_names[0])
    self.RAS2=arcpy.Raster(self.raster_path+self.condition+'/'+self.raster_names[1])
    ...
    self.RASi=arcpy.Raster(self.raster_path+self.condition+'/'+self.raster_names[i-1])
    ...
    self.RASn=arcpy.Raster(self.raster_path+self.condition+'/'+self.raster_names[n-1])
```

 
## Add analysis<a name="addana"></a>

The analysis routines are differentiated between and -functions, which are contained in the file `cLifespanDesignAnalysis.py`.\
`analyse_`-functions return rasters containing estimated survival times (in years) or on/off values (1/0). An `analyse_`-function will always try to find existing rasters produced from previous analysis functions according to the
[analysis hierarchy](#order), unless a dimensional hydraulic analysis (`u`, `h` or their combination) is performed. For this reason, `analyse_`-functions use the `verify_raster_info`-function to look up for previous analyses that are stored in `raster_dict_lf`. At the end of an `analyse_`-function,  `raster_dict_lf` is updated using `raster_dict_lf.update(”ras_current”)`. This serial raster analysis produces lifespan rasters, which can be regardlessly converted to design rasters by the `save_manager`-function when the feature properties are set to `self.ds = True` while `self.lf = False` (read more about [adding features](#addfeat)).\
`design_`-functions produce rasters containing specific parameter values, such as the critical grain size in inches. A `design_`-function will update the `raster_dict_ds`-dictionary which is passed to the `save_manager`-function when the feature variable `self.ds = True`.\
The major difference between the `raster_dict_lf` and `raster_dict_ds`-dictionaries is that the `save_manager()` saves only the last hierarchy-based entry of to produced lifespan rasters but all entries of `raster_dict_ds` to produced design rasters. The combination of multiple parameters into one design raster can be achieved anyway by setting `self.ds = True` while `self.lf = False` (see [add features](#add-feat) section). The latter settings convert lifespan rasters to design
rasters.\
Use the following workflow to implement a new parameter in the code:

1.  Ensure that all required parameters are available (see [Parameter list](#par) and [Add parameters](#addpar).

2.  Create an identifier string of 2 to 3 characters; the following explanations refer to a dummy identifier named `NEW` (replace with lowercase letters).

3.  Add a new `analyse_NEW` or `design_NEW`-function in the file `cLifespanDesignAnalysis.py` (cf. code example below).

4.  In `cFeatureLifespan.py` ensure that concerned features have the
    following properties:

    -   The `feature.paramter_list` needs to contain the new analysis' identifier (`NEW`)

    -   All required threshold values are defined (`feature.threshold_NEW1 = ...`)

5.  In `featureanalysis.py`, add a call of the new function:\

```python
	  if parameter_name == "NEW":
	    feature_analysis.analyse_NEW(feature.threshold_NEW1, ... )
```  

 
The template for a new `analyse_NEW`-function in the file `cLifespanDesignAnalysis.py` starts with the general statement of unit conversion (controlled by user input) and continues as follows (pay attention on indentation):\

```python
 def analyse_NEW(self, threshold_NEW1, ...):
     # Lines where changes are required are tagged with #--CHANGE--#
     # Convert length units of threshold values
     threshold_LENGTH = threshold_LENGTH * self.ft2m     #--CHANGE--#
     try:
      arcpy.CheckOutExtension('Spatial')  # check out license
      arcpy.gp.overwriteOutput = True
      arcpy.env.workspace = self.cache
      self.logger.info("      >>> Analyzing NEW.") #--CHANGE--#
      parameter1 = PARAMETER1(self.condition)      #--CHANGE--#
      parameter2 = PARAMETER2(self.condition)      #--CHANGE--#
      ...                                          #--CHANGE--#
      self.ras_NEW = calculation with parameter1, parameter2, ... threshold_NEW1, ...   #--CHANGE--#
      self.ras_LF = self.compare_raster_set(parameter_ras, threshold)
      # verify existing analyses
      if self.verify_raster_info():
          self.logger.info("            based on raster: " + self.raster_info_lf)
          # make temp_ras without noData pixels
          temp_ras_NEW = Con((IsNull(self.ras_NEW) == 1), (IsNull(self.ras_NEW) * some_factor), self.ras_NEW) #--CHANGE--#
          # compare temp_ras with raster_dict but use self.ras_... values if condition is True
          ras_NEW_update = Con((temp_ras_NEW == 1), self.ras_NEW, self.raster_dict_lf[self.raster_info_lf])   #--CHANGE--#
          self.ras_NEW = ras_NEW_update   #--CHANGE--#
      # update lf dictionary
      self.raster_info_lf = "ras_NEW"     #--CHANGE--#
      self.raster_dict_lf.update({self.raster_info_lf: self.raster_info_lf}) 
      arcpy.CheckInExtension('Spatial')
     except arcpy.ExecuteError:
        self.logger.info("ExecuteERROR: (arcpy) in NEW analysis.")    #--CHANGE--#
        self.logger.info(arcpy.GetMessages(2))
        arcpy.AddError(arcpy.GetMessages(2))
     except Exception as e:
        self.logger.info("ExceptionERROR: (arcpy) in NEW analysis.")  #--CHANGE--#
        self.logger.info(e.args[0])
        arcpy.AddError(e.args[0])
     except:
        self.logger.info("ERROR: (arcpy) in NEW analysis.")           #--CHANGE--#
        self.logger.info(arcpy.GetMessages())
```

The template for a new -function in the file `cLifespanDesignAnalysis.py` is as follows (pay attention on indentation):\

```python
 def design_NEW(self, threshold_NEW1, ...):
     # Lines where changes are required are tagged with #--CHANGE--#
     try:
      arcpy.CheckOutExtension('Spatial')  # check out license
      arcpy.gp.overwriteOutput = True
      arcpy.env.workspace = self.cache
      self.logger.info("      >>> Designing NEW.") #--CHANGE--#
      parameter1 = PARAMETER1(self.condition)      #--CHANGE--#
      parameter2 = PARAMETER2(self.condition)      #--CHANGE--#
      ...                                          #--CHANGE--#
      self.ras_NEW1 = calculation with parameter1, parameter2, ... threshold_NEW1, ...  #--CHANGE--#
      ## if required add more design rasters (all need to be added to self.raster_dict_ds)
      self.ras_NEWi = another (optional) calculation with parameter1, parameter2, ... threshold_NEW1, ... #--CHANGE--#

      # update ds dictionary
      self.raster_dict_ds.update({self.raster_info_lf: self.ras_NEW1}) #--CHANGE--#
      # if required uncomment:
      # self.raster_dict_ds.update({self.raster_info_lf: self.ras_NEWi}) #--CHANGE--#

      arcpy.CheckInExtension('Spatial')

     except arcpy.ExecuteError:
        self.logger.info("ExecuteERROR: (arcpy) in NEW design.")    #--CHANGE--#
        self.logger.info(arcpy.GetMessages(2))
        arcpy.AddError(arcpy.GetMessages(2))
     except Exception as e:
        self.logger.info("ExceptionERROR: (arcpy) in NEW design.")  #--CHANGE--#
        self.logger.info(e.args[0])
        arcpy.AddError(e.args[0])
     except:
        self.logger.info("ERROR: (arcpy) in NEW design.")           #--CHANGE--#
        self.logger.info(arcpy.GetMessages())
```  


 
## Extend features<a name="addfeat"></a>

The currently implemented features are listed in the [Signposts][2] pages and in the above [Features](#feat) section. New features can be implemented in the `cFeatureLifespan.py` file using the following workflow:

1.  Ensure that all required parameters are available (see [Parameter lists](#par) and [Add parameters](#addpar).

2.  Ensure that all required analysis and / or design functions are available (see [Add analyses](#addana).

3.  Choose a name for the new feature beginning with an uppercase letter followed by lowercase letters only; the name `NewFeature` is subsequently used for illustrative purposes

4.  In `cFeatureLifespan.py` modify the `class RestorationFeature`:\

    -   Implement the new feature instantiation when called by adding the following code to `def __init__(self, feature_name, ∗sub_feature )`:

	`if feature_name == "NewFeature" and not(sub_feature):`\
	`     self.feature = NewFeature()`\
	`     self.sub = False`\
	`     self.name = feature_name`\


    -   Please note: the shortname should not have more than 6 characters; otherwise the code will cutoff the shortname
        automatically.\

    -   Both the `__init__(self)` initiation  and the `NewFeature` instantiation are necessary to facilitate the external access to Methods and Properties.

    -   A feature may have subfeatures (as for example `class Plantings`). In this case, replace `and not(sub_feature)` with `and sub_feature` and set `self.sub = True`.

    Add a new class to `cFeatureLifespan.py` according to the example below, considering the required hierarchically ordered `self.parameter_list`, `self.threshold_` and lifespan `(self.lf=True/False)` / design `(self.ds=True/False)` raster analysis properties.

5.  Add new column in `LifespanDesign/.templates/thresholdvalues.xlsx` and add the feature name as well as relevant threshold values.

6.  Commit changes in `RiverArchitect/ModifyTerrain/cDefinitions.py` :

    -   Append the shortname to `self.id_list = [”backwt”, ”widen”, ”grade”, ”sideca”, ”sidech”, ”elj”, ”fines”, ”box”, ”cot”, ”whi”, ”wil”, ”rocks”, ”gravin”, ”gravou”, ”cust”]`

    -   Append full feature name to `self.name_ _list = [”Backwater”, ”Bermsetback (Widen)”, ”Grading”, ”Sidecavity”, ”Sidechannel”, ”Streamwood”, ”Finesediment”, ”Plantings: Box Elder”, ”Plantings: Cottonwood”, ”Plantings : White Alder”, ”Plantings: Willows”, ”Boulders/rocks”, ”Gravel replenishment”, ”Gravel stockpile ”, ”Custom DEM”]`

    -   Append feature threshold column (`thresholdvalues.xlsx`) name in  `self.threshold_cols = [”E”, ”Q”, ”G”, ”O”, ”P”, ”R”, ”F”, ”J”, ”K”, ”L”, ”M”, ”N”, ”H”, ”I”, ”S”]`

 
The template for a new `NewFeature`-class in the file `cFeatureLifespan.py` is as follows (pay attention on indentation), given that no subfeatures apply:

```python
class Newfeature():
  # This is the Newfeature class.
  def __init__(self):
      self.ds = False # identify if design map applies
      self.lf = True  # identify if lifespan map applies
      self.parameter_list = ["PAR1", "PAR2", ..., "PARi", , "PARn"] # Respect Hierarchy -- example: PAR1 = "hyd"
      self.shortname = "max6ch"
      thresh = ThresholdDirector(self.shortname) # instantiate reader of threshold values
      ## uncomment and adapt follow line if PAR = mu applies
      # self.mu_bad = thresh.get_thresh_value("mu_bad") 
      # self.mu_good = thresh.get_thresh_value("mu_good") 
      # self.mu_method = thresh.get_thresh_value("mu_method")
      self.threshold_1 = thresh.get_thresh_value("ID_1")
      self.threshold_2 = thresh.get_thresh_value("ID_2")
      ...
      self.threshold_i = thresh.get_thresh_value("ID_i")
      ...
      self.threshold_n = thresh.get_thresh_value("ID_n")
      thresh.close_wb() # close threshold workbook
  def __call__(self):
      pass
```  

Valid `ID_i` strings are either string of: `”mu bad”, ”mu good”, ”mu method”,”D”, ”d2w low”, ”d2w up”, ”det low”, ”det up”, ”fill”, ”Fr”, ”freq”, ”h”, ”inverse_tcd ”, ”scour”, ”sf”, ”taux”, ”u”`. The `get_thresh_value(”ID_i”)` -function is a routine of the `ThresholdDirector` class which is stored in `LifespanDesign/cThresholdDirector.py`. Modifications of the `ThresholdDirector` class are deprecated and threshold values should be modified in the spreadsheet [`LifespanDesign/.templates/thresholdvalues.xlsx`](#modthresh).

 
If the new feature has subfeatures, the following template applies:

```python
class NewFeature(Subfeature_1, Subfeature_2, ..., Subfeature_i, ... Subfeature_n):
  # This is the NewFeature class inheriting from Subfeature_1 to Subfeature_n.
  def __init__(self, subfeature):
      self.lf = True  # identify if lifespan map applies
      self.ds = False # identify if design map applies
      if subfeature == 'subfeature_1':
          Subfeature_1.__init__(self)
      if subfeature == 'subfeature_2':
          Subfeature_2.__init__(self)
      if subfeature == 'subfeature_i':
          Subfeature_i.__init__(self)
      if subfeature == 'subfeature_n':
          Subfeature_n.__init__(self)
  def __call__(self):
      pass
```  

Then, subfeature need to be defined (e.g., in an external file called `cNewSubFeature.py`). In this case, add `from cNewSub
Feature import ∗` at the top of `cFeatureLifespan.py`. Use the following class-template for each subfeature(`SubFeature_1 , ..., SubFeature_n`). Please note that the lifespan `self.lf = True / False` and design `self.ds = True / False` properties are already assigned in the inheriting feature class.

```python
class NewSubFeature_i():
  # This is the NewSubFeature_i class.
  def __init__(self):
      self.parameter_list = ["PAR1", "PAR2", ..., "PARi", , "PARn"] # Respect Hierarchy!; example: PAR1 = "hyd"
      self.shortname = "max6ch"
      thresh = ThresholdDirector(self.shortname) # instantiate reader of threshold values
      ## uncomment and adapt follow line if PAR = mu applies
      # self.mu_bad = thresh.get_thresh_value("mu_bad") 
      # self.mu_good = thresh.get_thresh_value("mu_good") 
      # self.mu_method = thresh.get_thresh_value("mu_method")
      self.threshold_1 = thresh.get_thresh_value("ID_1")
      self.threshold_2 = thresh.get_thresh_value("ID_2")
      ...
      self.threshold_i = thresh.get_thresh_value("ID_i")
      ...
      self.threshold_n = thresh.get_thresh_value("ID_n")
      thresh.close_wb() # close threshold workbook
  def __call__(self):
      pass
```  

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

[bywater15]: http://dx.doi.org/10.1002/2014WR016641
[carley12]: https://www.sciencedirect.com/science/article/pii/S0169555X12003819
[friedman99]: http://dx.doi.org/10.1002/(SICI)1099-1646(199909/10)15:5<463::AID-RRR559>3.0.CO;2-Z
[gaeuman08]: http://odp.trrp.net/DataPort/doc.php?id=346
[glenn15]: https://doi.org/10.1201/b18359
[jablkowski17]: http://www.sciencedirect.com/science/article/pii/S0169555X1730274X
[kui16a]: http://www.sciencedirect.com/science/article/pii/S0378112716300123
[lange05]: https://www.ethz.ch/content/dam/ethz/special-interest/baug/vaw/vaw-dam/documents/das-institut/mitteilungen/2000-2009/188.pdf
[manningsn]: https://en.wikipedia.org/wiki/Manning_formula#Manning_coefficient_of_roughness
[maynord08]: https://ascelibrary.org/doi/10.1061/9780784408148.apb
[ock13]: https://www.jstage.jst.go.jp/article/hrl/7/3/7_54/_article
[pasquale14]: http://dx.doi.org/10.1002/hyp.9993
[pasternack10a]: http://calag.ucanr.edu/archive/?article=ca.v064n02p69
[polzin06]: https://link.springer.com/article/10.1672/0277-5212(2006)26%5B965:EDSSSA%5D2.0.CO;2
[ruiz16b]: https://www.sciencedirect.com/science/article/pii/S0169555X15002019?via%3Dihub
[schwindt19]: https://www.sciencedirect.com/science/article/pii/S0301479718312751
[stromberg93]: http://www.jstor.org/stable/41712765
[usace00]: https://www.publications.usace.army.mil/Portals/76/Publications/EngineerManuals/EM_1110-2-1913.pdf
[vandenderen17]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.4267
[weber17]: http://www.sciencedirect.com/science/article/pii/S0169555X16309862
[wilcox13]: http://dx.doi.org/10.1002/wrcr.20256
[wyrick14]: https://www.sciencedirect.com/science/article/pii/S0169555X14000099
[wyrick16]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.3854
