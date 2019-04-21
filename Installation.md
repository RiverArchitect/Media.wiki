***

- [Install and start *River Architect*](#started)
- [Prepare file structure](#rastruct)
- [Program environment setup and batchfile modification](#raenv)
- [Requirements](#req)
- [Logfiles](#logs)

***

# Install and Get Started<a name="started"></a>

*River Architect* applies on *ArcGIS*' `arcpy` package and needs to be executed with the `C:\Python27\ArcGISx64VERSION\python.exe` as interpreter. See the [requirements](#req) section for more details and installation hints for external packages.\
*River Architect* is designed as an external application rather than a python package, but its modules can be imported as packages for external use (see the *Alternative Run* sections in the module Wikis).\
To start using *River Architect*:
 1. Clone or [download *River Architect* as zip](https://github.com/sschwindt/RiverArchitect_development/archive/master.zip).
 1. Unpack or copy the downloaded files to produce the below described [file structure](#structure).
 1. Right-click on `DRIVE:\path\to\...\RiverArchitect\Start_River_Architect.bat` and click on `Edit`.
     - In the `Start_River_Architect.bat`chfile, ensure that the Python path is correctly defined according to the installed version of *ArcGIS*: `start "River Architect" `**EDIT>>`"C:\Python27\ArcGISx6410.6\python.exe"`<<**`"%cd%\river_architect_gui.py"`. For ArcPro, see [descriptions](https://pro.arcgis.com/en/pro-app/arcpy/get-started/using-conda-with-arcgis-pro.htm).
     - Save and close `Start_River_Architect.bat`.
 1. Create a [Condition](Signposts#condition)
 1. Double-click on `DRIVE:\path\to\...\RiverArchitect\Start_River_Architect.bat` to start *River Architect* and create an ecohydraulic paradise for target [(fish) species](HabitatEvaluation#hefish) with sustainable [river design features](River-design-features) using [lifespan maps](https://www.sciencedirect.com/science/article/pii/S2215016119300913?via%3Dihub).\
    *Hint: The **Quick GUIde** sections in the module Wikis provide straight-forward application guidance.*


*River Architect* starts in a GUI that is stored in `master_gui.py`. Alternatively, modules can be individually launched by double-clicking on the `LAUNCH_Windows_x64.bat` in the module folders. Moreover, the lifespan and design map module can be executed as a standalone python script.

![ragui](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start.PNG)


# Package structure, requirements and logfiles
## File structure<a name="structure"></a>

The main directory (`/RiverArchitect/`) contains the  program launcher named `Start_River_Architect.bat` and the Python 2.7 file `river_architect_gui.py` with routines called by the launcher. The *River Architect* modules are located in sub-folders. The master folder (`/RiverArchitect/`) includes the following files and directories:

-   **.sitepackages**\
    Contains adapted third-party Python packages and own packages
    -   `openpyxl`\
        Contains a modified version of the (version 2.5.2) package for *River Architect*
    -   `riverpy`\
        Package-own python scripts with recurring routines and classes that are used in multiple modules.
        -   `cDefinitions.py` contains inter-module information of reach and feature keywords.
        -   `cGravel.py` contains subfeatures of the Gravel augmentation-feature in `cFeatures`.
        -   `cPlants.py` contains subfeatures of the Plantings-feature in `cFeatures` and the `ModifyTerrain` module.
        -   `cTerrainIO.py` applies on the package the assessment of reach information and for writing calculated volumes to `xlsx` output.
        -   `fGlobal.py` provides functions that are required in this module and the other modules in several classes.

-   **01\_Conditions**\
    This folder contains `condition` folders with parameter Rasters. The condition name begins with a 4-digit year number (e.g., `2008`), optionally followed by a 3-characters reach ID (e.g., `xyz`) and a feature layer indicator (e.g., `lyr10` for terraforming [features][2]). The syllables are separated by an underscore. The process of defining of reaches is explained in the [Signposts][2] and the [*ModifyTerrain* Wiki][5]. 

-   **Module (folder): [`RiverArchitect/LifespanDesign`][3]**\
    [Lifespan and Design analyses of restoration features][3].
    -   `Output` folder with sub-folders for `Mapping` and `Rasters` from individual module runs.
    -   `Products` folder with sub-folders `Layouts`, `Maps` and `Rasters` for manually storing results from relevant module runs.
    -   `.cache` folder occurs temporarily when the module is executed.
    -   `.templates` folder should not be modified and contains input (`*.inp`) files; if required, the module includes routines for changing the input files.
    -   `cFeatureLifespan.py` contains stream restoration features classes with pointers to parameters and threshold values.
    -   `cLifespanDesignAnalysis.py` contains GIS-based functional core for processing `Raster` files.
    -   `cMapLifespanDesign.py` contains routines creating layout files (`mxd`) and `PDF` maps.
    -   `cParameters.py` contains the parameter input core with pointers to `Raster`s and `Raster` names.
    -   `cReadInpLifespan.py` contains classes that read input data from `*.inp` files.
    -   `cThresholdDirector.py` provides the ThresholdDirector class for reading threshold values from spreadsheet "thresholds".
    -   `feature_analysis.py` coordinates class instantiations and function calls.
    -   `lifespan_desig_ngui.py` is a standalone script that creates the graphical user interface (GUI) for running the [*LifespanDesign*][3] module.
    -   `LAUNCH_Windows_x64.bat` is a batchfile that runs `lifespan_design_gui.py`.

-   **Module (folder): [`RiverArchitect/MaxLifespan`][4]**\
    [Maximum lifespan assessment of feature groups (concurring features)][4] 
    -   `Output` folder with sub-folders for `Layouts`, `Maps` and `Rasters` from individual module runs.
    -   `Products` folder with sub-folders `Layouts`, `Maps` and `Rasters` for manually storing results from relevant module runs.
    -   `.cache` folder occurs temporarily when the module is executed.
    -   `.templates` folder contains additional Rasters, which are required by this module; other Rasters are loaded from `01_Conditions`.
    -   `action_gui.py` is a standalone script that creates the graphical user interface (GUI) for running the *MaxLifespan* module.
    -   `action_planner.py` coordinates class instantiations and function calls.
    -   `cActionAssessment.py` contains the GIS-based functional core that identifies optimum lifespans and associated features by processing lifespan/design `Raster` and `shape` files.
    -   `cFeatureActions.py` contains pointers to [river restoration feature](River-design-features) data in the [*LifespanDesign*][3] module.
    -   `cMapActions.py` coordinates layout and action map creation.
    -   `cReadActionInput.py` contains functions for reading `*.inp` files from the `.templates` folder.
    -   `LAUNCH_Windows_x64.bat` is a batchfile that runs `action_plannergui.py`.

-   **Module (folder): [`RiverArchitect/ModifyTerrain`][5]**\
    [Performs half-automated terrain modifications and calculates excavation / fill volumes of terraforming features.][5]
    -   `Input` folder containing optional modified DEMs for volume difference assessment.
    -   `Output` folder with sub-folders `Logfiles` and `Rasters` from individual module runs.
    -   `Products` folder with sub-folders `Logfiles` and `Rasters` for manually storing results from relevant module runs.
    -   `.cache` folder occurs when the module is executed.
    -   `.templates` folder contains additional Rasters, which are required by this module; other Rasters are loaded from `01_Conditions`.
    -   `cMapModifyTerrain.py` provides routines for the layout creation and mapping of modified DEMs and volume/terrain elevation differences.
    -   `cModifyTerrain.py` contains GIS-based functional core for modifying DEM `Raster` files and calculating volumes using an ArcGIS "3D" extension.
    -   `modify_terrain_gui.py` is a standalone script that creates the graphical user interface (GUI) for running the [*ModifyTerrain*][5] module
    -   `LAUNCH_Windows_x64.bat` is a batchfile that runs `modify_terrain_gui.py` on Windows x64.

-   **Module (folder): [`RiverArchitect/HabitatEvaluation`][6]**\
    [Creates Habitat Suitability Index Rasters / maps and quantifies annually usable habitat area for target fish species and a user-defined range of discharges][6].
    -   `CHSI` contains subfolders with with composite habitat suitability index Rasters for pre- and post-project `conditions`.
    -   `FlowDurationCurves` contains workbooks with flow duration curves (exceedance probabilities). Refer to the [`Tools`][8] to generate appropriate workbooks.
    -   `HSI` contains subfolders with with habitat suitability index `Rasters` for pre- and post-project `conditions`.
    -   `AUA` contains result workbooks with AUA values for examined `conditions`. The `Rasters` subfolder contains the associated composite habitat suitability Rasters.
    -   `.cache` folder occurs temporarily when the module is executed.
    -   `.templates` folder contains spreadsheet templates for the quantification of annually usable habitat area and the definition of fish species, lifestages and associated habitat suitability curves.
    -   `cFish.py` contains the class that reads characteristic species and lifestage data from `.templates/Fish.xlsx`.
    -   `cHabitatIO.py` uses the package to read and write data from and to `xlsx` files, respectively.
    -   `cHSI.py` contains the , and classes to calculate composite habitat suitability Rasters, hydraulic habitat suitability Rasters and interpolating the annual flow duration of considered discharges.
    -   `habitat_gui.py` contains the class of this module.
    -   `sub_gui_covhhsi.py` opens a new GUI window to create cover habitat suitability Rasters.
    -   `sub_gui_hhsi.py` opens a new GUI window to create hydraulic habitat suitability Rasters and determine associated annual flow duration.
    -   `LAUNCH_Windows_x64.bat` is a batchfile that runs `habitat_gui.py` on Windows x64.

-   **Module (folder): [`RiverArchitect/ProjectMaker`][7]**\
    Applies on results from *MaxLifespan* and *HabitatEvaluation*, as well as manual inputs to [calculate project cost-benefit metrics][7].
    -   `.cache` folder occurs temporarily when the module is executed.
    -   `.templates` folder contains a template folder tree and template workbooks with unit cost tables, as well as sample application data that illustrate potential results of the module.
    -   `cIO.py` uses the package to read and write data from and to `xlsx` files, respectively.
    -   `cWUA.py` applies on *HabitatEvaluation* results, in particular *cHSI* Rasters for calculating AUA in the project area.
    -   `fFunctions.py` contains module-specific functions.
    -   `project_maker_gui.py` contains the class of this module.
    -   `s20_plantings_delineation.py` applies on [*MaxLifespan*][4] products for assessing most suitable vegetation plantings within the project area.
    -   `s21_plantings_stabilization.py` applies on [*MaxLifespan*][4] products and user-defined input parameters for mapping bioengineering futures required in order stabilize vulnerable vegetation plantings.
    -   `s40_compare_wua.py` applies on [*HabitatEvaluation*][6] *cHSI* rasters used in `cWUA.py` for assessing the annually usable habitat area for a target fish species and lifestage within the project area.
    -   `LAUNCH_Windows_x64.bat` is a batchfile that runs `habitat_gui.py` on Windows x64.

-   **Folder: [`Tools`][8]**\
    Applies on results from [*MaxLifespan*][4] and [*HabitatEvaluation*][6], as well as manual inputs to calculate project cost-benefit metrics.
    -   `.cache` folder occurs temporarily when the module is executed.
    -   `.templates` folder contains a template workbooks for multiple purposes.
    -   `Products` folder contains results of any script in this folder.
    -   `cDepth2Groundwater.py` provides routines for calculating depth to groundwater Rasters.
    -   `cDetrendedDEM.py` provides routines for generating detrended DEM Rasters.
    -   `cHydraulic.py` contains a class with routines for calculating cross-section-averaged flow characteristics.
    -   `cInputOutput.py` contains classes required for reading and writing data, as well as calculation progress logging.
    -   `cMorphUnit.py` provides routines for calculating instream morphological units ([Wyrick and Pasternack 2014][wyrick14]).
    -   `cPoolRiffle.py` provides routines for designing self-sustaining pool-riffle channels.
    -   `fTools.py` is a set of functions used by other Python applications within this folder.
    -   `make_annualpeak.py` prepares required input data for statistic flow analyses and with the U.S. Army Corps of Engineers' [*HEC-SPP*][hecspp] software.
    -   `make_d2w.py` calculates depth to groundwater Rasters (uses `cDepth2Groundwater.py`).
    -   `make_det.py` calculates detrended DEM Rasters (uses `cDetrendedDEM.py`).
    -   `make_flowduration.py` creates flow duration curves (annual averages) for the assessment of AUA.
    -   `make_mu.py` calculates instream morphological unit Rasters (uses `cMorphUnit.py`).
    -   `morphologydesigner.py` creates design tables for self-sustaining pool-riffle channels (uses `cHydraulic.py` and `cPoolRiffle.py`).
    -   `run_make_….bat` are a batchfiles that run `make_….py` on Windows x64.
    -   `run_morphology_designer.bat` is a batchfiles that runs `morphology_designer.py` on Windows x64.



## Program environment setup and batchfile modification<a name="raenv"></a>

The package is designed for an ArcGIS Python **x64** interpreter (ArcGIS 10.5 or higher -- older versions use the standard ArcGIS `python.exe`). Not that the sample files were generated with ArcGIS 10.6 and require that version. The appropriate Windows (x64) `python` interpreter is typically stored in `"C:\Python27\ ArcGISx64XX.X\python.exe"`. Please note the importance of using the **x64** version: The 32-bit version will result in `ERROR 999998: Unexpected Error`.\
Before launching the *River Architect* package for the first time, the batch files need to be adapted to the system environment. On **Windows**, set the batch file environment as follows:

1.  Right-click on `Start_River_Architect.bat` and choose *Edit* (*with Texteditor*) or *Open with \...* and choose a *Texteditor* software.

2.  Check, and if necessary, replace the path to the good python interpreter:\
    *Default:* `"C:\Python27\ArcGISx64XX.X\python.exe"`

3.  The string `\%cd\%` automatically points to the folder where the GUI is located.

4.  Save `LAUNCH_River_ArchitectWINx64.bat` and close *Texteditor*.

5.  Set default application to open input file type documents ([`*.inp` files](LifespanDesign-input-files)):\
    *Go to folder `...\River Architect\LifespanDesign\.templates\` and right-click on `mapping.inp` to access the menu `Open with ...`. Choose any text editor, such as `Notepad`, `Texteditor` or `Notepad++` and click `OK`*.

Apply the procedure repetitively to the `LAUNCH_Windows_x64.bat`-files stored in the module sub-folders for setting individual launches. Adapt the directories of the GUI creator according to the corresponding module GUI maker ending on `...gui.py`.\
There is no standard easy way to import ArcGIS' `arcpy` package in Python running on UNIX platforms (Apple or Linux). Future versions of *River Architect* aim at using other packages for geodata processing, which will also run on UNIX platforms (we are currently experimenting with `gdal` and `qgis.core`).\
After editing the batch files, launch *River Architect* by double-clicking on `Start_River_Architect.bat`.



## Requirements<a name="req"></a>

The execution of *River Architect* requires the following external packages to be installed, which are part of the standard ArcGIS -- `python` installation: `arcpy`, `arcpy.sa`, `argparse`,`glob`, `logging`, `os`, `shutil`, `subprocess` (not mandatory, also works without this package), and `Tkinter`. Furthermore, *River Architect* requires ArcGIS' "Spatial Analyst" and "3D" (ModifyTerrain only) extensions.\
Because *River Architect* builds on *ArcMap*, it can only be called on  Windows (x64) using ArcGIS' **64-bit** version of Python, which is typically stored in `C:/Python27/ArcGISx6410.6/`. The individual GUIs can either be called through any Python IDE or using the batch files (`LAUNCH_Windows_x64.bat`) of *River Architect*s individual modules. Please note that using the **sample raster files require ArcMap version 10.6**. *River Architect* will migrate to ArcPro and Python3 in the future and another version of *River Architect* using *QGIS* is planned.

Any folder beginning with a "." as for example `.cache`, `.idea` or `.ReferenceLayouts` must not be modified or assessed by any other program, in particular during the execution of package methods. Files stored in `.templates` folders are directly called by the GUIs if user definitions are admitted.\
At the end of an execution, the applied modules have created their output folders, which are indicated in the command prompt.

### External Packages and Software
A spreadsheet editing software such as *Excel* or [*LibreOffice*][libreoffice] is required for modifications of user definitions.

*River Architect* incorporates a modified version of [`openpyxl`](https://openpyxl.readthedocs.io/en/stable/), but a more proper way is installing `openpyxl` with ArcGIS's Python. External packages may be installed with the [Python Package Manager](https://pro.arcgis.com/en/pro-app/arcpy/get-started/what-is-conda.htm), or with the following crude method (supposing that other Python versions may be installed on your computer, this is probably still the best way to avoid option and version clashes):

 - In the *Windows Start* menu type `cmd` and right-click on `Command Prompt` to run it `As Administrator`
 - Type `C:\Python27\ArcGISx6410.6\Scripts\pip.exe install openpyxl` (replace `ArcGISx6410.6` with the installed version of *ArcGIS*)

***
> Future developments of *River Architect* aim at implementing [functional flow and form analyses ](https://onlinelibrary.wiley.com/doi/full/10.1002/eco.1969) using @leogoesger s [`FFF-connectors`](https://github.com/leogoesger/FFF-connectors). This package applies on `rasterio`, which is primarily designed for Unix systems. for installing `rasterio` in a Windows-`arcpy` environment, do the following (similar crude method as before):

 - Download the latest [`rasterio-whl`](http://www.lfd.uci.edu/~gohlke/pythonlibs/#rasterio) and a [`gdal-whl`](http://www.lfd.uci.edu/~gohlke/pythonlibs/#gdal) from Christoph Gohlke. Save the `.whl` files in a local folder (e.g., `D:/temp`).
 - In the *Windows Start* menu type `cmd` and right-click on `Command Prompt` to run it `As Administrator`
 - Enter in the `Command Prompt` type (replace `ArcGISx6410.6` with the installed version of *ArcGIS*):
     * `D:`
     * `cd D:\temp` (i.e., navigate to the download folder where the `.whl` binaries are located)
     * `C:\Python27\ArcGISx6410.6\Scripts\pip.exe install -U pip`
     * `C:\Python27\ArcGISx6410.6\Scripts\pip.exe install GDAL-2.2.4-cp27-cp27m-win_amd64.whl`
     * `C:\Python27\ArcGISx6410.6\Scripts\pip.exe install rasterio-1.0.22-cp27-cp27m-win_amd64.whl`
 - Go to the folder `C:\Python27\ArcGISx6410.6\Lib\site-packages\rasterio` and replace `__init__.py` and `io.py` with the versions provided in `...\RiverArchitect\.site_packages\externals\`
< 
***


## Logfiles<a name="logs"></a>

Logfiles `.log` are created in the module directories during every run task. These files contain time-stamped terminal messages of program activities, warnings and error messages. Thus, logfiles enable the user to review process duration and to trace back problems. The handling of potential errors and warning messages are listed in the [Troubleshooting Wiki][10]  with descriptions of problem sources (cause) and solutions (remedy).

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

[wyrick14]: https://www.sciencedirect.com/science/article/pii/S0169555X14000099
[hecspp]: https://www.hec.usace.army.mil/software/hec-ssp/
[libreoffice]: https://www.libreoffice.org/