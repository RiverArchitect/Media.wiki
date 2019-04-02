Error messages and Troubleshooting {#part:troub}
==================================

# Error and Warning messages

Most errors occur when the wrong python interpreter is used or when
rasters or layouts have bad formats or when the information stated in
the input file (see
Sec. [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
reference="sec:inpfile"}) is erroneous. The package writes process
errors and descriptions to logfiles. When the GUI encounters problems,
it directly provides causes and remedies in pop-up infoboxes. The common
error and warning messages, which can be particularly raised by the
package (alphabetical order) are listed in the following with detailed
descriptions of causes and remedies. Most error messages are written to
the logfiles, but some exception errors are only printed to the terminal
because they occur before logging could even be started. Such non-logged
`ExceptionErrors` are listed at the bottom of
Sec. [1.1](#sec:errors){reference-type="ref" reference="sec:errors"}.
Some non-identifiable errors raised by the `arcpy` package disappear
after rebooting the system.

## Error messages {#sec:errors}

-   **`ERROR 000641: Too few records for analysis.`**\

    -   This `arcpy` error message occurs here when tries to compute the
        area of an empty shapefile.

    -   If this error occurs within the calculation of AUA (annually
        usable habitat area) calculations, it may be ignored because
        some discharges do not provide any usable habitat area for a
        target fish species within a defined project area.\
        Otherwise, trace back files and check the shapefile
        consistency.\

-   **`ERROR 999998: Unexpected Error.`**\
    This is an operating system error and it can indicate different
    error conditions, i.e., the real reasons may have various error
    sources. Some of the most probable causes are:

    -   Usage of the wrong python interpreter

    -   -- Make sure to use the `ArcGISx64XX.X` python interpreter (64
        bit).\
        -- Make sure that all input rasters are in *(Esri) Grid* format
        and well placed in the folder
        `LifespanDe sign/Input/condition/`.\
        -- Rebooting the system can help in some cases.\

-   **`ERROR: .cache folder in use.`**

    -   The content in the cache folder is blocked by another software
        and the output is probably affected.

    -   Close the software that blocks `.cache`, including
        `explorer.exe`, other instances of `python` or `ArcGIS` and
        rerun the code. Also re-logging may be required if the folder
        cannot be unlocked.\

-   **`ERROR: .cache folder will be removed by package controls.`**

    -   could not clean up the `.cache` folder and the task is passed to
        *Python*'s package. The content in the cache folder is blocked
        by another process and the output is probably affected.

    -   Close the software that blocks `.cache`, including
        `explorer.exe`, other instances of *Python* or *ArcGIS* and
        rerun the code. Also re-logging may be required if the folder
        cannot be unlocked.\

-   **`ERROR: (arcpy) in PAR.`**

    -   Similar to . The error is raised by the , and other functions
        when raster calculations could not be performed. Missing
        rasters, bad raster assignments, errors in input geodata files,
        or bad raster calculation expressions are possible reasons. The
        error can also occur when the `Spatial` license is not
        available.

    -   See\

-   **`ERROR: Analysis stopped ([...] failed).`**

    -   Raised by function in `LifespanDesign/featureanalysis.py` when
        it encountered an error.

    -   Trace back the error message in brackets. If a results raster
        could not be saved, it means that the analyzed feature has no
        application, i.e., the results raster is empty, and therefore,
        it cannot be saved.\

-   **`ERROR: Area calculation failed.`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when it could not calculate the
        usable habitat area (see
        Sec. [\[sec:heauamethods\]](#sec:heauamethods){reference-type="ref"
        reference="sec:heauamethods"}).

    -   -- Ensure that the AUA threshold has a meaningful value between
        0.0 and 1.0
        (Sec. [\[sec:heintro\]](#sec:heintro){reference-type="ref"
        reference="sec:heintro"}).\
        -- Ensure that neither the directory `HabitatEvaluation/.cache/`
        nor the directory `HabitatEvalu ation/AUA/` or their contents
        are in use by other program.\
        -- Review the input settings according to
        Sec. [\[sec:hequick\]](#sec:hequick){reference-type="ref"
        reference="sec:hequick"}.\
        -- Follow up earlier error messages.\

-   **`ERROR: Bad assignment of x/y values in coordinate input file.`**

    -   Raised by the function of the class in either
        `LifespanDesign/cRead InpLifespan.py` or
        `MaxLifespan/cReadActionInput.py` when `mapping.inp` has bad
        assignments of $x$-$y$ coordinates.

    -   Ensure that the coordinate definitions in `mapping.inp`
        (`LifespanDesign/.templates/` or `Act ionPlanner/.templates/`)
        correspond to the definitions in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\

-   **`ERROR: Bad call of map centre coordinates. Creating squared-x layouts.`**

    -   Raised by function of the class in either
        `LifespanDesign/cReadInpLifespan.py` or
        `MaxLifespan/cReadActionInput.py` when `mapping.inp` has bad
        assignments of $x$-$y$ coordinates.

    -   -- *LifespanDesign*: Ensure that the file `mapping.inp` exists
        in the directory `LifespanDesign/.templates/` corresponding to
        the definitions in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\
        -- *MaxLifespan*: Ensure that the file `mapping.inp` exists in
        the directory `MaxLifespan/.temp lates/` corresponding to the
        definitions in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\
        -- General: Replace `mapping.inp` with the original file and
        re-apply modifications strictly following
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.

-   **`ERROR: Bad mapping input file.`**

    -   Raised by either , or function of the class in either
        `LifespanDesign/cReadInpLifespan.py` or
        `MaxLifespan/cReadActionInput.py` when `mapping.inp` has wrong
        formats or it is missing.

    -   See `ERROR: Bad call of map centre coordinates [...].`\

-   **`ERROR: Boundary shapefile in arcpy.PolygonToRaster[...].`**

    -   Raised the HabitatEvaluation module's function (`cHSI.py`) when
        it could not convert a provided shapefile defining calculation
        boundaries to a raster and load it as .

    -   Verify that a the selected boundary shapefile
        (Sec. [\[sec:hebound\]](#sec:hebound){reference-type="ref"
        reference="sec:hebound"}) has a valid rectangle and an `Id`
        field value of `1` for that rectangle.\

-   **`ERROR: Boundary shapefile provided but [...].`**

    -   Raised the HabitatEvaluation module's function (`cHSI.py`) when
        the \"To Raster\" conversion of the provided shapefile defining
        calculation boundaries failed.

    -   See `ERROR: Boundary shapefile in arcpy.PolygonToRaster[...].`\

-   **`ERROR: Calculation of cell statistics failed.`**

    -   Raised by of *MaxLifespan*'s class in
        `MaxLifes span/cActionAssessment.py` when could not be executed.

    -   -- The latest feature added to the internal best lifespan raster
        may contain inconsistent data. Manually load the last feature
        raster (the logfile tells the feature name) into *ArcMap* and
        trace back the error. If needed, re-run lifespan/design Raster
        Maker.\
        -- In the case that the error occurs already with the first
        feature added, the *MaxLifespan*'s `zero` raster may be
        corrupted. The remedy described for the error message
        `ExceptionERROR: Unable to create ZERO Raster. Manual intervention required`
        can be used to manually re-create the `zero` raster.\

-   **`ERROR: Calculation of volume from RASTER failed.`**

    -   The function of the class in `ModifyTerrain/cModify Terrain.py`
        raises this error when the command failed.

    -   -- Ensure that an *ArcGIS* `3D` extension license is available.\
        -- Ensure that manually modified (Customary Feature) raster DEMs
        contain valid data.\
        -- Ensure that the input directory of manually modified
        (Customary Feature) raster DEMs is correct (default:
        `ModifyTerrain/Input/DEM/condition/`).\

-   **`ERROR: Cannot find FEAT max. lifespan raster.`**

    -   The automated terrain modification with grading and/or widen
        features uses max. lifespan rasters (maps) to identify relevant
        areas. If the function of the class in
        `ModifyTerrain/cModifyTerrain.py` cannot find max. lifespan
        rasters in the defined max. lifespan raster directory (default:
        `MaxLifespan/Output/Rasters/condition/`), it raises this error
        message.

    -   Ensure that grading and/or widen max. lifespan rasters exist in
        the defined input folder (default
        `MaxLifespan/Output/Rasters/condition/`) and that the names of
        the rasters contain the feature shortname, i.e., `grade` and/or
        `widen`.\

-   **`ERROR: Cannot find flow depth raster.`**

    -   Raised by of the *HabitatEvaluation*'s class in
        `Habitat Evaluation/cHSI.py` when it could associate a flow
        depth raster based on the name of a habitat suitability index
        (HSI) raster name.

    -   -- Ensure that the flow depth raster names in
        `RiverArchitect/01Conditions/condition/` strictly comply with
        the naming conventions described in
        Sec. [\[sec:input\]](#sec:input){reference-type="ref"
        reference="sec:input"}.\
        -- Ensure that the HSI rasters are stored in
        `.../HabitatEvaluation/HSI/condition/`, with the correct raster
        names including information about the discharge (see
        Sec. [\[sec:heoutputhhsi\]](#sec:heoutputhhsi){reference-type="ref"
        reference="sec:heoutputhhsi"}).\

-   **`ERROR: Cannot find modified DEM. Ensure that file names contain ’dem’.`**

    -   The volume difference calculation and mapping of Custom
        CAD-modified DEM rasters failed because the function of the
        class in `ModifyTerrain/cModifyTerrain.py` cannot find the
        raster files.

    -   Ensure that Custom CAD-modified DEM rasters exist in the defined
        input folder (default `ModifyTerrain/Input/DEM/condition/`) and
        that the names of the rasters contain the keyword `dem`, e.g., a
        valid raster name is `dem14mod`, or feature shortname, i.e.,
        `cust`.\

-   **`ERROR: Could not access Fish.xlsx (...).`**

    -   The function of the class (`HabitatEvaluatio`\
        `n/cFish.py`) or the function in `s40comparewua.py` raise this
        error message when it cannot access `Fish.xlsx` or copy read
        values from the `/HabitatEvaluation/AUA/condition` directory.

    -   Ensure that neither `HabitatEvaluation/.templates/Fish.xlsx` nor
        any file in `/HabitatEva luation/AUA/condition` is used by
        another program.\

-   **`ERROR: Could not add cover HSI.`**

    -   The function of the class (`HabitatEvluation/cHSI.py`) raises
        this error message when it failed to add cover HSI rasters.

    -   Manually verify cover HSI rasters in `HabitatEvaluation / HSI/`
        and recompile cover HSI rasters if needed (see
        Sec. [\[sec:hemakecovhsi\]](#sec:hemakecovhsi){reference-type="ref"
        reference="sec:hemakecovhsi"}).\

-   **`ERROR: Could not append PDF page XX to map assembly.`**

    -   The or ,\
        functions of the class in `MaxLifespan/cMapper.py` or\
        `ModifyTerrain/cMapModifiedTerrain.py` raise this error when
        they failed to map the current page (extent).

    -   -- *MaxLifespan*: Ensure that the definitions of
        `MaxLifespan/.templates/mapping.inp` are correct, analog to the
        descriptions of the *LifespanDesign* module in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\
        -- *ModifyTerrain*: Also refer to error message
        `ERROR: Could not create PDF`.\
        -- General: Ensure that no other program accesses the
        `MaxLifespan/.cache/`, `ModifyTerrain/.cache/` or
        `MaxLifespan/Output/`, `ModifyTerrain/Output/` directories or
        its contents.\

-   **`ERROR: Could not calculate CellStatistics (raster comparison).`**

    -   Raised by function of the class in
        `LifespanDesign/cLifespanDesignAnalysis.py` when the provided it
        failed to combine the lifespan according to the provided input
        rasters (hydraulic or scour fill or morphological units).

    -   Manually open the input rasters and ensure that they comply with
        the requirements stated in
        Sec. [\[sec:input\]](#sec:input){reference-type="ref"
        reference="sec:input"}.\

-   **`ERROR: Could not create PDF`**

    -   The function of the class
        (`ModifyTerrain/cMap ModifiedTerrain.py`) raises this error
        message when it failed.

    -   Ensure consistent layout template definitions according to
        Sec. [\[sec:mtlyt\]](#sec:mtlyt){reference-type="ref"
        reference="sec:mtlyt"}.\

-   **`ERROR: Could not create Raster of the project area.`**

    -   Raised by of *ProjectMakers*'s class in `ProjectMaker/cWUA.py`
        when it failed to convert the project area shapefile to a
        raster, which it needs for limiting spatial calculations to the
        project extent.

    -   Ensure that the project was correctly delineated
        (Sec. [\[sec:pminp2\]](#sec:pminp2){reference-type="ref"
        reference="sec:pminp2"}).\

-   **`ERROR: Could not crop raster to defined flow depth.`**

    -   The function of the class (`HybitatEvluation/cHSI.py`) raises
        this error message when it failed cropping the raster with the
        spatial analyst operation .

    -   Ensure that the provided flow depth file (selected in the GUI)
        contains valid data and that `Fish.xlsx` contains a minimum flow
        depth value for the selected fish species and lifestage.\

-   **`ERROR: Could not export PDF page no. XX`**

    -   The function of the class in `MaxLifespan/cMapper.py` raises
        this error when `MaxLifespan/.templates/mapping.inp` contains
        invalid xy-coordinates (format).

    -   Ensure the definitions of `MaxLifespan/.templates/mapping.inp`
        analog to the descriptions of the *LifespanDesign* module in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\

-   **`ERROR: Could not find max. lifespan Rasters.`**

    -   Error raised by the function in
        `ProjectMaker/s20plantingsdelineation.py`) when the defined
        directory of max. lifespan rasters contains invalid or corrupted
        raster data.

    -   -- Ensure the correct usage of variables and input definitions
        (Sec. [\[sec:pmquick\]](#sec:pmquick){reference-type="ref"
        reference="sec:pmquick"}).\
        -- Ensure that max. lifespan Rasters were generated without
        errors; if necessary, visually control the consistency of max.
        lifespan rasters in
        `…/MaxLifespan/Products/Rasters/conditionreachl yr20plants/` and
        `…/MaxLifespan/Products/``Rasters/conditionreachlyr20plants/` or
        ...`bioengineering`(cf.
        Sec. [\[sec:pmactm\]](#sec:pmactm){reference-type="ref"
        reference="sec:pmactm"}).\

-   **`ERROR: Could not find any worksheet.`**

    -   Error raised by the function of the class in
        `ProjectMaker/cIO.py`) when the concerned workbook contains
        errors.

    -   -- Ensure the correct usage of
        `HabitatEvaluation/.templates/Fish.xlsx`
        (Sec. [\[sec:hefish\]](#sec:hefish){reference-type="ref"
        reference="sec:hefish"}).\
        -- Ensure the correct adaptation of
        `ProjectMaker/.../REACHstnassessmentvii.xlsx`\
        (Sec. [\[sec:pmcq\]](#sec:pmcq){reference-type="ref"
        reference="sec:pmcq"}).\

-   **`ERROR: Could not find sheet.`**

    -   Error raised by the function of the class in
        `HabitatEvaluation/cHabitatIO.py`) when the template workbook
        contains errors.

    -   Ensure the correct usage of
        `HabitatEvaluation/.templates/Fish.xlsx`
        (Sec. [\[sec:hefish\]](#sec:hefish){reference-type="ref"
        reference="sec:hefish"}) and the completeness of
        `HabitatEvaluation/.templates/Qdefhabtemplatesi.xlsx` and
        `Ha bitatEvaluation/.templates/Qdefhabtemplateus.xlsx`. If
        either template workbook is corrupted or does not exist,
        re-install missing files.\

-   **`ERROR: Could not find sheet “extents” in computationextents.xlsx.`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`) when the `extents` sheet
        in the reach coordinate spreadsheet
        (`ModifyTerrain/.templates/computationextents.xlsx`) could not
        be read.

    -   Ensure the correct setup of
        `ModifyTerrain/.templates/computationextents.xlsx`\
        (Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"}).\

-   **`ERROR: Could not find the cover input geofile [...]`**

    -   Error raised by the function of the class in
        `HabitatEvaluation/cHSI.py`) when the input cover geofile could
        not be read or is missing.

    -   Ensure that a geofile (raster or shapefile) exists in the
        specified `condition` folder for the specified cover type
        (checkbox activated in the GUI). The `Help` button in the GUI
        provides more information on required geofiles and
        Sec. [\[sec:heprin\]](#sec:heprin){reference-type="ref"
        reference="sec:heprin"}.\

-   **`ERROR: Could not interpolate exceedance probability of Q = [...]`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when the flow duration curve
        contains invalid data.

    -   Ensure the correct setup of the used flow duration curve in
        `HabitatEvaluation/FlowDuration Curves/`. The file structure
        must correspond to that of the provided template
        `flowdurationtempla te.xlsx` and all discharge values need to be
        positive floats. Review Sec.
        [\[sec:hemakehsi\]](#sec:hemakehsi){reference-type="ref"
        reference="sec:hemakehsi"} for details.\

-   **`ERROR: Could not open workbook.`**

    -   Error raised by the function of the class in
        `ProjectMaker/cIO.py`) when the concerned workbook contains
        errors.

    -   Ensure the correct usage of the concerned workbook
        (Part [\[part:pm\]](#part:pm){reference-type="ref"
        reference="part:pm"}.\

-   **`ERROR: Could not load newly created Raster of the project area.`**

    -   Raised by of *ProjectMakers*'s class in `ProjectMaker/cWUA.py`
        when the converted the project area shapefile is corrupted.

    -   Ensure that the project was correctly delineated
        (Sec. [\[sec:pminp2\]](#sec:pminp2){reference-type="ref"
        reference="sec:pminp2"}).\

-   **`ERROR: Could not perform spatial radius operations [...].`**

    -   The function of the class (`Habitat Evaluation/cHSI.py`) raises
        this error message when one or several spatial calculations
        failed, including , and / or\
        .

    -   Ensure that the cover input files and habitat suitability
        (curve) parameters are properly defined according to
        Sec. [\[sec:hemakecovhsi\]](#sec:hemakecovhsi){reference-type="ref"
        reference="sec:hemakecovhsi"}.\

-   **`ERROR: Could not process information from [...].`**

    -   The function in `ProjectMaker/s40comparewua.py` raises this
        error message when it could not calculate the annually usable
        habitat area for condition or (set of) discharge(s).

    -   Ensure that the variable (parameters) are properly defined
        according to
        Sec. [\[sec:pmquick\]](#sec:pmquick){reference-type="ref"
        reference="sec:pmquick"} and that the *HabitatEvaluation* module
        contains the required information.\

-   **`ERROR: Could not read parameter type [...] from Fish.xlsx.`**

    -   The function of the class (`HabitatEvaluati on/cFish.py`) raises
        this error message when it cannot read a habtiat suitability
        curve from `Fish.xlsx`.

    -   -- Ensure that`HabitatEvaluation/.templates/Fish.xlsx` is not
        opened in any other program.\
        -- Ensure that a habitat suitability curve is defined in
        Fish.xlsx for the considered hydraulic or cover parameter
        according to
        Sec. [\[sec:hefish\]](#sec:hefish){reference-type="ref"
        reference="sec:hefish"}.\

-   **`ERROR: Could not retrieve reach coordinates.`**

    -   The automated terrain modification with grading and/or widen
        features in the function of the class in
        `ModifyTerrain/cModifyTerrain.py` raises this error when the
        reach extents defined in
        `ModifyTerrain/.templates/computationex tents.xlsx` are not
        readable. In particular, the command caused the error.

    -   -- Follow the instructions in
        Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"} for correct reach definitions.\
        -- If the *ModifyTerrain* module is externally loaded, ensure
        the correct definition of features and feature shortnames (see
        Sec. [\[sec:mtaltrun\]](#sec:mtaltrun){reference-type="ref"
        reference="sec:mtaltrun"}).\

-   **`ERROR: Could not run AUA analysis.`**

    -   The function in `ProjectMaker/s40comparewua.py` raises this
        error message when it could not calculate AUA.

    -   Trace back warning and other error messages. Ensure the correct
        definition of parameters, creation of required geodata, and file
        naming (Part [\[part:pm\]](#part:pm){reference-type="ref"
        reference="part:pm"})\

-   **`ERROR: Could not save best lifespan raster.`**

    -   Raised by of *MaxLifespan*'s class in
        `MaxLifespan/cActionAssessment.py` when the calculated internal
        best lifespan raster is corrupted.

    -   -- Check prior WARNING and ERROR messages.\
        -- Ensure that neither the directory `MaxLifespan/.cache/` nor
        the directory `MaxLifespan/Output/` or their contents are in use
        by other programs.\

-   **`ERROR: Could not save CSI raster associated with ...`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvalua tion/cHSI.py` when the calculated cHSI raster is
        empty or corrupted.

    -   -- Ensure that neither the directory `HabitatEvaluation/.cache/`
        nor the directory `HabitatEval uation/AUA/` or their contents
        are used by another program.\
        -- Review the input settings according to
        Sec. [\[sec:hequick\]](#sec:hequick){reference-type="ref"
        reference="sec:hequick"}.\

-   **`ERROR: Could not save cover / H HSI [...] raster ...`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvalua tion/cHSI.py` when the calculated HHSI raster is
        empty or corrupted.

    -   -- Ensure that no other software uses data from neither the
        `HabitatEvaluation/` nor the `Stream Restoration/01Conditions/`
        directories.\
        -- Review the input flow velocity and depth rasters according to
        Sec. [\[sec:input\]](#sec:input){reference-type="ref"
        reference="sec:input"}.\

-   **`ERROR: Could not save WORKBOOK.`**

    -   The function in `ProjectMaker/s40comparewua.py` raises this
        error message when it could not save `AUAevaluationunit.xlsx`.

    -   Ensure that the workbook exists, has valid contents, and is not
        opened by another program.\

-   **`ERROR: Could not save AUA-CHSI raster.`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when the calculated cHSI raster is
        empty or corrupted.

    -   -- Ensure that the AUA threshold has a meaningful value between
        0.0 and 1.0
        (Sec. [\[sec:heintro\]](#sec:heintro){reference-type="ref"
        reference="sec:heintro"}).\
        -- Ensure that neither the directory `HabitatEvaluation/.cache/`
        nor the directory `HabitatEval uation/AUA/` or their contents
        are in use by other programs.\
        -- Review the input settings according to
        Sec. [\[sec:hequick\]](#sec:hequick){reference-type="ref"
        reference="sec:hequick"}.\

-   **`ERROR: Could not load existing Raster of the project area.`**

    -   Raised by of *ProjectMakers*'s class in `ProjectMaker/cWUA.py`
        when it found a raster that delineates the project area, but
        this raster is corrupted. The function requires the shapefile to
        raster conversion to limit applicable rasters to the project
        extent range, which is done with raster calculator operations.

    -   -- Ensure that the project was correctly delineated
        (Sec. [\[sec:pminp2\]](#sec:pminp2){reference-type="ref"
        reference="sec:pminp2"}).\
        -- Manually inspect the project delineation raster.\

-   **`ERROR: Could not transfer net AUA gain.`**

    -   The function in `ProjectMaker/s40comparewua.py` raises this
        error message when it could not copy the calculated AUA from
        `AUAevaluatio unit.xlsx` to `REACHstncostsvii.xlsx`.

    -   Open `AUAevaluationtemplateunit.xlsx` and verify the calculated
        values. Trace back potential error sources in the CHSI rasters
        `/HabitatEvaluation/` folder and other error messages.\

-   **`ERROR: Could not transfer AUA data for [FISH].`**

    -   The function in `ProjectMaker/s40comparewua.py` raises this
        error message when it could not retrieve AUA data from the
        `/HabitatEvaluation/AUA/` module to `AUAevaluation unit.xlsx`.

    -   Open `AUAevaluationtemplateunit.xlsx` and verify the calculated
        values. Trace back potential error sources in the CHSI rasters
        `/HabitatEvaluation/` folder and other error messages.\

-   **`ERROR: Could not write value to CELL [...]`**

    -   Error raised by the function of the class in
        `Habi tatEvaluation/cHabitatIO.py`) when it cannot write a value
        to `RiverArchitect/Habit atEvaluation/AUA/conditionfill.xlsx`.

    -   Close all applications that may use
        `RiverArchitect/HabitatEvaluation/AUA/condition fill.xlsx`.
        Detailed information on *HabitatEvaluation* workbook outputs are
        available in
        Sec. [\[sec:hemakehsi\]](#sec:hemakehsi){reference-type="ref"
        reference="sec:hemakehsi"}.\

-   **`ERROR: Could not write AUA data for [FISH].`**

    -   The function in `ProjectMaker/s40comparewua.py` raises this
        error message when it could not write the calculated AUA to when
        it cannot write a value to `AUAevaluationtemplate unit.xlsx`.

    -   Ensure that the workbook is not opened by another program and /
        or visually verify that the concerned `CHSI` rasters contain
        valid values.\

-   **`ERROR: Cover raster calculation (check input data).`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEv aluation/cHSI.py` when the cover HSI raster
        calculation failed.

    -   Ensure that the input geofiles (raster or shapefile) are
        correctly set up according to
        Sec. [\[sec:hemakecovhsi\]](#sec:hemakecovhsi){reference-type="ref"
        reference="sec:hemakecovhsi"} ff.\

-   **`ERROR: Extent is not FLOAT. Substituting to extent = 7000.00.`**

    -   Raised by the or functions of the class in either
        `LifespanDesign/cLifespanDesignAnalysis.py` when the output
        folder for rasters (the folder directory is stated in the
        logfile) contains rasters of the same name which cannot be
        deleted.

    -   Ensure that no other program uses the raster output folder and
        consider moving existing files in that folder to
        `LifespanDesign/Products/Rasters/condition`.\

-   **`ERROR: Existing files are locked. Consider deleting [...] file structure.`**

    -   Raised by the function of the class in either
        `LifespanDesign/cReadInpLifespan.py` or
        `MaxLifespan/cReadActionInput.py` when `mapping.inp` has bad
        assignments of $x$-$y$ coordinates (not a number).

    -   See `ERROR: Bad call of map centre coordinates ... `\

-   **`ERROR: Failed calling PAR analysis of FEATURE.`**

    -   Special case of **`ERROR: Function analysis`**, which may occur
        after code modifications.

    -   -- Make sure that the s of features
        (Sec. [\[sec:add-feat\]](#sec:add-feat){reference-type="ref"
        reference="sec:add-feat"}) has valid entries that also occur in
        (`LifespanDesign/featureanalysis.py`).\
        -- Make sure that valid function names exist in
        `LifespanDesign/cLifespanDesignAnalysis.py`
        (Sec. [\[sec:add-ana\]](#sec:add-ana){reference-type="ref"
        reference="sec:add-ana"}).\

-   **`ERROR: Failed to access computationextents.xlsx.`**

    -   Error raised by the function of the class in
        `Mod ifyTerrain/cReadTerrainIO.py`) when the reach coordinate
        spreadsheet (`ModifyTerrain/.templates/computationextents.xlsx`)
        could not be read.

    -   Ensure correct setup of
        `ModifyTerrain/.templates/computationextents.xlsx` (Sec.
        [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"}).\

-   **`ERROR: Failed to access /load Fish.xlsx / Qdefhab ...`**

    -   Error raised by the and functions of the class in
        `HabitatEvaluation/cHabitatIO.py`) when the template workbook
        contains errors.

    -   Ensure the correct usage of
        `HabitatEvaluation/.templates/Fish.xlsx`
        (Sec. [\[sec:hefish\]](#sec:hefish){reference-type="ref"
        reference="sec:hefish"}) and the completeness of
        `HabitatEvaluation/.templates/Qdefhabtemplatesi.xlsx` and
        `Ha bitatEvaluation/.templates/Qdefhabtemplateus.xlsx`. If
        either template workbook is corrupted or does not exist,
        re-install missing files.\

-   **`ERROR: Failed to access WORKBOOK.`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`) or the function of
        *ProjectMakers*'s class in `Project Maker/cIO.py` when the is
        inaccessible or locked by another program.

    -   Ensure that the concerned workbook exists and no other program
        uses the workbook.\

-   **`ERROR: Failed to add raster.`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when is could not find hydraulic
        input rasters.

    -   -- Ensure that no other software uses data from neither the
        `HabitatEvaluation/` nor the `Stream Restoration/01Conditions/`
        directories.\
        -- Review the input flow velocity and depth rasters according to
        Sec. [\[sec:input\]](#sec:input){reference-type="ref"
        reference="sec:input"}.\

-   **`ERROR: Failed to create WORKBOOK.`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`) when the `template` it
        could not add new sheets in
        `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        write to copies of
        `ModifyTerrain/Output/Spreadsheets/volumetemplate.xlsx`.

    -   Trace back earlier error messages, ensure that no other program
        locked `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx`
        and ensure that
        `ModifyTerrain/Output/Spr eadsheets/volumetemplate.xlsx` was not
        deleted.\

-   **`ERROR: Failed to open Fish.xlsx. Ensure that the workbook is not open.`**

    -   Raised by the function of the class in
        `HabitatEvaluation/cFish.py` when\
        `HabitatEvaluation/.templates/Fish.xlsx` is opened by another
        program or non-existent.

    -   Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx`
        exists and close any software that may use the workbook.\

-   **`ERROR: Failed to read coordinates from computationextents.xlsx (return 0).`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`) when the reach coordinate
        spreadsheet
        (`ModifyTer rain/.templates/computationextents.xlsx`) contains
        invalid data.

    -   Ensure correct setup of
        `ModifyTerrain/.templates/computationextents.xlsx` (Sec.
        [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"}).\

-   **`ERROR: Failed to read maximum depth to water value for [...].`**

    -   Error raised by the function of the class in
        `ModifyTerrain/cModifyTerrain.py`) when the threshold workbook
        (`LifespanDesign/.templates/thresh oldvalues.xlsx`) is not
        accessible or does not contain values for *Depth to groundwater
        (min) / max* contains invalid data.

    -   Ensure the correct setup of
        `LifespanDesign/.templates/thresholdvalues.xlsx`
        (Sec. [\[sec:modthresh\]](#sec:modthresh){reference-type="ref"
        reference="sec:modthresh"}). Note that starts reading depth to
        ground water values column by column, until it meets a
        non-numeric value.\

-   **`ERROR: Failed to save PDF map assembly.`**

    -   The function of the class in `MaxLifespan/cMapper.py` or
        `ModifyTerrain/cMapper.py` raises this error when the map
        assembly is corrupted.

    -   Ensure that no other program accesses the `MaxLifespan/.cache/`,
        `ModifyTerrain/.cache/` or `MaxLifespan/Output/`,
        `ModifyTerrain/Output/` directories or their contents.\

-   **`ERROR: Failed to save WORKBOOK.`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when it could not save
        `conditionfill.xlsx`.

    -   Ensure that no other software uses
        `HabitatEvaluation/AUA/conditionfill.xlsx`.\

-   **`ERROR: Failed to set reach extents – output is corrupted.`**

    -   The automated terrain modification with grading and/or widen
        features in the function of the class in
        `ModifyTerrain/cModifyTerrain.py` raises this error when the
        reach extents defined in
        `ModifyTerrain/.templates/computation extents.xlsx` are not
        readable.

    -   Follow the instructions in
        Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"} for correct reach definitions.\

-   **`ERROR: Feature identification failed. Using default layout.`**

    -   Raised by of *MaxLifespan*'s class in
        `MaxLifespan /cMapActions.py` when there no layout could be
        assigned to the argument. The argument is not either , , , or .

    -   -- If code was modified: Ensure that the new feature set can be
        recognized by the function. If needed, expand the statement by
        the new feature set.\
        -- Check consistency of suspected lifespan/design rasters, the
        correctness of lifespan/design input directory definitions
        (Sec. [\[sec:actquick\]](#sec:actquick){reference-type="ref"
        reference="sec:actquick"}) and if needed re-run lifespan/design
        Raster Maker.\

-   **`ERROR: FEAT SHORTNAME contains non-valid data or is empty.`**

    -   Raised by in `MaxLifespan/cActionAssessment.py` when the feature
        raster is empty or the itself does not match the code
        conventions.

    -   -- If code was modified: Review code modifications and ensure to
        define feature s as listed in
        Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
        reference="sec:featoverview"}. If a new feature was added, it
        also needs to be appended in the container lists () of the class
        in `.sitepackages/riverpy/cDefinit ions.py`. A new feature also
        requires modifications of the
        `RiverArchitect/LifespanDesign/.templates/thresholdvalues.xlsx`
        spreadsheet
        (Sec. [\[sec:modthresh\]](#sec:modthresh){reference-type="ref"
        reference="sec:modthresh"}), in line with the column state in
        the list of the class.\
        -- Check consistency of suspected lifespan/design rasters, the
        correctness of lifespan/design input directory definitions
        (Sec. [\[sec:actquick\]](#sec:actquick){reference-type="ref"
        reference="sec:actquick"}) and if needed re-run lifespan/design
        Raster Maker.\

-   **`ERROR: Function analysiscall received bad arguments.`**

    -   The method in `LifespanDesign/featureanalysis.py` causes this
        error when it is not able to assign an analysis function based
        on the provided . It may come along with
        `ERROR: .cache folder in use.` or after changes have been
        effected in the code.

    -   If the `.cache` folder is in use, delete it manually (works
        sometimes only after logging of and on). If the error occurs
        after code modifications, make sure that the s of features
        (Sec. [\[sec:add-feat\]](#sec:add-feat){reference-type="ref"
        reference="sec:add-feat"}) has valid entries that occur in
        (`LifespanDesign/featureanalysis.py`) and that valid function
        names exist in `LifespanDesign/cLifespanDesignAnalysis.py`
        (Sec. [\[sec:add-ana\]](#sec:add-ana){reference-type="ref"
        reference="sec:add-ana"}).\

-   **`ERROR: Incoherent data in RAS (raster comparison).`**

    -   Raised by function of the class in
        `LifespanDesign/cLifespanDesignAnalysis.py` when the provided
        input raster `RAS` (hydraulic or scour fill or morphological
        units) are invalid.

    -   -- Manually open the concerned `RAS` raster and ensure that it
        complies with the requirements for input rasters stated in
        Sec. [\[sec:input\]](#sec:input){reference-type="ref"
        reference="sec:input"}.\
        -- Verify that the Rasters defined in
        `LifespanDesign/.templates/inputdefinitions.inp` (lines 8 to 18)
        correspond to the GRID raster names in the select conditions
        folder in `01Conditions/`.\

-   **`ERROR: Input file not available.`**

    -   Raised by function of the class in
        `LifespanDesign/cRead InpLifespan.py` when it cannot access
        input files.

    -   -- Ensure that the file
        `LifespanDesign/.templates/inputdefinitions.inp` exists in the
        directory `LifespanDesign/.templates/` corresponding to the
        definitions in
        Sec. [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
        reference="sec:inpfile"}.\
        -- Ensure that the file `mapping.inp` exists in the directory
        `LifespanDesign/.templates/` corresponding to the definitions in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\
        -- In case of doubts: Replace
        `LifespanDesign/.templates/inputdefinitions.inp` and
        `mapping.inp` with the original files and re-apply modifications
        strictly following
        Sec. [\[sec:inp\]](#sec:inp){reference-type="ref"
        reference="sec:inp"}.\

-   **`ERROR: Insufficient data. Check raster consistency and add more flows(?).`**

    -   The function in `LifespanDesign/cLifespan DesignAnalysis.py`
        raises this error when insufficient hydraulic rasters are
        provided or when the provided hydraulic rasters have
        inconsistent data.

    -   -- Make sure to provide at least two pairs of hydraulic (`u` and
        `h`) rasters that correspond to two different discharges (one
        `u` and one `h` raster per discharge).\
        -- As a rule of thumb: the more hydraulic rasters provided, the
        better are the lifespan maps. However, for reasons of
        consistency, the maximum number of hydraulic rasters in six per
        `u` and one `h`, i.e., six lifespans.\
        -- Verify raster and corresponding lifespan definitions in
        `LifespanDesign/.templates/inputd efinitions.inp` (Sec.
         [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
        reference="sec:inpfile"}).\

-   **`ERROR: Invalid cell assignment for discharge / rasters.`**

    -   Error raised by the function of the class in
        `HabitatEval uation/cHabitatIO.py`) when it cannot write
        discharge values to
        `RiverArchitect/Habit atEvaluation/AUA/conditionfill.xlsx`.

    -   Ensure that the flow duration curve is well defined (see
        Sec. [\[sec:hemakehsi\]](#sec:hemakehsi){reference-type="ref"
        reference="sec:hemakehsi"}) and that
        `RiverArchitect/Habitat Evaluation/AUA/conditionfill.xlsx` is
        not used by any other application.\

-   **`ERROR: Invalid feature names for column headers.`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`, when the `template` sheet
        in the output (template) workbook
        (`Modify Terrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volumetemplate.xlsx`) has inconsistent feature (short-)
        names.

    -   Ensure that
        `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or\
        `...volumetemplate.xlsx` contain consistent header names
        (Sec. [\[sec:mtoutspread\]](#sec:mtoutspread){reference-type="ref"
        reference="sec:mtoutspread"}) corresponding to the definitions
        in
        Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
        reference="sec:featoverview"}.\

-   **`ERROR: Invalid feature ID.`**

    -   Error raised by the function of the class in
        `/LifespanDesign/cThresholdDirector.py`, when the feature IDs
        (shortnames) in
        `/LifespanDesign/.templates/thresholdvalues.xlsx` are
        incorrectly defined.

    -   -- Ensure correct definitions in
        `/LifespanDesign/.templates/thresholdvalues.xlsx`
        (Sec. [\[sec:modthresh\]](#sec:modthresh){reference-type="ref"
        reference="sec:modthresh"}).\
        -- Consider replacing corrupted threshold workbooks with the
        original file.\

-   **`ERROR: Invalid file name or data.`**

    -   Error raised by the function of the class in
        `HabitatEvaluation/cHabitatIO.py`) or `ProjectMaker/cIO.py`)
        when it cannot save
        `RiverArchitect/Habi tatEvaluation/AUA/conditionfill.xlsx` or a
        copy of the cost master workbook.

    -   -- *HabitatEvaluation*: Close all applications that may use
        `conditionfill.xlsx` and ensure that its template exists.
        Detailed information on *HabitatEvaluation* workbook outputs are
        available in
        Sec. [\[sec:hemakehsi\]](#sec:hemakehsi){reference-type="ref"
        reference="sec:hemakehsi"}.\
        -- *ProjectMaker*: Close all applications that may use the cost
        master workbook (`REACHstncostsver sion.xlsx`) and ensure that
        it exists. Detailed information are available in
        Sec. [\[sec:pmcq\]](#sec:pmcq){reference-type="ref"
        reference="sec:pmcq"}.\

-   **`ERROR: Invalid interpolation data type (type(Q flowdur) == ...)`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when the flow duration curve
        contains invalid data.

    -   Ensure the correct setup of the used flow duration curve in
        `HabitatEvaluation/FlowDurationCu rves/`. The file structure
        must correspond to that of the provided template
        `flowdurationtemplate.xlsx`. Review
        Sec. [\[sec:hemakehsi\]](#sec:hemakehsi){reference-type="ref"
        reference="sec:hemakehsi"} for details.\

-   **`ERROR: Invalid x-y coordinates in mapping.inp`**

    -   The function of the class in `MaxLifespan/cMapActions.py` raises
        this error when `MaxLifespan/.templates/mapping.inp` contains
        invalid map definitions (extents).

    -   Ensure the definitions of `MaxLifespan/.templates/mapping.inp`
        analog to the descriptions of the *LifespanDesign* module in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\

-   **`ERROR: Invalid x-y coordinates in reach spreadsheet.`**

    -   The , functions of the class in
        `ModifyTerrain/cMapModifiedTerrain.py` raises this error when
        the reach definition spreadsheet
        (`ModifyTerrain/.templates/computationextents.xlsx`) contains
        invalid coordinates.

    -   Ensure the definitions in
        `ModifyTerrain/.templates/computationextents.xlsx` correspond to
        the descriptions in
        Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"}, using consistent coordinate and
        unit systems.\

-   **`ERROR: Invalid xy-extents.`**

    -   The , fun-\
        ctions of class (`ModifyTerrain/cMapModifiedTerrain.py` raises
        this error message when the customary defined DEM raster is
        corrupted.

    -   Ensure that customary defined DEM rasters are non-empty rasters
        with coherent coordinate and units systems and that rasters are
        in the stated directory for customary DEMs (default directory:
        `ModifyTerrain/Input/DEM/condition/`), as described in
        Sec. [\[sec:mtcustdem\]](#sec:mtcustdem){reference-type="ref"
        reference="sec:mtcustdem"}.\

-   **`ERROR: Invalid keyword for feature type.`**

    -   The class in `MaxLifespan/cFeatureActions.py` raises this error
        when it received a argument that is not , , , or . The error may
        occur either after code modifications or when in
        `MaxLif espan/actionplanner.py` was executed as standalone or
        imported as a package in an external application.

    -   -- Ensure that code extensions comply with coding conventions
        and instructions in
        Sec. [\[sec:actcode\]](#sec:actcode){reference-type="ref"
        reference="sec:actcode"}.\
        -- Ensure that external calls of contain an acceptable , i.e.,
        either , , , or .\

-   **`ERROR: Lifespan data fetch failed.`**

    -   The or function of the class in
        `MaxLif espan/cActionAssessment.py` raise this error when it
        could not retrieve lifespan or design maps from the defined
        lifespan/design input directory.

    -   -- Check lifespan/design folder definitions (review
        Sec. [\[sec:actquick\]](#sec:actquick){reference-type="ref"
        reference="sec:actquick"}).\
        -- Ensure that lifespan and/or design rasters are in the defined
        folder.\

-   **`ERROR: Mapping failed.`**

    -   The function (`LifespanDesign/cMapLifespanDesign.py` or
        `Act ionPlanner/cMapActions.py`) or ,\
        (`ModifyTerrain/cMapModifiedTerrain.py`) raise this error
        message when it could not create `PDF` maps.

    -   -- *LifespanDesign (1)*: The layout files in
        `LifespanDesign/Output/Mapping/condition/Layou ts/` are either
        corrupted or non-existent. Re-run or successively re-run and .
        Follow exactly the instructions for preparing map files (see
        Sec. [\[sec:outmaps\]](#sec:outmaps){reference-type="ref"
        reference="sec:outmaps"}).\
        -- *LifespanDesign (2)*: Make sure that the file
        `legend.ServerStyle` exists in
        `LifespanDesign/Output/Mapping/.ReferenceLayouts`\
        -- *MaxLifespan*: Ensure consistent layout files in
        `MaxLifespan/.templates/layouts/` (see
        Sec. [\[sec:actoutmaps\]](#sec:actoutmaps){reference-type="ref"
        reference="sec:actoutmaps"}) and trace back earlier warning and
        error messages.\
        -- *ModifyTerrain*: Ensure consistent layout files in
        `ModifyTerrain/Input/Layouts/` (see
        Sec. [\[sec:mtlyt\]](#sec:mtlyt){reference-type="ref"
        reference="sec:mtlyt"}) and trace back earlier warning and error
        messages.\

-   **`ERROR: Map layout preparation failed.`**

    -   The functions of classes
        (`LifespanDesign/cMapLifespanDesi gn.py`,
        `MaxLifespan/cMapActions.py` or
        `ModifyTerrain/cMapModifiedTerrain.py`) raise this error message
        when they encounter problems with either the provided rasters or
        layout (`.mxd`) files.

    -   -- *LifespanDesign*: If a layout (`.mxd`) in
        `LifespanDesign/Output/Mapping/.ReferenceLay outs/` was
        modified, ensure similar layer structures in the `.mxd` files
        corresponding to the existing templates (default directory:
        `LifespanDesign/Output/Rasters/condition/`) or layout templates
        (`.mxd` files in
        `LifespanDesign/Output/Mapping/.ReferenceLayouts`).\
        -- *MaxLifespan*: Ensure that all relevant `.mxd` layouts (, , ,
        or ) are contained in the `MaxLifespan/.templates/layouts/`
        directory (see also
        Sec. [\[sec:actoutmaps\]](#sec:actoutmaps){reference-type="ref"
        reference="sec:actoutmaps"}). If needed, add new layouts after
        code modifications
        (Sec. [\[sec:actcode\]](#sec:actcode){reference-type="ref"
        reference="sec:actcode"}).\
        -- *ModifyTerrain*: Ensure that a layout template exists
        (explanations in
        Sec. [\[sec:mtlyt\]](#sec:mtlyt){reference-type="ref"
        reference="sec:mtlyt"}).\

-   **`ERROR: Mapping could not assign xy-values. Undefined zoom.`**

    -   Error raised by the functions of the classes
        (`LifespanDesign/cMapLi fespanDesign.py`,
        `MaxLifespan/cMapActions.py` or
        `ModifyTerrain/cMapModified Terrain.py`) when it receives a bad
        format of $x$-$y$ values.

    -   -- Ensure the correct format of `mapping.inp` (LifespanDesign or
        *MaxLifespan* module) corresponding to the definitions in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\
        -- Ensure correct setup of
        `ModifyTerrain/.templates/computationextents.xlsx`\
        (Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"}).\

-   **`ERROR: Missing (or wrong format of) raster input definitions.`**

    -   Raised by function of the class in
        `LifespanDesign/cRead InpLifespan.py` when\
        `LifespanDesign/.templates/inputdefinitions.inp` is corrupted.

    -   Ensure that the file
        `LifespanDesign/.templates/inputdefinitions.inp` exists in the
        directory `LifespanDesign/.templates/` corresponding to the
        definitions in
        Sec. [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
        reference="sec:inpfile"}. In case of doubts: Replace
        `LifespanDesign/.templates/inputdefinitions.inp` with the
        original file and re-apply modifications strictly following
        Sec. [\[sec:inp\]](#sec:inp){reference-type="ref"
        reference="sec:inp"}.\

-   **`ERROR: Multiple openings of Fish.xlsx. Close all office apps ...`**

    -   Raised by the function of the class in
        `HabitatEvaluation/cFish.py` when\
        `HabitatEvaluation/.templates/Fish.xlsx` is opened by another
        program or non-existent.

    -   Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx`
        exists and close any software that may use the workbook.\

-   **`ERROR: No HSI assigned for parameter type ...`**

    -   Raised by the function of the class in
        `Habitat Evaluation/cFish.py` when\
        `HabitatEvaluation/.templates/Fish.xlsx` it expected a habitat
        suitability curve for `par`, but it could not find values..

    -   Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx`
        has valid contents according to
        Sec. [\[sec:hefish\]](#sec:hefish){reference-type="ref"
        reference="sec:hefish"}.\

-   **`ERROR: No custom (DEM/feature) raster found.`**

    -   The function of class (`ModifyTerrain/cMapMo difiedTerrain.py`
        raises this error message when it cannot find customary defined
        DEM rasters (default directory:
        `ModifyTerrain/Input/DEM/condition/`).

    -   Ensure that customary defined DEM rasters are in the stated
        directory for customary DEMs (default directory:
        `ModifyTerrain/Input/DEM/condition/`), as described in
        Sec. [\[sec:mtcustdem\]](#sec:mtcustdem){reference-type="ref"
        reference="sec:mtcustdem"}.\

-   **`ERROR: No HSI assigned for parameter type ...`**

    -   Raised by the function of the class in
        `Habitat Evaluation/cFish.py` when\
        `HabitatEvaluation/.templates/Fish.xlsx` it expected a habitat
        suitability curve for `par`, but it could not find values..

    -   Ensure that the file `HabitatEvaluation/.templates/Fish.xlsx`
        has valid contents according to
        Sec. [\[sec:hefish\]](#sec:hefish){reference-type="ref"
        reference="sec:hefish"}.\

-   **`ERROR: No layout template found (feature ID: FEAT.`**

    -   Error raised by the function of the class in
        `ModifyTerrain/cMapModifiedTerrain.py` when it cannot match
        layout files in `ModifyTer rain/Input/Layouts/condition/` for
        the feature shortname and a or string.

    -   Ensure that a layout is available in
        `ModifyTerrain/Input/Layouts/condition/` according to the
        descriptions in
        Sec. [\[sec:mtlyt\]](#sec:mtlyt){reference-type="ref"
        reference="sec:mtlyt"}.\

-   **`ERROR: PAR - raster copy to Output/Rasters folder failed.`**

    -   The `.cache` folder does not exist or does not contain GRID
        rasters or the output folder is not accessible. This error is
        likely to occur when other errors occurred previously.

    -   -- Follow trouble shooting of other error messages and re-run.\
        -- Avoid modifications of any folder in the code directory while
        the program is running, in particular,\
        `.cache`, `01Conditions/`, `LifespanDesign/Output/Rasters/` and
        `Lifespan Design/Output/Mapping/`.\

-   **`ERROR: Raster copy to Output folder failed.`**

    -   The function of the class in `ModifyTerrain/cModifyTerra in.py`
        raises this error when saving a terrain differences or new DEM
        raster failed.

    -   Refer to the error `ERROR: Raster could not be saved.` message.\

-   **`ERROR: Raster could not be saved.`**

    -   The function of the class in `ModifyTerrain/cModifyTerra in.py`
        raises this error when a terrain differences or new DEM raster
        is corrupted.

    -   Potential reasons for corrupted rasters are:\
        -- The computed volume difference or new DEM raster is empty or
        contains `NoData` pixels only. The design parameters or raster
        of the concerned feature need to be reviewed.\
        -- The `ModifyTerrain/.cache/` folder is locked by another
        program. Close potential applications, and if necessary, reboot
        the system. -- If `ModifyTerrain/.cache/` was not empty before
        the module execution, error may occur. Manually delete
        `ModifyTerrain/.cache/` if it still exists after a run task.\
        -- The directory `ModifyTerrain/Output/Rasters/condition/` was
        deleted or it is locked by another program. Ensure that the
        directory exists and no other program uses
        `ModifyTerrain/Output/Rasters/condition/` or its contents.\

-   -   **`ERROR: Raster identification failed. Omitting layout creation of ...`**

    -   Error message raised by the function in
        `LifespanDesign/cMapLifespanDesign.py` when it cannot assign a
        layout template from
        `LifespanDesign/Out put/Mapping/.ReferenceLayouts` to a raster
        (default storage directory:
        `LifespanDesign/Out put/Rasters/condition/`).

    -   -- If a layout (`.mxd`) in
        `LifespanDesign/Output/Mapping/.ReferenceLayouts/` was modified,
        make sure to implement changes also in the function
        (`Life spanDesign/cMapLifespanDesign.py`).\
        -- If a new output raster type results from modifications or
        extensions of the parameters, analysis or feature methods
        (Sections [\[sec:add-par\]](#sec:add-par){reference-type="ref"
        reference="sec:add-par"},
         [\[sec:add-ana\]](#sec:add-ana){reference-type="ref"
        reference="sec:add-ana"} and
         [\[sec:add-feat\]](#sec:add-feat){reference-type="ref"
        reference="sec:add-feat"}, respectively), ensure that the
        conditional phrases in (`LifespanDesign/cMapLifespanDesign.py`)
        can identify it and assign an existing layout (`.mxd`) from
        `LifespanDesign/Output/Mapping/.Referen ceLayouts/` .\

-   **`ERROR: Received request for volume calculation but not input directory ...`**

    -   The function of the class in `ModifyTerrain/cModifyTer rain.py`
        raises this error when it received (enable volume calculator
        only), but no input directory for a modified terrain is given
        (missing ). This error may occur if the code was modified or
        called externally.

    -   Ensure that the input directory of manually modified (Customary
        Feature) raster DEMs (default:
        `Modify Terrain/Input/DEM/condition/`) is correctly passed to
        the *ModifyTerrain* object.\

-   **`ERROR: Scale is not INT. Substituting scale: 2000.`**

    -   Raised by function of the class in either
        `LifespanDesign/cReadInpLi fespan.py` or
        `MaxLifespan/cReadActionInput.py` when it cannot interpret the
        value assigned to the map scale.

    -   Ensure that the file `mapping.inp` (in
        `LifespanDesign/.templates/` or `MaxLifespan /.templates/`) has
        a correct assignment of the map scale according to the
        descriptions in
        Sec. [\[sec:inpmaps\]](#sec:inpmaps){reference-type="ref"
        reference="sec:inpmaps"}.\

-   **`ERROR: Shapefile conversion failed.`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when it could not convert the CHSI
        raster to a shapefile.

    -   -- Ensure that the AUA threshold has a meaningful value between
        0.0 and 1.0
        (Sec. [\[sec:heintro\]](#sec:heintro){reference-type="ref"
        reference="sec:heintro"}).\
        -- Ensure that neither the directory `HabitatEvaluation/.cache/`
        nor the directory `HabitatEval uation/AUA/` or their contents
        are in use by other programs.\
        -- Review the input settings according to
        Sec. [\[sec:hequick\]](#sec:hequick){reference-type="ref"
        reference="sec:hequick"}.\
        -- Follow up earlier error messages.\

-   **`ERROR: TEMPLATE sheet does not exist.`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`) or the of the class in
        `Habi tatEvaluation/cHabitatIO.py`) when the `template` sheet in
        the output (template) workbooks
        (`Modi fyTerrain/Output/Spreadsheets/conditionvolumes.xlsx`,
        `...volumetem plate.xlsx` or
        `HabitatEvaluation/.templates/Qdefhabtemplate....xlsx`) are
        corrupted.

    -   -- *ModifyTerrain*: Ensure that
        `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or\
        `...volumetemplate.xlsx` contain the `template` sheet
        (Sec. [\[sec:mtoutspread\]](#sec:mtoutspread){reference-type="ref"
        reference="sec:mtoutspread"}).\
        -- *HabitatEvaluation*: Ensure that
        `HabitatEvaluation/.templates/Qdefhabtemplate....xlsx` contains
        the `summary` sheet; re-install the templates if necessary.\

-   **`ERROR: u/h/hyd–raster analysis does not accept rasname raster.`**

    -   Internal programming error: A parameter module called a raster
        which does not match the batch processing hierarchy.

    -   Move new model downward in the processing hierarchy and avoid
        calling an u/h/hyd--raster with the optional argument
        `rasterinfo`.\

-   **`ERROR: Volume value assignment failed.`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`) when it received invalid
        volume data.

    -   Ensure that no other program uses
        `ModifyTerrain/Output/Spreadsheets/conditionvol ume.xlsx` and
        trace back earlier errors (modified DEM rasters may be
        corrupted).\

-   **`ERROR: Writing failed.`**

    -   Error raised by the function of the class in
        `.sitepackages/riverpy/cTerrainIO.py`) when the `template` it
        could not add new sheets in
        `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        write to copies of
        `ModifyTerrain/Output/Spreadsheets/volumetemplate.xlsx`.

    -   See error message `ERROR: Failed to create WORKBOOK`.\

-   **`ERROR: Wrong format of lifespan list (.inp)`**

    -   Raised by (in `LifespanDesign/cReadInpLifespan.py`) when the
        lifespan list in\
        `LifespanDesign/.templates/inputdefinitions.inp` has a wrong
        format or is empty.

    -   Ensure that the file
        `LifespanDesign/.templates/inputdefinitions.inp` (in
        `Lifespan Design/.templates/`) contains a lifespan list (return
        periods list) with not more than six comma-separated entries
        according to the definitions in
        Sec. [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
        reference="sec:inpfile"}.\

-   **`ExceptionERROR: (arcpy) [...].`**

    -   The error is raised if any application of any module encountered
        problems; e.g., the and functions in
        `LifespanDesign/cLifespanDesignAnalysis.py` raise this error
        when raster calculations could not be performed. Missing
        rasters, bad raster assignments or bad raster calculation
        expressions are possible reasons. The error can also occur when
        the `Spatial` license is not available.

    -   -- Make sure that a `Spatial` license is available.\
        -- Trace back previous error and warning messages.\
        -- Verify raster calculation expressions in concerned and
        functions\
        (`LifespanDesign/cLifespanDesignAnalysis.py`).\
        -- Verify raster definitions in concerned and functions
        (`LifespanDesign/cLifespanDesignAnalysis.py`).\
        -- Verify raster definitions of used parameters
        (`cParameters.py` and input files `*.inp` according to
        Sec. [\[sec:inp\]](#sec:inp){reference-type="ref"
        reference="sec:inp"}).\
        -- If further system errors are stated, trace back error
        messages.\

-   **`ExceptionERROR: Cannot find package files [...].`**

    -   The program cannot retrieve the listed internal files.

    -   Check the installation of the package and its file structure
        according to Sec. [\[sec:req\]](#sec:req){reference-type="ref"
        reference="sec:req"}.\

-   **`ExceptionERROR: Cannot open reference (condition) ...`**

    -   Raised by the class () in `ModifyTer rain/cModifyTerrain.py`
        when it cannot find a `...` raster in `01Conditions/condition/`
        (or other user defined input directory), where `...` is either a
        `dem` or a `wtdepthbase` raster. A `wtdepthbase` raster is
        required for automated terrain modification after grading and/or
        widen features.

    -   Ensure that the missing raster (`dem` or a `wtdepthbase`) exists
        in `01Conditions/condition/`, or if applies, the user defined
        input directory. If no `wtdepthbase` raster is available, the
        terrain modification of grading and/or widen features cannot be
        automated. In this case, consider adding a new DEM automation
        function (explained in
        Sec. [\[sec:addmtmod\]](#sec:addmtmod){reference-type="ref"
        reference="sec:addmtmod"}) or modifying the DEM manually.\

-   **`ExceptionERROR: Could not find base raster for assigning lifespans.`**

    -   Raised by *MaxLifespan*'s class () in
        `MaxLifespan/cActionAssessment.py` when it cannot find its zero
        raster template in `MaxLif espan/.templates/rasters/zeros`.

    -   Follow the instructions for the error message
        `ExceptionERROR: Unable to create ZERO Ras ter. Manual intervention required:...`
        to manually create the `MaxLifespan/.templates/rasters/zeros`
        raster.\

-   **`ExceptionERROR: Could not retrieve zero raster from MaxLifespan.`**

    -   Raised by the class () in `ModifyTer rain/cModifyTerrain.py`
        when it cannot find the zero raster template in
        `MaxLifespan/.templates/rasters/zeros`.

    -   Follow the instructions for the error message
        `ExceptionERROR: Unable to create ZERO Ras ter. Manual intervention required:...`
        to manually create the `MaxLifespan/.templates/rasters/zeros`
        raster.\

-   **`ExceptionERROR: Missing fundamental packages (required: ...).`**

    -   The listed (required) packages are not available.

    -   Check installation of required packages and code structure files
        according to Sec. [\[sec:req\]](#sec:req){reference-type="ref"
        reference="sec:req"}.\

-   **`ExceptionERROR: Unable to create ZERO Raster. Manual intervention required`**

    -   *MaxLifespan* failed to create a zero raster covering the
        computation area.

    -   The raster creation needs to be manually made in *ArcMap*'s
        Python interpreter (the external interpreter could not do the
        job and only the cuckoo from California knows why). Thus,
        manually create the zeros raster as follows:

        1.  Launch *ArcMap* and its implemented Python window
            (`Geoprocessing` dropdown menu: `Python`).

        2.  Enter the following sequences (replace according to the
            local environment):

            import os from arcpy.sa import \* zero\_ras\_str =
            os.getcwd() + \"\
            .templates\
            rasters\
            zeros\" condition = \"REPLACE\_CONDITION\" base\_dem =
            arcpy.Raster(\"REPLACE\_PATH\
            RiverArchitect\
            LifespanDesign\
            Input\
            \" + condition + \"\
            dem\") arcpy.gp.overwriteOutput = True arcpy.env.extent =
            base\_dem.extent arcpy.env.workspace = \"D:\
            Python\
            RiverArchitect\
            LifespanDesign\
            Input\
            \" + condition + \"\
            \" zero\_ras = Con(IsNull(base\_dem), 0, 0)
            zero\_ras.save(zero\_ras\_str)

        3.  Close *ArcMap*

-   **`ExecuteERROR: (arcpy) [...].`**

    -   Similar to . The error is raised by applications of all modules;
        e.g., by the and functions in
        `LifespanDesign/cLifespanDesignAnalysis.py` or when raster
        calculations could not be performed. Missing rasters, bad raster
        assignments or bad raster calculation expressions are possible
        reasons. The error can also occur when the `Spatial` license is
        not available.

    -   See `ExceptionERROR: (arcpy) [...]`\

-   **`WindowsError: [Error 32] The process cannot access the file because ...`**

    -   Files in the `.cache`--folder or the `Output`--folder are used
        by another program.

    -   -- Make sure that `ArcGIS` Desktop is not running.\
        -- Make sure that no other code copy (Python) uses these
        folders.\

## Warning messages

-   **`WARNING: .cache folder will be removed by package controls.`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when it could not clear and remove
        the `.cache/` folder.

    -   Ensure that no other software uses the temporary rasters stored
        in `HabitatEvaluation/.cache/`, and if necessary, delete the
        folder manually after quitting the module.\

-   -   **`WARNING: Bad value ( ... ).`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEvaluation/cHSI.py` when a CHSI polygon contains an
        invalid value.

    -   Review cHSI rasters `HabitatEvaluation/CHSI/condition/`.\

-   **`WARNING: computationextents.xls contains too many reach names.`**

    -   Raised by in `.sitepackages/riverpy/cTerrainIO.py` when
        `ModifyTerrain/.templates/computationextents.xlsx` contains more
        than eight reach names in columns `B` and/or `C`.

    -   Ensure that `ModifyTerrain/.templates/computationextents.xlsx`
        does not contain more than eight reaches, i.e., only cells
        `B6:C13` contain reach names and identifiers (cf.
        Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"}).\

-   **`WARNING: Conversion to polygon failed (FEAT).`**

    -   Raised by in `MaxLifespan/cActionAssessment.py` when the failed,
        e.g., because of an empty raster.

    -   An empty raster of best lifespans occurs when the feature has no
        spatial relevance. Consider other terrain modifications or
        maintenance features to increase the features lifespans and
        start over planning the feature (set).\

-   **`WARNING: Could not clear/remove .cache.`**

    -   All modules may raise this warning message when the content in
        the `.cache` folder was accessed and locked by another software.

    -   Make sure that no other software, including *ArcMap* Desktop or
        `explorer.exe` uses the `MODULE/.cache` folder.\

-   **`WARNING: Could not clean up PDF map temppages.`**

    -   The or functions of classes in either
        `Life spanDesign/cMapLifespanDesign.py`,
        `MaxLifespan/cMapActions.py` or `Modify`\
        `Terrain/cMapModifiedTerrain.py` create single `PDF`s of every
        map image. These single-page `PDF`s are finally combined into
        one `PDF` map assembly and the single-page `PDF`s are deleted
        afterward. If the single-page `PDF`s are locked by another
        process or corrupted, the function raises this warning message
        when it cannot remove temporary .

    -   Ensure that no other program is using the `PDF` files in
        `MODULE/Output/Maps/condition/` while mapping is in progress.\

-   **`WARNING: Could not clear temp.lyr`**

    -   The function (`LifespanDesign/cMapLifespanDesign.py`) prints
        this warning message when it cannot remove the `temp` layer from
        the layout template.

    -   Ensure that no other program is using the `.mxd` files (layout),
        which is used for the map preparation, or the `.cache` folder.\

-   **`WARNING: Could not divide [...] by [...]"`**

    -   Raised by of *HabitatEvaluation*'s class in
        `Habi tatEvaluation/cHSI.py` when the flow duration curve
        contains invalid data.

    -   Ensure the correct setup of the used flow duration curve in
        `HabitatEvaluation/FlowDurationCur ves/`. The data types and
        file structure must correspond to that of the provided template
        `flowduration template.xlsx` and all discharge values need to be
        positive floats. Review
        Sec. [\[sec:hemakehsi\]](#sec:hemakehsi){reference-type="ref"
        reference="sec:hemakehsi"} for details.\

-   **`WARNING: Could not get flow depth raster properties. Setting [...]`**

    -   The function (`HabitatEvaluation/cHSI.py`) prints this warning
        message when it cannot read the raster properties from the
        defined input flow depth raster.

    -   Make sure that the defined flow depth raster exists in
        `RiverArchitect/01Conditions/condition/`.\

-   **`WARNING: Could not get minimum flow depth [...]. Setting h min [...]`**

    -   The function (`HabitatEvaluation/cHSI.py`) prints this warning
        message when it could not read the minimum flow depth from
        `Fish.xlsx`. A default value of 0.1 (ft or m) is used to
        delineate relevant flow regions.

    -   Make sure that the defined Fish species / lifestage is assigned
        a cover value and at least one flow depth value in `Fish.xlsx`
        according to the definitions in
        Sec. [\[sec:hemakecovhsi\]](#sec:hemakecovhsi){reference-type="ref"
        reference="sec:hemakecovhsi"}.\

-   **`WARNING: Could not reset styles.`**

    -   Raised by in `.sitepackages/riverpy/cTerrainIO.py` when the
        `template` sheet in the output (template) workbook
        (`ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volumetemplate.xlsx`) is either locked or not accessible.

    -   Ensure that no other program uses
        `ModifyTerrain/Output/Spreadsheets/conditionvol umes.xlsx` or
        `...volumetemplate.xlsx` and that both workbooks have not been
        accidentally deleted.\

-   **`WARNING: Could not read project area extents.`**

    -   Raised by in `/ProjectMaker/cWUA.py` when the function failed to
        read the project area extents from the `ProjectArea.shp`
        shapefile.

    -   Ensure that the textttProjectArea.shp shapefile is correctly
        created (in particular the *Attributes Table*), according to
        Sec. [\[sec:pminp2\]](#sec:pminp2){reference-type="ref"
        reference="sec:pminp2"}.\

-   **`WARNING: Could not set project area extents ().`**

    -   Raised by in `/ProjectMaker/cWUA.py` when the function failed to
        set project area extents.

    -   Occurs when the CHSI Raster associated with a certain discharge
        is empty. Ignore this Warning if the CHSI Raster was correctly
        identified as being empty, otherwise, revise CHSI Raser creation
        with the *HabitatEvaluation* module
        (part [\[part:he\]](#part:he){reference-type="ref"
        reference="part:he"}).\

-   **`WARNING: Design map - Could not assign frequency threshold. [...]`**

    -   Design maps, such as stable grain size, refer to hydraulic data
        related to a defined return period. If functions )
        `LifespanDesign/cLifespanDesignAnalysis.py`) cannot identify a
        particular value, functions automatically try to use hydraulic
        data related to the first entry of (`Return periods` entry in
        `LifespanDesign/.templates/inputdefini tions.inp`, see
        Sec. [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
        reference="sec:inpfile"}).

    -   -- Assign a float value to the concerned feature in the
        `Mobility frequency threshold` row of the
        `LifespanDesign/.templates/thresholdvalues.xlsx[thresholds]`
        spreadsheet (see also
        Sec. [\[sec:modthresh\]](#sec:modthresh){reference-type="ref"
        reference="sec:modthresh"}).\
        -- Make sure that the defined defined
        `Mobility frequency threshold` float is consistent with the
        defined `Return periods` in
        `LifespanDesign/.templates/inputdefinitions.inp` (see
        Sec. [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
        reference="sec:inpfile"}).\

-   **`WARNING: Empty design raster [...]`**

    -   The analyzed feature is not applicable in the defined range.

    -   -- If the feature is not intended to be applied anyway, ignore
        the warning message.\
        -- If the feature is intended to be applied, manual terrain
        modifications adapting the feature's threshold values may be
        necessary.\

-   **`WARNING: Empty lifespan raster [...]`**

    -   The analyzed feature is not applicable in the defined range.

    -   -- If the feature is not intended to be applied anyway, ignore
        the warning message.\
        -- If the feature is intended to be applied, manual terrain
        modifications adapting the feature's threshold values may be
        necessary.\

-   -   **`WARNING: Failed to arrange worksheets.`**

    -   Raised by in `.sitepackages/riverpy/cTerrainIO.py`\
        when it could not bring to front the latest copy of the
        `template` sheet in the output (template) workbook
        (`Modify Terrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volume`\
        `template.xlsx`), which contains the calculation results.

    -   Trace back earlier error and warning messages. Ensure that no
        other program uses
        `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volumetemplate.xlsx` and that both workbooks have not been
        accidentally deleted.\

-   **`WARNING: Failed to write unit system to worksheet.`**

    -   Raised by in `.sitepackages/riverpy/cTerrainIO.py`\
        when it could not write volume (numbers) to a copy of the
        `template` sheet in the output (template) workbook
        (`ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volume`\
        `template.xlsx`).

    -   Trace back earlier error and warning messages. Ensure that no
        other program uses
        `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volumetemplate.xlsx` and that both workbooks have not been
        accidentally deleted.\

-   **`WARNING: Flowduration[...].xlsx has different lengths of [...]"`**

    -   Raised by of *HabitatEvaluation*'s class in
        `HabitatEval uation/cHSI.py` when the flow duration curve
        contains invalid data.

    -   Ensure that columns `B` and `C` of the flow duration curve
        workbook have the same length (in particular the last value /
        row must be the same) and check for empty cells.\

-   **`WARNING: Identification failed (FEAT).`**

    -   Raised by in `MaxLifespan/cActionAssessment.py` when the
        analyzed feature cannot matched with the internal best lifespan
        raster.

    -   Features with very low lifespan may result in empty rasters.
        Consider other terrain modifications or maintenance features to
        increase the features lifespans and start over planning the
        feature (set).\

-   **`WARNING: Invalid feature names for column headers.`**

    -   Raised by in `.sitepackages/riverpy/cTerrainIO.py`\
        when it could not write feature names to a copy of the
        `template` sheet in the output (template) workbook
        (`ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volume`\
        `template.xlsx`).

    -   -- Ensure that
        `ModifyTerrain/.templates/computationextents.xlsx` contains
        valid reach descriptions
        (Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
        reference="sec:mtsetreaches"}).\
        -- Ensure that no other program uses
        `ModifyTerrain/Output/Spreadsheets/condition volumes.xlsx` or
        `...volumetemplate.xlsx` and that both workbooks have not been
        accidentally deleted.\

-   **`WARNING: Invalid type assignment – setting reach names to IDs.`**

    -   Raised by in `.sitepackages/riverpy/cTerrainIO.py` when the
        argument is not or . In this case, the *ModifyTerrain* module
        uses column `C` in
        `ModifyTerrain/.templates/computationextents.xlsx` for reach
        names and IDs.

    -   This warning message only occurs if the GUI application was
        changed or when the *ModifyTerrain* module is externally called
        with bad argument order. Review the argument order/assignments
        in the external call and ensure that the variable is in the
        list.\

-   **`WARNING: Invalid unitsystem identifier.`**

    -   Raised by in `ModifyTerrain/cModifyTerrain.py` when the unit
        system identifier is not either `us` or `si`. The program will
        use the default unit system (`U.S. customary`).

    -   This warning message only occurs if the GUI application was
        changed or when the *ModifyTerrain* module is externally called
        with bad argument order. Review the argument order/assignments
        in the external call .\

-   **`WARNING: Old logfile is locked [...].`**

    -   Raised by the function (multiple classes) when the logfiles are
        locked by another process. The parenthesis `[...]` indicate the
        concerned run task.

    -   Ensure that the logfiles of the concerned module are not opened
        in any other process/program.\

-   **`WARNING: Overwriting existing/old ...`**

    -   The concerned directory already contains an output file of the
        same name, which is overwritten now.

    -   Ensure to save important layout files in another directory if
        overwriting is not desired. Cut and paste relevant layouts and
        maps after every run of Layout Maker or Map Maker to
        `LifespanDesign/Products/.../condition/` and modify file names.\

-   **`WARNING: Raster / layout identification failed. Using lifespan ...`**

    -   Warning message from the function
        (`LifespanDesign/cMap LifespanDesign.py`) if it cannot determine
        the raster type, i.e., whether it is a lifespan or a design
        raster. In this case, the layer symbology of lifespan maps is
        assign by default, which can cause errors later on.

    -   -- Verify the layout templates (`.mxd`) in
        `LifespanDesign/Output/Mapping/.ReferenceLay outs/` for correct
        layer names, i.e., for lifespan and for design map templates.\
        -- Ensure that all layout templates (`.mxd`) in
        `LifespanDesign/Output/Mapping/.Reference Layouts/` names either
        start with `lf` or `ds` for lifespan and design layouts,
        respectively.\

-   **`WARNING: Volume value assignment failed.`**

    -   Raised by in `.sitepackages/riverpy/cTerrainIO.py`\
        when it could not write volume (numbers) to a copy of the
        `template` sheet in the output (template) workbook
        (`ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volume`\
        `template.xlsx`).

    -   Trace back earlier error and warning messages. Ensure that no
        other program uses
        `ModifyTerrain/Output/Spreadsheets/conditionvolumes.xlsx` or
        `...volumetemplate.xlsx` and that both workbooks have not been
        accidentally deleted.\
