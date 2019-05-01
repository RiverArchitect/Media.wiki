Feature lifespan and design assessment
======================================

- [**Introduction to lifespan and design mapping**](#lfintro)
- [**Quick GUIde to lifespan and design maps**](#lfgui)
  * [Interface and choice of features](#interface-and-choice-of-features)
  * [Input: Condition and preparation of rasters](#inpras)
  * [Input: Modify threshold values](#modthresh)
  * [Input: Optional arguments](#lfinopt)
  * [Run](#run)
  * [Alternative run options](#lfrun)
  * [Output](#output)
- [Parameter hypotheses](LifespanDesign-parameters)
- [River design and restoration features](River-design-features)
- [Input definition files](LifespanDesign-input-files)
- [Code extension and modification](LifespaDesign-code)


***

# Introduction to lifespan and design mapping <a name="lfintro"></a>

Survival thresholds applied to a sequence of habitat enhancement features, can be spatially compared with hydraulic and sediment data as a result of 2D numerical modeling. Modeled discharges can be associated with flood return periods that determine feature lifespans. The resulting lifespan maps indicate the temporal stability of particular stream design features and techniques. Areas with particularly low or high lifespans help planners optimize the design and positioning of
features. Moreover, discharges related to specific flood-return periods enable probabilistic estimates of the longevity of particular features. Following these procedures described by [Schwindt et al. (2019)][schwindt19] ([open access factsheet-version](https://www.sciencedirect.com/science/article/pii/S2215016119300913/pdfft?md5=0609592e5beae22d0fc68adb409129f8&pid=1-s2.0-S2215016119300913-main.pdf)), the *LifespanDesign* module creates `raster`s and project (`aprx`)/`pdf` maps of the following types:

-   **Lifespan maps** qualitatively indicate areas where features make  sense and the associated feature lifetime estimate in years.

-   **Design maps** indicate dimensional requirements for achieving the success of a feature (e.g., the minimum required [log diameter for the stability of wood / LWM](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#elj)).

This Wiki page explains the usage of the *LifespanDesign* module and it is structured as follows:

 * A [Quick Guide](#lfgui) to the application of the code using GUI with descriptions of required input rasters and alternative launch options.
 * [Physical explanations of relevant parameters](LifespanDesign-parameters).
 * [Explanations of hypotheses in the design of river modification and restoration features](River-design-features).
 * [Detailed explanation of input file usage](LifespanDesign-input-files).
 * [Coding conventions with descriptions of extension possibilities](LifespanDesign-code).


# Quick GUIde to lifespan and design maps<a name="lfgui"></a>

## Interface and choice of features

The [Installation][1] and [Signposts][2] pages explain required modifications of the module batch launcher (`LAUNCH_Windows_x64.bat`) environment. The batchfile opens the following GUI:\
![lfgui](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start_lf.PNG)

To begin with lifespan/design mapping, click on the drop-down menu "Add Features" and select relevant features. Multiple selection is possible and will extend the "Selected features" list. The *LifespanDesign* module enables the selection of the feature groups of ["terraforming" (framework)](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#featoverview), ["vegetation plantings"](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#plants), ["other (soil) bioengineering"](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#bioeng) and ["connectivity / maintenance"](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features#featoverview). 

## Input: Condition and preparation of rasters<a name="inpras"></a>
The names of input raster files are defined in a proper file format (*.inp*), which can be changed directly from the GUI button "Modify raster input". The *.inp* files indicates where it requires single rasters only (`STRING`) or lists of rasters (min. two rasters, `LIST`). _The extension **.tif** is not required for in the raster names._\
The maximum number of rasters is unlimited, but it is recommended to use less than ten rasters to limit the calculation duration. The lifespans related to the hydraulic rasters are defined in a [separate *.inp* file](LifespanDesign-input-files#inpfile). The [input file section](LifespanDesign-input-files) provides more information on setting up the input file.\
Modifications of [map extents](LifespanDesign-input-files#inpmaps) can be made by clicking on the "Modify map extent" button or (un-)check the `Limit computation extent to background (back.tif) raster` box.


## Input: Modify threshold values<a name="modthresh"></a>

The "Modify survival threshold values" button opens a spreadsheet (location: `RiverArchitect/Lifespan Design/.templates/thresholdvalues.xlsx`), where threshold values and survival identifiers can be modified:
![thresholds](https://github.com/sschwindt/RiverArchitect/raw/master/images/threshold_values_illu.png)

Any modification beyond the "INPUT"-highlighted cells may corrupt the results or cause errors and program crashes. Valid changes limit to the `thresholds` sheet, while the `.templates` sheet must not be modified.\
The "Topographic change: inverse relevance" threshold applies when the feature relevance refers to regions where the scour and fill rates below the specific threshold values are relevant. By default, features such as angular boulders (rocks) are relevant where the topographic change rate (scour or fill) exceeds the angular boulders (rocks) threshold value for
scour rate. However, features such as grading or side cavities, are relevant where the scour or fill rates do not exceed the threshold rates because these areas are presumably disconnected from the river. Thus, "Topographic change: inverse relevance" is `TRUE` for the grading, side cavity, and side channel features.\
The unit system (U.S. customary or SI metric) in the threshold values spreadsheet are independent of the GUI settings but they need to be coherent with the input raster files.

More on information on threshold values is provided in the [Features](https://github.com/sschwindt/RiverArchitect/wiki/River-design-features) section, which discusses the identifiers and threshold value of the sample case scenario.

## Input: Optional arguments<a name="lfinpopt"></a>

The checkbox "Include mapping after raster preparation" provides the optional automated [mapping of results](#outmaps).\
The checkbox "Apply wildcard raster to spatially confine analysis" can be checked to use the `wild` raster for spatial limitation of the results. This application makes sense for example if the wildcard raster contains particular land parcels, where the owner wants to foster habitat enhancement.\
The checkbox "Apply habitat matching" provides the option of habitat matching to regions where the habitat suitability index is low (<0.4, see explanations in the [HabitatEvaluation][6] module.\
Switching between unit systems (U.S. customary or SI -- metric) is possible via the drop-down menu "Units"; please note that the unit system needs to be consistent with all input raster files.\
[Manning\'s *n*][manningsn] (in s/m<sup>1/3</sup>) is used in the grain mobility analysis [(Angular boulder feature descriptions)](River-design-features) to determine shear velocity that acts on grains. The default value is 0.0473934 s/m<sup>1/3</sup> (the GUI only shows the first three decimal places), which corresponds to a global optimum in the sample case (gravel-cobble bed river). Even if the unit system is set to U.S. customary, Manning's *n* is defined in the GUI in SI-metric units (an internal conversion factor of *k* = 1.49 (i.e., *n* / *k* is automatically applied for U.S. customary unit settings). The logfiles (produced during the program execution) will state the applied Manning's *n* value if used.

## Run<a name="lfrungui"></a>

Once all inputs are defined, click on "Run" and "Verify settings" to ensure the consistency of the chosen settings (the window will freeze for some seconds). After successful verification, the selected options change to green font.\
Three "Run" drop-down menu provides the following routines:

-   `Raster Maker` prepares lifespan and design rasters in the directory `RiverArchitect/LifespanDesign/Output/Rasters/CONDITION/`

-   `Map Maker` prepares project maps and *PDF* assemblies in the directory `RiverArchitect/02_Maps/CONDITION/`;\
	Before running `Map Maker`, ensure that the correct background image (`01_Conditions/CONDITION/back.tif`) is linked in the project template file `RiverArchitect/02_Maps/templates/river_template.aprx`.\
 	The mapping extents can be modified using the [`mapping.inp` input file](https://github.com/sschwindt/RiverArchitect/wiki/LifespanDesign-input-files#mapping) and the [[Mapping]] Wiki explains how the symbology, layouts and other extent settings may be modified.

Either "Run" option causes a run confirmation window popping up and clicking "OK" calls the analysis, which will run in the background python window and it freezes the GUI windows. Running the `Raster Maker` may take 0.1 to 10 hours, depending on the feature set and habitat matching.\
After the analysis, the GUI unfreezes and a red button will appear, which invites reading the logfiles with information, error and warning messages that occurred during the analysis.\
Read the following [Alternative Run options](#lfrun) for external code import and program launches without GUI.

## Alternative run options<a name="lfrun"></a>

The three run options of the GUI call the following methods:

1.  `Raster Maker` calls `feature_analysis.raster_maker` for the preparation of rasters in the directory `Output/Rasters/CONDITION/`

1.  `Map maker` calls `feature_analysis.map_maker` for the preparation of an *ArcPro* project (*aprx*) file and maps assembled in `pdf`s in the directory `RiverArchitect/02_Maps/CONDITION/`; by default the layouts stored in `RiverArchitect/02_Maps/CONDITION/` underlie the `pdf` creation but the method also accepts other input directories as an optional argument. *Please note that directories always need to be **absolute**; relative paths will result in errors.*

The alternative run options are relevant for example to batch process several [conditions](https://github.com/sschwindt/RiverArchitect/wiki/Signposts#conditions). The first alternative run option is to import the *LifespanDesign* module in the *ArcPro*s Python environment as follows:

1.  Prepare input data in `.../01_Conditions/CONDITION/` and adapt the background layer image datasets in `RiverArchitect/02_Maps/templates/river_template.aprx`

1.  Go to *ArcPro*s Python folder and double-click one of the following:\
    `C:\Program Files\ArcGIS\Pro\bin\Python\scripts\propy.bat` or\
    `C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\python.exe`

1.  Enter `import os`

1.  Navigate to the script direction using the command `os.chdir("ScriptDirectory")`\
    Example: `os.chdir("D:/Python/RiverArchitect/LifespanDesign/")`

1.  Import the module: `import feature_analysis as fa`

Once the module is imported three methods are available and their use is intended in the following order:

1.  `fa.raster_maker("condition", ∗args)` for raster (GeoTIFF) creation

1.  `fa.map_maker("condition", ∗args)` for map (`pdf`) creation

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

The code creates a temp folder called `.cache` where it stores temp variables, databases, and rasters. Avoid accessing `.cache` while the code is running and ensure its (manual) deletion in the case that the code crashed.

`fa.map_maker(∗args, **kwargs)` creates `pdf` map assemblies based on the layout files stored in `RiverArchitect/02_Maps/CONDITION/map_CONDITION_design.aprx` and rasters prepared with `fa.raster_maker("condition", ["Featurename"], True)`.  `fa.map_maker(∗args, **kwargs)` accepts an optional argument defining a `CONDITION` and a keyworded argument defining map-able *reach ID*s:

-   Option 1: `fa.map_maker("2018_mod")` uses the map folder `RiverArchitect/02_Maps/2018_mod/` and rasters stored in `RiverArchitect/Output/Rasters/2018_mod/`

-   Option 2: `fa.map_maker("2018_mod", "rrr")`  uses the map folder `RiverArchitect/02_Maps/2018_mod/`,  rasters stored in `RiverArchitect/Output/Rasters/2018_mod/`, and limits mapping to the extents related to a reach `"rrr"` with its extents defined in `RiverArchitect/ModifyTerrain/.templates/computation_extents.xlsx` 


The second alternative run option for the *LifespanDesign* module is to run it as a standalone script (`feature_analysis.py`) from the system command line:

1.  Launch terminal (Start -> type *cmd*)

2.  Navigate to the place where *ArcGIS* `python.exe` is stored:\
    For example: `C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\`

3.  Run as script: `python.exe DriveLetter:\...\LifespanDesign\feature_analysis("condition", ["Featurename"])` 

4.  The code asks for a condition, which needs to be typed case-sensitive and without any apostrophes:\
    For example: `Enter the condition (shape: >> XXXX (e.g., >> 2008))>> 2008`

5.  Next, the code asks for a `feature_list`, which is and optional argument (simply hitting enter works though); the feature list must be typed as list (in brackets): `Enter the condition (no mandatory; do not forget brackets − example: >> ["Featurename1", "Featurename2"] >> ["Sidecavity", "Bermsetback"]`

6.  The code is now running (this takes time) and it will prompt when it finished.

Calling the module as `.py` script may cause in errors because of differences between path interpretation methods and it is limited to the creation of rasters only. Therefore, the fastest and most consistent way for using the `feature_analysis` module is to import it as above described.

## Output<a name="output"></a>

### Rasters

The output rasters are either of the types lifespan (`lf_shortname`) or design (`ds_shortname`) and they are created in `.../Output/Rasters/condition/`. The usage of `shortname`s (see list on the [Features page](River-design-features#featoverview)) is necessary because `arcpy` cannot handle rasters with names longer than 13 characters when the GRID format is used (even though the standard raster type is GeoTIFF). The analysis automatically shortens too long raster names on the basis of shortnames and it creates the condition-output directory if it does not yet exist. Existing files in the `Output/Rasters/condition/` folder are overwritten (the code enforces overwriting and tries to delete any existing content  (i.e., ensure that the output folder does not contain any important files).

### Mapping<a name="outmaps"></a>

The module produces an *ArcPro* project file (`.aprx`) and `pdf`s in `RiverArchitect/02_Maps/CONDITION/map_CONDITION_design.aprx`. The map extents can be modified in the [`mapping.inp` input file](https://github.com/sschwindt/RiverArchitect/wiki/LifespanDesign-input-files#mapping). For map modifications, read the [above](#lfrungui) descriptions or the [[Mapping]] Wiki.


### Interpretation

The success of features corresponds to their ecological sustainability and physical stability, which may positively correlate (i.e., high stability corresponds to high ecological sustainability). However, features such as gravel augmentation or grading have an inverse relationship between ecological sustainability and physical stability. For example, frequently mobile gravel injections create valuable habitat but are, by definition, unstable. In such cases, the lifespan maps need to be considered in the opposite way: Optimum areas for application correspond to regions with low lifespans (see more in [Schwindt et al. 2019][schwindt19]).

### Quit module and logfiles

The GUI can be closed via the `Close` dropdown menu if no background processes are going on (see terminal messages). The GUI flashes and rings a system bell when it completed a run task. If layout creation and/or mapping were successfully applied, the target folder automatically opens. After execution of either run task, the GUI disables functionalities, which would overwrite the results and it changes button functionality to open logfiles and quit the program. Logfiles are stored in the `RiverArchitect/LifespanDesign/` folder with names `logfile.log` (Raster Maker) and `mapper.log` (Layout/Map\_Maker). Logfiles from the previous runs are overwritten.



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
