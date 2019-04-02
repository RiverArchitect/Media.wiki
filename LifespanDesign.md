Feature lifespan and design assessment {#part:lf}
======================================

## Introduction to lifespan and design mapping {#sec:lfintro}

Survival thresholds applied to a sequence of habitat enhancement
features, can be spatially compared with hydraulic and sediment data as
a result of 2D numerical modeling. Modeled discharges can be associated
with flood return periods that determine feature lifespans. The
resulting lifespan maps indicate the temporal stability of particular
stream design features and techniques. Areas with particularly low or
high lifespans help planners optimize the design and positioning of
features. Moreover, discharges related to specific flood-return periods
enable probabilistic estimates of the longevity of particular features.
Following these procedures described by @schwindt19a, the
*LifespanDesign* module creates `raster`s, `mxd`-layouts and `pdf`-maps
of the following types:

-   **Lifespan maps** qualitatively indicate areas where features make
    sense and the associated feature lifetime estimate in years.

-   **Design maps** indicate dimensional requirements for achieving the
    success of a feature, e.g., the minimum required block (grain) sizes
    for angular boulders (rocks) stability.

This chapter explains the usage of the *LifespanDesign* module and it is
structured as follows:\

l L0.9\
Section  [2](#sec:lfgui){reference-type="ref" reference="sec:lfgui"}: &
Quick Guide to the application of the code using GUI with descriptions
of required input rasters and alternative launch options.\
Section  [3](#sec:par){reference-type="ref" reference="sec:par"}: &
Physical explanations of relevant parameters.\
Section  [4](#sec:feat){reference-type="ref" reference="sec:feat"}: &
Explanations of hypotheses and restoration features.\
Section  [5](#sec:inp){reference-type="ref" reference="sec:inp"}: &
Detailed explanation of input file usage.\
Section [6](#sec:code){reference-type="ref" reference="sec:code"}: &
Detailed explanations of coding conventions with descriptions of
extension possibilities.\
\

# Quick GUIde to lifespan and design maps {#sec:lfgui}

## Interface and choice of features

The introduction (Sec. [\[sec:gui\]](#sec:gui){reference-type="ref"
reference="sec:gui"}) explains required modifications of the module
batch launcher (`LAUNCHWindowsx64.bat`) environment.\
Figure [[gui_start_lf\]](#fig:gui_start_lf){reference-type="ref"
reference="fig:gui_start_lf"} shows the modules GUI at start-up, which
may take a couple of seconds to launch because the module creates some
of its menu entries from a spreadsheet. To begin, click on the drop-down
menu "Add Features" and select relevant features. Multiple selection is
possible and will extend the "Selected features" list. The
*LifespanDesign* module enables the selection of the feature groups
"terraforming" (framework), "vegetation plantings", "other (soil)
bioengineering" and "maintenance" according to the descriptions in
Sec. [4](#sec:feat){reference-type="ref" reference="sec:feat"}. Soil
bioengineering considers slope stability in the *MaxLifespan* and
*ModifyTerrain* modules.

[The Lifespan Design GUI. [[gui_start_lf\]]{#fig:gui_start_lf
label="fig:gui_start_lf"}](https://github.com/sschwindt/RiverArchitect/tree/master/images/gui_start_lf.PNG){width="1.0\columnwidth"}

## Input: Condition and preparation of rasters {#sec:inpras}

The names of input raster files are defined in a proper file format
(*.inp*), which can be changed directly from the GUI button "Modify
raster input". The *.inp* files indicates where it requires singles
rasters only (`STRING`) or lists of rasters (min. two rasters, `LIST`).
The maximum number of rasters is unlimited, but it is recommended to use
less than ten rasters to limit the calculation duration. The lifespans
related to the hydraulic rasters are defined in the *.inp* file.
Modifications of map extents
(Sec. [5.2](#sec:inpmaps){reference-type="ref" reference="sec:inpmaps"})
can be made by clicking on the "Modify map extent" button.
Sec. [5.1](#sec:inpfile){reference-type="ref" reference="sec:inpfile"}
provides more information on setting up the input file.

## Input: Modify threshold values {#sec:modthresh}

The "Modify survival threshold values" button opens a spreadsheet
(location:
`RiverArchitect/Lifespan Design/.templates/thresholdvalues.xlsx`), where
threshold values and survival identifiers can be modified (cf.
Fig. [[thresholdvaluesillu\]](#fig:threshold_values_illu){reference-type="ref"
reference="fig:threshold_values_illu"}) and modifications of the
spreadsheet are intuitive. Any modification beyond the
"INPUT"-highlighted cells may corrupt the results or cause errors and
program crashes. Valid changes limit to the `thresholds` sheet, while
the `.templates` sheet must not be modified.\
The "Topographic change: inverse relevance" threshold applies when the
feature relevance refers to regions where the scour and fill rates below
the specific threshold values are relevant. By default, features such as
angular boulders (rocks) are relevant where the topographic change rate
(scour or fill) exceeds the angular boulders (rocks) threshold value for
scour rate. However, features such as grading or side cavities, are
relevant where the scour or fill rates do not exceed the threshold rates
because these areas are presumably disconnected from the river. Thus,
"Topographic change: inverse relevance" is `TRUE` for the grading, side
cavity, and side channel features.\
The unit system (U.S. customary or SI metric) in the threshold values
spreadsheet
(Fig. [[threshold\_values\_illu\]](#fig:threshold_values_illu){reference-type="ref"
reference="fig:threshold_values_illu"}) are independent of the GUI
settings but they need to be coherent with the input raster files.

[Spreadsheet with threshold values and survival identifiers.
[[threshold\_values\_illu\]]{#fig:threshold_values_illu
label="fig:threshold_values_illu"}](https://github.com/sschwindt/RiverArchitect/tree/master/images/threshold_values_illu.png){width="1.0\columnwidth"}

More on information on threshold values is provided in
Sec. [4](#sec:feat){reference-type="ref" reference="sec:feat"}, which
discusses the identifiers and threshold value of the base case scenario
(lower Yuba River in 2008).

## Input: Optional arguments

The checkbox "Include layout creation in raster analysis" provides the
optional automated preparation of `.mxd` files for mapping the results
(see explanations in Sec. [2.7.2](#sec:outmaps){reference-type="ref"
reference="sec:outmaps"}).\
The checkbox "Apply wildcard raster to spatially confine analysis" can
be checked to use the `wild` raster for spatial limitation of the
results. This application makes sense, e.g., if the wildcard raster
contains particular land parcels, where the owner wants to foster
habitat enhancement.\
The checkbox "Apply habitat matching" provides the option of habitat
matching to regions where the habitat suitability index is low ($<$0.4,
see explanations in part [\[part:he\]](#part:he){reference-type="ref"
reference="part:he"}).\
Switching between unit systems (U.S. customary or SI -- metric) is
possible via the drop-down menu "Units"; please note that the unit
system needs to be consistent with all input raster files.\
Manning's $n$ (in s/m$^{1/3}$) is used in the grain mobility analysis
(see formulae in Sec. [4.8](#sec:rocks){reference-type="ref"
reference="sec:rocks"}) to determine shear velocity that acts on grains.
The default value is 0.0473934 s/m$^{1/3}$ (the GUI only shows the first
three decimal places), which corresponds to a global optimum in the
sample case (gravel-cobble bed river). Even if the unit system is set to
U.S. customary, Manning's $n$ is defined in the GUI in SI -- metric
units (an internal conversion factor of $k$ = 1.49, i.e., $n$ / $k$ is
automatically applied for U.S. customary unit settings). The logfiles
(produced during the program execution) will state the applied
Manning's $n$ value if used.

## Run

Once all inputs are defined, click on "Run" and "Verify settings" to
ensure the consistency of the chosen settings (the window will freeze
for some seconds). After successful verification, the selected options
change to green font.\
Three "Run" drop-down menu provides the following routines:

-   prepares lifespan and design rasters in the directory
    `Output/Rasters/condition/`

-   prepares `.mxd` layouts in the directory
    `Output/Mapping/condition/Layouts`;\
    by default the layout maker applies on the rasters stored in
    `Output/Rasters/condition/` but it also accepts other raster input
    directories as an optional argument when the module is used without
    GUI (see Alternative Run options in
    Sec. [2.6](#sec:lfrun){reference-type="ref" reference="sec:lfrun"}).

-   prepares map assemblies (`pdf`s) in the directory
    `Output/Mapping/condition/`;\
    by default the maps are created based on the layouts stored in
    `Output/Mapping/condition/` but the method also accepts other layout
    input directories as an optional argument when the module is used
    without GUI (see Alternative Run options in
    Sec. [2.6](#sec:lfrun){reference-type="ref" reference="sec:lfrun"})

Either "Run" option causes a run confirmation window popping up and
clicking "OK" calls the analysis, which will run in the background
python window and it freezes the GUI windows. Running the Raster Maker
takes 1 to 10 hours, depending on the feature set and habitat matching.
The Layout Maker requires that rasters exist in the
`Output/Rasters/condition/` directory. After the Layout creation, manual
intervention is required to run Map Maker (see explanations in
Sec. [2.7.2](#sec:outmaps){reference-type="ref"
reference="sec:outmaps"}).\
After the analysis, the GUI unfreezes and a red button will appear,
which invites reading the logfiles with information, error and warning
messages that occurred during the analysis.\
Moreover, the module requires the directory `01Conditions/condition/` to
be located in the same folder as the `.py`-files.
Section [\[sec:input\]](#sec:input){reference-type="ref"
reference="sec:input"} explains the preparation of this directory.\
The directory `Output/Mapping/.ReferenceLayouts` is essential for .
Section [5.2](#sec:inpmaps){reference-type="ref"
reference="sec:inpmaps"} illustrates possibilities and procedures for
adapting map layouts.\

## Alternative run options {#sec:lfrun}

The three run options of the GUI call the following methods:

1.  Raster Maker calls for the preparation of rasters in the directory
    `Output/Rasters/condition/`

2.  Layout Maker calls for the preparation of `.mxd` layouts in the
    directory `Out put/Mapping/condition/Layouts`; this method applies
    on rasters stored in `Output/Rasters/con dition/` by default but it
    also accepts other raster input directories as an optional argument

3.  Map maker calls for the preparation of maps assembled in `pdf`s in
    the directory `Output/Mapping/condition/`; by default the layouts
    stored in `Output/Mapping/condition/` underlie the `pdf` creation
    but the method also accepts other layout input directories as an
    optional argument\
    *Please not that directories always need to be **absolute**;
    relative paths will result in errors.*

The alternative run options are relevant, e.g., for the batch processing
of several conditions. Moreover, the alternatives enable running the
Layout Maker or Map Maker in another folder than
`Output/Rasters/condition/`. The first alternative is importing the
module *LifespanDesign* in the ArcGIS Python **x64** interpreter as
follows:

1.  Prepare input in `.../01Conditions/condition/` folder

2.  Go to ArcGIS Python folder\
    Example: `C:/Python27/ArcGISx64XX.X`

3.  Launch `python.exe`

4.  Enter

5.  Navigate to Script direction using the command\
    Example:

6.  Import the module:\

Once the module is imported three methods are available and their use is
intended in the following order:

1.  for raster (ESRI GRID) creation

2.  for layout (`.mxd`) creation

3.  for map (`pdf`) creation

The following steps illustrate the application of for creating rasters.

-   Basic execution: , for example:

-   The code is now running (this takes two to four hours) and it will
    prompt its activities.

-   Alternatively, the analysis can be limited to some features only
    (count 2 to 30 minutes per feature). accepts optional arguments.
    which are `featurelist`, which enables the analysis of any feature
    listed in
    Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
    reference="sec:featoverview"}, and , which calls layout (`mxd`)
    creation. Some examples for particular applications:\
    $\rightarrow$ Example 1: analyses plantings only.\
    $\rightarrow$ Example 2: analyses plantings and angular boulders
    (rocks) only with an optional argument that activates the creation
    of layouts for plantings and angular boulders (rocks).\
    $\rightarrow$ Example 3: analyses all available features (see
    Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
    reference="sec:featoverview"}).

-   The complete list of optional arguments of is as follows:\
    *Hint: Respecting the order of optional arguments is crucial to
    ensure proper application of the desired analysis options.*

    -   = as above described.

    -   = , which can be or (default).

    -   = , which can be or (default) for activating or deactivating
        habitat delineation (limitation) of restoration features to
        zones with low habitat suitability (`cHSI` = 0.0 to 0.4).

    -   = is a number determining in what distance to low habitat
        suitability zones restoration features should be applied
        (default = 400.0 ft or m).

    -   = is either (default) or .

    -   = is either or (default).

The code creates a temp folder called `.cache` where it stores temp
variables, databases, and rasters. Avoid accessing `.cache` while the
code is running and ensure its (manual) deletion in the case that the
code crashed.\
creates layout files (`.mxd`) and it can be used as follows.

-   With prior creation of rasters (see above Example 2):\
    or ; please note that needs to be given at third place and the
    default is (layout creation deactivated).

-   Creating layouts only (requires that rasters exist):\
    Option 1: uses the raster input folder
    `.../Output/Rasters/condition/` or\
    Option 2: uses an alternative raster input folder (must be an
    absolute path); ensure finishing the path with or

for creating `pdf` map assemblies requires layout files `.mxd` prepared
by either or . After either method has created layout files `.mxd`,
manual intervention is required because of an `arcpy` deficiency: called
outside of *ArcMap Desktop*, `arcpy` works as a background process that
cannot actively change layer symbology. The module has an own
`ServerStyle` file stored in `.../Output/Mapping/.ReferenceLayouts`,
which defines the legend style. Currently *ArcGIS* can apply the styles
of any `.ServerStyle` to the legend only but not to layers, even though
the styles are contained in the file. For more information, follow the
discussion on
[GeoNet](https://community.esri.com/thread/210442-how-do-i-apply-arcpymappingupdatelayer-to-a-mapdocument-in-a-background-process).\
In the meanwhile, manual intervention is required as explained in the
Output-Section [2.7](#sec:output){reference-type="ref"
reference="sec:output"}. Also accepts an optional argument defining an
alternative layout input path:

-   Option 1: uses the layout input folder
    `.../Output/Mapping/condition/`

-   Option 2: uses an alternative layout input folder (must be an
    absolute path); ensure finishing the path with or

The second alternative is running the module as standalone script
(`featureanalysis.py`) from the system command line:

1.  Launch terminal\
    Windows: Launch `cmd`\
    Mac OS: Launch `Terminal.app`\
    Linux: Open terminal

2.  On Windows: navigate to the place where *ArcGIS* `python.exe` is
    stored:\
    For example: and pay attention using\

3.  Run as script:

    -   Windows:\

    -   Linux\
        *Hint: Ensure that python calls the correct version used by
        arcpy.*

4.  The code asks for a condition, which needs to be typed
    case-sensitive and without any apostrophes:\
    For example:

5.  Next, the code asks for a , which is and optional argument (simply
    hitting enter will work, too); the feature list must be typed as
    list (in brackets):\
    For example:\

6.  The code is now running - this takes time - and it will prompt when
    it finished.

Calling the module as `.py` script may cause in errors because of
differences between path interpretation methods and it is limited to the
creation of rasters only. Therefore, the fastest and most consistent way
for using the module is to import it as above described.

## Output {#sec:output}

### Rasters

The output rasters are either of the types lifespan (`lfshortname`) or
design (`dsshortname`) and they are created in
`.../Output/Rasters/condition/`. The usage of `shortname`s (see list in
Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
reference="sec:featoverview"}) is necessary because `arcpy` does cannot
handle rasters with names longer than 13 characters. The analysis
automatically shortens too long raster names on the basis of shortnames
and it creates the condition-output directory if it does not yet exist.
Existing files in the `Output/Rasters/condition/` folder are overwritten
(the code enforces overwriting and tries to delete any existing content,
i.e., ensure that the output folder does not contain any important
files).

### Layouts and Maps {#sec:outmaps}

The module provides a half-automated routine for mapping the rasters in
`pdf`s. Full automation is not possible because when `arcpy` is called
outside of an *ArcMap-Desktop* application, it runs as a background
process, which cannot transfer the symbology from any layer or feature
to another layer or feature (see above comments in
Sec. [2.6](#sec:lfrun){reference-type="ref" reference="sec:lfrun"}). The
following workflow can be used to obtain `pdf` maps of all rasters from
`Output/Rasters/condition/`.

1.  Prepare layouts

    1.  GUI: Either check button before launching "Run: Raster Maker" or
        directly by clicking on "Run: Layout Maker" from the "Run" menu.

    2.  Alternative `python` console: Either use of :

        -   Calling the with the optional argument "1", e.g., calls the
            function based on prepared layouts for lifespan and design
            maps.

        -   Directly call for creating layouts only.

        -   Directly call for creating layouts from a directory that
            differs from `Output/Rasters/condition/`.

2.  Python now prepares layout files (`.mxd`) in the folder
    `Output/Mapping/condition/Layouts/` corresponding to the raster
    names in `Output/Rasters/condition/`.

3.  Open each layout file (`lf \ldots.mxd` and `ds\_ \ldots.mxd`) in
    *ArcMap-Desktop* and use the following procedure to apply the
    symbology (see illustration in
    Fig. [[make\_layouts\]](#fig:make_layouts){reference-type="ref"
    reference="fig:make_layouts"}):

    1.  In the Table of Contents, double-click on the gray-scaled `temp`
        layer for accessing the *Properties* window.

    2.  Go to the *Symbology* tab and click on "Classified" (computing
        histograms is required, if queried). Click on "Import\..."
        button (folder symbol in the top-right corner) and select
        `lfsymras` (for lifespan maps) or `dssymras` (for design maps).\
        *Hint: Some layouts contain on/off ("NoData+/1) values only. In
        these cases, "Unique Values" apply instead of "Classified".*

    3.  Click OK and the gray layer should adapt its colors.

    4.  Save and exit the `.mxd` file.

4.  Run: Map Maker

    1.  GUI: Click on "Run" and "Run: Map Maker".

    2.  Alternative `python` console: type and run , which produces a
        `pdf` catalog of each layout.

5.  Find the maps in the `Output/Rasters/condition/Layouts/` directory.

\centering
![Steps a) to c) for adapting the symbology in *ArcGIS Desktop*
according to the descriptions in the
text.[[make\_layouts\]]{#fig:make_layouts
label="fig:make_layouts"}](make_layouts.pdf){width="0.75\columnwidth"}

The module uses layouts that are placed in the directory
`.../Output/Mapping/.ReferenceLayouts/`, which should not be changed
unless the `pdf` style requires adaptations. The map extents, scales and
focus can be changes in the `mapping.inp` file (see
Sec. [5.2](#sec:inpmaps){reference-type="ref" reference="sec:inpmaps"}).

### Interpretation

The success of features corresponds to their ecological sustainability
and physical stability, which may positively correlate, i.e., high
stability corresponds to high ecological sustainability. However,
features such as gravel augmentation or grading have an inverse
relationship between ecological sustainability and physical stability.
For example, frequently mobile gravel injections create valuable habitat
but are, by definition, unstable. In such cases, the lifespan maps need
to be considered in the opposite way: Optimum areas for application
correspond to regions with low lifespans.

### Quit module and logfiles

The GUI can be closed via the `Close` dropdown menu if no background
processes are going on (see terminal messages). The GUI flashes and
rings a system bell when it completed a run task. If layout creation
and/or mapping were successfully applied, the target folder
automatically opens. After execution of either run task, the GUI
disables functionalities, which would overwrite the results and it
changes button functionality to open logfiles and quit the program.
Logfiles are stored in the `RiverArchitect/LifespanDesign/` folder with
names `lifespandesign.log` (Raster Maker) and `mapper.log` (Layout/Map
Maker). Logfiles from the previous runs are overwritten.

# Parameter hypothesis {#sec:par}

Combinations of recurring parameters determine the lifespans of
features. The code analyses the following parameters, where the
application order (hierarchy) differs from the alphabetic order for
reasons of map integrity (see coding conventions in
Sec. [6.2](#sec:order){reference-type="ref" reference="sec:order"} for
details).

-   `chsi` composite Habitat Suitability Index (dimensionless value
    between 0 and 1)

-   `d2w` is the surface depth to the groundwater table (length units)

-   `det` is the detrended DEM (length units)

-   `Dcr` are mobile or stable grain sizes that are entrained by rare
    discharges that occur according to a defined return period (see
    angular boulders (rocks) in
    Sec. [4.8](#sec:rocks){reference-type="ref" reference="sec:rocks"}

-   `fill` corresponds to annual sediment deposition rates [length
    units; see also @wyrick16]

-   `Fr` is the Froude number corresponding to `u`/(`h` $g$), where $g$
    denotes gravity acceleration (dimensionless hydraulic)

-   `h` is the flow depth (length units)

-   `mu` are the morphological units [strings; see also @wyrick14b]

-   `Se` is the energy slope (cf. angular boulders (rocks) in
    Sec. [4.8](#sec:rocks){reference-type="ref" reference="sec:rocks"}
    and side channels in Sec. [4.11](#sec:sidechnl){reference-type="ref"
    reference="sec:sidechnl"})

-   `scour` corresponds to annual erosion rates [length units, see also
    @wyrick16]

-   `sidech` delineation of priority regions for side channels
    [@vandenderen17]

-   `taux` (or $\tau_*$) is the dimensionless bed shear stress and its
    critical value $\tau_{*,cr}$ (--)

-   `tcd` combines `scour` and `fill` analysis

-   `u` is the flow velocity (length per time, i.e., fps or m/s)

-   `wild` wildcard parameter that can only take on/off values (noData,
    0 or 1)

The code uses the `mu` raster to identify feature-adequate morphological
units that are stored in and feature-inadequate units that are stored in
. Thus, two approaches are possible: an inclusive approach that limits
relevant areas using the list and an exclusive approach that excludes
non-relevant areas using the list. The following morphological units are
considered [@wyrick14b]:\

p0.9cm l L0.295 l l L0.29\
&-- & agriplain & &-- & bank\
&-- & bedrock & &-- & chute\
&-- & cutbank & &-- & fast glide\
&-- & flood runner & &-- & floodplain\
&-- & high floodplain & &-- & hillside\
&-- & island high floodplain & &-- & island-floodplain\
&-- & lateral bar & &-- & levee\
&-- & medial bar & &-- & mining pit\
&-- & point bar & &-- & pond\
&-- & pool & &-- & riffle\
&-- & riffle transition & &-- & run\
&-- & slackwater & &-- & slow glide\
&-- & spur dike & &-- & swale\
&-- & tailings & &-- & terrace\
&-- & tributary channel & &-- & tributary delta\
&-- &\
\

# Feature hypothesis {#sec:feat}

The *River Architect* package applies the following hypothesis to
habitat enhancement features referring to the base case of the lower
Yuba River in its 2008 condition. For the topographic change, scour and
fill rates are considered over a six-year observation period [2008 to
2014, see @weber17]. The base case stores the below stated threshold
parameters in
`RiverArchitect/LifespanDesign/.templates/thresholdvalues.xlsx`.

## Backwater {#sec:backwtr}

The creation of artificial backwaters and swales, or more generally calm
water zones, makes sense where the stream power is low and the observed
topographic changes are small. The following parameters identify
relevant areas for backwater creation:

-   `u` with a threshold of 0.1 fps (0.03 m/s).

-   `mobilegrains` with frequency threshold of 4.7 years (in the sample
    case) and $\tau_{*,cr}$ threshold of 0.047.

-   `tcd` with scour and fill thresholds of $\geq$ 0.1 ft$\cdot$6 years
    (in the sample case).

-   `mu` using the inclusive method with .

## Bioengineering {#sec:bioeng}

Areas with a 1.0-year lifespan require bioengineering features that are
independent of the depth to the groundwater table because plantings
likely will not have sufficient water to survive. Such features
typically imply the placement of angular boulders (see
Sec. [4.8](#sec:rocks){reference-type="ref" reference="sec:rocks"}).

In the context of river engineering, soil-bioengineering applies living
materials (plants) to stabilize terrain and enhance habitat. Alas, dry
conditions in arid and semi-arid (Mediterranean) climate zones limits
the possibilities of application. The LifespanDesign module maps
potential bioengineering areas, as a function of

-   `d2w` the maximum depth to groundwater distance indicates where
    vegetation plantings-based bioengineering applies.

-   `dem` is used to compute the percentwise terrain slope `S0`, where
    modified terrain with slopes of more than a certain percentage is
    considered to require reinforcement (set `S0` threshold in
    `RiverArchitect/Lifespan Design/.templates/thresholdvalues.xlsx`,
    see Sec. [2.3](#sec:modthresh){reference-type="ref"
    reference="sec:modthresh"})

The lifespan maps of bioengineering features can take three values:

-   `20.0` years (or maximum value as defined in the input definitions
    file, cf. Sec. [2.2](#sec:inpras){reference-type="ref"
    reference="sec:inpras"}), if the terrain slope is greater than
    defined in the thresholds workbook and the depth to groundwater is
    lower than defined in the thresholds workbook (cf.
    Sec. [2.3](#sec:modthresh){reference-type="ref"
    reference="sec:modthresh"});

-   `1.0` year, if the terrain slope is greater than defined in the
    thresholds workbook and the depth to groundwater is greater than
    defined in the thresholds workbook;

-   `NoData`, if the terrain slope is lower than defined in the
    thresholds workbook.

## Berm Setback / Widen {#sec:berms}

Berms are artificial lateral confinements that are represented by
human-made bars and dikes. Also, levees represent a lateral confinement
but their flood protection-function should not be deleted, and
therefore, levees are not considered for setback action. The code
replaces the keyword "Bermsetback" with "Widen" because the removal of
lateral confinements represents a river widening.

-   `mu` using the inclusive method with\
    .

-   `det` detrended DEM with a lower limit of 17 ft (5.18 m) and an
    upper limit of 25 ft (7.62 m).

The complete detrended DEM range of the morphological unit covers values
between -1.24 ft (0.38 m) to 29.5 ft (9.0 m) and the morphological unit
covers `det`-values between 1.9 ft (0.58 m) to 25.9 ft (7.89 m) in the
sample case. The other morphological units are in similar ranges.
However, the detrended DEM limits the application of berm setback and
widening to economically reasonable extents. The `det` limits in the
code refer to empiric values corresponding to berm setback features
according to [@ycwa16].

## Streamwood and Engineered Log Jams {#sec:ejl}

Lifespan maps and design maps are created for streamwood placement and
engineered log jams (ELJs), where the following parameters apply:

-   Lifespan maps

-   `h` with mobility threshold of 1.7 multiplied with the log diameter
    of 2 ft [0.6 m @lange06; @ycwa16].

-   `Fr` with a threshold of 1 (critical flow conditions).

-   `mu` excluding tributary sections (see below descriptions).

-   Design maps

-   `h` is used to computed the minimum required log diameter to avoid
    motion for a 20-years flood.

Regarding morphological units, riffle-pool and plane bed morphologies
are favorable for streamwood placement, where side channel and tributary
systems are not convenient for wood placement. Streamwood inclusive list
is defined as\
and the exclusive list is defined as . For streamwood, the exclusive
approach based on applies (see details in the parameter descriptions in
Sec. [3](#sec:par){reference-type="ref" reference="sec:par"}).\
The design maps for the minimum required log diameter $D_w$ result from
[@ruiz16b]'s interpolation curve as a function of the flow depth. The
module applies on the single-thread formula because it returns larger
values for the log diameter than the multi-thread formula when the
probability of motion is set to zero: `Dw` = 0.32 / 0.18 $*$ `h`. The
output map limits to regions where `Dw` is smaller than 300 in (7.6 m).

## Fine sediment {#sec:finesed}

Artificially introduced fine sediment facilitates root growth of new
plantings but the flow may easily entrain artificially placed fine
sediment. Moreover, spontaneous percolation of fine sediment into the
voids of the coarser existing sediment may occur. Therefore,
plantings-specific parameters apply to the introduction of fine
sediment, as well as filter criteria. The analysis considers fine
sediment with a maximum grain diameter of 0.08 in (2 mm sand). The
module uses the following raster criteria:

-   Lifespan maps

-   `taux` with a threshold of $\tau_{*,cr}$ = 0.030.

-   `Dcf` is the maximum admissible size of fine sediment including the
    ($D_{max, fine}~<$ 0.08 in \[2 mm\]) that results from grain
    mobility (see Sec. [4.8](#sec:rocks){reference-type="ref"
    reference="sec:rocks"}).

-   `tcd` with the scour threshold of White Alder (largest for
    plantings) of 1 ft (0.308 m) multiplied with 6 years (sample case)
    and the fill threshold of Cottonwood (highest for plantings) of
    0.8$\cdot$0.2$\cdot$7 ft \[2.13 m\]$\cdot$6 years (in the sample
    case)

-   `d2w` with a lower limit of 1 ft and an upper limit of 10 ft
    corresponding to plantings limits.

-   Design maps

-   `filter` criteria resulting in a design map according to
    [@usace00]:\
    $D_{15, fine}~>~D_{15, coarse}$ / 20;\
    $D_{85, fine}~>~D_{15, coarse}$ / 5;\
    $D_{max, fine}$ must be finer than sand, i.e., $<$ 0.08 in (2 mm),
    to satisfy its "fine" character.

The topographic change and depth to water table thresholds correspond to
the largest values that any plantings type (cf.
Sec. [4.7](#sec:plants){reference-type="ref" reference="sec:plants"})
supports because only these areas are of interest for the incorporation
of fine sediment in soils.

## Grading {#sec:grading}

Grading aims at the reconnection of high floodplains and isolated
islands by means of floodplain terracing and bar lowering. Its
application is from an interest in areas where potential plantings
cannot reach the groundwater table or where even high discharges cannot
rework the channel. Low dimensionless shear stress, infrequent grain
mobilization or low scour rates indicate relevant sites. The following
parameter Rasters and hypothesis apply to lifespan maps for grading
measures (no design maps).

-   `mobilegrains` with frequency threshold of 12.7 years (in the sample
    case) and $\tau_{*,cr}$ threshold of 0.047.

-   `taux` with mobility threshold of $\tau_{*,cr}$ equal to 0.047.

-   `scour` with a threshold value of 0.1 ft multiplied with 6 years (in
    the sample case) and the inverse argument, i.e., areas of interest
    correspond to regions where the scour threshold is not exceeded.

-   `d2w` with a lower limit of 7 ft (2.13 m) and an upper limit of
    10 ft (3.05 m) according to the sample case.

Further aspects may be considered in addition to the implemented
parameters:

-   Depth to groundwater\
    @ycwa16 proposes grading to enable plant survival in Mediterranean
    climates to achieve depths to groundwater between 7 (2.13 m) and
    10 ft (3.05 m).

-   Morphological Units\
    Currently not applied in the sample case, but can be optionally
    enabled.

## Plantings {#sec:plants}

The survival analysis of plantings assumes a general cutting length of
min. 7 ft (2.13 m), where approximately 80 $\%$ of the cuttings are
planted in the ground and 20 $\%$ protrude above the ground. The
lifespan maps for plantings vary among four indigenous species, which
have previously been determined to be relevant for habitat enhancement
at lower Yuba River. No design maps are created because the lifespan
maps already contain all relevant information.

-   Box Elder\
    Parameters [extracted from @friedman99; @kui16a]: `h` (exclude all
    submerged regions for more than 1'000 cfs), `taux` (threshold of
    0.047) and `d2w` (lower threshold is 3 ft and upper threshold is
    6 ft);\
    The maximum submergence duration supported by Box Elder cuttings is
    85 days per year. The discharge duration curve from Marysville
    gaging station (1967--2015) indicate a cumulative annual submergence
    of 85 days per year for a discharge of 569 cfs, where the
    Hallwood-study indicates successive 21-submergence when the
    discharge exceeds 2'000 cfs. The code uses the 1'000-cfs-discharge
    situation as tradeoff for the 85-days submergence criterion.

-   Cottonwood\
    Parameters [extracted from
    @stromberg93; @polzin06; @wilcox13; @bywater15; @kui16a]: `hyd`
    ($h~\geq$ 1.5$\cdot$0.2$\cdot$7 ft \[2.13 m\] and $u~\geq$ 3.0 fps),
    `tcd` (scour$\geq$ 0.1$\cdot$0.8$\cdot$7 ft \[2.13 m\] $\cdot$6
    years and fill $\geq$ 0.8$\cdot$0.2$\cdot$7 ft$\cdot$6 years) and
    `d2w` (lower threshold is 5 ft and upper threshold is 10 ft);\
    Uses thresholds for combined hydraulics analysis (velocity and
    depth), scour and fill (tcd) and depth to water table. Given the
    minimum cutting length of 7 ft (2.13 m), cottonwood plantings have a
    of 0.1$\cdot$0.8$\cdot$7 ft$\cdot$6 years (2008 to 2014) and a of
    0.8$\cdot$0.2$\cdot$7 ft$\cdot$6 years (in the sample case).

-   White Alder\
    Parameters: `taux` (threshold of 0.047), `scour`
    [$\geq$ 1 ft$\cdot$6 years in the sample case, cf. @jablkowski17]
    and `d2w` (lower threshold is 1 ft and upper threshold is 5 ft);\
    In addition to the scour maps, potential scour resulting from a
    grain mobility frequency analysis provide information on the
    lifespans of White Alder plantings. is 1 ft$\cdot$6 years (in the
    sample case).

-   Willow\
    Parameters [extracted from
    @stromberg93; @pasquale11; @pasquale12; @pasquale14]: `h`
    ($h~\geq$ 0.7 ft + 0.2$\cdot$7 ft), `taux` (threshold of 0.1),
    `scour` ($\geq$ 0.1$\cdot$0.8$\cdot$7 ft$\cdot$6 years) and `d2w`
    (lower threshold is 3 ft and upper threshold is 5 ft);\
    Willow cuttings have a maximum submergence survival that defines the
    as 0.7 ft + 0.2$\cdot$7 ft and maximum scour survival of
    0.1$\cdot$0.8$\cdot$7 ft$\cdot$6 years (in the sample case).

## Angular boulders (rocks) and grain mobility {#sec:rocks}

The punctual placing of boulders and comprehensive rock cover is
referred to as "angular boulders" for stabilizing banks or erosion-prone
surfaces [e.g., @maynord08]. The mobility of the present terrain refers
to the present grain size and indicates the necessity of boulder
placement on the basis of lifespan maps. The required minimum diameter
for boulders or mobile grains results from the spatial evaluation of
$D_{cr}$ on mobile grain design maps, where the following parameters
apply:

-   Lifespan maps

-   `taux` with mobility threshold of $\tau_{*,cr}$ equal to 0.047.

-   `scour` with a threshold value of 1 ft multiplied with 6 years (in
    the sample case).

-   Design maps

-   `stablegrains` for design maps (see below formulae), with a
    frequency threshold of 20.0 years and $\tau_{*,cr}$ threshold of
    0.047.

The minimum required grain sizes are determined in a two-way analysis,
i.e., two minimum angular boulders (rocks) size maps are produced based
on the highest discharge where hydraulic data is available (20.0 years):

1.  `dsrocksDcr` is a derivative of the Gauckler-Manning-Strickler
    formula using Manning's $n$:\
    $D_{cr}$ =
    *SF* $\cdot u^2 \cdot n^2$ / $\left[\left(s - 1\right) \cdot h^{1/3} \cdot \tau_{*,cr} \right]$

2.  `dsrocksDcr` is a derivative of the Chézy formula using the energy
    slope:\
    $D_{cr}$ =
    *SF* $\cdot h \cdot S_e$ / $\left[\left(s - 1\right) \cdot \tau_{*,cr} \right]$

where:

-   is the minimum required angular boulders (rocks) size (in INCHES);

-   is the flow depth (pixel-wise, in ft);

-   is Manning's n (in s/ft$^{1/3}$ or s/m$^{1/3}$ -- an internal
    conversion factor of k = 1.49 applies in the case of the US
    customary system) that can be changed in the GUI;

-   is the dimensionless relative grain density (ratio of sediment and
    water density, equal to 2.68);

-   is the energy slope (derived from 's "Slope" function,
    dimensionless);

-   is a safety factor equal to 1.3 (dimensionless);

-   is the flow velocity (pixel-wise, in fps or m/s);

-   is the threshold value of dimensionless bed shear stress for
    incipient grain motion, equal to 0.047.

The energy slope maps result from computing the theoretic energy height
maps as = + + $^2$/(2 $g$), where $g$ denotes gravitational acceleration
and the hydraulic rasters correspond to the highest modeled discharge.

## Sediment replenishment / gravel augmentation {#sec:gravel}

Large dams tend to retain the nearby-totality of the catchment sediment
supply. The missing sediment causes channel incision and the
morphological depletion of rivers in the long term. Regular artificial
gravel injections can antagonize this artificial sediment scarcity
[e.g., @pasternack10a]. Other authors ([@gaeuman08] and [@ock13])
distinguish replenishment techniques inside and outside of the main
channel. According to this, two types of gravel augmentation are
considered:

1.  Gravel stockpiles on the floodplain and river banks; and

2.  Gravel injections or stockpiles directly in the main channel.

Gravel deposits on floodplains should be erodible by frequent floods,
i.e., stockpiles make sense where only larger floods entrain grains. In
contrast, gravel injections in the main channel aim at the immediate
creation of spawning habitat that should not wash out with the next
minor flood event. However, gravel injections with low longevity in the
main channel can also serve for an urgent equilibrium of river sediment
budget. Therefore, the lifespan maps for gravel replenishment require
two different interpretations inside and outside of the main channel:
High lifespans are desirable in the main channel for immediate habitat
creation and low lifespans are desirable for equilibrating the sediment
budget.

-   In-channel gravel injections

    -   Lifespan maps

    -   `mobilegrains` analysis with a minimum frequency of 1.0 year and
        $\tau_{*,cr}$ threshold of 0.047 (see grain mobility formulae in
        Sec. [4.8](#sec:rocks){reference-type="ref"
        reference="sec:rocks"}).

    -   `mu` uses the inclusive method with\

    -   Design maps

    -   `stablegrains` for design maps (see grain mobility formulae in
        Sec. [4.8](#sec:rocks){reference-type="ref"
        reference="sec:rocks"}), with of 1.0 years and
        $\tau_{*,cr}$--threshold of 0.047.

-   Floodplain / overbank gravel stockpiles

    -   Lifespan maps

    -   `mobilegrains` analysis with a minimum frequency of 1.0 year and
        $\tau_{*,cr}$ threshold of 0.047 (see grain mobility formulae in
        Sec. [4.8](#sec:rocks){reference-type="ref"
        reference="sec:rocks"}).

    -   `scour` with a threshold value of 1 ft (0.3 m) per year.

    -   `mu` uses the inclusive method with\
        \

    -   Design maps

    -   `stablegrains` for design maps (see grain mobility formulae in
        Sec. [4.8](#sec:rocks){reference-type="ref"
        reference="sec:rocks"}), with of 1.0 years and
        $\tau_{*,cr}$--threshold of 0.047.

## Side cavities {#sec:sidecav}

From a parametric point of view, side cavities make sense at channel
banks to create preservable habitat and/or endorse protection to prevent
bank collapses. In the latter case, groin cavities are an adequate
protection measure that can additionally improve habitat conditions. The
code analyses relevant sites based on the morphological units and
important scour rates at banks. It excludes fill zones where artificial
side cavities are prone to sedimentation making the measure ecologically
inefficient.

-   `tcd` with a fill threshold value of 1 ft multiplied with 6 years
    (in the sample case) and a scour threshold of 100 ft (30.5 m) leads
    to the exclusion of fill-prone sites.

-   `mu` using the inclusive method with .

\clearpage
## Side channels / anabranches {#sec:sidechnl}

Any discrete parameters exist for assessing design or lifespan maps for
side channels, anabranches, anastomosed or multithread channels. The
identification of splays and bank rigidity requires manual and visual
proof.\
An initial decision support on the basis of design maps was contemplated
by comparing the minimum energy slope $S_{e,min}$ with the terrain
slope$S_0$. In the 1D-theory, the minimum energy slope results from the
$H$-$h$ diagram [@glenn15], based on the assumption that the minimum
energy per unit force and pixel $H_{min}$ corresponds to the Froude
number $Fr$ = 1 with the critical flow velocity $u_c$ and flow
depth $h_c$. The pixel unitary discharge results from $q$ = $u~\cdot h$,
where $u$ and $h$ are pixel values from the `u` and `h` rasters. Thus,
the following system of equations can be used:

$&Fr &=&\hspace{0.25cm} 1 &\leftrightarrow \hspace{0.25cm} &1 = \frac{u_c}{\sqrt{g~h_c}} &\hspace{0.25cm}\leftrightarrow& \hspace{0.25cm}u_c = \sqrt{g~h_c}& \hspace{5.0cm}$[\[eq:Fr\]]{#eq:Fr
label="eq:Fr"}\
$&h_c &=&\hspace{0.25cm} \left(\frac{q^2}{g}\right)^{1/3} &&&&$[\[eq:hc\]]{#eq:hc
label="eq:hc"}\
$&q &=&\hspace{0.25cm} u \cdot h &&&&$[\[eq:q\]]{#eq:q label="eq:q"}\
$\Rightarrow \hspace{0.25cm}&H_{min} &=&\hspace{0.25cm} h_c + \frac{u_c^2}{2~g} &\hspace{0.25cm}=\hspace{0.25cm}& 1.5\cdot \left(\frac{q^2}{g}\right)^{1/3}&&&$[\[eq:Hmin\]]{#eq:Hmin
label="eq:Hmin"}

Thus, the available discharges and related flow velocity `u` / depth `h`
rasters could be used for the following calculation (python script
sample):\

S0 = Slope(dem.raster, \"$PERCENT\_RISE$\", 1.0))/100 for h.ras in
h.rasters and u.ras in u.rasters: \#\# compute energetic level
energy\_level\[discharge\] = dem.raster + 1.5 \*
Power(Square(h.ras\[discharge\] \* u.ras\[discharge\]) / g, 1/3)) \#\#
compute energy slope Se,min Se\[discharge\] =
Slope(energy\_level\[discharge\], \"$PERCENT\_RISE$\", 1.0))/100 \#\#
result = compare Se and S0 (Se / S0) Se\_S0\[discharge\] =
Se\[discharge\] / S0))

This sample function uses `arcpy.sa`'s `Slope` function with the
arguments `PERCENTRISE` for obtaining percent values instead of degrees
and `zFactor` = 1.0 because the x-y-grid units are the same as in
z-direction. `g` denotes gravity acceleration (SI metric: 9.81 m/s$^s$
or U.S. customary: 32.2 ft/s$^2$).\
However, the underlying 2D numerical model uses the critical flow depth
as an iteration criterion for stability, which causes that $S_{e,min}$
approximately equals $S_{0}$. Thus, the $S_{e,min}$ / $S_{0}$ ratio is
approximately unity and not meaningful. Otherwise, the $S_{e,min}$ /
$S_{0}$ indicated pixels with excess energy ($S_{e,min}$ / $S_0~>$ 1)
that allegedly caused erosion. In contrast, pixels with energy shortage
($S_{e,min}$ / $S_0~<$ 1) allegedly resulted in sediment deposition.
Minor topographic change would be expected where the
$S_{e,min}$ / $S_0$--ratio is close to unity.\
Unless this problem is not solved, the package indicates the adequacy of
side channel construction on lifespan maps using the following criteria:

-   `fill` the fill rate does not exceed the threshold value defined in
    the thresholds spreadsheet
    (Sec. [2.3](#sec:modthresh){reference-type="ref"
    reference="sec:modthresh"})

-   `taux` the critical dimensionless bed shear stress should be smaller
    than the threshold value defined in the thresholds spreadsheet
    (Sec. [2.3](#sec:modthresh){reference-type="ref"
    reference="sec:modthresh"})

-   `sidech` needs to be a manually created *Arc GRID* raster in
    `01Conditions/condition/`. The delineation is typically made in a
    shape file, which is then converted into an *Arc GRID* raster file.
    The delineation criteria are [@vandenderen17]:

    -   Side channel intakes are situated at the outer bank, downstream
        of outer bends or at the inner bank, inside mild inner bends;

    -   A side channel should be longer than the main channel to avoid
        cutting off the main channel;

    -   Structures should be placed in the side channel to control the
        flow re-partitioning and to avoid flow separation in the main
        channel.

Moreover

# Input definition files {#sec:inp}

## Raster data {#sec:inpfile}

The file `inputdefinitions.inp` is stored on the directory
`/.templates/` and can be accessed using the link `InputDefinitions.lnk`
directly in the code directory. `inputdefinitions.inp` contains
information about lifespan duration and raster names, which link to
Rasters containing spatial information as described in
Sec. [3](#sec:par){reference-type="ref" reference="sec:par"}. The order
of definitions and lines must not be changed to ensure the proper
functioning of the module. Enter or change information in the
corresponding lines, only between the "=" and the "$\#$" signs (the
input routines uses these signs as start and end identifiers for
relevant information). The following definitions apply line by line:\

l p0.2 L0.65\
Lines 1--3 & None &Do not change\
Line 4 & Return periods & Comma-separated list of flood discharge return
periods corresponding to the hydraulic rasters; i.e., the first entry
after "=" corresponds to the return period of the first velocity and
flow depth raster (Lines 11 and 12, respectively)\
Lines 5--7 & None &Do not change\
Line 8 & CHSI & One raster name of spatial composite Habitat Suitability
Indexes\
Line 9 & DoD & Comma-separated list of two (first = scour, second =
fill) DEM of Differences rasters; if one raster is missing, replace it
by double quotation marks, for example scour is missing:\
Line 10 & det & One raster name defining the detrended DEM raster\
Line 11 & u & Comma-separated list defining flow velocity rasters
corresponding to discharge return periods (Line 4); replace missing
rasters by double quotation marks, for example, when `u` rasters of a
return period list of five entries are not available for entries 2 and
4, type . However, ensure that at least two `u` rasters are defined. The
identifier relates to the underlying discharge in thousand cfs or
m$^3$/s. Smaller discharges are written without \"`k`\". For example, a
velocity raster related to a discharge of 110423 cfs is named , and a
velocity raster related to a discharge of 544.4 cfs is named .\
Line 12 & h & Comma-separated list defining flow depth rasters
corresponding to discharge return periods (Line 4); replace missing
rasters by double quotation marks, for example, when `h` rasters of a
return period list of six entries are not available for entries 2, 3 and
5, type . Ensure that at least two `h` rasters are defined. The
identifier relates to the underlying discharge in thousand cfs or
m$^3$/s. Smaller discharges are written without \"`k`\". For example, a
flow depth raster related to a discharge of 110423 cfs is named , and a
flow depth raster related to a discharge of 544.4 cfs is named .\
Line 13 & Grains& One raster name defining the raster containing mean
grain diameters (pay attention on raster units: use feet for U.S.
customary and m for S.I.)\
Line 14 & mu & One raster name delineating morphological units according
to the definitions in Sec. [3](#sec:par){reference-type="ref"
reference="sec:par"}\
Line 15 & d2w & One raster name defining the depth to groundwater table\
Line 16 & DEM & One raster name defining the digital elevation model\
Line 17 & sidech & One raster name delineating appropriate sites for
side channels\
Line 18 & wild & One raster name for the spatial confinement of the
feature analysis of 0/nodata (= off) and 1 (= on) values for any purpose
(wildcard raster)\
\

The module produces results based on the available information only,
where any raster name can be substituted with double quotation marks .
However, this lack of information reduces the accuracy of final lifespan
and design maps. No maps are produced for a feature where the
information is insufficient for the analysis. The required information
for every feature corresponds to the definitions in
Sec. [5.1](#sec:inpfile){reference-type="ref" reference="sec:inpfile"}.

## Mapping {#sec:inpmaps}

The file `mapping.inp` defines map center points, extents ($dx$ and $dy$
in ft) and scales (scale has no effect currently). `mapping.inp` is
stored on the directory `/.templates/` and directly accessible from the
code directory via the link `MapLayouts.lnk`.\
The extent of the map determines the map scale, where the corresponding
$dx$ and $dy$ values define the map width and height in ft,
respectively. The layout templates (`.mxd` in the directory
`.../Output/Mapping/.Reference Layouts/` define the paper size, which is
by default "ANSI E landscape" (width = 44 inches, height = 34 inches).\
The map focus is defined page-wise in `mapping.inp` from Line 8 onward.
Existing pages can be removed by simply deleting the line. Additional
pages can be added by inserting or appending a new line below Line 8,
which needs to begin with the keyword "`Page`" and $x$ and $y$ need to
be stated in brackets, separated by a comma without any white space ().\
Good practice for changing the map layouts starts with opening the
`findcenterpoints.mxd` layout from
`.../Output/Mapping/.ReferenceLayouts/`. Zoom to new focus point using,
for example, *ArcGIS* `Go To XY` function from the `Tools` toolbar or
freehand to any convenient extent. Use *ArcGIS* `Info` cursor and click
in the center of the reticule to obtain the current center point. Write
new center point coordinates for the desired page number in
`mapping.inp`.\
For retrieving the extent, in *ArcGIS* Desktop, go to the `View` menu,
click on `Data Frame Properties...` and go to the `Data Frame` tab. In
the `Extent` box, click on the scroll-down menu and choose
`Fixed Extent`. Subtracting the `Right` value from the `Left` value
defines $dx$ (Line 3 in `mapping.inp`) and subtracting the `Top` value
from the `Bottom` value defines $dy$ (Line 4 in `mapping.inp`).\
The function uses these definitions for zooming to each point defined
below Line 8 in `mapping.inp`, cropping the map to the defined extents
and exporting each page to a `PDF` map bundle containing as many pages
as there are defined in `mapping.inp`.\
The program uses the reference coordinate system and projection defined
in the layout templates (`.mxd`); i.e., coordinate definitions in
`mapping.inp` and `.mxd` files need to refer to the same coordinate
system and projection.

# Code extension and modification {#sec:code}

The code can be extended with new parameters, e.g., direct shear stress
output from the numerical model, new analyses, e.g., a new shear stress
law, and features, e.g., another plant species block ramps.

## Conventions

The rasters creation results from and functions that are stored in
`cLifespanDesignAnalysis`. functions create rasters with lifespan data
(0 to 20 years in the sample case) and functions create rasters with
design parameters such as the required stables grain size of angular
boulders (rocks).\
Class names start with an upper case letter and do not contain any
special characters, also excluding dash or underscore signs.
Instantiations of classes are all lower case letters. Features,
Parameters and Analysis classes are stored in separate files called
`cFeatureLifespan.py`, `cParameters.py` and
`cLifespanDesignAnalysis.py`, respectively. In addition, Feature classes
may inherit subfeature classes from files names `cSubfeature.py`, for
example `cPlants.py`.\
Function names consist of lower case letters only and the underscore
sign "" separates words.\
All class names, variable names and function names are in alphabetic
order (a = up, z = down), except the s, which determine the run
hierarchy (see Sec. [6.2](#sec:order){reference-type="ref"
reference="sec:order"}).

## Order of analysis and temp (.cache) raster names {#sec:order}

The best position of restoration features and their lifespans depend on
multiple parameters in most cases. The output rasters (lifespan maps)
are computed in by batch-processing every parameter, i.e., one parameter
map is processed after another. This batch processing strictly follows
the below-listed hierarchy:

1.  Flow depth rasters (dimensional) starting with the lowest discharge
    to the highest discharge\
    Internal raster name: `rashXXXk`

2.  Flow velocity rasters (dimensional) starting with the lowest
    discharge to the highest discharge\
    Internal raster name: `rasuXXXk`

3.  Hydraulic rasters (dimensionless)\
    Internal raster name: `rastaux` (dimensionless bed shear stress) or
    `rasFr` (Froude number); if needed: the hierarchy among the
    dimensionless hydraulic numbers is not important

4.  Mobile bed, fine sediment and stable grain size raster analysis\
    Internal raster name: `rasDcr` (mobile or stable grain size)

5.  Topographic change rasters\
    Internal raster names: `rasfill` (fill raster only), `rasscour`
    (scour only) or `rastcd` (combined fill and scour)

6.  Detrended DEM raster analysis\
    Internal raster name: `rasdet` (relevant, e.g., for berm setback)

7.  Morphological Unit rasters\
    Internal raster name: `rasmu`

8.  Side channel delineation\
    Internal raster name: `rassch`

9.  Depth to water table\
    Internal raster name: `rasd2w` (relevant, e.g., for plantings and
    terrain grading)

The dimensional hydraulic maps need to be invoked before any other
analysis is performed because the $u$ and $h$ maps are the only ones
that entirely cover the area of interest, without "`noData`" pixels.\
Every has a attribute containing a list of parameters that determine the
feature lifespan and applicability space. The parameters are ordered in
the according to the hierarchy. Once the last element of is processed
and stored in the cache folder, the code exits the loop and copies the
last `rasparameter` to the `Output/Rasters/condition/` folder. This copy
is renamed `lfshortname`, where the usage of shortnames (see list in
Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
reference="sec:featoverview"}) is necessary because `arcpy` cannot save
or copy raster with names exceeding 13 characters.

## Add parameters {#sec:add-par}

The currently implemented parameters are listed in
Sec. [3](#sec:par){reference-type="ref" reference="sec:par"}. New
parameters require new input rasters in addition to the list in
Sec. [\[sec:input\]](#sec:input){reference-type="ref"
reference="sec:input"}. The rasters need to be saved in the folder
`01Conditions/condition/` using the *Esri Grid* format. Other raster
formats such as `.tif` may cause inconsistencies that result in error
messages when the code attempts to save the final rasters. The template
for creating a new parameter class is shown in the box. Use the
following workflow to implement a new parameter in the code:

1.  Create *Esri Grid* parameter rasters in the folder
    `01Conditions/condition/`.

2.  Add a new parameter class in the file `cParameters.py` (cf. box
    explanations).

3.  Add a new function called `analyseparameter` to the `ArcPyAnalysis`
    class in the file\
    `cLifespanDesignAnalysis.py` (see
    Sec. [6.4](#sec:add-ana){reference-type="ref"
    reference="sec:add-ana"}) or change existing analysis for using the
    new parameter.

\problemAnswer{
\textbf{Add new parameter class to \texttt{cParameters.py}}
\begin{itemize}
    \item[--] Replace \texttt{EXPRESSIONS} as indicated
    \item[--] Write function in alphabetic order in \texttt{cParameters.py}; e.g., the class \texttt{Mypar} should be placed below the existing class \texttt{GrainSizes} and \texttt{WaterTable}
    \item[--] Coding convention: the class name begins with a Capital letter, where an instance of the class would begin with a small letter
\end{itemize}}
class PARAMETERNAME(): def \_\_init\_\_(self, condition):
self.condition=condition \# \[str\] planning situation, .e.g., \"2008\"
self.raster\_path='YOUR PATH/01\_Conditions/'
self.raster\_names=\['RASTER1', 'RASTER2', \..., 'RASTERi', \...,
'RASTERn'\]
self.RAS1=arcpy.Raster(self.raster\_path+self.condition+'/'+self.raster\_names\[0\])
self.RAS2=arcpy.Raster(self.raster\_path+self.condition+'/'+self.raster\_names\[1\])
\...
self.RASi=arcpy.Raster(self.raster\_path+self.condition+'/'+self.raster\_names\[i-1\])
\...
self.RASn=arcpy.Raster(self.raster\_path+self.condition+'/'+self.raster\_names\[n-1\])

\clearpage
## Add analysis {#sec:add-ana}

The analysis routines are differentiated between and -functions, which
are contained in the file\
`cLifespanDesignAnalysis.py`.\
-functions return rasters containing estimated survival times (in years)
or on/off values (1/0). An -function will always try to find existing
rasters produced from previous analysis functions according to the
analysis hierarchy (Sec. [6.2](#sec:order){reference-type="ref"
reference="sec:order"}), unless a dimensional hydraulic analysis (`u`,
`h` or their combination) is performed. For this reason, -function uses
the -function to look up for previous analyses that are stored in . At
the end of an -function, the is updated using . This serial map-analysis
produces lifespan rasters, which can be regardlessly converted to design
rasters by the -function when the feature properties are set to while
(Sec. [6.5](#sec:add-feat){reference-type="ref"
reference="sec:add-feat"}).\
-functions produce rasters containing specific parameter values, such as
the critical grain size in inches. A -function will update the
-dictionary which is passed to the -function when the feature variable
.\
The major difference between the and -dictionaries is that the saves the
only the last hierarchy-based entry of to produced lifespan rasters but
all entries of to produced design rasters. The combination of multiple
parameters into one design raster can be achieved anyway by setting
while (Sec. [6.5](#sec:add-feat){reference-type="ref"
reference="sec:add-feat"}), which converts lifespan rasters to design
rasters.\
Use the following workflow to implement a new parameter in the code:

1.  Ensure that all required parameters are available (Parameter list:
    Sec. [3](#sec:par){reference-type="ref" reference="sec:par"}; Add
    parameters: Sec. [6.3](#sec:add-par){reference-type="ref"
    reference="sec:add-par"}).

2.  Create an identifier string of 2 to 3 characters; the following
    explanations refer to a dummy identifier named (replace with
    lowercase letters).

3.  Add a new or -function in the file `cLifespanDesignAnalysis.py` (cf.
    code example below).

4.  In `cFeatureLifespan.py` ensure that concerned features have the
    following properties:

    -   The needs to contain the new analysis' identifier ()

    -   All required threshold values are defined ()

5.  In `featureanalysis.py`, add a call of the new function:\

    if parameter\_name == \"NEW\":
    feature\_analysis.analyse\_NEW(feature.threshold\_NEW1, \... )

\clearpage
The template for a new -function in the file
`cLifespanDesignAnalysis.py` starts with the general statement of unit
conversion (controlled by user input) and continues as follows (pay
attention on indentation):\

def analyse\_NEW(self, threshold\_NEW1, \...): \#\# Lines where changes
are required are tagged with \#--CHANGE--\# \#\# Convert length units of
threshold values threshold\_LENGTH = threshold\_LENGTH \* self.ft2m
\#--CHANGE--\# try: arcpy.CheckOutExtension('Spatial') \# check out
license arcpy.gp.overwriteOutput = True arcpy.env.workspace = self.cache
self.logger.info(\" \>\>\> Analyzing NEW.\") \#--CHANGE--\# parameter1 =
PARAMETER1(self.condition) \#--CHANGE--\# parameter2 =
PARAMETER2(self.condition) \#--CHANGE--\# \... \#--CHANGE--\#
self.ras\_NEW = calculation with parameter1, parameter2, \...
threshold\_NEW1, \... \#--CHANGE--\# self.ras\_LF =
self.compare\_raster\_set(parameter\_ras, threshold) \#\# verify
existing analyses if self.verify\_raster\_info(): self.logger.info(\"
based on raster: \" + self.raster\_info\_lf) \#\# make temp\_ras without
noData pixels temp\_ras\_NEW = Con((IsNull(self.ras\_NEW) == 1),
(IsNull(self.ras\_NEW) \* some\_factor), self.ras\_NEW) \#--CHANGE--\#
\#\# compare temp\_ras with raster\_dict but use self.ras\_\... values
if condition is True ras\_NEW\_update = Con((temp\_ras\_NEW == 1),
self.ras\_NEW, self.raster\_dict\_lf\[self.raster\_info\_lf\])
\#--CHANGE--\# self.ras\_NEW = ras\_NEW\_update \#--CHANGE--\# \#\#
update lf dictionary self.raster\_info\_lf = \"ras\_NEW\" \#--CHANGE--\#
self.raster\_dict\_lf.update(self.raster\_info\_lf:
self.raster\_info\_lf) arcpy.CheckInExtension('Spatial') except
arcpy.ExecuteError: self.logger.info(\"ExecuteERROR: (arcpy) in NEW
analysis.\") \#--CHANGE--\# self.logger.info(arcpy.GetMessages(2))
arcpy.AddError(arcpy.GetMessages(2)) except Exception as e:
self.logger.info(\"ExceptionERROR: (arcpy) in NEW analysis.\")
\#--CHANGE--\# self.logger.info(e.args\[0\]) arcpy.AddError(e.args\[0\])
except: self.logger.info(\"ERROR: (arcpy) in NEW analysis.\")
\#--CHANGE--\# self.logger.info(arcpy.GetMessages())

\clearpage
The template for a new -function in the file
`cLifespanDesignAnalysis.py` is as follows (pay attention on
indentation):\

def design\_NEW(self, threshold\_NEW1, \...): \#\# Lines where changes
are required are tagged with \#--CHANGE--\# try:
arcpy.CheckOutExtension('Spatial') \# check out license
arcpy.gp.overwriteOutput = True arcpy.env.workspace = self.cache
self.logger.info(\" \>\>\> Designing NEW.\") \#--CHANGE--\# parameter1 =
PARAMETER1(self.condition) \#--CHANGE--\# parameter2 =
PARAMETER2(self.condition) \#--CHANGE--\# \... \#--CHANGE--\#
self.ras\_NEW1 = calculation with parameter1, parameter2, \...
threshold\_NEW1, \... \#--CHANGE--\# \#\# if required add more design
rasters (all need to be added to self.raster\_dict\_ds) self.ras\_NEWi =
another (optional) calculation with parameter1, parameter2, \...
threshold\_NEW1, \... \#--CHANGE--\#

\#\# update ds dictionary
self.raster\_dict\_ds.update(self.raster\_info\_lf: self.ras\_NEW1)
\#--CHANGE--\# \#\# if required uncomment: \#
self.raster\_dict\_ds.update(self.raster\_info\_lf: self.ras\_NEWi)
\#--CHANGE--\#

arcpy.CheckInExtension('Spatial')

except arcpy.ExecuteError: self.logger.info(\"ExecuteERROR: (arcpy) in
NEW design.\") \#--CHANGE--\# self.logger.info(arcpy.GetMessages(2))
arcpy.AddError(arcpy.GetMessages(2)) except Exception as e:
self.logger.info(\"ExceptionERROR: (arcpy) in NEW design.\")
\#--CHANGE--\# self.logger.info(e.args\[0\]) arcpy.AddError(e.args\[0\])
except: self.logger.info(\"ERROR: (arcpy) in NEW design.\")
\#--CHANGE--\# self.logger.info(arcpy.GetMessages())

\clearpage
## Extend features {#sec:add-feat}

The currently implemented features are listed in
Sec. [\[sec:featoverview\]](#sec:featoverview){reference-type="ref"
reference="sec:featoverview"}. New features can be implemented in the
`cFeatureLife span.py` file using the following workflow:

1.  Ensure that all required parameters are available (Parameter list:
    Sec. [3](#sec:par){reference-type="ref" reference="sec:par"}; Add
    parameters: Sec. [6.3](#sec:add-par){reference-type="ref"
    reference="sec:add-par"}).

2.  Ensure that all required analysis and / or design functions are
    available (cf. Sec. [6.4](#sec:add-ana){reference-type="ref"
    reference="sec:add-ana"}).

3.  Choose a name for the new feature beginning with an uppercase letter
    followed by lowercase letters only; the name is subsequently used
    for illustrative purpose

4.  In `cFeatureLifespan.py` modify the :\

    -   Implement the new feature instantiation when called by adding
        the following to :

        if feature\_name == \"Newfeature\" and not(sub\_feature):
        self.feature = Newfeature() self.sub = False self.name =
        feature\_name

    -   Please note: the shortname should not have more than 6
        characters; otherwise the code will cutoff the shortname
        automatically.\

    -   Both the initiation and the instantiation are necessary to
        facilitate the external access to Methods and Properties.

    -   A feature may have subfeatures (as for example the ). In this
        case, replace with and set .

    Add a new class to `cFeatureLifespan.py` according to the example
    below, considering the required hierarchically ordered , and
    lifespan () / design () raster analysis properties.

5.  Add new column in `LifespanDesign/.templates/thresholdvalues.xlsx`
    and add feature name as well as relevant threshold values.

6.  Commit changes in `RiverArchitect/ModifyTerrain/cDefinitions.py` :

    -   Append shortname to\

    -   Append full feature name to\
        \

    -   Append feature threshold column (`thresholdvalues.xlsx`) name in

\clearpage
The template for a new -class in the file `cFeatureLifespan.py` is as
follows (pay attention on indentation), given that no subfeatures apply:

class Newfeature(): \#\# This is the Newfeature class. def
\_\_init\_\_(self): self.ds = False \# identify if design map applies
self.lf = True \# identify if lifespan map applies self.parameter\_list
= \[\"PAR1\", \"PAR2\", \..., \"PARi\", , \"PARn\"\] \# Respect
Hierarchy -- example: PAR1 = \"hyd\" self.shortname = \"max6ch\" thresh
= ThresholdDirector(self.shortname) \# instantiate reader of threshold
values \#\# uncomment and adapt follow line if PAR = mu applies \#
self.mu\_bad = thresh.get\_thresh\_value(\"mu\_bad\") \# self.mu\_good =
thresh.get\_thresh\_value(\"mu\_good\") \# self.mu\_method =
thresh.get\_thresh\_value(\"mu\_method\") self.threshold\_1 =
thresh.get\_thresh\_value(\"ID\_1\") self.threshold\_2 =
thresh.get\_thresh\_value(\"ID\_2\") \... self.threshold\_i =
thresh.get\_thresh\_value(\"ID\_i\") \... self.threshold\_n =
thresh.get\_thresh\_value(\"ID\_n\") thresh.close\_wb() \# close
threshold workbook def \_\_call\_\_(self): pass

Valid strings are either string of: . The function is a routine of the
class which is stored in `LifespanDesign/cThresholdDirec tor.py`.
Modifications of the class are not recommended and threshold values
should be modified in the spreadsheet
`LifespanDesign/.templates/thresholdvalues.xlsx` (see
Sec. [2.3](#sec:modthresh){reference-type="ref"
reference="sec:modthresh"}).

\clearpage
If the new feature has subfeatures, the following template applies:

class NewFeature(Subfeature\_1, Subfeature\_2, \..., Subfeature\_i, \...
Subfeature\_n): \#\# This is the Newfeature class inheriting from
Subfeature\_1 to Subfeature\_n. def \_\_init\_\_(self, subfeature):
self.lf = True \# identify if lifespan map applies self.ds = False \#
identify if design map applies if subfeature == 'subfeature\_1':
Subfeature\_1.\_\_init\_\_(self) if subfeature == 'subfeature\_2':
Subfeature\_2.\_\_init\_\_(self) if subfeature == 'subfeature\_i':
Subfeature\_i.\_\_init\_\_(self) if subfeature == 'subfeature\_n':
Subfeature\_n.\_\_init\_\_(self) def \_\_call\_\_(self): pass

Then, subfeature need to be defined, e.g., in an external file called
`cNewSubFeature.py` (if so, add at the top of `cFeatureLifespan.py`),
according to the following class-template and for each subfeature ().
Please note that the lifespan and design properties are already assigned
in the inheriting feature class.

class NewSubFeature\_i(): \#\# This is the NewSubFeature\_i class. def
\_\_init\_\_(self): self.parameter\_list = \[\"PAR1\", \"PAR2\", \...,
\"PARi\", , \"PARn\"\] \# Respect Hierarchy!; example: PAR1 = \"hyd\"
self.shortname = \"max6ch\" thresh = ThresholdDirector(self.shortname)
\# instantiate reader of threshold values \#\# uncomment and adapt
follow line if PAR = mu applies \# self.mu\_bad =
thresh.get\_thresh\_value(\"mu\_bad\") \# self.mu\_good =
thresh.get\_thresh\_value(\"mu\_good\") \# self.mu\_method =
thresh.get\_thresh\_value(\"mu\_method\") self.threshold\_1 =
thresh.get\_thresh\_value(\"ID\_1\") self.threshold\_2 =
thresh.get\_thresh\_value(\"ID\_2\") \... self.threshold\_i =
thresh.get\_thresh\_value(\"ID\_i\") \... self.threshold\_n =
thresh.get\_thresh\_value(\"ID\_n\") thresh.close\_wb() \# close
threshold workbook def \_\_call\_\_(self): pass
