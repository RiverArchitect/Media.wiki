# Getting started (GUI) {#sec:gui}

## Prepare file structure {#sec:prepdir}

The first step is to copy the template file structure (`NewRiver`
folder) in *River Architect* and to rename the copy corresponding to the
name of the analyzed river.

## Program environment setup and batchfile modification

The package is designed for an ArcGIS Python **x64** interpreter (ArcGIS
10.5 or higher -- older versions use the standard ArcGIS `python.exe`).
The appropriate Windows (x64) `python` interpreter is typically stored
in `"C:\Python27\ ArcGISx64XX.X\python.exe"`. Please note the importance
of using the **x64** version: The 32-bit version will result in
`ERROR 999998: Unexpected Error`.\
Before launching the *River Architect* package for the first time, the
batch files need to be adapted to the system environment. On Windows,
set the batch file environment as follows:

1.  Right-click on `LAUNCHRiver ArchitectWIN64.bat` and choose *Edit
    with *Texteditor** or *Open with \...* and choose a *Texteditor*
    software.

2.  Check, and if necessary, replace the path to the good python
    interpreter:\
    *Default:* `"C:\Python27\ArcGISx64XX.X\python.exe"`

3.  The string `\%cd\%` automatically points to the folder where the GUI
    is located.

4.  Save `LAUNCHRiver ArchitectWINx64.bat` and close *Texteditor*.

5.  Set default application to open input file type documents (`*.inp`
    files):\
    *Go to folder `...\River Architect\LifespanDesign\.templates\` and
    right-click on `mapping.inp` to access the menu `Open with ...`.
    Choose any text editor, such as `Notepad`, `Texteditor` or
    `Notepad++` and click `OK`*.

Apply the procedure repetitively to the `LAUNCHWindowsx64.bat` stored in
the modules sub-folders for setting individual launches. Adapt the
directories of the GUI creator according to the corresponding module GUI
maker ending on `...gui.py`.\
On UNIX platforms (Apple or Linux), make sure that the python
interpreter is version 2.7 and that it can import the package. Then,
open the system terminal, navigate to the directory where the package is
installed (location of `.py` files) and type: `./LAUNCHUNIX.sh`.\
After editing the batch files, launch *River Architect* by
double-clicking on\
`LAUNCHRiver ArchitectWINx64.bat`.

## Welcome GUI

The *River Architect* package starts in a GUI now
(Fig. [[gui\_start\]](#fig:gui_start){reference-type="ref"
reference="fig:gui_start"}), which contains three buttons to launch one
of the package modules. Please note that the main window will close and
a new GUI window will open. The options of the module GUIs are described
in the corresponding chapters (see "Quick GUI to \...").\
Alternatively, modules can be individually launched by double-clicking
on `LAUNCHWindowsx64.bat` in the corresponding module folders. Moreover,
the lifespan and design map module can be executed as a standalone
python script, which is described in the module
chapter [\[part:lf\]](#part:lf){reference-type="ref"
reference="part:lf"}.

![`River Architect` GUI start up window.
[[gui\_start\]]{#fig:gui_start
label="fig:gui_start"}](gui_start.PNG){width="0.4\columnwidth"}

# Restoration features {#sec:featoverview}

The *River Architect* package differentiates between feature layers that
actively modify the terrain (terraforming features), vegetation
plantings features as well as (soil-) bioengineering features that
provide direct aid for habitat enhancement or stabilize terrain
modifications, and features that maintain artificially created, habitat
enhancing morphological units (maintenance features). The features can
be modified in the *LifespanDesign* module's thresholds workbook
(`.../RiverArchitect/LifespanDesign/.templates/thresholdvalues.xlsx`),
which can be open from the GUI's whenever needed. Changes in this
workbook should limit to cells with `INPUT`-type formatting and only
`Feature Names` and `FeatureID`s of vegetation plantings should be
modified. Other modifications may cause calculation instabilities or
program crashes. The following list provides an overview on default
features, where *shortname*s occur in output file names of Rasters,
layouts, PDF-maps, and spreadsheets and plantings

-   **Terraforming features** modify the terrain elevation:

    -   Backwater, representative for swale and slackwater creation
        (*shortname: backwt*)

    -   Berm Setback (Widening, *shortname: widen*)

    -   Grading of terrain (Bar and Floodplain Lowering *shortname:
        grade*)

    -   Side Cavities (Bank Scalloping or Groins, *shortname: sideca*)

    -   Side Channels, representative for Anabranches, Multithread- or
        Anastomosed Channels and Flood Runners (*shortname: sidech*)

-   **Plantings features** are up to four vegetation plantings that can
    be defined in the *LifespanDesign* module's `thresholdvalues.xlsx`
    workbook. The default plant species are (can be modified, except for
    the fields that are marked for input in the thresholds workbook):

    -   (Fremont) Cottonwood (*Populus Fremontii*, *shortname: cot*)

    -   Box Elder (*Acer Negundo*, *shortname: box*)

    -   White Alder (*Alnus Rhombifolia*, *shortname: whi*)

    -   Willows (*Salix Goodingii / various*, *shortname: wil*)

-   **Toolbox features** have a direct effect on habitat suitability and
    stabilize terrain modifications (framework features). The features
    are considered:

    -   Engineered Log Jams and instream wood placement including
        rootstocks (*shortname: elj*)

    -   Angular boulders (rocks), representative for bolder or rock
        placements (*shortname: rocks*)

    -   Other soil-bioengineering for terrain (slope) stabilization
        comprise for instance brush layers and / or fascines

-   **Complementary features** enhance the stability of artificial river
    systems that result from framework and toolbox features, such as:

    -   Sediment Replenishment (instream, *shortname: gravin*)

    -   Stockpiles of gravel or Gravel Augmentation (on banks or
        floodplain, *shortname: gravou*)

    -   Incorporation of Fine Sediment in soils to increase the
        survivorship of plantings (*shortname: fines*)

In addition, the package provides the option of limiting restoration
feature maps to zones of low habitat suitability (see details in the
descriptions of the *HabitatEvaluation* module, part
[\[part:he\]](#part:he){reference-type="ref" reference="part:he"}).

# Conditions, input Rasters and folder management {#sec:input}

A *condition* folder filled with Rasters corresponding to the analyzed
situation needs to be prepared in `RiverArchitect /01Conditions/`
folder. For example, if feature lifespans need to be assessed based on
the situation in the year 2008, the condition folder name is `2008` and
the Raster input folder is `/01Conditions/2008/`. The `condition` name
may NOT include any SPACE character and the initial condition should
correspond to a 4-digit year.\
The five modules provide options to process input data according to the
defined starting condition year. The modules create output folders
beginning with the 4-digit year and automatically append feature layer
(cf. Sec. [6.2](#sec:modfeat){reference-type="ref"
reference="sec:modfeat"}) and reach (cf.
Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
reference="sec:mtsetreaches"}) information.\
The input Rasters need to be in (ArcGIS) GRID format, notably, a
`Rastername.aux.xml` file and an `Rasterna me` folder with *adf* and
*xml* files. Depth Raster names must start with `h` and velocity Raster
names must start with `u`, followed by a three digit discharge `QQQ`,
which is independent of the unit system. If the discharge is larger than
1000 cfs (or 1000 m$^3$/s), the letter `k` must be appended. For
example, a flow depth Raster associated with a discharge of 55 cfs needs
to be called `h055` and a velocity Raster associated with a discharge of
11000 cfs needs to be called `u011k`. Likewise, a flow depth Raster
associated with a discharge of 55 m$^3$/s needs to be called `h055`.
Thus, the Raster names ignore discharge digits after the decimal point
for discharges smaller than 1000 cfs or m$^3$/s and three digits to the
left of the decimal point for discharges larger than 1000 cfs or
m$^3$/s. Moreover, every flow depth Raster requires a matching velocity
Raster and vice verse; e.g., `h055` requires a Raster called `u055`.\
The package does not consider pixels with `noData` values and the *River
Architect* package has its own routines to handle `noData` during the
calculation. To ensure computation stability and pertinence, the
hydraulic input Rasters (flow depth and flow velocity) need to be fitted
manually to set assign zero values to `noData` pixels, even in the
absence of water. This can be achieved with the following formula either
in python using the `arcpy.sa` package or in *ArcGIS* Desktop using the
`Raster Calculator` (for discharges larger than 1000 cfs or m$^3$/s):
for flow depth and for flow velocity. The `XXX` values indicate that the
formulae need to be applied to all `h` and `u` Rasters.\
Relevant Raster names for calculation are defined in an input file
(`.inp`) of the *LifespanDesign* module (see
Sec. [\[sec:inpfile\]](#sec:inpfile){reference-type="ref"
reference="sec:inpfile"} for details and definitions). More Rasters
indicating morphological units [e.g. @wyrick14b] or topographic change
[e.g. @carley12] as well as a detrended digital elevation model (DEM),
surface grain size estimate and a depth to groundwater Raster are
(optionally) required. The input preparation *Tools* `maked2w.py`,
`makedet.py` and `makemu.py` can be used to generate depth to
groundwater, detrended DEM and morpholoical units Rasters,
respectively.\
A sample case is provided with the *River Architect* installation files.
The input files of the sample case (defined in the *.inp* file)
represent a patch of the lower Yuba River in 2008. The sample case
includes a set of Rasters for flood scenarios corresponding to flood
return periods of $<$1.0 year, 1.2 years, 2.5 years, 4.7 years and
12.7 years, as well as a couple of annual discharges for habitat
assessments. The below listed Rasters are available in
`01Conditions/2008rrr/` for the sample case `condition` = `2008`.
indicates optional Rasters, which are however recommended to use because
they significantly increase the pertinence of lifespan maps; Rasters
written in `Courier New` font are mandatory. The Raster names correspond
to the above-described naming conventions.\

l p0.13 L0.295 l l p0.14 L0.26\
& &\
- & `u530` & for habitat evaluation & &- & `h530` & for habitat
evaluation\
- & `u700` & for habitat evaluation & &- & `h700` & for habitat
evaluation\
- & `u880` & for habitat evaluation & &- & `h880` & for habitat
evaluation\
- & `u001k` & for habitat evaluation and flood velocities & &- & `h001k`
& for habitat evaluation and flood flow depths\
- & `u005k` & 1.2-years flood velocities & &- & `h005k` & 1.2-years
flood depths\
- & `u021k` & 2.5-years flood velocities & &- & `h021k` & 2.5-years
flood depths\
- & `u042k` & 4.7-years flood velocities & &- & `h042k` & 4.7-years
flood depths\
- & `u084k` & 12.7-years flood velocities & &- & `h084k` & 12.7-years
flood depths\
- & `u110k` & 20.0-years flood velocities & &- & `h110k` & 20.0-years
flood depths\
\
& &\
- & & 2006/2008--2014 deposition heights & &- & & referring to base
flows of\
- & & 2006/2008--2014 scour depths & & & & 530--880 cfs\
\
& &\
- & `mu` & generated with `makemu.py` & &- & `dmeanft` & mean valley
grain size\
\
& &\
- & `dem` & Digital Elevation Model & &- &`demdetrend` & `makedet.py`\
\
& &\
- & & Side channel delineation & &- & & 0/nodata (= off) and 1 (= on)
values for any purpose to confine analysis\
\

Some parameters, such as the dimensionless bed shear stress or the
mobile grain size, can be directly computed from the flow velocity,
depth, and present grain size. Additional input Rasters could be used
for every parameter to shorten calculation duration, but this approach
required large storage capacity on the hard disk and it is less flexible
regarding computation methods. Therefore, the *River Architect* uses its
own routines for calculating parameters such as the dimensionless bed
shear stress or mobile grain sizes.

# Define Reaches and Features {#sec:define}

## Set Reaches {#sec:introsetreaches}

Particular rivers or reaches for the analysis can be defined from the
*LifespanDesign* and *ModifyTerrain* GUIs, referring to:\
`ModifyTerrain/.templates/computationextents.xlsx`\
The *ModifyTerrain* and *LifespanDesign* modules provide options for
reach differentiation and limit calculations to defined particular
reaches. These limitations are automatically used by the other modules.
This subdivision of the computation domain enables the analysis of up to
eight reaches per copy of *River Architect*.
Fig. [[illu\_reaches\]](#fig:illu_reaches){reference-type="ref"
reference="fig:illu_reaches"} illustrates the of the *ModifyTerrain*
GUI. Changes can be effected by clicking on the `Reaches` dropdown menu
and then `DEFINE REACHES`, or directly in the folder
`ModifyTerrain/.templates/`. Detailed instructions are provided in
Sec. [\[sec:mtsetreaches\]](#sec:mtsetreaches){reference-type="ref"
reference="sec:mtsetreaches"}.

![Spreadsheet with reach definitions (stored in
`ModifyTerrain/.templates/computationextents.xlsx`).
[[illu\_reaches\]]{#fig:illu_reaches
label="fig:illu_reaches"}](https://github.com/sschwindt/RiverArchitect/tree/master/images/computation_extents_illu.pdf){width="0.75\columnwidth"}

If the workbook is accidentally deleted or irreparable, incorrect
modifications were made, there is a backup copy available:\
`ModifyTerrain/.templates/computationextents - Copy.xlsx`

## Define or modify features {#sec:modfeat}

The *LifespanDesign* module uses a spreadsheet to read threshold value
for feature failures (cf. Sec. [6.2](#sec:modfeat){reference-type="ref"
reference="sec:modfeat"}). This spreadsheet additionally defines feature
names and features IDs, which can be modified if needed. The spreadsheet
can be accessed either by clicking on the *LifespanDesign* GUI's The
"Modify survival threshold values" button or directly from:\
`/RiverArchitect/LifespanDesign/.templates/thresholdvalues.xlsx` (see
Fig. [[threshold\_values\_illu\]](#fig:threshold_values_illu){reference-type="ref"
reference="fig:threshold_values_illu"})\
Modifications of feature IDs and names require careful consideration
because the packages apply analysis routines as a function of the
features *Python* classes. Changing feature names and parameters and IDs
only provides the possibility of renaming features and modifying
threshold values, as well as the unit system. The feature IDs are
internal abbreviations, which also determine the names of output
Rasters, shapefiles, and maps. Editing feature evaluations (e.g., adding
an analysis routines) requires changes in the *Python* code as explained
in Sec. [\[sec:add-feat\]](#sec:add-feat){reference-type="ref"
reference="sec:add-feat"}.\
The workbook enables changing vegetation plantings species in columns
`J` to `M`. The following columns are associated with distinct feature
layers (cf. definitions in
Sec. [4](#sec:featoverview){reference-type="ref"
reference="sec:featoverview"}) in the workbook:

-   Terraforming features: Columns `"E"`, `"F"`, `"G"`, `"H"`, `"I"`.

-   Plant features: Columns `"J"`, `"K"`, `"L"`, `"M"`.

-   Other Bioengineering features: Columns `"N"`, `"O"`, `"P"`.

-   Maintenance features: Columns `"Q"`, `"R"`, `"S"`.

Detailed instructions for the usage of `thresholdvalues.xlsx` is
provided in Sec. [6.2](#sec:modfeat){reference-type="ref"
reference="sec:modfeat"} and more information on threshold values is
provided in Sec. [\[sec:feat\]](#sec:feat){reference-type="ref"
reference="sec:feat"}. If the spreadsheet is accidentally deleted or
irreparable, incorrect modifications were made, there is a backup copy
available:\
`/RiverArchitect/LifespanDesign/.templates/thresholdvalues - Copy.xlsx`
