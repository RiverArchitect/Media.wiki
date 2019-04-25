Error messages and Troubleshooting
==================================

# How to use this Wiki<a name="howto"></a>
If *River Architect* encounters problems, the code writes *WARNING* and *ERROR* messages to the *Python* command line and to the same logfile where all other computation progress information is logged. The *WARNING* and *ERROR* messages provide information on the error cause and this Wiki contains all possible *WARNING* and *ERROR* messages of *River Architect*.

Thus, for troubleshooting, press the `CTRL` + `F` key, enter (part of) the *WARNING* or *ERROR* message that occurred, and press enter. *Causes* and *Remedies* are provided for every *WARNING* and *ERROR* message. Do not include specific parameters or expressions in parentheses.

Otherwise, the *WARNING* and *ERROR* messages are listed in alphabetic order (starting with **E**rror messages, then **E**xceptionalError message, then **W**arning messages ...).

***


# Details on Error and Warning message generation

Most errors occur when the wrong python interpreter is used or when rasters or layouts have bad formats or when the information stated in the [input files](LifespanDesign-input-files) is erroneous.
The *River Architect* writes process errors and descriptions to logfiles. When the GUI encounters problems, it directly provides causes and remedies in pop-up infoboxes. The common error and warning messages, which can be particularly raised by the package (alphabetical order) are listed in the following with detailed descriptions of causes and remedies. Most error messages are written to the logfiles, but some exception errors are only printed to the terminal because they occur before logging could even be started. Such non-logged `ExceptionErrors` are listed at the bottom of the Error messages.
Some non-identifiable errors raised by the `arcpy` package disappear after rebooting the system.


Error messages
================
	
- **`ERROR 000641: Too few records for analysis.`**
    - *Cause:*   This  `arcpy* error message occurs here when `arcpy.CalculateAreas_stats* tries to compute the area of an empty shapefile.
    - *Remedy:*  If this error occurs within the calculation of AUA (annually usable habitat area) calculations, it may be ignored because some discharges do not provide any usable habitat area for a target fish species within a defined project area. Otherwise, trace back files and check the shapefile consistency.

	
- **`ERROR 999998: Unexpected Error.`**This is an operating system error and it can indicate different error conditions (i.e., the real reasons may have various error sources). Some of the most probable causes are:

    - *Cause:*   Usage of the wrong python interpreter
    - *Remedy:*
        + Make sure to use the *ArcGIS**x64**XX.X* python interpreter (64 bit).
        + Make sure that all input rasters are in *(Esri) Grid* format and well placed in the folder `LifespanDesign/Input/CONDITION/`.
        + Rebooting the system can help in some cases.

	
- **`ERROR: .cache folder in use.`**
    - *Cause:*   The content in the cache folder is blocked by another software and the output is probably affected.
    - *Remedy:*  Close the software that blocks `.cache`, including `explorer.exe`, other instances of `python` or *ArcGIS* and rerun the code. Also re-logging may be required if the folder cannot be unlocked.

	
- **`ERROR: .cache folder will be removed by package controls.`**
    - *Cause:*   `arcpy* could not clean up the `.cache` folder and the task is passed to *Python*'s`os` package. The content in the cache folder is blocked by another process and the output is probably affected.
    - *Remedy:*  Close the software that blocks `.cache`, including `explorer.exe`, other instances of *Python* or *ArcGIS* and rerun the code. Also re-logging may be required if the folder cannot be unlocked.

	
 - **`ERROR: (arcpy) in *PAR*.`**
    - *Cause:*   Similar to`ExceptionERROR: (arcpy) ...*. The error is raised by the `analysis_...`,`design_...` and other functions when `arcpy* raster calculations could not be performed. Missing rasters, bad raster assignments, errors in input geodata files, or bad raster calculation expressions are possible reasons. The error can also occur when the `Spatial* license is not available.
    - *Remedy:*  See`ExceptionERROR: (arcpy) ...*

	
 - **`ERROR: Analysis stopped ([...] failed).`**
    - *Cause:*   Raised by `analysis(...)` function in `LifespanDesign/feature_analysis.py` when it encountered an error.
    - *Remedy:*  Trace back the error message in brackets. If a results raster could not be saved, it means that the analyzed feature has no application, i.e., the results raster is empty, and therefore, it cannot be saved.

	
 - **`ERROR: Area calculation failed.`**
    - *Cause:*   Raised by `calculate_wua(self)` of [*HabitatEvaluation*][6]'s `CHSI()` class in `HabitatEvaluation/cHSI.py` when it could not calculate the usable habitat area (see [AUA Methods](HabitatEvaluation#herunaua)).
    - *Remedy:*
        + Ensure that the AUA threshold has a meaningful value between 0.0 and 1.0 ([HabitatEvaluation Intro](HabitatEvaluation)).
        + Ensure that neither the directory `HabitatEvaluation/.cache/` nor the directory `HabitatEvaluation/AUA/` or their contents are in use by other program.
        + Review the input settings according to the [HabitatEvaluation Quick GUIde](HabitatEvaluation#hegui).
        + Follow up earlier error messages.

	
 - **`ERROR: Bad assignment of x/y values in coordinate input file.`**
    - *Cause:*   Raised by the `coordinates_read(self)` function of the `Info()` class in either `LifespanDesign/cRead InpLifespan.py` or `MaxLifespan/cReadActionInput.py` when `mapping.inp` has bad assignments of *x*-*y* coordinates.
    - *Remedy:*  Ensure that the coordinate definitions in `mapping.inp` (`LifespanDesign/.templates/` or `MaxLifespan/.templates/`) correspond to the definitions in [*LifespanDesign* Output maps](LifespanDesign#outmaps).

	
 - **`ERROR: Bad call of map centre coordinates. Creating squared-x layouts.`**
    - *Cause:*   Raised by `get_map_extent(self, direction)` function of the `Info()` class in either `LifespanDesign/cReadInpLifespan.py` or `MaxLifespan/cReadActionInput.py` when `mapping.inp` has bad assignments of *x*-*y* coordinates.
    - *Remedy:*
        + [*LifespanDesign*][3]: Ensure that the file `mapping.inp` exists in the directory `LifespanDesign/.templates/` corresponding to the definitions in [*LifespanDesign* Output maps](LifespanDesign#outmaps).
        + [*MaxLifespan*][4]: Ensure that the file `mapping.inp` exists in the directory `MaxLifespan/.templates/` corresponding to the definitions in [*LifespanDesign* Output maps](LifespanDesign#outmaps).
        + General: Replace `mapping.inp` with the original file and re-apply modifications strictly following [*LifespanDesign* Output maps](LifespanDesign#outmaps).

	
 - **`ERROR: Bad mapping input file.`**
    - *Cause:*   Raised by either`get_map_extent(self, direction)`,`coordinates_read(self)` or`get_map_scale(self)` function of the `Info()` class in either `LifespanDesign/cReadInpLifespan.py` or `MaxLifespan/cReadActionInput.py` when `mapping.inp` has wrong formats or it is missing.
    - *Remedy:*  See `ERROR: Bad call of map centre coordinates [...]`.

	
 - **`ERROR: Boundary shapefile in arcpy.PolygonToRaster[...].`**
    - *Cause:*   Raised the HabitatEvaluation module's `make_boundary_ras(self, shapefile)` function (`cHSI.py`) when it could not convert a provided shapefile defining calculation boundaries to a raster and load it as `arcpy.Raster(.../HabitatEvaluation/HSI/condition/bound_ras)`.
    - *Remedy:*  Verify that a the selected boundary shapefile ([HabitatEvaluation computation boundaries](HabitatEvaluation#hebound)) has a valid rectangle and an `Id` field value of `1` for that rectangle.

	
 - **`ERROR: Boundary shapefile provided but [...].`**
    - *Cause:*   Raised the HabitatEvaluation module's`make_chsi(self, fish, boundary_shp)` function (`cHSI.py`) when the "To Raster" conversion of the provided shapefile defining calculation boundaries failed.
    - *Remedy:*  See `ERROR: Boundary shapefile in arcpy.PolygonToRaster[...]`.

	
 - **`ERROR: Calculation of cell statistics failed.`**
    - *Cause:*   Raised by `identify_best_features(self)` of [*MaxLifespan*][4]'s `ArcpyContainer()` class in `MaxLifespan/cActionAssessment.py` when `arcpy.sa.CellStatistics()` could not be executed.
    - *Remedy:*
        + The latest feature added to the internal best lifespan raster may contain inconsistent data. Manually load the last feature raster (the logfile tells the feature name) into *ArcMap* and trace back the error. If needed, re-run lifespan/design Raster Maker.
        +In the case that the error occurs already with the first feature added, the [*MaxLifespan*][4]'s `zero` raster may be corrupted. The remedy described for the error message `ExceptionERROR: Unable to create ZERO Raster. Manual intervention required* can be used to manually re-create the `zero` raster.

	
 - **`ERROR: Calculation of volume from RASTER failed.`**
    - *Cause:*   The `volume_computation(self)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModify Terrain.py` raises this error when the command `arcpy.SurfaceVolume_3d(RASTER, "", "ABOVE", 0.0, 1.0)` failed.
    - *Remedy:*
        + Ensure that an *ArcGIS* `3D` extension license is available.
        + Ensure that manually modified (Customary Feature) raster DEMs contain valid data.
        + Ensure that the input directory of manually modified (Customary Feature) raster DEMs is correct (default: `ModifyTerrain/Input/DEM/CONDITION/`).

	
 - **`ERROR: Cannot find FEAT max. lifespan raster.`**
    - *Cause:*   The automated terrain modification with grading and/or widen features uses max. lifespan rasters (maps) to identify relevant areas. If The `get_action_raster(self, feature_name)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModifyTerrain.py` cannot find max. lifespan rasters in the defined max. lifespan raster directory (default: `MaxLifespan/Output/Rasters/CONDITION/`), it raises this error message.
    - *Remedy:*  Ensure that grading and/or widen max. lifespan rasters exist in the defined input folder (default `MaxLifespan/Output/Rasters/CONDITION/`) and that the names of the rasters contain the feature shortname (i.e., `grade` and/or `widen`).

	
 - **`ERROR: Cannot find flow depth raster.`**
    - *Cause:*   Raised by `make_chsi(self, fish, boundary_shp)` of the [*HabitatEvaluation*][6]'s `CHSI()` class in `Habitat Evaluation/cHSI.py` when it could associate a flow depth raster based on the name of a habitat suitability index (HSI) raster name.
    - *Remedy:*
        + Ensure that the flow depth raster names in `RiverArchitect/01_Conditions/CONDITION/` strictly comply with the naming conventions described in the [Conditions / Input Rasters section](Signposts#conditions).
        + Ensure that the HSI rasters are stored in `.../HabitatEvaluation/HSI/CONDITION/`, with the correct raster names including information about the discharge (see the [HabitatEvaluation output section](HabitatEvaluation#heoutput)).

	
 - **`ERROR: Cannot find modified DEM. Ensure that file names contain 'dem'.`**
    - *Cause:*   The volume difference calculation and mapping of Custom CAD-modified DEM rasters failed because The `get_cad_rasters_for_volume(self, feat_id)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModifyTerrain.py` cannot find the raster files.
    - *Remedy:*  Ensure that Custom CAD-modified DEM rasters exist in the defined input folder (default `ModifyTerrain/Input/DEM/CONDITION/`) and that the names of the rasters contain the keyword `dem`, e.g., a valid raster name is `dem14_mod*, or feature shortname (i.e., `cust`).
    
    
- **`ERROR: Cannot open project: DIR/module_name.aprx.`**
    - *Cause:*   Mapping of `module_name` raises this error message when the stated project file (*.aprx*) cannot be opened.
    - *Remedy:*  Ensure that the stated is not opened in any other program (*ArcPro Desktop*) and that the stated project file exists.

	
	 - **`ERROR: Could not access Fish.xlsx (...).`**
    - *Cause:*   The `get_hsi_curve(self, species, lifestage, par)` function of the `Fish()` class (`HabitatEvaluation/cFish.py`) or the `main()` function in `s40_compare_wua.py` raise this error message when it cannot access `Fish.xlsx` or copy read values from the `/HabitatEvaluation/AUA/`condition*` directory.
    - *Remedy:*  Ensure that neither `HabitatEvaluation/.templates/Fish.xlsx` nor any file in `/HabitatEvaluation/AUA/`condition*` is used by another program.

	
 - **`ERROR: Could not add cover HSI.`**
    - *Cause:*   The `make_chsi(self, fish)` function of the `CHSI()` class (`HabitatEvluation/cHSI.py`) raises this error message when it failed to add cover HSI rasters.
    - *Remedy:*  Manually verify cover HSI rasters in `HabitatEvaluation/HSI/` and recompile cover HSI rasters if needed (see [CoverHSI](HabitatEvaluation#hemakecovhsi)).
		
	
 - **`ERROR: Could not append PDF page XX to map assembly.`**
    - *Cause:*   The `make_pdf_maps(self, *args)` or`map_custom(self, input_ras_dir, *args)`,`map_reach(self, reach_id, feature_id, *args)` functions of the `Mapper* class in `MaxLifespan/cMapper.py` or `ModifyTerrain/cMapModifiedTerrain.py` raise this error when they failed to map the current page (extent).
    - *Remedy:* 
	        + [*MaxLifespan*][4]: Ensure that the definitions of `MaxLifespan/.templates/mapping.inp` are correct, analog to the descriptions of the [*LifespanDesign*][3] module in [*LifespanDesign* Output maps](LifespanDesign#outmaps).
	        + [*ModifyTerrain*][5]: Also refer to error message `ERROR: Could not create PDF*.
	        + General: Ensure that no other program accesses the `MaxLifespan/.cache/`, `ModifyTerrain/.cache/` or `MaxLifespan/Output/`, `ModifyTerrain/Output/` directories or its contents.

	
 - **`ERROR: Could not calculate CellStatistics (raster comparison).`**
    - *Cause:*   Raised by `compare_raster_set(self, ...)` function of the `arcpyAnalysis()` class in `LifespanDesign/cLifespanDesignAnalysis.py` when the provided it failed to combine the lifespan according to the provided input rasters (hydraulic or scour fill or morphological units).
    - *Remedy:*  Manually open the input rasters and ensure that they comply with the requirements stated in the [Conditions / Input Rasters section](Signposts#conditions).

	
 - **`ERROR: Could not create PDF`**
    - *Cause:*   The `map_custom(self, input_ras_dir, *args)` function of the `Mapper()` class (`ModifyTerrain/cMap ModifiedTerrain.py`) raises this error message when it `arcpy.mapping.ExportToPDF(self.mxd, self.output_map_dir + map_name, image_compression="ADAPTIVE", resolution=96)` failed.
    - *Remedy:*  Ensure consistent layout template definitions according to the [layout preparation for the *ModifyTerrain* module](ModifyTerrain#mtlyt).
    
    
- **`ERROR: Could not create new project (...)`**
    - *Cause:*   A module cannot find a project for mapping when it tries to open `aprx_origin = arcpy.mp.ArcGISProject(self.ref_lyt_dir + "module_name.aprx")` or when it tries to save a copy of the source project (`aprx_origin.saveACopy(self.output_mxd_dir + "module_name.aprx")`).
    - *Remedy:*  Ensure that the source project `aprx_origin` exists (quoted in ERROR-message brackets) and that the target directory (`to:`) can be accessed (writing rights). If the source project is missing, re-download it from the [source code][sourcecode].

	
 - **`ERROR: Could not create Raster of the project area.`**
    - *Cause:*   Raised by `set_project_area(self)` of *ProjectMakers*'s `CAUA()` class in `ProjectMaker/cWUA.py` when it failed to convert the project area shapefile to a raster, which it needs for limiting spatial calculations to the project extent.
    - *Remedy:*  Ensure that the project was correctly delineated ([Project Area Polygon preparation](ProjectMaker#pminp2)).

	
 - **`ERROR: Could not crop raster to defined flow depth.`**
    - *Cause:*   The `crop_input_raster(self, fish_species, fish_lifestage, depth_raster_path)` function of the `CovHSI(HHSI)` class (`HybitatEvluation/cHSI.py`) raises this error message when it failed cropping the raster with the spatial analyst operation`Con((Float(h_raster) >= h_min), cover_type_raster)`.
    - *Remedy:*  Ensure that the provided flow depth file (selected in the GUI) contains valid data and that `Fish.xlsx` contains a minimum flow depth value for the selected fish species and lifestage.

	
 - **`ERROR: Could not export PDF page no. XX`**
    - *Cause:*   The `make_pdf_maps(self, *args)` function of the `Mapper* class in `MaxLifespan/cMapper.py` raises this error when `MaxLifespan/.templates/mapping.inp` contains invalid xy-coordinates (format).
    - *Remedy:*  Ensure the definitions of `MaxLifespan/.templates/mapping.inp` analog to the descriptions of the [*LifespanDesign*][3] module in [*LifespanDesign* Output maps](LifespanDesign#outmaps).

	
 - **`ERROR: Could not find max. lifespan Rasters.`**
    - *Cause:*   Error raised by the `main()` function in `ProjectMaker/s20_plantings_delineation.py`) when the defined directory of max. lifespan rasters contains invalid or corrupted raster data.
    - *Remedy:*
        + Ensure the correct usage of variables and input definitions ([ProjectMaker Quick GUIde](ProjectMaker#pmquick)).
        + Ensure that max. lifespan Rasters were generated without errors; if necessary, visually control the consistency of max. lifespan rasters in `.../MaxLifespan/Output/Rasters/CONDITION_reach_lyr20_plants/` and `.../MaxLifespan/Products/Rasters/CONDITION_reach_lyr20_plants/` or ...`bioengineering` (cf. [ProjectMaker Vegetation Plantings and Supporting Features](ProjectMaker#pmplants)).

	
 - **`ERROR: Could not find any worksheet.`**
    - *Cause:*   Error raised by the `open_wb(self)` function of the `Read()` class in `ProjectMaker/cIO.py`) when the concerned workbook contains errors.
    - *Remedy:*
        + Ensure the correct usage of `HabitatEvaluation/.templates/Fish.xlsx` ([HabitatEvaluation Fish section](HabitatEvaluation#hefish)).
        +Ensure the correct adaptation of `ProjectMaker/.../REACH_stn_assessment_vii.xlsx` ([ProjectMaker Cost quantity section](ProjectMaker#pmcq)).

	
 - **`ERROR: Could not find sheet.`**
    - *Cause:*   Error raised by the `open_wb(self)` function of the `Read()` class in `HabitatEvaluation/cHabitatIO.py`) when the template workbook contains errors.
    - *Remedy:*  Ensure the correct usage of `HabitatEvaluation/.templates/Fish.xlsx` ([HabitatEvaluation Fish section](HabitatEvaluation#hefish)) and the completeness of `HabitatEvaluation/.templates/Q_def_hab_template_si.xlsx` and `HabitatEvaluation/.templates/Q_def_hab_template_us.xlsx`. If either template workbook is corrupted or does not exist, re-install missing files.

	
 - **`ERROR: Could not find sheet ``extents'' in computation_extents.xlsx.`**
    - *Cause:*   Error raised by the `get_reach_coordinates(self, internal_reach_id)` function of the `Read()` class in `.site_packages/riverpy/cTerrainIO.py`) when the `extents* sheet in the reach coordinate spreadsheet (`ModifyTerrain/.templates/computation_extents.xlsx`) could not be read.
    - *Remedy:*  Ensure the correct setup of `ModifyTerrain/.templates/computation_extents.xlsx` ([reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches)).

	
 - **`ERROR: Could not find the cover input geofile [...]`**
    - *Cause:*   Error raised by the `__init__(self, ...)` function of the `CovHSI(HHSI)` class in `HabitatEvaluation/cHSI.py`) when the input cover geofile could not be read or is missing.
    - *Remedy:*  Ensure that a geofile (raster or shapefile) exists in the specified `*condition`** folder for the specified cover type (checkbox activated in the GUI). The `Help* button in the GUI provides more information on required geofiles and the [HabitatEvaluation Working Principles](Habitat-working-principles#heprin).

	
 - **`ERROR: Could not interpolate exceedance probability of Q =  [...]`**
    - *Cause:*   Raised by `interpolate_flow_exceedance(self, Q_value)` of [*HabitatEvaluation*][6]'s `FlowAssessment()` class in `HabitatEvaluation/cHSI.py` when the flow duration curve contains invalid data.
    - *Remedy:*  Ensure the correct setup of the used flow duration curve in `HabitatEvaluation/FlowDurationCurves/`. The file structure must correspond to that of the provided template `flow_duration_template.xlsx` and all discharge values need to be positive floats. Review the [HHSI input preparation](HabitatEvaluation#hemakehsi) for details.

	
 - **`ERROR: Could not open workbook.`**
    - *Cause:*   Error raised by the `__init__(self)` function of the `Read()` class in `ProjectMaker/cIO.py`) when the concerned workbook contains errors.
    - *Remedy:*  Ensure the correct usage of the concerned workbook ([*ProjectMaker* Wiki][7]).

	
 - **`ERROR: Could not load newly created Raster of the project area.`**
    - *Cause:*   Raised by `set_project_area(self)` of *ProjectMakers*'s `CAUA()` class in `ProjectMaker/cWUA.py` when the converted the project area shapefile is corrupted.
    - *Remedy:*  Ensure that the project was correctly delineated ([Project Area Polygon preparation](ProjectMaker#pminp2)).

	
 - **`ERROR: Could not perform spatial radius operations [...].`**
    - *Cause:*   The `spatial_join_analysis(self, rater, curve_data)` function of the `CovHSI(HHSI)` class (`Habitat Evaluation/cHSI.py`) raises this error message when one or several spatial calculations failed, including `arcpy.RasterToPoint_conversion[...]*, `arcpy.SpatialJoin_analysis[...]* and / or  `arcpy.PointToRaster_conversion[...]*.
    - *Remedy:*  Ensure that the cover input files and habitat suitability (curve) parameters are properly defined according to [CoverHSI](HabitatEvaluation#hemakecovhsi).

	
 - **`ERROR: Could not process information from [...].`**
    - *Cause:*   The `main()` function in `ProjectMaker/s40_compare_wua.py` raises this error message when it could not calculate the annually usable habitat area for condition or (set of) discharge(s).
    - *Remedy:*  Ensure that the variable (parameters) are properly defined according to [ProjectMaker Quick GUIde](ProjectMaker#pmquick) and that the [*HabitatEvaluation*][6] module contains the required information.

		
 - **`ERROR: Could not read parameter type [...] from Fish.xlsx.`**
    - *Cause:*   The `get_hsi_curve(self, species, lifestage, par)` function of the `Fish()` class (`HabitatEvaluati on/cFish.py`) raises this error message when it cannot read a habtiat suitability curve from `Fish.xlsx`.
    - *Remedy:*
        + Ensure that`HabitatEvaluation/.templates/Fish.xlsx` is not opened in any other program.
        + Ensure that a habitat suitability curve is defined in `Fish.xlsx` for the considered hydraulic or cover parameter according to [HabitatEvaluation Fish section](HabitatEvaluation#hefish).
	
	
- **`ERROR: Could not read source project (...)`**
    - *Cause:*   A module cannot find a project for mapping when it tries to open `aprx_origin = arcpy.mp.ArcGISProject(self.ref_lyt_dir + "module_name.aprx")`.
    - *Remedy:*  Ensure that the source project `aprx_origin` exists (quoted in ERROR-message brackets) and not opened in any other application (e.g., *ArcPro Desktop*). If the source (origin) project is missing, re-download it from the [source code][sourcecode].
    

	
 - **`ERROR: Could not retrieve reach coordinates.`**
    - *Cause:*   The automated terrain modification with grading and/or widen features in the `modification_manager(self, feat_id)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModifyTerrain.py` raises this error when the reach extents defined in `ModifyTerrain/.templates/computation_ex tents.xlsx` are not readable. In particular, the command `self.reader.get_reach_coordinates(self.reaches.dict_id_int_id[self.current_reach_id])` caused the error.
    - *Remedy:*
        + Follow the instructions in [reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches) for correct reach definitions.
	        + If the [*ModifyTerrain*][5] module is externally loaded, ensure the correct definition of features and feature shortnames (see the [alternative run options for the *ModifyTerrain* module](ModifyTerrain#mtaltrun)).

	
 - **`ERROR: Could not run AUA analysis.`**
    - *Cause:*   The `main()` function in `ProjectMaker/s40_compare_wua.py` raises this error message when it could not calculate AUA.
    - *Remedy:*  Trace back warning and other error messages. Ensure the correct definition of parameters, creation of required geodata, and file naming ([*ProjectMaker* Wiki][7]))

	
 - **`ERROR: Could not save best lifespan raster.`**
    - *Cause:*   Raised by `identify_best_features(self)` of [*MaxLifespan*][4]'s `ArcpyContainer()` class in `MaxLifespan/cActionAssessment.py` when the calculated internal best lifespan raster is corrupted.
    - *Remedy:*
        + Check prior WARNING and ERROR messages.
	        + Ensure that neither the directory `MaxLifespan/.cache/` nor the directory `MaxLifespan/Output/` or their contents are in use by other programs.

	
 - **`ERROR: Could not save CSI raster associated with ...`**
    - *Cause:*   Raised by `make_chsi_hydraulic(self, fish)` of [*HabitatEvaluation*][6]'s `CHSI()` class in `HabitatEvaluation/cHSI.py` when the calculated cHSI raster is empty or corrupted.
    - *Remedy:*
        + Ensure that neither the directory `HabitatEvaluation/.cache/` nor the directory `HabitatEvaluation/AUA/` or their contents are used by another program.
        + Review the input settings according to [HabitatEvaluation Quick GUIde](HabitatEvaluation#hegui).

	
 - **`ERROR: Could not save cover / H HSI [...] raster ...`**
    - *Cause:*   Raised by `make_hhsi(self, fish_applied)` of [*HabitatEvaluation*][6]'s `HHSI()` class in `HabitatEvaluation/cHSI.py` when the calculated HHSI raster is empty or corrupted.
    - *Remedy:*
        + Ensure that no other software uses data from neither the `HabitatEvaluation/` nor the `RiverArchitect/01_Conditions/` directories.
        + Review the input flow velocity and depth rasters according to the [Conditions / Input Rasters section](Signposts#conditions).

	
 - **`ERROR: Could not save WORKBOOK.`**
    - *Cause:*   The `main()` function in `ProjectMaker/s40_compare_wua.py` raises this error message when it could not save `AUA_evaluation*_unit*.xlsx`.
    - *Remedy:*  Ensure that the workbook exists, has valid contents, and is not opened by another program.

		
 - **`ERROR: Could not save AUA-CHSI raster.`**
    - *Cause:*   Raised by `calculate_wua(self)` of [*HabitatEvaluation*][6]'s `CHSI()` class in `HabitatEvaluation/cHSI.py` when the calculated cHSI raster is empty or corrupted.
    - *Remedy:*
        + Ensure that the AUA threshold has a meaningful value between 0.0 and 1.0 ([HabitatEvaluation Intro](HabitatEvaluation)).
        + Ensure that neither the directory `HabitatEvaluation/.cache/` nor the directory `HabitatEvaluation/AUA/` or their contents are in use by other programs.
        + Review the input settings according to [HabitatEvaluation Quick GUIde](HabitatEvaluation#hegui).

	
 - **`ERROR: Could not load existing Raster of the project area.`**
    - *Cause:*   Raised by `set_project_area(self)` of *ProjectMakers*'s `CAUA()` class in `ProjectMaker/cWUA.py` when it found a raster that delineates the project area, but this raster is corrupted. The function requires the shapefile to raster conversion to limit applicable rasters to the project extent range, which is done with raster calculator operations.
    - *Remedy:*
        + Ensure that the project was correctly delineated ([Project Area Polygon preparation](ProjectMaker#pminp2)).
        + Manually inspect the project delineation raster.

	
 - **`ERROR: Could not transfer net AUA gain.`**
    - *Cause:*   The `main()` function in `ProjectMaker/s40_compare_wua.py` raises this error message when it could not copy the calculated AUA from `AUA_evaluation*_unit*.xlsx` to **`REACH_stn_costs_vii.xlsx`**.
    - *Remedy:*  Open `AUA_evaluation*_template_unit*.xlsx` and verify the calculated values. Trace back potential error sources in the CHSI rasters `/HabitatEvaluation/` folder and other error messages.
	
	
 - **`ERROR: Could not transfer AUA data for [FISH].`**
    - *Cause:*   The `main()` function in `ProjectMaker/s40_compare_wua.py` raises this error message when it could not retrieve AUA data from the `/HabitatEvaluation/AUA/` module to  `AUA_evaluation*_unit*.xlsx`.
    - *Remedy:*  Open `AUA_evaluation*_template_unit*.xlsx` and verify the calculated values. Trace back potential error sources in the CHSI rasters `/HabitatEvaluation/` folder and other error messages.
	
	
 - **`ERROR: Could not write value to CELL [...]`**
    - *Cause:*   Error raised by the `write_data_cekk(self, column, row, value)` function of the `Write()` class in `HabitatEvaluation/cHabitatIO.py`) when it cannot write a value to `RiverArchitect/HabitatEvaluation/AUA/`condition_fill*.xlsx`.
    - *Remedy:*  Close all applications that may use `RiverArchitect/HabitatEvaluation/AUA/CONDITION_fill.xlsx`. Detailed information on [*HabitatEvaluation*][6] workbook outputs are available in the [HHSI input preparation](HabitatEvaluation#hemakehsi) section.

	
 - **`ERROR: Could not write AUA data for [FISH].`**
    - *Cause:*   The `main()` function in `ProjectMaker/s40_compare_wua.py` raises this error message when it could not write the calculated AUA to when it cannot write a value to `AUA_evaluation_template_unit.xlsx`.
    - *Remedy:*  Ensure that the workbook is not opened by another program and / or visually verify that the concerned `CHSI* rasters contain valid values.

	
 - **`ERROR: Cover raster calculation (check input data).`**
    - *Cause:*   Raised by `call_analysis(self, curve_data)` of [*HabitatEvaluation*][6]'s`CovHSI(HHSI)` class in `HabitatEvaluation/cHSI.py` when the cover HSI raster calculation failed.
    - *Remedy:*   Ensure that the input geofiles (raster or shapefile) are correctly set up according to [CoverHSI](HabitatEvaluation#hemakecovhsi).
	
	
 - **`ERROR: Extent is not FLOAT. Substituting to extent = 7000.00.`**
    - *Cause:*   Raised by the `save_design(self, name)` or`save_lifespan(self, name)` functions of the `arcpyAnalysis* class in either `LifespanDesign/cLifespanDesignAnalysis.py` when the output folder for rasters (the folder directory is stated in the logfile) contains rasters of the same name which cannot be deleted.
    - *Remedy:*  Ensure that no other program uses the raster output folder and consider moving existing files in that folder to `LifespanDesign/Products/Rasters/CONDITION`.

	
 - **`ERROR: Existing files are locked. Consider deleting [...] file structure.`**
    - *Cause:*   Raised by the `get_map_extent(self, direction)` function of the `Info()` class in either `LifespanDesign/cReadInpLifespan.py` or `MaxLifespan/cReadActionInput.py` when `mapping.inp` has bad assignments of *x*-*y* coordinates (not a number).
    - *Remedy:*  See `ERROR: Bad call of map centre coordinates ... *

	
 - **`ERROR: Failed calling *PAR* analysis of *FEATURE*.`**
    - *Cause:*   Special case of **`ERROR: Function analysis`**, which may occur after code modifications.
    - *Remedy:*
        + Make sure that The `self.parameter_list`s of features ([Code Extension / Extend Features within the *LifespanDesign* module](LifespanDesign-code)) has valid entries that also occur in `analysis_call(*args)` (`LifespanDesign/feature_analysis.py`).
	        + Make sure that valid function names exist in `LifespanDesign/cLifespanDesignAnalysis.py` ([Add analysis within the *LifespanDesign* module](LifespanDesign-code#addana)).

	
 - **`ERROR: Failed to access computation_extents.xlsx.`**
    - *Cause:*   Error raised by the `get_reach_coordinates(self, internal_rach_id)` function of the `Read()` class in `Mod ifyTerrain/cReadTerrainIO.py`) when the reach coordinate spreadsheet (`ModifyTerrain/.templates/computation_extents.xlsx`) could not be read.
    - *Remedy:*  Ensure correct setup of `ModifyTerrain/.templates/computation_extents.xlsx` ([reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches)).

	
 - **`ERROR: Failed to access /load  Fish.xlsx / Q_def_hab ...`**
    - *Cause:*   Error raised by the `open_wb(self)` and`make_condition_xlsx(self, fish_sn)` functions of the `Read()` class in `HabitatEvaluation/cHabitatIO.py`) when the template workbook contains errors.
    - *Remedy:*  Ensure the correct usage of `HabitatEvaluation/.templates/Fish.xlsx` ([HabitatEvaluation Fish section](HabitatEvaluation#hefish)) and the completeness of `HabitatEvaluation/.templates/Q_def_hab_template_si.xlsx` and `HabitatEvaluation/.templates/Q_def_hab_template_us.xlsx`. If either template workbook is corrupted or does not exist, re-install missing files.

	
 - **`ERROR: Failed to access WORKBOOK.`**
    - *Cause:*   Error raised by the `write_volumes(self, ...)` function of the `Writer()` class in `.site_packages/riverpy/cTerrainIO.py`) or the `__init__(..)` function of *ProjectMakers*'s `Read()` class in `ProjectMaker/cIO.py` when The `WORKBOOK` is inaccessible or locked by another program.
    - *Remedy:*  Ensure that the concerned workbook exists and no other program uses the workbook.

	
 - **`ERROR: Failed to add raster.`**
    - *Cause:*   Raised by `read_hyd_rasters(self)` of [*HabitatEvaluation*][6]'s `HHSI()` class in `HabitatEvaluation/cHSI.py` when is could not find hydraulic input rasters.
    - *Remedy:*
        + Ensure that no other software uses data from neither the `HabitatEvaluation/` nor the `RiverArchitect/01_Conditions/` directories.
        + Review the input flow velocity and depth rasters according to the [Conditions / Input Rasters section](Signposts#conditions).

	
 - **`ERROR: Failed to create WORKBOOK.`**    - *Cause:*   Error raised by the `write_volumes(self, ...)` function of the `Writer()` class in `.site_packages/riverpy/cTerrainIO.py`) when the `template` it could not add new sheets in `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or write to copies of `ModifyTerrain/Output/Spreadsheets/volume_template.xlsx`.
    - *Remedy:*  Trace back earlier error messages, ensure that no other program locked `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` and ensure that `ModifyTerrain/Output/Spreadsheets/volume_template.xlsx` was not deleted.

	
 - **`ERROR: Failed to open Fish.xlsx. Ensure that the workbook is not open.`**
    - *Cause:*   Raised by the `edit_xlsx(self)` function of the `Fish()` class in `HabitatEvaluation/cFish.py` when  `HabitatEvaluation/.templates/Fish.xlsx` is opened by another program or non-existent.
    - *Remedy:*  Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx` exists and close any software that may use the workbook.

	
 - **`ERROR: Failed to read coordinates from computation_extents.xlsx (return 0).`**
    - *Cause:*   Error raised by the `get_reach_coordinates(self, internal_rach_id)` function of the `Read()` class in `.site_packages/riverpy/cTerrainIO.py`) when the reach coordinate spreadsheet (`ModifyTerrain/.templates/computation_extents.xlsx`) contains invalid data.
    - *Remedy:*  Ensure correct setup of `ModifyTerrain/.templates/computation_extents.xlsx` ([reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches)).

	
 - **`ERROR: Failed to read maximum depth to water value for [...].`**
    - *Cause:*   Error raised by the `lower_dem_for_plants* function of the `ModifyTerrain* class in `ModifyTerrain/cModifyTerrain.py`) when the threshold workbook (`LifespanDesign/.templates/thresh old_values.xlsx`) is not accessible or does not contain values for *Depth to groundwater (min) / max*  contains invalid data.
    - *Remedy:*  Ensure the correct setup of `LifespanDesign/.templates/threshold_values.xlsx` ([Modify Threshold Values within the *LifespanDesign* module](LifespanDesign#modthresh)). Note that *ModifyTerrain* starts reading depth to ground water values column by column, until it meets a non-numeric value.

	
 - **`ERROR: Failed to save PDF map assembly.`**
    - *Cause:*   The `make_pdf_maps(self, *args)` function of the `Mapper* class in `MaxLifespan/cMapper.py` or `ModifyTerrain/cMapper.py` raises this error when the map assembly is corrupted.
    - *Remedy:*  Ensure that no other program accesses the `MaxLifespan/.cache/`, `ModifyTerrain/.cache/` or `MaxLifespan/Output/`, `ModifyTerrain/Output/` directories or their contents.

	
 - **`ERROR: Failed to save WORKBOOK.`**
    - *Cause:*   Raised by `calculate_wua(self)` of [*HabitatEvaluation*][6]'s `CHSI()` class in `HabitatEvaluation/cHSI.py` when it could not save `CONDITION_*fill*.xlsx`.
    - *Remedy:*  Ensure that no other software uses `HabitatEvaluation/AUA/CONDITION_fill.xlsx`.

	
 - **`ERROR: Failed to set reach extents -- output is corrupted.`**
    - *Cause:*   The automated terrain modification with grading and/or widen features in the `lower_dem_for_plants(self, feat_id, extents)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModifyTerrain.py` raises this error when the reach extents defined in `ModifyTerrain/.templates/computation _extents.xlsx` are not readable.
    - *Remedy:*  Follow the instructions in [reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches) for correct reach definitions.

	
 - **`ERROR: Feature identification failed. Using default layout.`**
    - *Cause:*   Raised by `choose_ref_layout(self, feature_type)` of [*MaxLifespan*][4]'s `Mapper` class in `MaxLifespan/cMapActions.py` when there no layout could be assigned to The  `feature_type` argument. The  `feature_type` argument is not either `"terraforming"`, `"plantings"`, `"bioengineering"`, or `"maintenance"`.
    - *Remedy:*
        + If code was modified: Ensure that the new feature set can be recognized by the `choose_ref_layout(self, feature_type)` function. If needed, expand the `if* statement by the new feature set.
        + Check consistency of suspected lifespan/design rasters, the correctness of lifespan/design input directory definitions ([MaxLifespan Quick GUIde](MaxLifespan#actquick)) and if needed re-run lifespan/design Raster Maker.

	
 - **`ERROR: FEAT SHORTNAME contains non-valid data or is empty.`**
    - *Cause:*   Raised by `get_design_data(self)` in `MaxLifespan/cActionAssessment.py` when the  feature `shortname` raster is empty or the `shortname* itself does not match the code conventions.
    - *Remedy:*        
        + If code was modified: Review code modifications and ensure to define feature `shortname`s as listed in the [River Design and Restoration Features pages](River-design-features#featoverview). If a new feature was added, it also needs to be appended in the container lists (`self.id_list, self.threshold_cols, self.name_list`) of the `Feature()` class in `.site_packages/riverpy/cDefinit ions.py`. A new feature also requires modifications of the `RiverArchitect/LifespanDesign/.templates/threshold_values.xlsx` spreadsheet ([Modify Threshold Values within the *LifespanDesign* module](LifespanDesign#modthresh)), in line with the column state in the `self.threshold_cols* list of the `Feature()` class.
        + Check consistency of suspected lifespan/design rasters, the correctness of lifespan/design input directory definitions ([MaxLifespan Quick GUIde](MaxLifespan#actquick)) and if needed re-run lifespan/design Raster Maker.

	
- **`ERROR: Function analysis_call received bad arguments.`**
    - *Cause:*   The `analysis_call(*args)` method in `LifespanDesign/feature_analysis.py` causes this error when it is not able to assign an analysis function based on the provided `parameter_name*. It may come along with `ERROR: .cache folder in use.* or after changes have been effected in the code.
    - *Remedy:*  If the `.cache` folder is in use, delete it manually (works sometimes only after logging of and on). If the error occurs after code modifications, make sure that The `self.parameter_list`s of features ([Code Extension / Extend Features within the *LifespanDesign* module](LifespanDesign-code)) has valid entries that occur in `analysis_call(*args)` (`LifespanDesign/feature_analysis.py`) and that valid function names exist in `LifespanDesign/cLifespanDesignAnalysis.py` ([Add analysis within the *LifespanDesign* module](LifespanDesign-code#addana)).

	
 - **`ERROR: Incoherent data in RAS (raster comparison).`**
    - *Cause:*   Raised by `compare_raster_set(self, ...)` function of the `arcpyAnalysis()` class in `LifespanDesign/cLifespanDesignAnalysis.py` when the provided input raster `RAS` (hydraulic or scour fill or morphological units) are invalid.
    - *Remedy:*
        + Manually open the concerned `RAS` raster and ensure that it complies with the requirements for input rasters stated in the [Conditions / Input Rasters section](Signposts#conditions).
        + Verify that the Rasters defined in `LifespanDesign/.templates/input_definitions.inp` (lines 8 to 18) correspond to the GRID raster names in the select conditions folder in `01_Conditions/`.
	
	
 - **`ERROR: Input file not available.`**
    - *Cause:*   Raised by `get_line_entries(self, line_no)` function of the `Info()` class in `LifespanDesign/cRead InpLifespan.py` when it cannot access input files.
    - *Remedy:*
        + Ensure that the file `LifespanDesign/.templates/input_definitions.inp` exists in the directory `LifespanDesign/.templates/` corresponding to the definitions in the [Input definitions files of the *LifespanDesign* module](LifespanDesign-input-files).
	        + Ensure that the file `mapping.inp` exists in the directory `LifespanDesign/.templates/` corresponding to the definitions in [*LifespanDesign* Output maps](LifespanDesign#outmaps).
	        + In the case of doubts: Replace `LifespanDesign/.templates/input_definitions.inp` and `mapping.inp` with the original files and re-apply modifications strictly following the [Conditions / Input Rasters section](Signposts#conditions).

	
 - **`ERROR: Insufficient data. Check raster consistency and add more flows(?).`**
    - *Cause:*   The `compare_raster_set(self, raster_set, threshold)` function in `LifespanDesign/cLifespanDesignAnalysis.py` raises this error when insufficient hydraulic rasters are provided or when the provided hydraulic rasters have inconsistent data.
    - *Remedy:*
        + Make sure to provide at least two pairs of hydraulic (`u` and `h`) rasters that correspond to two different discharges (one `u` and one `h` raster per discharge).
        + As a rule of thumb: the more hydraulic rasters provided, the better are the lifespan maps.
        + Verify raster and corresponding lifespan definitions in `LifespanDesign/.templates/input_definitions.inp` ([Input definitions files of the *LifespanDesign* module](LifespanDesign-input-files)).

	
 - **`ERROR: Invalid cell assignment for discharge / rasters.`**
    - *Cause:*   Error raised by the `make_condition_xlsx(self, fish_sn)` function of the `Write()` class in `HabitatEvaluation/cHabitatIO.py`) when it cannot write discharge values to `RiverArchitect/HabitatEvaluation/AUA/CONDITION_fill.xlsx`.
    - *Remedy:*  Ensure that the flow duration curve is well defined (see the [HHSI input preparation](HabitatEvaluation#hemakehsi)) and that `RiverArchitect/HabitatEvaluation/AUA/CONDITION_fill.xlsx` is not used by any other application.
	
	
 - **`ERROR: Invalid feature names for column headers.`**
    - *Cause:*   Error raised by the `write_volumes(self, ...)` function of the `Writer()` class in `.site_packages/riverpy/cTerrainIO.py`, when the `template` sheet in the output (template) workbook (`Modify Terrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx`) has inconsistent feature (short-) names.
    - *Remedy:*  Ensure that `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx` contain consistent header names ([output descriptions of the *ModifyTerrain* module](ModifyTerrain#mtoutput)) corresponding to the definitions in the [River Design and Restoration Features pages](River-design-features#featoverview).

	
 - **`ERROR: Invalid feature ID.`**
    - *Cause:*   Error raised by the `__init__(self, ...)` function of the `ThresholdDirector()` class in `/LifespanDesign/cThresholdDirector.py`, when the feature IDs (shortnames) in `/LifespanDesign/.templates/threshold_values.xlsx` are incorrectly defined.
    - *Remedy:*
        + Ensure correct definitions in `/LifespanDesign/.templates/threshold_values.xlsx` ([Modify Threshold Values within the *LifespanDesign* module](LifespanDesign#modthresh)).
	        + Consider replacing corrupted threshold workbooks with the original file.

	
 - **`ERROR: Invalid file name or data.`**
    - *Cause:*   Error raised by the `save_close_wb(self, *args)` function of the `Write()` class in `HabitatEvaluation/cHabitatIO.py`) or `ProjectMaker/cIO.py`) when it cannot save `RiverArchitect/HabitatEvaluation/AUA/CONDITION_fill.xlsx` or a copy of the cost master workbook.
    - *Remedy:*
        + [*HabitatEvaluation*][6]: Close all applications that may use `CONDITION_*fill*.xlsx` and ensure that its template exists. Detailed information on [*HabitatEvaluation*][6] workbook outputs are available in the [HHSI input preparation](HabitatEvaluation#hemakehsi).
			+[*ProjectMaker*][7]:  Close all applications that may use the cost master workbook (`REACH_stn_costs_VERSION.xlsx`) and ensure that it exists. Detailed information are available in [ProjectMaker Cost quantity section](ProjectMaker#pmcq).

	
 - **`ERROR: Invalid interpolation data type (type(Q flowdur) ==  ...)`**
    - *Cause:*   Raised by `interpolate_flow_exceedance(self, Q_value)` of [*HabitatEvaluation*][6]'s `FlowAssessment()` class in `HabitatEvaluation/cHSI.py` when the flow duration curve contains invalid data.
    - *Remedy:*  Ensure the correct setup of the used flow duration curve in `HabitatEvaluation/FlowDurationCurves/`. The file structure must correspond to that of the provided template `flow_duration_template.xlsx`. Review the [HHSI input preparation](HabitatEvaluation#hemakehsi) for details.

	
 - **`ERROR: Invalid x-y coordinates in mapping.inp`**
    - *Cause:*   The `make_pdf_maps(self, *args)` function of the `Mapper* class in `MaxLifespan/cMapActions.py` raises this error when `MaxLifespan/.templates/mapping.inp` contains invalid map definitions (extents).
    - *Remedy:*  Ensure the definitions of `MaxLifespan/.templates/mapping.inp` analog to the descriptions of the [*LifespanDesign*][3] module in [*LifespanDesign* Output maps](LifespanDesign#outmaps).

	
 - **`ERROR: Invalid x-y coordinates in reach spreadsheet.`**
    - *Cause:*   The `map_custom(self, input_ras_dir, *args)`,`map_reach(self, reach_id, feature_id, *args)` functions of the `Mapper* class in `ModifyTerrain/cMapModifiedTerrain.py` raises this error when the reach definition spreadsheet (`ModifyTerrain/.templates/computation_extents.xlsx`) contains invalid coordinates.
    - *Remedy:*  Ensure the definitions in `ModifyTerrain/.templates/computation_extents.xlsx` correspond to the descriptions in [reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches), using consistent coordinate and unit systems.

	
 - **`ERROR: Invalid xy-extents.`**
    - *Cause:*   The `map_custom(self, input_ras_dir, *args)`,`map_reach(self, reach_id, feature_id, *args)` functions of`Mapper()` class (`ModifyTerrain/cMapModifiedTerrain.py` raises this error message when the customary defined DEM raster is corrupted.
    - *Remedy:*  Ensure that customary defined DEM rasters are non-empty rasters with coherent coordinate and units systems and that rasters are in the stated directory for customary DEMs (default directory: `ModifyTerrain/Input/DEM/CONDITION/`), as described in the [layout preparation for the *ModifyTerrain* module](ModifyTerrain#mtlyt).

	
 - **`ERROR: Invalid keyword for feature type.`**
    - *Cause:*   The `Manager` class in `MaxLifespan/cFeatureActions.py` raises this error when it received a `feature_type` argument that is not `"terraforming"`, `"plantings"`, `"bioengineering"`, or `"maintenance"`. The error may occur either after code modifications or when`geo_file_maker(condition, feature_type, *args)` in `MaxLifespan/action_planner.py` was executed as standalone or imported as a package in an external application.
    - *Remedy:*
        + Ensure that code extensions comply with coding conventions and instructions in the [MaxLifespan module code modification possibilities](MaxLifespan#actcode). 
        + Ensure that external calls of `geo_file_maker(condition, feature_type, *args)` contain an acceptable  `feature_type` (i.e., `feature_type=` either  `"terraforming"`, `"plantings"`, `"bioengineering"`, or `"maintenance"`).

	
 - **`ERROR: Lifespan data fetch failed.`**
    - *Cause:*   The `get_lifespan_data(self)` or`get_design_data(self)` function of the `ArcpyContainer` class in `MaxLifespan/cActionAssessment.py` raise this error when it could not retrieve lifespan or design maps from the defined lifespan/design input directory.
    - *Remedy:*
        + Check lifespan/design folder definitions (review [MaxLifespan Quick GUIde](MaxLifespan#actquick)).
        + Ensure that lifespan and/or design rasters are in the defined folder.

	
 - **`ERROR: Mapping failed.`**
    - *Cause:*   The function`make_pdf_maps(self, *args)` (`LifespanDesign/cMapLifespanDesign.py` or `MaxLifespan/cMapActions.py`) or`map_custom(self, input_ras_dir, *args)`,`map_reach(self, reach_id, feature_id, *args)` (`ModifyTerrain/cMapModifiedTerrain.py`) raise this error message when it could not create `PDF` maps. 
    - *Remedy:*
        + *LifespanDesign (1)*: The layout files in `LifespanDesign/Output/Mapping/CONDITION/Layouts/` are either corrupted or non-existent. Re-run`Layout Maker* or successively re-run`Raster Maker* and`Layout Maker*. Follow exactly the instructions for preparing map files (see the [*LifespanDesign* Output maps](LifespanDesign#outmaps)).
        + *LifespanDesign (2)*: Make sure that the file `legend.ServerStyle* exists in `LifespanDesign/Output/Mapping/.ReferenceLayouts`
        + [*MaxLifespan*][4]: Ensure consistent layout files in `MaxLifespan/.templates/layouts/` (see the [MaxLifespan module's layout and maps](MaxLifespan#actoutmaps)) and trace back earlier warning and error messages.
        + [*ModifyTerrain*][5]: Ensure consistent layout files in `ModifyTerrain/Input/Layouts/` (see the [layout preparation for the *ModifyTerrain* module](ModifyTerrain#mtlyt)) and trace back earlier warning and error messages.

	
 - **`ERROR: Map layout preparation failed.`**
    - *Cause:*   The `prepare_layout(self)` functions of`Mapper()` classes (`LifespanDesign/cMapLifespanDesign.py`, `MaxLifespan/cMapActions.py` or `ModifyTerrain/cMapModifiedTerrain.py`) raise this error message when they encounter problems with either the provided rasters or layout (`.mxd`) files.
    - *Remedy:*
        + [*LifespanDesign*][3]: If a layout (`.mxd`) in `LifespanDesign/Output/Mapping/.ReferenceLayouts/` was modified, ensure similar layer structures in the `.mxd` files corresponding to the existing templates  (default directory: `LifespanDesign/Output/Rasters/CONDITION/`) or layout templates (`.mxd` files in `LifespanDesign/Output/Mapping/.ReferenceLayouts`).
        + [*MaxLifespan*][4]: Ensure that all relevant `.mxd` layouts (`"terraforming"`, `"plantings"`, `"bioengineering"`, or `"maintenance"`) are contained in the `MaxLifespan/.templates/layouts/` directory (see also the [MaxLifespan module's layout and maps](MaxLifespan#actoutmaps)). If needed, add new layouts after code modifications (the [MaxLifespan module code modification possibilities](MaxLifespan#actcode)).
	    + [*ModifyTerrain*][5]: Ensure that a layout template exists (explanations in the [layout preparation for the *ModifyTerrain* module](ModifyTerrain#mtlyt)).

	
 - **`ERROR: Mapping could not assign xy-values. Undefined zoom.`**
    - *Cause:*   Error raised by the `zoom2map(self, xy)` functions of the `Mapper()` classes (`LifespanDesign/cMapLifespanDesign.py`, `MaxLifespan/cMapActions.py` or `ModifyTerrain/cMapModifiedTerrain.py`) when it receives a bad format of *x*-*y* values.
    - *Remedy:*
        + Ensure the correct format of `mapping.inp` ([*LifespanDesign*][3] or [*MaxLifespan*][4] modules) corresponding to the definitions in [*LifespanDesign* Output maps](LifespanDesign#outmaps).
        + Ensure correct setup of `ModifyTerrain/.templates/computation_extents.xlsx` ([reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches)).

	
 - **`ERROR: Missing (or wrong format of) raster input definitions.`**
    - *Cause:*   Raised by `get_line_entries(self, line_no)` function of the `Info()` class in `LifespanDesign/cRead InpLifespan.py` when  `LifespanDesign/.templates/input_definitions.inp` is corrupted.
    - *Remedy:*  Ensure that the file `LifespanDesign/.templates/input_definitions.inp` exists in the directory `LifespanDesign/.templates/` corresponding to the definitions in the [Input definitions files of the *LifespanDesign* module](LifespanDesign-input-files). In case of doubts: Replace `LifespanDesign/.templates/input_definitions.inp` with the original file and re-apply modifications strictly following the [Conditions / Input Rasters section](Signposts#conditions).

	
 - **`ERROR: Multiple openings of Fish.xlsx. Close all office apps ...`**
    - *Cause:*   Raised by the `assign_fish_names(self)` function of the `Fish()` class in `HabitatEvaluation/cFish.py` when  `HabitatEvaluation/.templates/Fish.xlsx` is opened by another program or non-existent.
    - *Remedy:*  Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx` exists and close any software that may use the workbook.

	
 - **`ERROR: No HSI assigned for parameter type ...`**
    - *Cause:*   Raised by the `get_hsi_curve(self, species, lifestage, par)` function of the `Fish()` class in `Habitat Evaluation/cFish.py` when `HabitatEvaluation/.templates/Fish.xlsx` it expected a habitat suitability curve for `par*, but it could not find values..
    - *Remedy:*  Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx` has valid contents according to [HabitatEvaluation Fish section](HabitatEvaluation#hefish).

	
 - **`ERROR: No custom (DEM/feature) raster found.`**
    - *Cause:*   The `map_custom(self, input_ras_dir, *args)` function of`Mapper()` class (`ModifyTerrain/cMapModifiedTerrain.py` raises this error message when it cannot find customary defined DEM rasters (default directory: `ModifyTerrain/Input/DEM/CONDITION/`).
    - *Remedy:*  Ensure that customary defined DEM rasters are in the stated directory for customary DEMs (default directory: `ModifyTerrain/Input/DEM/CONDITION/`), as described in the [layout preparation for the *ModifyTerrain* module](ModifyTerrain#mtlyt).

		
 - **`ERROR: No HSI assigned for parameter type ...`**
    - *Cause:*   Raised by the `get_hsi_curve(self, species, lifestage, par)` function of the `Fish()` class in `Habitat Evaluation/cFish.py` when  `HabitatEvaluation/.templates/Fish.xlsx` it expected a habitat suitability curve for `par*, but it could not find values..
    - *Remedy:*  Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx` has valid contents according to [HabitatEvaluation Fish section](HabitatEvaluation#hefish).
	
	
 - **`ERROR: No layout template found (feature ID: FEAT).`**
    - *Cause:*   Error raised by the `choose_ref_layout(self, feature_id, volume_type)` function of the `Mapper()` class in `ModifyTerrain/cMapModifiedTerrain.py` when it cannot match layout files in `ModifyTerrain/Input/Layouts/CONDITION/` for the feature shortname `FEAT` and a`neg* or`pos` string.
    - *Remedy:*  Ensure that a layout is available in `ModifyTerrain/Input/Layouts/CONDITION/` according to the descriptions in the [layout preparation for the *ModifyTerrain* module](ModifyTerrain#mtlyt).
    - 
    
- **`ERROR: No project/layout available (...).`**
    - *Cause:*   Error raised by mapping routines when map making without project file (*.aprx*) or layout file (*.mxd*) is invoked.
    - *Remedy:*  Using the [LifespanDesign][3] module, ensure to run the `Layout Maker` first.

	
 - **`ERROR: *PAR* - raster copy to Output/Rasters folder failed.`**
    - *Cause:*   The `.cache` folder does not exist or does not contain GRID rasters or the output folder is not accessible. This error is likely to occur when other errors occurred previously. 
    - *Remedy:* 
        + Follow trouble shooting of other error messages and re-run.
        + Avoid modifications of any folder in the code directory while the program is running, in particular, `.cache`, `01_Conditions/`, `LifespanDesign/Output/Rasters/` and `LifespanDesign/Output/Mapping/`.

	
 - **`ERROR: Raster copy to Output folder failed.`**
    - *Cause:*   The `save_rasters(self)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModifyTerrain.py` raises this error when saving a terrain differences or new DEM raster failed.
    - *Remedy:*  Refer to the error `ERROR: Raster could not be saved.` message.

	
 - **`ERROR: Raster could not be saved.`**
    - *Cause:*   The `save_rasters(self)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModifyTerrain.py` raises this error when a terrain differences or new DEM raster is corrupted.
    - *Remedy:*  Potential reasons for corrupted rasters are:
        + The computed volume difference or new DEM raster is empty or contains `NoData` pixels only. The design parameters or raster of the concerned feature need to be reviewed.
        + The `ModifyTerrain/.cache/` folder is locked by another program. Close potential applications, and if necessary, reboot the system.
        + If `ModifyTerrain/.cache/` was not empty before the module execution, error may occur. Manually delete `ModifyTerrain/.cache/` if it still exists after a run task.
        + The directory `ModifyTerrain/Output/Rasters/CONDITION/` was deleted or it is locked by another program. Ensure that the directory exists and no other program uses `ModifyTerrain/Output/Rasters/CONDITION/` or its contents.


	
 - **`ERROR: Raster identification failed. Omitting layout creation of ...`**
    - *Cause:*   Error message raised by the `choose_ref_layout(self, raster_name)` function in `LifespanDesign/cMapLifespanDesign.py` when it cannot assign a layout template from `LifespanDesign/Output/Mapping/.ReferenceLayouts` to a raster (default storage directory: `LifespanDesign/Output/Rasters/CONDITION/`).
    - *Remedy:* 
        + If a layout (`.mxd`) in `LifespanDesign/Output/Mapping/.ReferenceLayouts/` was modified, make sure to implement changes also in the `choose_ref_layout(self, raster_name)` function (`LifespanDesign/cMapLifespanDesign.py`).
        + If a new output raster type results from modifications or extensions of the parameters, analysis or feature methods ([Code Extension / Extend Features within the *LifespanDesign* module](LifespanDesign-code)), ensure that the conditional phrases in`choose_ref_layout(self, raster_name)` (`LifespanDesign/cMapLifespanDesign.py`) can identify it and assign an existing layout (`.mxd`) from `LifespanDesign/Output/Mapping/.Referen ceLayouts/` .

	
 - **`ERROR: Received request for volume calculation but not input directory ...`**
    - *Cause:*   The `__call__(self, *args)` function of the `ModifyTerrain()` class in `ModifyTerrain/cModifyTerrain.py` raises this error when it received `args[0] = True* (enable volume calculator only), but no input directory for a modified terrain is given (missing `args[1] = DIRECTORY`). This error may occur if the code was modified or called externally.
    - *Remedy:*  Ensure that the input directory of manually modified (Customary Feature) raster DEMs (default: `ModifyTerrain/Input/DEM/CONDITION/`) is correctly passed to the [*ModifyTerrain*][5] object.

	
 - **`ERROR: Scale is not INT. Substituting scale: 2000.`**
    - *Cause:*   Raised by `get_map_scale(self)` function of the `Info()` class in either `LifespanDesign/cReadInpLifespan.py` or `MaxLifespan/cReadActionInput.py` when it cannot interpret the value assigned to the map scale.
    - *Remedy:*  Ensure that the file `mapping.inp` (in `LifespanDesign/.templates/` or `MaxLifespan /.templates/`) has a correct assignment of the map scale according to the descriptions in [*LifespanDesign* Output maps](LifespanDesign#outmaps).

	
 - **`ERROR: Shapefile conversion failed.`**
    - *Cause:*   Raised by `calculate_wua(self)` of [*HabitatEvaluation*][6]'s `CHSI()` class in `HabitatEvaluation/cHSI.py` when it could not convert the CHSI raster to a shapefile.
    - *Remedy:*
        + Ensure that the AUA threshold has a meaningful value between 0.0 and 1.0 ([HabitatEvaluation Intro](HabitatEvaluation)).
        + Ensure that neither the directory `HabitatEvaluation/.cache/` nor the directory `HabitatEvaluation/AUA/` or their contents are in use by other programs.
        + Review the input settings according to [HabitatEvaluation Quick GUIde](HabitatEvaluation#hegui).
        + Follow up earlier error messages.

	
 - **`ERROR: TEMPLATE sheet does not exist.`**
    - *Cause:*   Error raised by the `write_volumes(self, ...)` function of the `Writer()` class in `.site_packages/riverpy/cTerrainIO.py`) or the `make_condition_xlsx(self, fish_sn)` of the `Write()` class in `HabitatEvaluation/cHabitatIO.py`) when the `template` sheet in the output (template) workbooks (`Modi fyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx`, `...volume_tem plate.xlsx` or `HabitatEvaluation/.templates/Q_def_hab_template_....xlsx`) are corrupted.
    - *Remedy:*
        + [*ModifyTerrain*][5]: Ensure that `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx` contain the `template` sheet ([output descriptions of the *ModifyTerrain* module](ModifyTerrain#mtoutput)).
        + [*HabitatEvaluation*][6]: Ensure that `HabitatEvaluation/.templates/Q_def_hab_template_....xlsx` contains the `summary` sheet; re-install the templates if necessary.

	
- **`ERROR: u/h/hyd--raster analysis does not accept ras_*name* raster.`**
    - *Cause:*   Internal programming error: A parameter module called a raster which does not match the batch processing hierarchy.
    - *Remedy:*  Move new model downward in the processing hierarchy and avoid calling an u/h/hyd--raster with the optional argument `raster_info*.

	
 - **`ERROR: Volume value assignment failed.`**
    - *Cause:*   Error raised by the `write_volumes(self, ...)` function of the `Writer()` class in `.site_packages/riverpy/cTerrainIO.py`) when it received invalid volume data.
    - *Remedy:*  Ensure that no other program uses `ModifyTerrain/Output/Spreadsheets/CONDITION_volume.xlsx` and trace back earlier errors (modified DEM rasters may be corrupted).

	
 - **`ERROR: Writing failed.`**
    - *Cause:*   Error raised by the `write_volumes(self, ...)` function of the `Writer()` class in `.site_packages/riverpy/cTerrainIO.py`) when the `template` it could not add new sheets in `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or write to copies of `ModifyTerrain/Output/Spreadsheets/volume_template.xlsx`.
    - *Remedy:*  See error message `ERROR: Failed to create WORKBOOK*.

	
 - **`ERROR: Wrong format of lifespan list (.inp)`**
    - *Cause:*   Raised by `lifespan_read(self)` (in `LifespanDesign/cReadInpLifespan.py`) when the lifespan list in `LifespanDesign/.templates/input_definitions.inp` has a wrong format or is empty.
    - *Remedy:*  Ensure that the file `LifespanDesign/.templates/input_definitions.inp` (in `LifespanDesign/.templates/`) contains a lifespan list (return periods list) with not more than six comma-separated entries according to the definitions in the [Input definitions files of the *LifespanDesign* module](LifespanDesign-input-files).

	
 - **`ExceptionERROR: (arcpy) [...].`**
    - *Cause:*   The error is raised if any `arcpy* application of any module encountered problems; e.g., The `analysis_...` and `design_...` functions in `LifespanDesign/cLifespanDesignAnalysis.py` raise this error when raster calculations could not be performed. Missing rasters, bad raster assignments or bad raster calculation expressions are possible reasons. The error can also occur when the `Spatial* license is not available.
    - *Remedy:*
        + Make sure that a `Spatial* license is available.
        + Trace back previous error and warning messages.
        + Verify raster calculation expressions in concerned`analysis_...` and `design_...` functions  (`LifespanDesign/cLifespanDesignAnalysis.py`).
        + Verify raster definitions in concerned`analysis_...` and `design_...` functions (`LifespanDesign/cLifespanDesignAnalysis.py`).
        + Verify raster definitions of used parameters (`cParameters.py` and input files `*.inp` according to the [Conditions / Input Rasters section](Signposts#conditions)).
        + If further system errors are stated, trace back error messages.

	
 - **`ExceptionERROR: Cannot find package files [...].`**
    - *Cause:*   The program cannot retrieve the listed internal files.
    - *Remedy:*  Check the installation of the package and its file structure according to the [Requirements stated in the *Introduction and Installation*](Installation#req).

	
 - **`ExceptionERROR: Cannot open reference (condition) ...`**
    - *Cause:*   Raised by the `ModifyTerrain()` class (`__init__(self,condition, feature_type, *args)`) in `ModifyTerrain/cModifyTerrain.py` when it cannot find a `...* raster in `01_Conditions/CONDITION/` (or other user defined input directory), where `...* is either a `dem` or a `wt_depth_base` raster. A `wt_depth_base` raster is required for automated terrain modification after grading and/or widen features. 
    - *Remedy:*  Ensure that the missing raster (`dem` or a `wt_depth_base`) exists in `01_Conditions/CONDITION/`, or if applies, the user defined input directory. If no `wt_depth_base` raster is available, the terrain modification of grading and/or widen features cannot be automated. In this case, consider adding a new DEM automation function (explained in the [Add Routine section in the *ModifyTerrain* module](ModifyTerrain#addmtmod)) or modifying the DEM manually.

	
 - **`ExceptionERROR: Could not find base raster for assigning lifespans.`**
    - *Cause:*   Raised by [*MaxLifespan*][4]'s `ArcpyContainer()` class (`__init__(self,condition, feature_type, *args)`) in `MaxLifespan/cActionAssessment.py` when it cannot find its zero raster template in `MaxLifespan/.templates/rasters/zeros`.
    - *Remedy:*  Follow the instructions for the error message `ExceptionERROR: Unable to create ZERO Raster. Manual intervention required:...` to manually create the `MaxLifespan/.templates/rasters/zeros` raster.

	
 - **`ExceptionERROR: Could not retrieve zero raster from [*MaxLifespan*][4].`**
    - *Cause:*   Raised by the `ModifyTerrain()` class (`__init__(self,condition, feature_type, *args)`) in `ModifyTerrain/cModifyTerrain.py` when it cannot find the zero raster template in `MaxLifespan/.templates/rasters/zeros`.
    - *Remedy:*  Follow the instructions for the error message `ExceptionERROR: Unable to create ZERO Raster. Manual intervention required:...` to manually create the `MaxLifespan/.templates/rasters/zeros` raster.

	
 - **`ExceptionERROR: Missing fundamental packages (required: ...).`**
    - *Cause:*   The listed (required) packages are not available.
    - *Remedy:*  Check installation of required packages and code structure files according to the [Requirements stated in the *Introduction and Installation*](Installation#req).

	
 - **`ExceptionERROR: Unable to create ZERO Raster. Manual intervention required`**
    - *Cause:*   [*MaxLifespan*][4] failed to create a zero raster covering the computation area.
    - *Remedy:*  The raster creation needs to be manually made in *ArcMap*'s Python interpreter (the external interpreter could not do the job and only the cuckoo from California knows why). Thus, manually create the zeros raster as follows:
	  + Launch *ArcMap* and its implemented Python window (`Geoprocessing` dropdown menu: `Python`).
	  + Enter the following sequences (replace `REPLACE_...` according to the local environment):\
		`import os`
		`from arcpy.sa import *`
		`zero_ras_str = os.getcwd() + ".templatesrasterszeros"`
		`condition = "REPLACE_CONDITION"`
		`base_dem = arcpy.Raster("REPLACE_PATHRiverArchitectLifespanDesignInput" + condition + "dem")`
		`arcpy.gp.overwriteOutput = True`
		`arcpy.env.extent = base_dem.extent`
		`arcpy.env.workspace = "D:PythonRiverArchitectLifespanDesignInput" + condition + ""`
		`zero_ras = Con(IsNull(base_dem), 0, 0)`
		`zero_ras.save(zero_ras_str)`
		
		+ Close *ArcMap*



	
 - **`ExecuteERROR: (arcpy) [...].`**
    - *Cause:*   Similar to`ExceptionERROR: (arcpy) ...*. The error is raised by `arcpy* applications of all modules; e.g., by the `analysis_...` and `design_...` functions in `LifespanDesign/cLifespanDesignAnalysis.py` or when raster calculations could not be performed. Missing rasters, bad raster assignments or bad raster calculation expressions are possible reasons. The error can also occur when the `Spatial* license is not available.
    - *Remedy:*  See `ExceptionERROR: (arcpy) [...]*
	
- **`WindowsError: [Error 32] The process cannot access the file because ...`**
    - *Cause:*   Files in the `.cache`--folder or the `Output*--folder are used by another program.
    - *Remedy:*
        + Make sure that *ArcGIS* Desktop is not running.
        + Make sure that no other code copy (Python) uses these folders.

- **`OSError: ....`**
    - *Cause:*   `arcpy` raises this error for various reasons; in particular, if code was modified or the code environment is not set up properly.
    - *Remedy:*  Check the correct installation of *Rvier Architect* and input files (refer to the [[Installation]]  and [[Signposts]] pages). Make sure that no other program uses files required by *River Architect*.


Warning messages
================

 - **`WARNING: .cache folder will be removed by package controls.`**
    - *Cause:*   Raised by `clear_cache(self)` of [*HabitatEvaluation*][6]'s `CHSI()` class in `HabitatEvaluation/cHSI.py` when it could not clear and remove the `.cache/` folder.
    - *Remedy:*  Ensure that no other software uses the temporary rasters stored in `HabitatEvaluation/.cache/`, and if necessary, delete the folder manually after quitting the module.


 - **`WARNING: Bad value ( ... ).`**
    - *Cause:*   Raised by `calculate_wua(self)` of [*HabitatEvaluation*][6]'s `CHSI()` class in `HabitatEvaluation/cHSI.py` when a CHSI polygon contains an invalid value.
    - *Remedy:*  Review cHSI rasters `HabitatEvaluation/CHSI/CONDITION/`.

 - **`WARNING: Cannot load ...\LifespanRasterSymbology.lyrx.`**
    - *Cause:*   Raised by `prepare_layout(...)` of the `Mapper()` (`.site_packages/riverpy/cMapper.py`) when it cannot load */RiverArchitect/02_Maps/templates/symbology/LifespanRasterSymbology.lyrx*.
    - *Remedy:*  Ensure that */RiverArchitect/02_Maps/templates/symbology/LifespanRasterSymbology.lyrx* exists and that the layer file is not broken (e.g., by opening the file in *ArcGIS Pro*).


 - **`WARNING: computation_extents.xls contains too many reach names.`**
    - *Cause:*   Raised by `Read().get_reach_info(self, type)` in `.site_packages/riverpy/cTerrainIO.py` when `ModifyTerrain/.templates/computation_extents.xlsx` contains more than eight reach names in columns `B` and/or `C`.
    - *Remedy:*  Ensure that `ModifyTerrain/.templates/computation_extents.xlsx` does not contain more than eight reaches, i.e., only cells `B6:C13* contain reach names and identifiers (cf. [reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches)).
	
	
 - **`WARNING: Conversion to polygon failed (FEAT).`**
    - *Cause:*   Raised by `identify_best_features(self)` in `MaxLifespan/cActionAssessment.py` when the `arcpy.RasterToPolygon_conversion(FEAT raster)` failed, e.g., because of an empty `FEAT` raster.
    - *Remedy:*  An empty `FEAT` raster of best lifespans occurs when the feature has no spatial relevance. Consider other terrain modifications or maintenance features to increase the features lifespans and start over planning the feature (set).

	
- **`WARNING: Could not clear/remove .cache.`**
    - *Cause:*   All modules may raise this warning message when the content in the `.cache` folder was accessed and locked by another software.
    - *Remedy:*  Make sure that no other software, including *ArcMap* Desktop or `explorer.exe` uses the `MODULE/.cache` folder.

	
 - **`WARNING: Could not clean up PDF map temp_pages.`**
    - *Cause:*   The `make_pdf_maps(self, *args)` or`finalize_map(self)` functions of`Mapper()` classes in either `Life spanDesign/cMapLifespanDesign.py`, `MaxLifespan/cMapActions.py` or `Modify*`Terrain/cMapModifiedTerrain.py` create single `PDF`s of every map image. These single-page `PDF`s are finally combined into one `PDF` map assembly and the single-page `PDF`s are deleted afterward. If the single-page `PDF`s are locked by another process or corrupted, The `make_pdf_maps(self, *args)` function raises this warning message when it cannot remove temporary .
    - *Remedy:*  Ensure that no other program is using the `PDF` files in `MODULE/Output/Maps/CONDITION/` while mapping is in progress.

	
 - **`WARNING: Could not clear temp.lyr`**
    - *Cause:*   The function`prepare_layout(self)` (`LifespanDesign/cMapLifespanDesign.py`) prints this warning message when it cannot remove the `temp* layer from the layout template.
    - *Remedy:*  Ensure that no other program is using the `.mxd` files (layout), which is used for the map preparation, or the `.cache` folder.


 - **`WARNING: Could not divide [...] by [...]"`**
    - *Cause:*   Raised by `calculate_relative_exceedance(self)` of [*HabitatEvaluation*][6]'s `FlowAssessment()` class in `HabitatEvaluation/cHSI.py` when the flow duration curve contains invalid data.
    - *Remedy:*  Ensure the correct setup of the used flow duration curve in `HabitatEvaluation/FlowDurationCurves/`. The data types and file structure must correspond to that of the provided template `flow_duration _template.xlsx` and all discharge values need to be positive floats. Review the [HHSI input preparation](HabitatEvaluation#hemakehsi) for details.

	
 - **`WARNING: Could not get flow depth raster properties. Setting [...]`**
    - *Cause:*   The `crop_input_raster(self, ...)` function (`HabitatEvaluation/cHSI.py`) prints this warning message when it cannot read the raster properties from the defined input flow depth raster.
    - *Remedy:*  Make sure that the defined flow depth raster exists in `RiverArchitect/01_Conditions/CONDITION/`.

	
 - **`WARNING: Could not get minimum flow depth [...]. Setting h min [...]`**
    - *Cause:*   The `crop_input_raster(self, ...)` function (`HabitatEvaluation/cHSI.py`) prints this warning message when it could not read the minimum flow depth from `Fish.xlsx`. A default value of 0.1 (ft or m) is used to delineate relevant flow regions.
    - *Remedy:*  Make sure that the defined Fish species / lifestage is assigned a cover value and at least one flow depth value in `Fish.xlsx` according to the definitions in [CoverHSI](HabitatEvaluation#hemakecovhsi).

 - **`WARNING:  Could not load /01_Conditions/CONDITION/back.tif - ...`**
    - *Cause:*   The `sect_extent()` function (`LifespanDesign/cLifespanDesignAnalysis.py`) prints this warning message when it could not load the `back.tif` raster in the `CONDITION` folder. This warning message can only occur when the checkbox `Limit computation extent to background (back.tif) raster` is activated.
    - *Remedy:*  Make sure that there is a `back.tif` raster in the `CONDITION` folder. Otherwise, uncheck the checkbox, but using a background raster `back.tif` is strongly recommended.

 - **`WARNING: Could not reset styles.`**
    - *Cause:*   Raised by `Write().write_volumes(self, ...)` in `.site_packages/riverpy/cTerrainIO.py` when the `template` sheet in the output (template) workbook (`ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx`) is either locked or not accessible.
    - *Remedy:*  Ensure that no other program uses `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx` and that both workbooks have not been accidentally deleted.

	
 - **`WARNING: Could not read project area extents.`**
    - *Cause:*   Raised by `CAUA().get_extents(self, ...)` in `/ProjectMaker/cWUA.py` when the function failed to read the project area extents from the `ProjectArea.shp` shapefile.
    - *Remedy:*  Ensure that the `ProjectArea.shp` shapefile is correctly created (in particular the *Attributes Table*), according to [Project Area Polygon preparation](ProjectMaker#pminp2).		

	
 - **`WARNING: Could not set project area extents ().`**
    - *Cause:*   Raised by `CAUA().set_env(self)` in `/ProjectMaker/cWUA.py` when the function failed to set project area extents.
    - *Remedy:*  Occurs when the CHSI Raster associated with a certain discharge is empty. Ignore this Warning if the CHSI Raster was correctly identified as being empty, otherwise, revise CHSI Raster creation with the [*HabitatEvaluation*][6] module.		

	
 - **`WARNING: Design map - Could not assign frequency threshold. [...]`**
    - *Cause:*   Design maps, such as stable grain size, refer to hydraulic data related to a defined return period. If`design_...` functions ) `LifespanDesign/cLifespanDesignAnalysis.py`) cannot identify a particular`threshold_freq* value,`design_...` functions automatically try to use hydraulic data related to the first entry of`lifespans* (`Return periods` entry in `LifespanDesign/.templates/input_defini tions.inp`, see the [Input definitions files of the *LifespanDesign* module](LifespanDesign-input-files)).
    - *Remedy:*
        + Assign a float value to the concerned feature in the `Mobility frequency threshold* row of the `LifespanDesign/.templates/threshold_values.xlsx[thresholds]* spreadsheet (see also [Modify Threshold Values within the *LifespanDesign* module](LifespanDesign#modthresh)).
	    + Make sure that the defined defined `Mobility frequency threshold* float is consistent with the defined `Return periods` in `LifespanDesign/.templates/input_definitions.inp` (see the [Input definitions files of the *LifespanDesign* module](LifespanDesign-input-files)).

	
 - **`WARNING: Empty design raster [...]`**
    - *Cause:*   The analyzed feature is not applicable in the defined range.
    - *Remedy:*
        + If the feature is not intended to be applied anyway, ignore the warning message.
        + If the feature is intended to be applied, manual terrain modifications adapting the feature's threshold values may be necessary.

	
 - **`WARNING: Empty lifespan raster [...]`**
    - *Cause:*   The analyzed feature is not applicable in the defined range.
    - *Remedy:*
        + If the feature is not intended to be applied anyway, ignore the warning message.
        + If the feature is intended to be applied, manual terrain modifications adapting the feature's threshold values may be necessary.
			

 - **`WARNING: Failed to arrange worksheets.`**
    - *Cause:*   Raised by `Write().write_volumes(self, ...)` in `.site_packages/riverpy/cTerrainIO.py` when it could not bring to front the latest copy of the `template` sheet in the output (template) workbook (`Modify Terrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume(_template.xlsx`), which contains the calculation results.
    - *Remedy:*  Trace back earlier error and warning messages. Ensure that no other program uses `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx` and that both workbooks have not been accidentally deleted.

	
 - **`WARNING: Failed to write unit system to worksheet.`**
    - *Cause:*   Raised by `Write().write_volumes(self, ...)` in `.site_packages/riverpy/cTerrainIO.py` when it could not write volume (numbers) to a copy of the `template` sheet in the output (template) workbook (`ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume(_template.xlsx`).
    - *Remedy:*  Trace back earlier error and warning messages. Ensure that no other program uses `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx` and that both workbooks have not been accidentally deleted.
	
	
 - **`WARNING: Flow_duration[...].xlsx has different lengths of [...]"`**
    - *Cause:*   Raised by `get_flow_data(self, *args)` of [*HabitatEvaluation*][6]'s `FlowAssessment()` class in `HabitatEvaluation/cHSI.py` when the flow duration curve contains invalid data.
    - *Remedy:*  Ensure that columns `B` and `C` of the flow duration curve workbook have the same length (in particular the last value / row must be the same) and check for empty cells.

	
 - **`WARNING: Identification failed (FEAT).`**
    - *Cause:*   Raised by `identify_best_features(self)` in `MaxLifespan/cActionAssessment.py` when the analyzed feature cannot matched with the internal best lifespan raster.
    - *Remedy:*  Features with very low lifespan may result in empty rasters. Consider other terrain modifications or maintenance features to increase the features lifespans and start over planning the feature (set).

	
 - **`WARNING: Invalid feature names for column headers.`**
    - *Cause:*   Raised by `Write().write_volumes(self, ...)` in `.site_packages/riverpy/cTerrainIO.py` when it could not write feature names to a copy of the `template` sheet in the output (template) workbook (`ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume(_template.xlsx`).
    - *Remedy:* 
        + Ensure that `ModifyTerrain/.templates/computation_extents.xlsx` contains valid reach descriptions ([reach preparation within the *ModifyTerrain* module](ModifyTerrain#mtsetreaches)).
        + Ensure that no other program uses `ModifyTerrain/Output/Spreadsheets/CONDITION_ volumes.xlsx` or `...volume_template.xlsx` and that both workbooks have not been accidentally deleted.

	
 - **`WARNING: Invalid type assignment -- setting reach names to IDs.`**
    - *Cause:*   Raised by `Read().get_reach_info(self, type)` in `.site_packages/riverpy/cTerrainIO.py` when The `type* argument is not`full_name* or`Id`. In this case, the [*ModifyTerrain*][5] module uses column `C` in `ModifyTerrain/.templates/computation_extents.xlsx` for reach names and IDs.
    - *Remedy:*  This warning message only occurs if the GUI application was changed or when the [*ModifyTerrain*][5] module is externally called with bad argument order. Review the argument order/assignments in the external call and ensure that The `type* variable is in the `allowed_types = ["full_name", "id"]` list.

	
 - **`WARNING: Invalid unit_system identifier.`**
    - *Cause:*  Raised by `ModifyTerrain.__init__()` in `ModifyTerrain/cModifyTerrain.py` when the unit system identifier is not either `us` or `si`. The program will use the default unit system (*U.S. customary*).
    - *Remedy:*  This warning message only occurs if the GUI application was changed or when the [*ModifyTerrain*][5] module is externally called with bad argument order. Review the argument order/assignments in the external call`var = mt.ModifyTerrain(condition=..., unit_system=..., ...)`.

	
 - **`WARNING: Old logfile is locked [...].`**
    - *Cause:*   Raised by the `logging_start(logfile_name)` function (multiple classes) when the logfiles are locked by another process. The parenthesis `[...]` indicate the concerned run task.
    - *Remedy:*  Ensure that the logfiles of the concerned module are not opened in any other process/program.

	
 - **`WARNING: Overwriting existing/old ...`**
    - *Cause:*   The concerned directory already contains an output file of the same name, which is overwritten now. 
    - *Remedy:*  Ensure to save important layout files in another directory if overwriting is not desired. Cut and paste relevant layouts and maps after every run of Layout Maker or Map Maker to `LifespanDesign/Products/.../CONDITION/` and modify file names.

	
 - **`WARNING: Raster / layout identification failed. Using lifespan ...`**
    - *Cause:*   Warning message from The `choose_ref_layer(self, feature_type)` function (`LifespanDesign/cMapLifespanDesign.py`) if it cannot determine the raster type (i.e., whether it is a lifespan or a design raster). In this case, the layer symbology of lifespan maps is assign by default, which can cause errors later on.
    - *Remedy:*
        + Verify the layout templates (`.mxd`) in `LifespanDesign/Output/Mapping/.ReferenceLayouts/` for correct layer names (i.e., `"lf_sym"` for lifespan and `"ds_sym"` for design map templates).
        + Ensure that all layout templates (`.mxd`) in `LifespanDesign/Output/Mapping/.Reference Layouts/` names either start with `lf` or `ds` for lifespan and design layouts, respectively.

 - **`WARNING: The provided path to rasters for mapping are invalid. Using templates instead.`**
    - *Cause:*   Raised by the `Mapper()` in `.site_packages/riverpy/cMapper.py` when it could not work with the provided input raster path.
    - *Remedy:*  If code changes were made, ensure that `Mapper()` received correct `condition` and `map_type` arguments. Otherwise, `Mapper()` will use the template raster files located in `RiverArchitect/02_Maps/templates/rasters/`.
	
 - **`WARNING: Volume value assignment failed.`**
    - *Cause:*   Raised by `Write().write_volumes(self, ...)` in `.site_packages/riverpy/cTerrainIO.py` when it could not write volume (numbers) to a copy of the `template` sheet in the output (template) workbook (`ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume(_template.xlsx`).
    - *Remedy:*  Trace back earlier error and warning messages. Ensure that no other program uses `ModifyTerrain/Output/Spreadsheets/CONDITION_volumes.xlsx` or `...volume_template.xlsx` and that both workbooks have not been accidentally deleted.
	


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
[sourcecode]: https://github.com/sschwindt/RiverArchitect_development/archive/master.zip