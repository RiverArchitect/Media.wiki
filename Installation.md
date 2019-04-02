# Package structure, requirements and logfiles {#sec:req}

## File structure

The main directory (`/RiverArchitect/`) contains the documentation file,
a `Tools` folder, and a template folder tree named `/NewRiver/`. This
template folder contains the program launcher named\
`LAUNCHRiver ArchitectWINx64.bat` and the Python 2.7 file
`streamrestorationgui.py` with routines called by the launcher. The
*River Architect* modules are located in sub-folders of `/NewRiver/`.
Thus, the master folder (`/RiverArchitect/`) includes the following
files and directories:

-   **.sitepackages**\
    Contains adapted third-party Python packages and own packages

    -   `openpyxl`\
        Contains a modified version of the (version 2.5.2) package for
        *River Architect*

    -   `riverpy`\
        Package-own python scripts with recurring routines and classes
        that are used in multiple modules.

        -   `cDefinitions.py` contains inter-module information of reach
            and feature keywords.

        -   `cGravel.py` contains subfeatures of the Gravel
            augmentation-feature in `cFeatures`.

        -   `cPlants.py` contains subfeatures of the Plantings-feature
            in `cFeatures` and the `ModifyTerrain` module.

        -   `cTerrainIO.py` applies on the package the assessment of
            reach information and for writing calculated volumes to xlsx
            output.

        -   `fGlobal.py` provides functions that are required in this
            module and the other modules in several classes.

-   **00Documentation**\
    Contains this manual.

-   ***NewRiver*/01Conditions**\
    This folder contains `condition` folders with parameter Rasters. The
    condition name begins with a 4-digit year number (e.g., `2008`),
    optionally followed by a 3-characters reach ID (e.g., `xyz`) and a
    feature layer indicator (e.g., `lyr01` for terraforming features).
    The syllables are separated by an underscore. The process of
    defining of reaches is explained in
    Sec. [6.1](#sec:introsetreaches){reference-type="ref"
    reference="sec:introsetreaches"} and
    Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
    reference="sec:mtsetreaches"}. The setting of feature layers is
    introduced in Sec. [6.2](#sec:modfeat){reference-type="ref"
    reference="sec:modfeat"}.

-   **Module (folder): `NewRiver/LifespanDesign`**\
    Lifespan and Design analyses of restoration features (see Manual
    Chapter [\[part:lf\]](#part:lf){reference-type="ref"
    reference="part:lf"}).

    -   `Output` folder with sub-folders for `Mapping` and `Rasters`
        from individual module runs.

    -   `Products` folder with sub-folders `Layouts`, `Maps` and
        `Rasters` for manually storing results from relevant module
        runs.

    -   `.cache` folder occurs temporarily when the module is executed.

    -   `.templates` folder should not be modified and contains input
        (`*.inp`) files; if required, the module includes routines for
        changing the input files.

    -   `cFeatureLifespan.py` contains stream restoration features
        classes with pointers to parameters and threshold values.

    -   `cLifespanDesignAnalysis.py` contains GIS-based functional core
        for processing `Raster` files.

    -   `cMapLifespanDesign.py` contains routines creating layout files
        (`mxd`) and `PDF` maps.

    -   `cParameters.py` contains the parameter input core with pointers
        to `Raster`s and `Raster` names.

    -   `cReadInpLifespan.py` contains classes that read input data from
        `*.inp` files.

    -   `cThresholdDirector.py` provides the ThresholdDirector class for
        reading threshold values from spreadsheet "thresholds".

    -   `featureanalysis.py` coordinates class instantiations and
        function calls.

    -   `lifespandesigngui.py` is a standalone script that creates the
        graphical user interface (GUI) for running the *LifespanDesign*
        module.

    -   `LAUNCHWindowsx64.bat` is a batchfile that runs
        `lifespandesigngui.py`.

-   **Module (folder): `NewRiver/MaxLifespan`**\
    Action planner in folder `MaxLifespan` (see Manual
    Chapter [\[part:ap\]](#part:ap){reference-type="ref"
    reference="part:ap"})

    -   `Output` folder with sub-folders for `Layouts`, `Maps` and
        `Rasters` from individual module runs.

    -   `Products` folder with sub-folders `Layouts`, `Maps` and
        `Rasters` for manually storing results from relevant module
        runs.

    -   `.cache` folder occurs temporarily when the module is executed.

    -   `.templates` folder contains additional Rasters, which are
        required by this module; other Rasters are loaded from
        *01Conditions*.

    -   `actiongui.py` is a standalone script that creates the graphical
        user interface (GUI) for running the *MaxLifespan* module.

    -   `actionplanner.py` coordinates class instantiations and function
        calls.

    -   `cActionAssessment.py` contains the GIS-based functional core
        that identifies optimum lifespans and associated features by
        processing lifespan/design `Raster` and `shape` files.

    -   `cFeatureActions.py` contains pointers to stream restoration
        feature data in the *LifespanDesign* module.

    -   `cMapActions.py` coordinates layout and action map creation.

    -   `cReadActionInput.py` contains functions for reading `*.inp`
        files from the `.templates` folder.

    -   `LAUNCHWindowsx64.bat` is a batchfile that runs
        `actionplannergui.py`.

-   **Module (folder): `NewRiver/ModifyTerrain`**\
    Performs half-automated terrain modifications and calculates
    excavation / fill volumes of terraforming features (see Manual
    Chapter [\[part:mt\]](#part:mt){reference-type="ref"
    reference="part:mt"}).

    -   `Input` folder containing optional modified DEMs for volume
        difference assessment.

    -   `Output` folder with sub-folders `Logfiles` and `Rasters` from
        individual module runs.

    -   `Products` folder with sub-folders `Logfiles` and `Rasters` for
        manually storing results from relevant module runs.

    -   `.cache` folder occurs when the module is executed.

    -   `.templates` folder contains additional Rasters, which are
        required by this module; other Rasters are loaded from
        `01Conditions`.

    -   `cMapModifyTerrain.py` provides routines for the layout creation
        and mapping of modified DEMs and volume/terrain elevation
        differences.

    -   `cModifyTerrain.py` contains GIS-based functional core for
        modifying DEM `Raster` files and calculating volumes using
        ArcGIS "3D" extension.

    -   `modifyterraingui.py` is a standalone script that creates the
        graphical user interface (GUI) for running the *ModifyTerrain*
        module

    -   `LAUNCHWindowsx64.bat` is a batchfile that runs
        `modifyterraingui.py` on Windows x64.

-   **Module (folder): `NewRiver/HabitatEvaluation`**\
    Creates Habitat Suitability Index Rasters / maps and quantifies
    annually usable habitat area for target fish species and a
    user-defined range of discharges (see Manual
    Chapter [\[part:he\]](#part:he){reference-type="ref"
    reference="part:he"}).

    -   `CHSI` contains subfolders with with composite habitat
        suitability index Rasters for pre- and post-project
        `conditions`.

    -   `FlowDurationCurves` contains workbooks with flow duration
        curves (exceedance probabilities). Refer to the external `Tools`
        to generate appropriate `Spreadsheets`.

    -   `HSI` contains subfolders with with habitat suitability index
        `Rasters` for pre- and post-project `conditions`.

    -   `AUA` contains result workbooks with AUA values for examined
        `conditions`. The `Rasters` subfolder contains the associated
        composite habitat suitability Rasters.

    -   `.cache` folder occurs temporarily when the module is executed.

    -   `.templates` folder contains spreadsheet templates for the
        quantification of annually usable habitat area and the
        definition of fish species, lifestages and associated habitat
        suitability curves.

    -   `cFish.py` contains the class that reads characteristic species
        and lifestage data from `.templates/Fish.xlsx`.

    -   `cHabitatIO.py` uses the package to read and write data from and
        to `xlsx` files, respectively.

    -   `cHSI.py` contains the , and classes to calculate composite
        habitat suitability Rasters, hydraulic habitat suitability
        Rasters and interpolating the annual flow duration of considered
        discharges.

    -   `habitatgui.py` contains the class of this module.

    -   `subguihhsi.py` opens a new GUI window to create hydraulic
        habitat suitability Rasters and determine associated annual flow
        duration.

    -   `LAUNCHWindowsx64.bat` is a batchfile that runs `habitatgui.py`
        on Windows x64.

-   **Module (folder): `NewRiver/ProjectMaker`**\
    Applies on results from *MaxLifespan* and *HabitatEvaluation*, as
    well as manual inputs to calculate project cost-benefit metrics (see
    Manual Chapter [\[part:pm\]](#part:pm){reference-type="ref"
    reference="part:pm"}).

    -   `.cache` folder occurs temporarily when the module is executed.

    -   `.templates` folder contains a template folder tree and template
        workbooks with unit cost tables, as well as sample application
        data that illustrate potential results of the module.

    -   `cIO.py` uses the package to read and write data from and to
        `xlsx` files, respectively.

    -   `cWUA.py` applies on *HabitatEvaluation* results, in particular
        CHSI Rasters for calculating AUA in the project area.

    -   `fFunctions.py` contains module-specific functions.

    -   `projectmakergui.py` contains the class of this module.

    -   `s20plantingsdelineation.py` applies on *MaxLifespan* products
        for assessing most suitable vegetation plantings within the
        project area.

    -   `s21plantingsstabilization.py` applies on *MaxLifespan* products
        and user-defined input parameters for mapping bioengineering
        futures required in order stabilize vulnerable vegetation
        plantings.

    -   `s40comparewua.py` applies on *HabitatEvaluation* CHSI rasters
        used in `cWUA.py` for assessing the annually usable habitat area
        for a target fish species and lifestage within the project area.

    -   `LAUNCHWindowsx64.bat` is a batchfile that runs `habitatgui.py`
        on Windows x64.

-   **Folder: `Tools`**\
    Applies on results from *MaxLifespan* and *HabitatEvaluation*, as
    well as manual inputs to calculate project cost-benefit metrics (see
    Manual Chapter [\[part:pm\]](#part:pm){reference-type="ref"
    reference="part:pm"}).

    -   `.cache` folder occurs temporarily when the module is executed.

    -   `.templates` folder contains a template workbooks for multiple
        purposes.

    -   `Products` folder contains results of any script in this folder.

    -   `cDepth2Groundwater.py` provides routines for calculating depth
        to groundwater Rasters.

    -   `cDetrendedDEM.py` provides routines for generating detrended
        DEM Rasters.

    -   `cHydraulic.py` contains a class with routines for calculating
        cross-section-averaged flow characteristics.

    -   `cInputOutput.py` contains classes required for reading and
        writing data, as well as calculation progress logging.

    -   `cMorphUnit.py` provides routines for calculating instream
        morphological units [@wyrick14b].

    -   `cPoolRiffle.py` provides routines for designing self-sustaining
        pool-riffle channels.

    -   `fTools.py` is a set of functions used by other Python
        applications within this folder.

    -   `makeannualpeak.py` prepares required input data for statistic
        flow analyses and with the U.S. Army Corps of Engineers'
        `HEC-SPP` software.

    -   `maked2w.py` calculates depth to groundwater Rasters (uses
        `cDepth2Groundwater.py`).

    -   `makedet.py` calculates detrended DEM Rasters (uses
        `cDetrendedDEM.py`).

    -   `makeflowduration.py` creates flow duration curves (annual
        averages) for the assessment of AUA.

    -   `makemu.py` calculates instream morphological unit Rasters (uses
        `cMorphUnit.py`).

    -   `morphologydesigner.py` creates design tables for
        self-sustaining pool-riffle channels (uses `cHydr aulic.py` and
        `cPoolRiffle.py`).

    -   `runmake….bat` are a batchfiles that run `make….py` on Windows
        x64.

    -   `runmorphologydesigner.bat` are a batchfiles that run
        `morphologydesigner.py` on Windows x64.

## Additional River Architect Tools {#sec:tools}

Beyond the fully automated generation of many Raster and shapefile types
for stream restoration, an additional Toolbox is available that helps to
prepare input files such as detrended digital elevation models, depth to
groundwater Rasters or flow duration curves. Moreover, routines for the
hydraulic design of pool-riffle sequences or flood analysis are
available, where the flood analysis applies on the U.S. Army Corps of
Engineers' `HEC-SPP` software. The *Tools* routines are located in
`RiverArchitect/Tools/`. Using the tool routines (*Python* files)
requires basic knowledge of *Python* and manual modifications of
particular codes.

## Requirements

The execution of *River Architect* requires the following external
packages to be installed, which are part of the standard ArcGIS --
`python` installation: , , , , , , , (not mandatory, also works without
this package), , , and . Furthermore, *River Architect* requires ArcGIS'
"Spatial Analyst" and "3D" (ModifyTerrain only) extensions.\
Because *River Architect* builds on *ArcMap*, it can only be called on
Windows (x64) using ArcGIS' **64-bit** version of Python, which is
typically stored in `C:/Python27/ArcGISx6410.6/`. The individual GUIs
can either be called through any Python IDE or using the batch files
(`LAUNCHWindowsx64.bat`) of *River Architect*s individual modules.
Please note that using the sample raster files requires ArcMap version
10.6. *River Architect* will migrate to ArcPro and Python3 in the future
and another version of *River Architect* using *QGIS* is planned.\
Any folder beginning with a "." as for example `.cache`, `.idea` or
`.ReferenceLayouts` must not be modified or assessed by any other
program, in particular during the execution of package methods. Files
stored in `.templates` folders are directly called by the GUIs if user
definitions are admitted.\
At the end of an execution, the applied modules have created their
output folders, which are indicated in the command prompt.\
A spreadsheet editing software such as *Excel* or *OpenOffice* is
required for modifications of user definitions.

## Logfiles

Logfiles `.log` are created in the module directories during every run
task. These files contain time-stamped terminal messages of program
activities, warnings and error messages. Thus, logfiles enable the user
to review process duration and to trace back problems. The handling of
potential errors and warning messages are listed in
Chapter [\[part:troub\]](#part:troub){reference-type="ref"
reference="part:troub"} with descriptions of problem sources and
solutions.
