\newpage
Modification of terrain (terraforming) assessment {#part:mt}
=================================================

# Introduction to the ModifyTerrain module {#sec:mtintro}

The *ModifyTerrain* module can remodel the terrain DEM according to
widen (berm setback) and grading threshold values to enable plantings.
Moreover, the module quantifies mass movement volumes by comparing an
initial DEM with a modified DEM. Modified DEMs can be automatically
generated for widen and grading features based on maximum lifepsan maps
or manually created for other framework features or any terrain
modification. The module produces spreadsheets containing reach-wise
volume differences (excavation and fill), modified raster DEMs,
`mxd`-layouts and `pdf`-maps. This chapter explains the module
application in the following sections:\

l L0.9\
Section [2](#sec:mtquick){reference-type="ref" reference="sec:mtquick"}:
& Quick Guide to the application of the GUI with descriptions of input
requirements and output descriptions.\
Section [3](#sec:mtprin){reference-type="ref" reference="sec:mtprin"}: &
Descriptions of outputs and procedures for half-automated pdf-map
generation.\
Section [4](#sec:mtcode){reference-type="ref" reference="sec:mtcode"}: &
Detailed explanations of coding conventions with descriptions of
extension possibilities.\
\

Please note that an *ArcGIS* `3D` extension is required for running this
module.

# Quick GUIde to terrain assessment {#sec:mtquick}

## Main window set-up and run

The GUI start-up takes a couple of seconds because the module updates
reach information from a spreadsheet.
Fig. [[gui\_start\_mt\]](#fig:gui_start_mt){reference-type="ref"
reference="fig:gui_start_mt"} shows the *ModifyTerrain* GUI at start-up.
First, the module requires the choice of a feature set from the dropdown
menu, which limits to "CUSTOM", "Widen" and "Grading". Second, a
`condition` (exactly four characters, corresponding to
Sec. [\[sec:input\]](#sec:input){reference-type="ref"
reference="sec:input"}) needs to be defined, which requires a click on
the "Verify" button to update the windows. This behavior is different
from the *LifespanDesign* and *MaxLifespan* modules.

[GUI start up window. [[gui\_start\_mt\]]{#fig:gui_start_mt
label="fig:gui_start_mt"}](https://github.com/sschwindt/RiverArchitect/tree/master/images/gui_start_mt.PNG){width="0.7\columnwidth"}

## Input: Set initial DEM input folder

For terrain modifications, the module requires an input topo (DEM),
which it looks up in the
`.../RiverArchit ect/LifespanDesign/Input/condition/` directory by
default. The input directory can be modified by clicking on the "Change
input topo (condition DEM) directory (optional)" button. Note that the
input folder needs to contain a GRID-type DEM raster with the name
`dem`; other raster names are not recognized and the input `dem` is
crucial for any operation of the module.

## Input: Set Reaches {#sec:mtsetreaches}

A particularity of this module is that it enables running analysis for
specific river reaches, which can be renamed and the reach extents can
be modified. By default, the module analyzes all reaches which are
defined in a spreadsheet stored in
`/ModifyTerrain/.templates/computationextents.xlsx`. This spreadsheet,
shown in
Fig. [[computation\_extents\_illu\]](#fig:computation_extents_illu){reference-type="ref"
reference="fig:computation_extents_illu"}, can be opened by clicking on
the `Modify Reaches` dropdown menu and then "`DEFINE REACHES`".

![Spreadsheet with reach definitions (stored in
`ModifyTerrain/.templates/computationextents.xlsx`).
[[computation\_extents\_illu\]]{#fig:computation_extents_illu
label="fig:computation_extents_illu"}](https://github.com/sschwindt/RiverArchitect/tree/master/images/computation_extents_illu.pdf){width="0.95\columnwidth"}

The workbook enables the definition of up to eight reach names and the
extents. The extents need to correspond to the input DEM coordinate and
unit system types. In the example of
Fig. [[computation\_extents\_illu\]](#fig:computation_extents_illu){reference-type="ref"
reference="fig:computation_extents_illu"}, the unit system is
`GRS1980LambertCon formalConic` with the linear unit of `FootUS`. If the
reaches 00 to 07 align from the East to the West, the `Max x` value of a
reach corresponds to the `Min x` value of the next upstream reach. If a
is situated in the south of an upstream reach, its `Max y` value
corresponds to the `Min y` value of the upstream reach. These gap-less
transitions enable consistent mapping of DEM differences and
excavation/fill volume calculations.\
After editing, saving and closing the spreadsheet, the GUI window can be
updated by clicking on the `Modify Reaches` dropdown menu and then
"`RE-BUILD MENU`". Whatever name is stored in the spreadsheet, the
module uses internal identifiers that point at the rows in the
spreadsheet, and therefore, output rasters are enumerated with tags
`r00`, `r01`, \... `r07`.\
All reaches can be deselected by clicking on "`CLEAR ALL`" to add
particular reaches only. If more than five reaches are selected, the GUI
truncates the list and displays `Many / All`.

## Input: CUSTOM DEM options {#sec:mtcustdem}

If the "CUSTOM: Use CAD-modified DEM" feature was selected, the
`Enable volume difference calcu lator` check box is auto-selected as
required module operation. In addition, the check box
`Automatically run mapping after DEM / volume calculation` can be
selected to map volume differences between the initial DEM and the
customary modified DEM. By default, the module looks for a modified DEM
in the folder `ModifyTerrain/Input/DEM/condition/` and the modified DEM
needs to have either the string `dem` or a feature shortname
(Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
reference="sec:featoverview"}) in its name for getting recognized. The
directory of the modified DEM can be changed by clicking on the
`Set directory of CAD-modified DEM rasters` button, but the **name
convention (raster DEM name contains `dem` or feature shortname) always
needs to be respected**. Refer to
Sec. [3.2](#sec:mtvoldiff){reference-type="ref"
reference="sec:mtvoldiff"} for more information on volume difference
(fill/excavate) calculation with customary DEMs.

## Input: Widen and Grading options {#sec:mtdemmod}

The "Widen" and "Grading" features use the maximum required distance to
the groundwater table, which is admissible for plantings. These
threshold values are defined in the *LifespanDesign* modules spreadsheet
`RiverArchit ect/LifespanDesign/Input/.templates/thresholdvalues.xlsx`
(see explanations in
Sec. [\[sec:modthresh\]](#sec:modthresh){reference-type="ref"
reference="sec:modthresh"}). If the
`Enable max. lifespan raster-based terrain modification (Grading and Widen only)`\
check box is selected, the module provides the option
`Run: DEM Modification` to apply the threshold values defined in the
cells `J6:M6` for lowering the terrain where maximum lifepsan rasters
indicate that widening and grading are most pertinent. Thus, the prior
run of the *MaxLifespan* module is required to enable *ModifyTerrain*
reading rasters containing the keywords `grade` or `widen` from the
folder `RiverArchitect/MaxLifespan/Output/Rasters/condition/`. Moreover,
a depth to groundwater table raster (GRID format) with the name `d2w` is
required in the directory
`RiverArchitect/LifespanDesign/Input/condition/`.\
The directory of maximum lifespan and depth to groundwater rasters can
be modified by clicking on the
`Change feature max. lifespan raster directory (widen/grading)` button,
but there need to be rasters in the defined folders which contain the
keywords `grade` or `widen` in their name. The DEM modification
auto-selects the `Enable volume difference calculator` check box. Please
note that the volume calculator is executed after the automated terrain
modification, even if the check box is deselected.\
Selecting the check box
`Automatically run mapping after DEM / volume calculation` enables
mapping of volume differences between the initial DEM and the customary
modified DEM, as well as mapping of the modified DEMs after widening and
grading.

## Input: Prepare mapping layouts {#sec:mtlyt}

The Run: Map Maker uses layout files (`.mxd`) stored in the directory
`ModifyTerrain/Input/Layouts/condition/`. Template layout files are
provided in `ModifyTerrain/Input/Layouts/Templates/` and need to be
manually copied and adapted to the `condition`:

1.  Copy relevant layouts from `ModifyTerrain/Input/Layouts/Templates/`.

2.  Create new folder `ModifyTerrain/Input/Layouts/condition/` and paste
    copied layouts in this folder.

3.  Open copied layouts in *ArcMap* and adapt links to raster source
    files, page setup, symbology, legend title, background image source
    or any other styles.\
    *Hint 1: The layer names in the templates refer to distinct reaches.
    Do not remove, add or rename layers, even if the source is
    missing.*\
    *Hint 2: Ensure that the raster sources in the `neg.mxd` file point
    at rasters ending on \"dneg\" in the directory
    `ModifyTerrain/Output/Rasters/condition/`, and similar for `pos.mxd`
    files.*\
    *Hint 3: Therefore, it is recommended to not auto-include mapping in
    the case of `widen` and/or `grading`.*

## Run {#sec:mtrun}

All run options in the `Run` dropdown menu are deactivated at the GUI
start-up and relevant run options will become available as a function of
the selected feature types:

-   is available if grading and/or widen are among the chosen features
    (descriptions in Sec. [2.5](#sec:mtdemmod){reference-type="ref"
    reference="sec:mtdemmod"}); creates modified DEMs and automatically
    calculates volume differences.

-   becomes available since the selection of any feature; calculates
    fill and excavation volumes by comparing the input condition DEM
    with a modified DEM.

-   prepares map assemblies (`pdf`s) of modified rasters and/or volume
    differences maps of selected reaches in the directory
    `RiverArchitect/ModifyTerrain/Output/Maps/condition/` (more
    information on layouts in
    Sec. [2.9.2](#sec:mtoutmaps){reference-type="ref"
    reference="sec:mtoutmaps"}).

## Alternative run options {#sec:mtaltrun}

The *ModifyTerrain* module has no standalone statement and it is
recommended to use the GUI for launching the modules routines. If
needed, the module can alternatively be imported and used as python
package as follows:

1.  Go to ArcGIS Python folder\
    Example: `C:/Python27/ArcGISx64XX.X`

2.  Launch `python.exe`

3.  Enter

4.  Navigate to Script direction using the command\
    Example:

5.  Import the module:\

6.  Instantiate a *ModifyTerrain* object:\
    \
    must be either "us" or "si"\
    is a list of features shortnames
    (Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
    reference="sec:featoverview"})\
    is an input directory for DEM and depth to groundwater table
    rasters\
    is an input directory for feature max. lifespan rasters; for custom
    DEMs, this can be a dummy directory\
    is a list of reach names to limit the analysis

7.  The DEM Modification is launched by calling the *ModifyTerrain*
    object:

8.  The analysis is limited to running the Volume Calculator when the
    *ModifyTerrain* object is called with arguments:\

9.  Mapping requires importing the modules mapping class file:\

10. A map object is instantiated with:

11. Automatically generated DEMs of adapted terrain after grading or
    widening can be mapped by looping over relevant reach IDs as defined
    in the spreadsheet
    (Sec. [2.3](#sec:mtsetreaches){reference-type="ref"
    reference="sec:mtsetreaches"}):\
    \
    If the is -1, excavation areas are mapped and if the is 1, fill
    areas are mapped.\

12. Terrain elevation differences between an initial (condition-defined)
    DEM and a customary modified DEM can be mapped with:\

13. IMPORTANT: The final step for drawing maps is entering:\
    The command prompt informs about mapping progress and occasional
    warning/error messages.

## Output {#sec:mtoutput}

### Rasters

The module creates rasters of modified DEMs for grading and/or widen
features and terrain difference rasters for all relevant feature types
(grading, widen, custom) in the directory
`.../ModifyTerrain/Output/Rasters/condition/`). Raster names contain a
reach identifier (`r00`, `r01`, \... `r07` corresponding to spreadsheet
rows 6--13), part of the feature shortname and, if it is a terrain
**d**ifference raster, "`d`" with either "`neg`" for excavation or
"`pos`" for fill.

### Layouts and Maps {#sec:mtoutmaps}

The Map Maker uses `.mxd` layout templates stored in
`.../ModifyTerrain/.templates/layouts/` to overlay

-   a background raster
    (`.../RiverArchitect/LifespanDesign/Input/condition/back`) and

-   volume difference rasters stored in
    (`.../ModifyTerrain/Output/Rasters/condition/`).

### Spreadsheets {#sec:mtoutspread}

The resulting volume differences are reach-wise written to a spreadsheet
in the directory `.../ModifyTerrain/Output/Spreadsheets/`. This folder
contains a template called `volumestemplate.xlsx`, which must not be
modified. When *ModifyTerrain* is run for the first time on a DEM
`condition`, it creates a copy of the spreadsheet template, which is
called `conditionvolumes.xlsx`. In this spreadsheet, *ModifyTerrain*
copies the `template` sheet twice per run. One of the copies is called
`excavateYYYYMMDDHHhMM` and lists the reach-wise required excavation
volumes in the chosen unit system. The other copy is called
`fillYYYYMMDDHHhMM` and lists the reach-wise required fill volumes in
the chosen unit system. The strings `YYYYMMDD` and `HHhMM` indicate the
date and time of program execution. Anew runs of *ModifyTerrain* on the
same `condition` will append two more copies (excavate and fill) of the
`template` sheet with the date-time indicator. It is recommended to
cut-paste `conditionvolumes.xlsx` in the `.../ModifyTerrain/Products/`
directory after every run to keep results well-arranged and to force the
module to create a new `conditionvolumes.xlsx` file for every run.

## Quit module and logfiles

The GUI can be closed via the `Close` dropdown menu if no background
processes are going on (see terminal messages). The GUI flashes and
rings a system bell when it completed a run task. If mapping was
successfully applied, the target folder automatically opens. After
execution of either run task, the GUI disables functionalities, which
would overwrite the results and it changes button functionality to open
logfiles and quit the program. Logfiles are primarily stored in the
`RiverArchitect/ModifyTerrain/` folder and named `logfileYYYYMMDD.log`.
Logfiles from the same date are overwritten and safe copies of logfiles
are made in `RiverArchitect/ModifyTerrain/Output/Logfiles/`. The input
and output class produces its own logfiles called `IOlogger.log`. This
decoupled logging is necessary to enable problem identification in the
reach-defining spreadsheet, which is used on multiple code levels.

# Working principles {#sec:mtprin}

## Modify terrain DEM

The module can lower the terrain for grading and/or widen features to
make relevant areas adequate for plantings. It looks up the maximum
possible depth to groundwater for the considered planting types in
`RiverArchitect/LifespanDesign/Input/.templates/thresholdvalues.xlsx`,
cells `J6:M6`. The required lowering $dz$ results from the minimum depth
to groundwater value of the latter cells:\
\
\
The `condition` DEM () is lowered using the s spatial analyst:\

## Volume differences {#sec:mtvoldiff}

The `condition` DEM () is subtracted from the of grading or widen
features, or the of customary modifications to obtain a difference DEM
indicating the $dz$ differences in elevation. The module assumes that a
customary modified DEM results from Contour line modifications that were
transformed to a raster (). This transformation uses interpolations that
cause imprecision in the raster DEM leading to virtual surface
difference between the `condition` DEM and the modified DEM. Therefore,
the module uses a level of change detection  of 0.99 ft (or 0.30 m) to
eliminate such virtual differences: .\
Then, the difference DEMs result from\
for fill and\
for excavations.\
The volume of excavation and fill results from s function, which
requires an *ArcGIS* `3D` extension:\
\
\
The variable and are then written to the output spreadsheet
(Sec. [2.9.3](#sec:mtoutspread){reference-type="ref"
reference="sec:mtoutspread"}).

# Code modification: Feature sets for maximum lifepsan maps {#sec:mtcode}

## Change sensitivity threshold (lod) for terrain modification detection

The variable serves for the elimination of virtual terrain differences
that result from the interpolation of rasters from contour lines (see
explanation in Sec. [3.2](#sec:mtvoldiff){reference-type="ref"
reference="sec:mtvoldiff"}). The internal variable name for is and it is
defined in the initiator of the *ModifyTerrain* class (file
`.../ModifyTerrain/cModifyTerrain`). The assigned values of 0.99 (U.S.
customary) or 0.30 (SI metric) can be changed in $\rightarrow$
$\rightarrow$ paragraph:\

if self.units == \"us\": self.convert\_volume\_to\_cy = 0.037 \#ft3 -\>
cy: float((1/3)\*\*3) self.unit\_info = \" cubic yard\"
self.volume\_threshold = 0.99 \# -- CHANGE lod US customary HERE --
else: self.convert\_volume\_to\_cy = 1.0 self.unit\_info = \" cubic
meter\" self.volume\_threshold = 0.30 \# -- CHANGE lod SI metric HERE --

Ensure that a layout exists in `ModifyTerrain/Input/Layouts/condition/`
according to the descriptions in
Sec. [2.6](#sec:mtlyt){reference-type="ref" reference="sec:mtlyt"}.

## Add routine for automated DEM modification {#sec:addmtmod}

Other routines for the automated generation of modified terrains can be
added as follows:

1.  Create new function in the *ModifyTerrain* class (file
    `.../ModifyTerrain/cModifyTerrain`), which contains routines for
    creating a new DEM, for example:\

    def create\_new\_dem(self, feat\_id, extents):
    self.logger.info(\"\") feature\_name =
    self.features.feat\_name\_dict\[feat\_id\] self.logger.info(\"\* \*
    \* \* \* \* \" + feature\_name.capitalize() + \" \* \* \* \* \*
    \*\") \#\# set arcpy env arcpy.gp.overwriteOutput = True
    arcpy.env.workspace = self.cache if not (type(extents) == str): try:
    \#\# XMin, YMin, XMax, YMax arcpy.env.extent =
    arcpy.Extent(extents\[0\], extents\[1\], extents\[2\], extents\[3\])
    except: self.logger.info(\"ERROR: Failed to set reach extents.\")
    return (-1) else: arcpy.env.extent = extents \#
    arcpy.CheckOutExtension('Spatial') \# check out license if needed

    \#\# get feature maximum lifepsan raster (or any other input
    raster): feat\_act\_ras = self.get\_action\_raster(feat\_id) \#\#
    set NoData values to 0: feat\_ras\_cor = Con(IsNull(feat\_act\_ras),
    self.null\_ras, feat\_act\_ras) self.logger.info(\" \>\> Calculating
    DEM after terrain \" + feature\_name + \" \... \")

    \#\# assign a dem for modification (see descriptions below) if
    self.raster\_info.\_\_len\_\_() \> 0 and not (\"diff\" in
    self.raster\_info): \#\# use modified DEM if there was a prior
    automated modification self.logger.info(\" \... based on \" +
    str(self.raster\_info) + \"-DEM \... \") dem =
    self.raster\_dict\[self.raster\_info\] \...add other required
    rasters else: \#\# use condition DEM if there was no prior raster
    modification dem = self.ras\_dem \...add other required rasters

    \#\# IMPLEMENT FORMULAE HERE new\_dem = \...some function\... \#\#
    calculated difference DEM for volume calculation new\_dem\_diff\_neg
    = \... new\_dem\_diff\_pos = \...

    \#\# update class dictionaries (communicate modifications)
    self.raster\_dict.update(feat\_id\[0:3\] + \"\_diffneg\":
    new\_dem\_diff\_neg) self.raster\_dict.update(feat\_id\[0:3\] +
    \"\_diffpos\": new\_dem\_diff\_pos) self.raster\_info =
    feat\_id\[0:3\] self.raster\_dict.update(self.raster\_info:
    new\_dem)

    \# arcpy.CheckInExtension('Spatial') \# release license if necessary

    Note:

    -   The arguments are required for the implementation in the
        call-routine, where is a feature shortname
        (Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
        reference="sec:featoverview"}) and is an variable that limits
        DEM creation to this extent.

    -   sends messages to the logger, which are also printed in the
        terminal.

    -   uses the latest DEM version; this is the `condition` DEM if no
        other terrain modification was applied before. Otherwise, for
        example if "grading" was used for the automated terrain
        modification before this function is used, points at the terrain
        DEM after grading.

2.  Implement the new function in the modification manager:\

    def modification\_manager(self, feat\_id): if
    not(self.reach\_delineation): extents = \"MAXOF\" else: try: extents
    =
    self.reader.get\_reach\_coordinates(self.reaches.dict\_id\_int\_id\[self.current\_reach\_id\])
    except: extents = \"MAXOF\" self.logger.info(\"ERROR: Reach
    delineation recognized but not identifiable in input \#\# START
    CHANGE FROM HERE ON if (\"grad\" in feat\_id) or (\"wide\" in
    feat\_id): self.lower\_dem\_for\_plants(feat\_id, extents) if
    (\"feature\_shortname\" in feat\_id):
    self.create\_new\_dem(feat\_id, extents)

3.  Save edits

4.  The adapted code can now be executed using the alternative run
    options described in Sec. [2.8](#sec:mtaltrun){reference-type="ref"
    reference="sec:mtaltrun"}, where .\
    *Hint:* The new method can also be implemented in the GUI by adding
    a to of the class in the file `modifyterraingui.py`. This requires
    adding an statement in the function according to the function
    environment.
