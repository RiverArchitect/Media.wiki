Modification of terrain (terraforming) assessment
=================================================
- [Introduction to the ModifyTerrain module](#mtintro)
- [Quick GUIde to terrain assessment](#mtquick)
  * [Main window set-up and run](#mtgui)
  * [Input: Set initial DEM input folder](#mtinp)
  * [Input: Define Reaches](#mtsetreaches)
  * [Input: CUSTOM DEM options](#mtcustdem)
  * [Input: Widen and Grading options](#mtdemmod)
  * [Input: Prepare mapping layouts](#mtlyt)
  * [Run](#mtrun)
  * [Alternative run options](#mtaltrun)
  * [Output](#mtoutput)
  * [Quit module and logfiles](#mtquit)
- [Working principles](#mtprin)
  * [Modify terrain DEM](#mtmt)
  * [Volume differences](#mtvoldiff)
- [Code modification: Feature sets for maximum lifepsan maps](#mtcode)
  * [Change sensitivity threshold (lod) for terrain modification detection](#mtchange)
  * [Add routine for automated DEM modification](#addmtmod)
***

# Introduction to the ModifyTerrain module<a name="mtintro"></a>

The *ModifyTerrain* module can remodel the terrain DEM according to [widen (berm setback)](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#berms) and [grading](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#grading) threshold values to enable plantings. Moreover, the module quantifies mass movement volumes by comparing an initial DEM with a modified DEM. Modified DEMs can be automatically generated for widen and grading features based on maximum lifepsan maps or manually created for other framework features or any terrain modification. The module produces workbooks containing reach-wise or project-wise volume differences (excavation and fill), modified raster DEMs, and `pdf`-maps. This chapter explains the module application in the following sections:

 - [Quick Guide](#mtquick) to the application of the GUI with descriptions of input requirements and output descriptions.

 - [Outputs and procedures for pdf-map generation](#mtprin).

 - [Code conventions and extension](#mtcode).


Please note that an *ArcGIS* `3D` extension is required for running this module.


# Quick GUIde to terrain assessment<a name="mtquick"></a>
## Main window set-up and run<a name="mtgui"></a>

The GUI start-up takes a couple of seconds because the module updates reach information from a spreadsheet until the following window opens.

![mtgui](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start_mt.PNG)

To start with the *ModifyTerrain* module, first a feature set must be chosen from the dropdown menu, which limits to "CUSTOM", ["Widen"](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#berms) and ["Grading"](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#grading). Second, a [`condition`](https://github.com/sschwindt/RiverArchitect/wiki/Signposts#conditions) needs to be defined, which requires a click on the `Verify` button to update the GUI. This behavior differs from the [*LifespanDesign*][3] and [*MaxLifespan*][4] modules, where the verification is integrated in the run dropdown menu.


## Input: Set initial DEM input folder<a name="mtinp"></a>

For terrain modifications, the module requires an input topo (DEM), which it looks up in the `RiverArchitect/LifespanDesign/Input/CONDITION/` directory by default. The input directory can be modified by clicking on the "Change input topo (condition DEM) directory (optional)" button. Note that the input folder needs to contain a *GeoTIFF* DEM raster with the name `dem`; other raster names are not recognized and the input `dem` is crucial for any operation of the module.

## Input: Set Reaches<a name="mtsetreaches"></a>

A particularity of this module is that it enables running analysis for specific river reaches, which can be renamed and the reach extents can be modified. By default, the module analyzes all reaches which are defined in a spreadsheet stored in
`/ModifyTerrain/.templates/computation_extents.xlsx`.

![compextents](https://github.com/sschwindt/RiverArchitect/raw/master/images/computation_extents_illu.jpg)

This spreadsheet can be opened by clicking on the `Modify Reaches` dropdown menu and then "`DEFINE REACHES`".

The workbook enables the definition of up to eight reach names and the extents. The extents need to correspond to the input DEM coordinate and unit system types(e.g., a georeference may be *GRS\_1980\_Lambert\_Conformal\_Conic* with the linear unit of *Foot\_US*). If the reaches 00 to 07 align from the East to the West, the `Max x` value of a reach corresponds to the `Min x` value of the next upstream reach. If a reach is situated in the south of its upstream reach, its `Max y` value corresponds to the `Min y` value of the upstream reach. Such gap-less transitions enable consistent mapping of DEM differences and excavation/fill volume calculations.\
After editing, saving and closing the spreadsheet, the GUI window can be updated by clicking on the `Modify Reaches` dropdown menu and then "`RE-BUILD MENU`". Whatever name is stored in the workbook, the module uses internal identifiers that point at the rows in the spreadsheet, and therefore, output rasters are enumerated with tags `r00`, `r01`, ... `r07`.\
All reaches can be deselected by clicking on "`CLEAR ALL`" to add particular reaches only. If more than five reaches are selected, the GUI truncates the list and displays `Many / All`.

## Input: CUSTOM DEM options<a name="mtcustdem"></a>

If the "CUSTOM: Use CAD-modified DEM" feature was selected, the `Enable volume difference calculator` check box is auto- selected as required module operation. In addition, the check box `Automatically run mapping after DEM / volume calculation` can be selected to map volume differences between the initial DEM and the customary modified DEM. By default, the module looks for a modified DEM in the folder `ModifyTerrain/Input/DEM/CONDITION/` and the modified DEM needs to have either the string `dem` or a [feature shortname](River-design-features) in its name for getting recognized. The directory of the modified DEM can be changed by clicking on the `Set directory of CAD-modified DEM rasters` button, but the **name convention (raster DEM name contains `dem` or [feature shortname](River-design-features)) always needs to be respected**. [More information on volume difference (fill/excavate) calculation](#mtvoldiff) with customary DEMs is below provided.

## Input: Widen and Grading options<a name="mtdemmod"></a>

The ["Widen"](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#berms) and ["Grading"](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#grading) features use the maximum required distance to the groundwater table, which is admissible for plantings. These threshold values are defined in the [*LifespanDesign*][3] module's workbook `RiverArchitect/LifespanDesign/Input/.templates/threshold_values.xlsx`. If the `Enable max. lifespan raster-based terrain modification (Grading and Widen only)` check box is selected, the module provides the option `Run: DEM Modification` to apply the threshold values defined in the cells `J6:M6` for lowering the terrain where maximum lifepsan rasters indicate that widening and grading are most pertinent. Thus, the prior run of the [*MaxLifespan*][4] module is required to enable *ModifyTerrain* reading rasters containing the keywords `grade` or `widen` from the folder `RiverArchitect/MaxLifespan/Output/Rasters/CONDITION/`. Moreover, a depth to groundwater table raster (*GeoTIFF* format) with the name `d2w.tif` is required in the directory `RiverArchitect/LifespanDesign/Input/CONDITION/`.\
The directory of maximum lifespan and depth to groundwater rasters can be modified by clicking on the `Change feature max. lifespan raster directory (widen/grading)` button. This directory needs to contain tif-rasters, which have the keywords `grade` or `widen` in their filename. The DEM modification auto-selects the `Enable volume difference calculator` check box. Please note that the volume calculator is executed after the automated terrain modification, even if the check box is deselected.\
Selecting the check box `Automatically run mapping after DEM / volume calculation` enables mapping of volume differences between the initial DEM and the customary modified DEM, as well as mapping of the modified DEMs after widening and grading.

## Input: Prepare mapping layouts<a name="mtlyt"></a>

The Run: `Map Maker` uses layout files stored in the *ArcPro* project file `RiverArchitect/02_Maps/templates/river_template.aprx`. Running `Map Maker` for the first time for a `CONDITION ` will produce a copy of the template project file (`.aprx`) that is stored in `RiverArchitect/02_Maps/CONDITION/map_CONDITION_design.aprx`. Before the running `Map Maker` for the first time for a `CONDITION `, ensure that the background layer points at the good background raster (typically `RiverArchitect/01_Conditions/CONDITION/back.tif`) The relevant layout names for the *ModifyTerrain* module are:

 - `volumes_cust_neg` for mapping the terrain differences (excavation terraforming works) of a manually modified DEM
 - `volumes_cust_pos` for mapping the terrain differences (fill terraforming works) of a manually modified DEM
 - `volumes_grade_neg` for mapping the terrain differences of parametrically (threshold-based) floodplain [grading](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#grading) within the [[ModifyTerrain]] module (only excavation `neg` is meaningful)
 - `volumes_widen_neg` for mapping the terrain differences of parametrically (threshold-based) river [widening](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#berms) within the [[ModifyTerrain]] module (only excavation `neg` is meaningful)
 

The *ModifyTerrain* module produces maps with the extents of the input raster by default. Refer to the [[Mapping]] wiki for more information on map extents, symbology, and legend modifications.

## Run<a name="mtrun"></a>

All run options in the `Run` dropdown menu are deactivated at the GUI start-up and relevant run options will become available as a function of the selected feature types:

-   is available if grading and/or widen are among the [chosen features](#mtdemmod); creates modified DEMs and automatically
    calculates volume differences.

-   becomes available since the selection of any feature; calculates fill and excavation volumes by comparing the input condition DEM with a modified DEM.

-   prepares map assemblies (`pdf`s) of modified rasters and/or volume differences maps of selected reaches in the directory
    `RiverArchitect/02_Maps/CONDITION/`.

## Alternative run options<a name="mtaltrun"></a>

The *ModifyTerrain* module has no standalone statement and it is recommended to use the GUI for launching the modules routines. If needed, the module can alternatively be imported and used as python package as follows:

1.  Go to *ArcPro*s Python folder and double-click one of the following:\
    `C:\Program Files\ArcGIS\Pro\bin\Python\scripts\propy.bat` or\
    `C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\python.exe`

1.  Enter `import os`

1.  Navigate to Script direction using the command `os.chdir("ScriptDirectory")`\
    Example: `os.chdir("D:/Python/RiverArchitect/ModifyTerrain/")`

1.  Import the module: `import cModifyTerrain as cmt`

1.  Instantiate a *ModifyTerrain* object:\
	`mt = cmt.ModifyTerrain(condition , unit_system, feature_ids , topo_in_dir , feat_in_dir , reach_ids)`\
    `unit_system` must be either "us" or "si"\
    `feature_ids` is a list of [features shortnames](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#introduction-and-feature-groups)\
    `topo_in_dir` is an input directory for DEM and depth to groundwater table rasters\
    `feat_in_dir` is an input directory for feature max. lifespan rasters; for custom DEMs `feat_in_dir` can be a dummy directory\
    `reach_ids` is a list of reach names to limit the analysis

7.  The DEM Modification is launched by calling the *ModifyTerrain* object that outputs the calculation logfile with volume change information: `logfile = mt()`

8.  The analysis is limited to running the Volume Calculator when the *ModifyTerrain* object is called with arguments: `logfile = mt(True, path_to_modified_DEM)`

Mapping requires the `Mapper()` class from `RiverArchitect/.site_packages/riverpy/cMapper.py` and an object is instantiated as `map_builder = cMapper.Mapper(condition, feature_shortname)`. The `Mapper()` functions are tailored for working within in the GUI framework, and therefore, alternative run options are not provided.


## Output<a name="mtoutput"></a>

### Rasters<a name="mtoutras"></a>

The module creates rasters of modified DEMs for grading and/or widen features and terrain difference rasters for all relevant feature types (grading, widen, custom) in the directory `.../ModifyTerrain/Output/Rasters/CONDITION/`). Raster names contain a reach identifier (`r00`, `r01`, \... `r07` corresponding to spreadsheet rows 6--13), part of the [features shortnames](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#introduction-and-feature-groups) and, if it is a terrain **d**ifference raster, "`d`" with either "`neg`" for excavation or "`pos`" for fill.

### Maps<a name="mtoutmaps"></a>

The `Map Maker` produces `pdf` maps of volume difference rasters (stored in `.../ModifyTerrain/Output/Rasters/CONDITION/`) and a map project file in  `RiverArchitect/02_Maps/CONDITION/` (descriptions of map preparation steps are [above described](#mtlyt) and in the [[Mapping] wiki]). 


### Workbook (spreadsheets)<a name="mtoutspread"></a>

The resulting volume differences are reach-wise written to a workbook in the directory `.../ModifyTerrain/Output/Spreadsheets/`. This folder contains a template called `volumes_template.xlsx`, which must not be modified. When *ModifyTerrain* is run for the first time on a DEM `condition`, it creates a copy of the spreadsheet template, which is called `condition_volumes.xlsx`. In this spreadsheet, *ModifyTerrain* copies the `template` sheet twice per run. One of the copies is called `excavate_YYYYMMDDHHhMM` and lists the reach-wise required excavation volumes in the chosen unit system. The other copy is called `fill_YYYYMMDDHHhMM` and lists the reach-wise required fill volumes in the chosen unit system. The strings `YYYYMMDD` and `HHhMM` indicate the date and time of program execution. Anew runs of *ModifyTerrain* on the same `condition` will append two more copies (excavate and fill) of the `template` sheet with the date-time indicator. It is recommended to cut-paste `condition_volumes.xlsx` in the `.../ModifyTerrain/Products/` directory after every run to keep results well-arranged and to force the module to create a new `condition_volumes.xlsx` file for every run.

## Quit module and logfiles<a name="mtquit"></a>

The GUI can be closed via the `Close` dropdown menu if no background processes are going on (see terminal messages). The GUI flashes and rings a system bell when it completed a run task. If mapping was successfully applied, the target folder automatically opens. After execution of either run task, the GUI disables functionalities, which would overwrite the results and it changes button functionality to open logfiles and quit the program. Logfiles are primarily stored in the `RiverArchitect/ModifyTerrain/` folder and named `logfile_YYYYMMDD.log`. Logfiles from the same date are overwritten and safe copies of logfiles are made in `RiverArchitect/ModifyTerrain/Output/Logfiles/`. The input and output class produces its own logfiles called `IO_logger.log`. This decoupled logging is necessary to enable problem identification in the reach-defining spreadsheet, which is used on multiple code levels.

# Working principles<a name="mtprin"></a>

## Modify terrain DEM<a name="mtmt"></a>

The module can lower the terrain for grading and/or widen features to make relevant areas adequate for plantings. It looks up the maximum possible depth to groundwater for the considered planting types in `RiverArchitect/LifespanDesign/Input/.templates/threshold_values.xlsx`, cells `J6:M6`. The required lowering *dz* results from the minimum depth
to groundwater value of the latter cells:\
`required_d2w = min([plant1.threshold_d2w_up, plant2.threshold_d2w_up, plant3.threshold_d2w_up, plant4.threshold_d2w_up])`\
The `condition` DEM (`act_dem`) is lowered using the `arcpy`'s spatial analyst:\
`new_dem = Con((d2w > required_d2w), Float(act_dem - (d2w - required_d2w)), act_dem)`

## Volume differences<a name="mtvoldiff"></a>

The `condition` DEM (`act_dem`) is subtracted from `new_dem` of grading or widen features, or `mod_dem` of customary modifications to obtain a difference DEM `diff_dem` indicating the *dz* differences in elevation. The module assumes that a
customary modified DEM results from Contour line modifications that were transformed to a raster (`mod_dem`). This transformation uses interpolations that cause imprecision in the raster DEM leading to virtual surface difference between the `condition` DEM and the modified DEM. Therefore, the module uses a level of change detection `lod` of 0.99 ft (or 0.305 m) to
eliminate such virtual differences: `new_dem = Con(Abs(act_dem - mod dem)>= lod, mod_dem, 0)`.\
Then, the difference DEMs result from `diff_dem_pos = Con(act_dem < new_dem, new_dem − act_dem, 0) ` for fill and\
`diff_dem_neg = Con(act_dem >= new_dem > 0, act_dem - new_dem, 0)` for excavation.\
The volume of excavation and fill results from `arcpy`'s `SurfaceVolume_3d` function, which requires an *ArcGIS* `3D` extension:\
`volume_fill = arcpy.SurfaceVolume_3d(diff_dem_pos, "", "ABOVE", 0.0, 1.0)`\
`volume_excavation = arcpy.SurfaceVolume_3d(diff_dem_neg, "", "ABOVE", 0.0, 1.0)`\
The variable and are then written to the [output workbook](#mtoutspread).

# Code modification: Feature sets for maximum lifepsan maps<a name="mtcode"></a>

## Change sensitivity threshold (lod) for terrain modification detection<a name="mtchange"></a>

The `lod` variable serves for the elimination of virtual terrain differences that result from the interpolation of rasters from contour lines (see [above explanations](#mtvoldiff)). The internal variable name for `lod` is `self.volume_threshold` and it is defined in the initiator of the *ModifyTerrain* class (file `.../ModifyTerrain/cModifyTerrain`). The assigned values of 0.99 fr (U.S. customary) or 0.305 m (SI metric) can be changed in  `class ModifyTerrain()` -> `def __init__(self, condition, ...):` -> `# set unit system` paragraph`:\

```python
  if self.units == "us":
      self.convert_volume_to_cy = 0.037 #ft3 -> cy: float((1/3)**3)
      self.unit_info = " cubic yard"
      self.volume_threshold = 0.99 # -- CHANGE lod US customary HERE --
  else:
      self.convert_volume_to_cy = 1.0
      self.unit_info = " cubic meter"
      self.volume_threshold = 0.30 # -- CHANGE lod SI metric HERE --

```

Ensure that a layout exists in `RiverArchitect/02_Maps/templates/river_template.aprx` ([see above descriptions](#mtlyt)).

## Add routine for automated DEM modification<a name="addmtmod"></a>

Other routines for the automated generation of modified terrains can be added as follows:

1.  Create new function in the `ModifyTerrain` class (file `.../ModifyTerrain/cModifyTerrain.py`), which contains routines for creating a new DEM, for example:

```python
  def create_new_dem(self, feat_id, extents):
    self.logger.info("") 
    feature_name = self.features.feat_name_dict[feat_id]
    self.logger.info("* *   * *   * * " + feature_name.capitalize() + " * *   * *  * *")
    # set arcpy env
    arcpy.gp.overwriteOutput = True
    arcpy.env.workspace = self.cache
    if not (type(extents) == str):
      try:
        # XMin, YMin, XMax, YMax
        arcpy.env.extent = arcpy.Extent(extents[0], extents[1], extents[2], extents[3])
      except:
        self.logger.info("ERROR: Failed to set reach extents.")
        return (-1)
    else:
      arcpy.env.extent = extents
    # arcpy.CheckOutExtension('Spatial')  # check out license if needed
	
    # get feature maximum lifepsan raster (or any other input raster):
    feat_act_ras = self.get_action_raster(feat_id)
    # set NoData values to 0:
    feat_ras_cor = Con(IsNull(feat_act_ras), self.null_ras, feat_act_ras)
    self.logger.info("  >> Calculating DEM after terrain " + feature_name + " ... ")
	
    # assign a dem for modification (see descriptions below)
    if self.raster_info.__len__() > 0 and not ("diff" in self.raster_info):
      # use modified DEM if there was a prior automated modification
      self.logger.info("   ... based on " + str(self.raster_info) + "-DEM  ... ")
      dem = self.raster_dict[self.raster_info]
      ...add other required rasters
    else:
      # use condition DEM if there was no prior raster modification 
      dem = self.ras_dem
      ...add other required rasters
	
    # IMPLEMENT FORMULAE HERE
    new_dem = ...some function...
    # calculated difference DEM for volume calculation
    new_dem_diff_neg = ...
    new_dem_diff_pos = ...
	
    # update class dictionaries (communicate modifications)
    self.raster_dict.update({feat_id[0:3] + "_diffneg": new_dem_diff_neg})
    self.raster_dict.update({feat_id[0:3] + "_diffpos": new_dem_diff_pos})
    self.raster_info = feat_id[0:3]
    self.raster_dict.update({self.raster_info: new_dem})
	
    # arcpy.CheckInExtension('Spatial')  # release license if necessary	
```

   
Note:

 -   The `self , feat_id , extents` arguments are required for the implementation in the call-routine, where is a [features shortnames](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#introduction-and-feature-groups) `extent` and is an `arcpy.Extent` variable that limits DEM creation to this extent.

 -   `self.logger.info()` sends messages to the logger, which are also printed on the *Python* terminal.

 -   `dem = self.raster_dict[self.raster_info]` uses the latest DEM version; this is the `condition` DEM if no other terrain modification was applied before. Otherwise, for example if "grading" was used for the automated terrain modification before this function is used, `dem = self.raster_dict[self.raster_info]` points to the terrain DEM after grading.

2.  Implement the new function in the modification manager:

```python
  def modification_manager(self, feat_id):
    if not(self.reach_delineation):
      extents = "MAXOF"
    else:
      try:
        extents = self.reader.get_reach_coordinates(self.reaches.dict_id_int_id[self.current_reach_id])
      except:
        extents = "MAXOF"
        self.logger.info("ERROR: Reach delineation recognized but not identifiable in input
      # START CHANGES FROM HERE ON
      if ("grad" in feat_id) or ("wide" in feat_id):
        self.lower_dem_for_plants(feat_id, extents)
      if ("feature_shortname" in feat_id):
        self.create_new_dem(feat_id, extents)

```

3.  Save edits

4.  The adapted code can now be executed using the [alternative run options](#mtaltrun), where `feature_ids = ["shortname of new feature"]`.\
    *Hint:* The new method can also be implemented in the GUI by adding `self.featmenu.add_command(label="New Feature", command=lambda: self.define_feature("new ID")` to `def __init__(...)` of the `FaGui()` class in the file `modify_terrain_gui.py`. This requires adding an `if not(feature_id == "new ID"): ... else: ...` statement in the `self.define_feature` function according to the function environment.

[1]: https://github.com/sschwindt/RiverArchitect/wiki/Installation
[2]: https://github.com/sschwindt/RiverArchitect/wiki/Signposts
[3]: https://github.com/sschwindt/RiverArchitect/wiki/LifespanDesign
[4]: https://github.com/sschwindt/RiverArchitect/wiki/MaxLifespan
[5]: https://github.com/sschwindt/RiverArchitect/wiki/ModifyTerrain
[6]: https://github.com/sschwindt/RiverArchitect/wiki/HabitatEvaluation
[7]: https://github.com/sschwindt/RiverArchitect/wiki/ProjectMaker
[8]: https://github.com/sschwindt/RiverArchitect/wiki/Tools
[9]: https://github.com/sschwindt/RiverArchitect/wiki/FAQ