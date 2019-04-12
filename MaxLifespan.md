Maximum Lifespan Assessment (MaxLifespan)
=========================================

- [Introduction to maxium (best) lifespan mapping<a name="actintro"></a>](#introduction-to-maxium--best--lifespan-mapping-a-name--actintro----a-)
- [Quick GUIde to maximum lifespan maps<a name="actquick"></a>](#quick-guide-to-maximum-lifespan-maps-a-name--actquick----a-)
  * [Main window set-up and run](#main-window-set-up-and-run)
  * [Alternative run options<a name="actrun"></a>](#alternative-run-options-a-name--actrun----a-)
  * [Output<a name="actoutput"></a>](#output-a-name--actoutput----a-)
    + [Geofiles](#geofiles)
    + [Layouts and Maps<a name="actoutmaps"></a>](#layouts-and-maps-a-name--actoutmaps----a-)
  * [Quit module and logfiles](#quit-module-and-logfiles)
- [Working principle<a name="actprin"></a>](#working-principle-a-name--actprin----a-)
- [Code modification: Add feature sets for maximum lifespan maps<a name="actcode"></a>](#code-modification--add-feature-sets-for-maximum-lifespan-maps-a-name--actcode----a-)


## Introduction to maxium (best) lifespan mapping<a name="actintro"></a>

The *MaxLifespan* module serves for the GIS -- based prioritization of stream restoration features based on lifespan and design maps and it creates `raster`s, `shapefiles`, `mxd`-layouts and `pdf`-maps. This Wiki page is structured as follows:\

 - [Quick Guide](#actquick) to the application of the GUI with description of required input (rasters), alternative run options and output descriptions.
 - [Output and procedures for half-automated pdf-map generation](#actprin).
 - [Code conventions and extension possibilities](#actcode).

Maximum lifespan mapping uses lifespan maps produced with the [*LifespanDesign*][3] to identify the feature(s) with the highest lifespan for every pixel within the three feature groups. If the maximum pixel lifespan can be obtained by several features, the *MaxLifespan* module overlays polygons indicating the best feature types. For terrain modifications, all relevant features (grading, widening/berm setback, backwater enhancement as well as side channel or side cavity creation) are equally considered. Thus, the planner has to decide and manually manipulate feature polygons which are relevant for the particular project. Regarding toolbox features, the *MaxLifespan* module evaluates plantings against wood (engineered log jams) and angular boulders (rocks) placement to increase habitat suitability and stabilize terrain modifications. Again the planner has to decide, which plantings, wood or angular boulders (rocks) polygons are relevant to keep for the final version. Finally, the *MaxLifespan* module uses complementary feature lifespan and design maps as well as terrain slope analysis to highlight areas where gravel augmentation, the incorporation of fine sediment in the soil and bioengineering features for terrain/slope stabilization are relevant. Also in this last step, the planner needs to decide, which feature polygons to keep. However, if the analysis of complementary features identifies unstable slopes, it is strongly recommended to take action in the concerned areas.

# Quick GUIde to maximum lifespan maps<a name="actquick"></a>

## Main window set-up and run

The *MaxLifespan* module requires lifespan and design maps (i.e., the prior run of the [*LifespanDesign*][3] module is required). Then, the *MaxLifespan* module can be launched and the following window opens up.
![mlgui]](https://github.com/sschwindt/RiverArchitect/tree/master/images/gui_start_ap.PNG)

First, the module requires the choice of a feature set from the dropdown menu. Second, a `condition` (see [Signposts][2] pages) needs to be defined analog to the [*LifespanDesign*][3] module.

By default, the *MaxLifespan* will look up lifespan and design maps which are stored in the folder `.../RiverArchitect/LifespanDesign/Products/Rasters/condition/`. This input directory can be modified by clicking on the `Change input directory` button. Furthermore, the extents of the maximum lifespan map output can be modified by clicking on the "Modify map extent" button, which opens an input file (`*.inp`) analog to the [*LifespanDesign*][3] module.\
The *MaxLifespan* will automatically look for raster files beginning with "`lf`" or "`ds`" and containing the shortname of the considered features (see shortname list in the [Signposts][2] pages). Please note that raster names that do not start with either "`lf`" or "`ds`" and/or that do not contain the complete shortname of the considered features are not recognized by *MaxLifespan*. The background image of the maximum lifespan maps also refers to lifespan and design maps and corresponds to the raster `.../RiverArchitect/01_Conditions/condition/back`.\
The mapping check box provides the optional creation of maps with the creation of geofiles (rasters and shapefiles). If the check box is selected, running the Geofile Maker also includes the successive runs of the Layout Maker and Map Maker. It is recommended to keep this box checked (default) because maximum lifespan mapping is fully automated and the procedure is fast.\
Once all inputs are defined, click on "Run" and "Verify settings" to ensure the consistency of the chosen settings. After successful verification, the selected feature list and the verified condition change to green font.\
Three "Run" options exist in the drop-down menu:

-   prepares the optimum lifespan raster and associated feature polygons (shapefiles) in the directories
    `RiverArchitect/MaxLifespan/Output/Rasters/condition/` and `.../Output /Shapefiles/condition/`

-   prepares `.mxd` layouts in the directory `RiverArchitect/MaxLifespan/Output/Layout/condition/` ([more information on layouts](#actoutmaps)).

-   prepares maximum lifespan map assemblies (`pdf`s) in the directory `RiverArchitect/MaxLifespan/Output/Maps/condition/` ([more information on layouts](#actoutmaps)).
-   

## Alternative run options<a name="actrun"></a>

The three principal run options of the GUI call the following methods:

1.  Run: Geofile Maker calls `action_planner.geo_file_maker`

2.  Run: Layout Maker calls `action_planner.layout_maker`

3.  Run: Map Maker calls `action_planner.map_maker`

In the batch processing of multiple scenarios, it can be useful to call the from a script as a standalone. This can be done as follows:

1.  Go to ArcGIS Python folder\
    Example: `C:/Python27/ArcGISx64XX.X`

2.  Launch `python.exe`

3.  Enter `import os`

4.  Navigate to script directory using the command `os.chdir("ScriptDirectory")`\
    Example: `os.chdir("D:/Python/ RiverArchitect /MaxLifespan/")`

5.  Import the module: `import actione_planner as ap`

6.  Launch Geofile Maker: `ap.geo_file_maker(condition , feature type , ∗args)`, where `args[0]` is a boolean value for activating or deactivation of integrated PDF-mapping (default = `False`), `args[1]` is a string that indicates the unit system (either "us" or "si"; default = "us") and `args[2]` can be an alternative input path of lifespan maps than the default directory (see above)\
    Example: ` ap.geo_file_maker(2008, "framework", True, "us", "D:/temp/")`\
    This command calls the Geofile Maker for the condition "2008" for framework features, with activated mapping, U.S. customary units and it sets the raster input path to `D:/temp/`.

## Output<a name="actoutput"></a>

### Geofiles

The principal output of the module's Geofile Maker is one raster called `maxlf` (stored in `.../MaxLifespan/Output/Rasters/condition/`) and one shapefile per analyzed feature containing polygons of the feature's best performing areas (stored in
`.../MaxLifespan/Output/Shapefiles/condition/`). Moreover, the module produces rasters with names corresponding to the lifespan/design raster names and feature shortnames, which essentially contain the same information as the feature shapefiles. These raster files are side products from the production of the feature shapefiles.

### Layouts and Maps<a name="actoutmaps"></a>

The Layout Maker uses `.mxd` layout templates to overlay

-   a background raster (`.../RiverArchitect/01_Conditions/condition/back`),

-   the best lifespan raster (`.../MaxLifespan/Output/Rasters/condition/maxlf`) and

-   shapefiles of best performing feature areas (`.../MaxLifespan/Output/Shapefile/condition/lf_feat...`
    or`dsfeat...`).

The layouts templates are stored in `.../MaxLifespan/.templates/layouts/` and they are named after the feature set type; notably `framework.mxd`, `toolbox.mxd` and `complementary.mxd`. These templates can be changed to modify the maximum lifespan map layout, e.g., the legend, paper size, symbology or background source image. Apart from the background image raster, the shapefile and raster sources in the template `mxd`s refer to the *MaxLifespan*s output folder and the sources should not be modified. The Layout Maker chooses the correct layout as a function of the feature set type and copies this layout to the `.../MaxLifespan/Output/Layouts/condition/` directory.\
The *MaxLifespan*'s Map Maker run-routine uses this layout copy (`.mxd`) and the [map extent definitions](#actquick) and [other user settings](#inpmaps). Unlike in the [*LifespanDesign*][3] module, the production of maximum lifespan map `PDF`s completely automated and they are produced in `.../MaxLifespan/Output/Maps/condition/`.\
The module enforces overwriting of existing files in the output folder and it tries to delete any existing content. Therefore, it is recommended to copy relevant outputs to the directory `.../MaxLifespan/Products/.../...`.

## Quit module and logfiles

The GUI can be closed via the `Close` dropdown menu if no background processes are going on (see terminal messages). The GUI flashes and rings a system bell when it completed a run task. If layout creation and/or mapping were successfully applied, the target folder automatically opens. After execution of either run task, the GUI disables functionalities, which would overwrite the results and it changes button functionality to open logfiles and quit the program. Logfiles are stored in the `RiverArchitect/MaxLifespan/` folder and named `actionplanner.log`. Logfiles from the previous runs are overwritten.

# Working principle<a name="actprin"></a>

The Geofile Maker uses the `CellStatistics` (with "Max" argument) command of `arcpy`'s Spatial Analyst toolbox to identify the best lifespans of features. In the case of features where only design rasters are available ()i.e., raster units
are either on/off (1/0) or dimensional indicators, for example minimum grain sizes), the Geofile Maker converts any non-zero value of the design raster to 0.8. The value of 0.8 is an arbitrarily chosen identifier with the hypothetical unit of years, where the only importance is that this identifier is larger than zero and smaller than 0.9. Thus, the identifier is smaller than any lifespan value and the `CellStatistics`'s "Max" corresponds to the lifespan value when lifespan rasters are compared with design rasters. In other words, the Geofile Maker prioritizes lifespan rasters over design rasters. This choice was made because the data quality of lifespan rasters is better (higher data abundance) than the quality of design rasters, considering that the data quality is a function of available layers (DEM, morphological unit, grain size, hydraulic rasters, etc.). Therefore, pixels where no lifespan value but a design value is available to get assigned a value of 0.8. Finally, the
0.8-pixels are converted to the highest defined lifespan (see [*LifespanDesign*][3] module - 20 years in the sample case) based on the assumption that if the feature is constructed corresponding to the design criteria, its lifespan will be high. Note the difference: lifespan values are prioritized because of the better data quality and the *max*-years-value of design raster-only pixels applies to a chain of safe constructive assumptions potentially resulting in high costs.\
Recall that `Other bioengineering` features can take three values: (1) `max` years, if the terrain slope is greater than defined in the thresholds workbook and the depth to groundwater is lower than defined in the thresholds workbook (cf. [*LifespanDesign*][3]); (2) `1.0` year, if the terrain slope is greater than defined in the thresholds workbook and the depth to groundwater is greater than defined in the thresholds workbook; (3) `NoData`, if the terrain slope is lower than defined in the thresholds workbook. Thus, where maximum lifespan maps indicate a 1.0-year lifespan, bioengineering features that are independent of the depth to the groundwater table are required. Such features typically imply the placement of angular boulders.

# Code modification: Add feature sets for maximum lifespan maps<a name="actcode"></a>

The comprehensive *MaxLifespan* module provides flexibility regarding input directories, layout modifications and mapping extents without modifications of the code. However, modifications of the feature sets (framework, toolbox and complementary) require code modifications. The relevant python classes are in the file `cFeatureActions.py`, notably  `class FrameworkFeatures(Director)`, `class ToolboxFeatures(Director)` and `class ComplementaryFeatures(Director)`. These classes all inherit from the `Director` class which identifies and assigns lifespan and design rasters in the input folder. The following code example indicates where single features can be added or removed from feature sets. It is a generalized code sample where "Framework", "Plants", "Other Bioengineering" and "Longitudinal connectivity" are replaced with "TYPE". The feature `FullName_i` and `shortname_i` must comply with the terminology in the [Signposts][2] pages because also the *MaxLifespan* module uses the centralized feature identifier class that is stored in `RiverArchitect/ModifyTerrain/cDefinitions.py`.

```python
class TYPEFeatures(Director):
    # This class stores all information about TYPE features
    def __init__(self, condition, *args):
        try:
            ## check if args[0] = alternative input path exists
            Director.__init__(self, condition, args[0])
        except:
            Director.__init__(self, condition)
        self.names = ["FullName_1", "FullName_2", ..., "FullName_n"] #--CHANGE HERE
        self.shortnames = ["shortname_1", "shortname_2", ..., "shortname_n"] #--CHANGE HERE
        self.ds_rasters = self.append_ds_rasters(self.shortnames)
        self.lf_rasters = self.append_lf_rasters(self.shortnames)

```

Moreover, the `choose_ref_layout(self, feature_type)` function of the `Mapper` class in `MaxLifespan/cMapActions.py` needs to be updated:

```python
  def choose_ref_layout(self, feature_type):
    ## type(feature_type) == str
    if type(feature_type) == str:
      if feature_type == "framework":
        ref_layout_name = "framework.mxd"
      if feature_type == "toolbox":
        ref_layout_name = "toolbox.mxd"
      if feature_type == "complementary":
        ref_layout_name = "complementary.mxd"
      if feature_type == "NEW":
        ref_layout_name = "NEW.mxd"
    ...

```

This also requires the creation of the `NEW.mxd` layout in `MaxLifespan/.templates/layouts`.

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
