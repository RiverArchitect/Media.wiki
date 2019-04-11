# Getting started
***
- [Prepare file structure](#prepare-file-structure)
- [Program environment setup and batchfile modification](#program-environment-setup-and-batchfile-modification)
- [Welcome GUI](#welcome-gui)
- [River Design and Restoration features](#featoverview)
- [Conditions, input Rasters and folder management](#conditions--input-rasters-and-folder-management)
- [Define Reaches and Features](#define)
  * [Set Reaches](#introsetreaches)
  * [Define or modify features](#modfeat)

***

## Prepare file structure 

Start with copying the template file structure (which may correspond to a `New River` - folder) in *River Architect* and to rename the copy corresponding to the name of the analyzed river.


## Program environment setup and batchfile modification

The package is designed for an ArcGIS Python **x64** interpreter (ArcGIS 10.5 or higher -- older versions use the standard ArcGIS `python.exe`). Not that the sample files were generated with ArcGIS 10.6 and require that version. The appropriate Windows (x64) `python` interpreter is typically stored in `"C:\Python27\ ArcGISx64XX.X\python.exe"`. Please note the importance of using the **x64** version: The 32-bit version will result in `ERROR 999998: Unexpected Error`.\
Before launching the *River Architect* package for the first time, the batch files need to be adapted to the system environment. On **Windows**, set the batch file environment as follows:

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

Apply the procedure repetitively to the `LAUNCH_Windows_x64.bat` stored in the modules sub-folders for setting individual launches. Adapt the directories of the GUI creator according to the corresponding module GUI maker ending on `...gui.py`.\
There is no standard easy way to import ArcGIS' `arcpy` package in Python running on UNIX platforms (Apple or Linux). Future versions of *River Architect* aim at using other packages for geodata processing, which will also run on UNIX platforms (we are currently experimenting with `gdal` and `qgis.core`).\
After editing the batch files, launch *River Architect* by double-clicking on `Start_River_Architect.bat`.

## Welcome GUI

*River Architect* starts in a GUI that is stored in `river_architect_gui.py`. The GUI contains five buttons to launch one
of the package modules. The main window will close once one of the modules is selected. The options of the module GUIs are described in the corresponding chapters (see "Quick GUI to ...").\
Alternatively, modules can be individually launched by double-clicking on the `LAUNCH_Windows_x64.bat` in the module folders. Moreover, the lifespan and design map module can be executed as a standalone python script.

![ragui](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start.PNG)

# <a name="featoverview"></a>River Design and Restoration features

The *River Architect* package differentiates between feature layers that actively modify the terrain (terraforming features), vegetation plantings features as well as (soil-) bioengineering features that provide direct aid for habitat enhancement or stabilize terrain modifications, and features that maintain artificially created, habitat enhancing morphological units (maintenance features). The features can be modified in the [LifespanDesign][3] module's thresholds workbook (`.../RiverArchitect/LifespanDesign/.templates/thresholdvalues.xlsx`), which can be open from the GUIs whenever needed. Changes in this workbook should limit to cells with `INPUT`-type formatting and only `Feature Names` and `FeatureID`s of vegetation plantings should be modified. Other modifications may cause calculation instabilities or program crashes. The following list provides an overview on default features, where *shortname*s occur in output file names of Rasters, layouts, PDF-maps, and spreadsheets and plantings

-   **Terraforming features** modify the terrain elevation:

    -   Backwater, representative for swale and slackwater creation (*shortname: backwt*)

    -   Berm Setback (Widening, *shortname: widen*)

    -   Grading of terrain (Bar and Floodplain Lowering *shortname: grade*)

    -   Side Cavities (Bank Scalloping or Groins, *shortname: sideca*)

    -   Side Channels, representative for Anabranches, Multithread- or Anastomosed Channels and Flood Runners (*shortname: sidech*)

-   **Plantings features** are up to four vegetation plantings that can be defined in the [*LifespanDesign*][3] module's `thresholdvalues.xlsx` workbook. The default plant species are (can be modified, except for the fields that are marked for input in the thresholds workbook):

    -   (Fremont) Cottonwood (*Populus Fremontii*, *shortname: cot*)

    -   Box Elder (*Acer Negundo*, *shortname: box*)

    -   White Alder (*Alnus Rhombifolia*, *shortname: whi*)

    -   Willows (*Salix Goodingii / various*, *shortname: wil*)

-   **Other bioengineering features** have a direct effect on habitat suitability and stabilize terrain modifications (framework features). These features are considered:

    -   Streamwood, engineered log jams (ELJ) and large woody material (LWM) placement including rootstocks (*shortname: elj*)

    -   Angular boulders (rocks), representative for bolder or rock placements (*shortname: rocks*)

    -   Other soil-bioengineering for terrain (slope) stabilization comprise for instance brush layers and / or fascines

-   **Longitudinal connectivity features** enhance the stability of (artificial) river systems that result from the above feature applications:

    -   Sediment Replenishment for restoring sediment continuity (instream, *shortname: gravin*)

    -   Stockpiles of gravel or Gravel Augmentation  for restoring sediment continuity(on banks or floodplain, *shortname: gravou*)

    -   Incorporation of Fine Sediment in soils to increase the survivorship of plantings (*shortname: fines*)
   
    -   Flow controls are only indirectly considered in the [*HabitatEvaluation*][6] module, where discharges drive habitat suitability

    -   Dam removal and the removal of other lateral barriers (e.g., ground sills) are currently not considered in *River Architect*

In addition, the package provides the option of limiting restoration feature maps to zones of low habitat suitability (see details in the descriptions of the [*HabitatEvaluation*][6] module.

# Conditions, input Rasters and folder management

A *condition* folder filled with Rasters corresponding to the analyzed situation needs to be prepared in `RiverArchitect /01_Conditions/` folder. For example, if feature lifespans need to be assessed based on the situation in the year 2008, the condition folder name is `2008` and the Raster input folder is `/01Conditions/2008/`. The `condition` name may NOT include any SPACE character and the initial condition should start with a 4-digit year.\
The five modules provide options to process input data according to the defined starting condition year. The modules create output folders beginning with the 4-digit year and automatically append [feature layer](#modfeat) and [reach][5] information.\
The input Rasters need to be in **GeoTIFF** (*.tif*) format, notably, a `rastername.tif` file. _Note that River Architect is designed to also handle Esri's GRID format, but the primary raster file type should be GeoTIFF_. Depth Raster names must start with `h` and velocity Raster names must start with `u`, followed by a three digit discharge `QQQ`, which is independent of the unit system. If the discharge is larger than 1000 m³/s (or 1000 cfs), the letter `k` must be appended. For example, a flow depth Raster associated with a discharge of 55 m³/s needs to be called `h055.tif` and a velocity Raster associated with a discharge of 11000 m³/s needs to be called `u011k.tif`. Likewise, a flow depth Raster associated with a discharge of 55 cfs needs to be called `h055.tif`. Thus, the Raster names ignore discharge digits after the decimal point for discharges smaller than 1000 m³/s or cfs and three digits to the left of the decimal point for discharges larger than 1000 m³/s or
cfs. Moreover, every flow depth Raster requires a matching velocity Raster and vice verse; e.g., `h055.tif` requires a Raster called `u055.tif`.\
The package does not consider pixels with `noData` values and *River Architect* has its own routines to handle `noData` during the calculation. To ensure computation stability and pertinence, the hydraulic input Rasters (flow depth and flow velocity) need to be fitted manually to assign zero values to `noData` pixels, even in the absence of water. This can be achieved with the following formula either in python using the `arcpy.sa` package or in *ArcGIS* Desktop using the
`Raster Calculator` (for discharges larger than 1000 m³/s or cfs and for flow depth and velocity):\

```python
Con((IsNull(”hXXXk.tif”)== 1), (IsNull(”hXXXk.tif”)∗ 0), Float(”hXXXk.tif”)) for flow depth and Con((IsNull(”uXXXk.tif”)== 1), (IsNull(”uXXXk.tif”)∗ 0), Float(”uXXXk.tif”))
```

The `XXX` values indicate that the formulae need to be applied to all `h` and `u` Rasters.\
Relevant Raster names for calculation are defined in an input file (`.inp`) of the [*LifespanDesign*][3] module (input section see for details and definitions). More Rasters indicating morphological units (e.g., [Wyrick and Pasternack 2014][wyrick14]) or topographic change (e.g., [Carley et al. 2012][carley12]) as well as a detrended digital elevation model (DEM), surface grain size estimate and a depth to groundwater Raster are (optionally) required. The input preparation [*Tools*][8] `maked2w.py`, `makedet.py` and `makemu.py` can be used to generate depth to groundwater, detrended DEM and morpholoical units Rasters, respectively.\
A sample case is provided with the *River Architect* installation files. The input files of the sample case (defined in the *.inp* file) represent a patch of the lower Yuba River in 2008. The sample case includes a set of Rasters for flood scenarios corresponding to flood return periods of <1.0 year, 1.2 years, 2.5 years, 4.7 years and 12.7 years, as well as a couple of annual discharges for habitat assessments. The below listed Rasters are available in GeoTIFF format in `01_Conditions/2008_rrr/` for the sample case `condition` = `2008_rrr`. *Italic font* indicates *optional* Rasters, which are, however, recommended to use because
they significantly increase the pertinence of lifespan maps; Rasters written in **bold font** font are **mandatory**. The Raster names correspond to the above-described naming conventions.\

| **Flow velocity** (in fps or m/s):  |           |                                             | **Flow depth** (in ft or m):       |               |                                                                          |
|---------------------------------|-----------|---------------------------------------------|--------------------------------|---------------|--------------------------------------------------------------------------|
| -                               |  u530     | for habitat evaluation                      | -                              |  h530         | for habitat evaluation                                                   |
| -                               |  u700     | for habitat evaluation                      | -                              |  h700         | for habitat evaluation                                                   |
| -                               |  u880     | for habitat evaluation                      | -                              |  h88          | for habitat evaluation                                                   |
| -                               |  u001k    | for habitat evaluation and flood velocities | -                              |  h001k        | for habitat evaluation and flood velocities                              |
| -                               |  u005k    | years flood velocities                      | -                              |  h005k        | years flood depths                                                       |
| -                               |  u021k    | years flood velocities                      | -                              |  h021k        | years flood depths                                                       |
| -                               |  u042k    | years flood velocities                      | -                              |  h042k        | years flood depths                                                       |
| -                               |  u084k    | years flood velocities                      | -                              |  h084k        | years flood depths                                                       |
| -                               |  u110k    | years flood velocities                      | -                              |  h110k        | years flood depths                                                       |
| *Topographic change* (in ft):     |           |                                             | **Depth two water table** (in ft): |               |                                                                          |
| -                               |  dodfill  | 6-years deposition heights                  | -                              | d2w           | referring to a baseflow of  15 m³/s (530 cfs)                            |
| -                               |  dodscour | 6-years scour depths                        |                                |               |                                                                          |
| **Morphological Units (string):**   |           |                                             | **D mean** valley (in ft):         |               |                                                                          |
| -                               |  mu       | generated with make mu.py                   | -                              |  dmean\_ft     | mean valley grain size                                                   |
| DEM (in ft a.s.l.):             |           |                                             | **DEM detrended** (in ft):         |               |                                                                          |
| -                               |  dem      | *Digital Elevation Model*                     | -                              |  dem\_detrend  | generated with make det.py                                               |
| *Side channel*                    |           |                                             | *Wildcard*                       |               |                                                                          |
| -                               |  sidech   | *Side channel delineation*                    | -                              |  wild         | 0/nodata (= off) and 1 (= on) values for any purpose to confine analyses |

Some parameters, such as the dimensionless bed shear stress or the mobile grain size, can be directly computed from the flow velocity, depth, and present grain size. Additional input Rasters could be used for every parameter to shorten calculation duration, but this approach required large storage capacity on the hard disk and it is less flexible regarding computation methods. Therefore, the *River Architect* uses its own routines for calculating parameters such as the dimensionless bed
shear stress or mobile grain sizes.

# <a name="define"></a>Define Reaches and Features

## <a name="introsetreaches"></a>Set Reaches

Particular rivers or reaches for the analysis can be defined from the [*LifespanDesign*][3] and [*ModifyTerrain*][5] GUIs, referring to:\
`ModifyTerrain/.templates/computationextents.xlsx`\
The [*ModifyTerrain*][5] and [*LifespanDesign*][3] modules provide options for reach differentiation and limit calculations to defined particular reaches. These limitations are automatically used by the other modules.
This subdivision of the computation domain enables the analysis of up to eight reaches per copy of *River Architect*. The below figure illustrates the workbook spreadsheet for reach delineation.
![reache](https://github.com/sschwindt/RiverArchitect/raw/master/images/computation_extents_illu.jpg)
Changes can be effected by clicking on the `Reaches` dropdown menu and then `DEFINE REACHES`, or directly in the folder
`ModifyTerrain/.templates/`.

If the workbook is accidentally deleted or irreparable, incorrect modifications were made, there is an offline backup copy available:\
`ModifyTerrain/.templates/computationextents - Copy.xlsx`

## <a name="modfeat"></a>Define or modify features

The [*LifespanDesign*][3] module uses a spreadsheet to read threshold value for feature failures. This spreadsheet additionally defines feature names and features IDs, which can be modified if needed. The spreadsheet
can be accessed either by clicking on the [*LifespanDesign*][3] GUI's The "Modify survival threshold values" button or directly from:\
`/RiverArchitect/LifespanDesign/.templates/thresholdvalues.xlsx`\
Modifications of feature IDs and names require careful consideration because the packages apply analysis routines as a function of the features *Python* classes. Changing feature names and parameters and IDs only provides the possibility of renaming features and modifying threshold values, as well as the unit system. The feature IDs are internal abbreviations, which also determine the names of output Rasters, shapefiles, and maps. Editing feature evaluations (e.g., adding
an analysis routines) requires changes in the *Python* code as explained on the [*LifespanDesign*][3] pages.\
The workbook enables changing vegetation plantings species in columns `J` to `M`. The following columns are associated with distinct feature layers (cf. definitions in the [feature overview section](#featoverview)) in the workbook:

-   Terraforming features: Columns `"E"`, `"F"`, `"G"`, `"H"`, `"I"`.

-   Plant features: Columns `"J"`, `"K"`, `"L"`, `"M"`.

-   Other Bioengineering features: Columns `"N"`, `"O"`, `"P"`.

-   Maintenance features: Columns `"Q"`, `"R"`, `"S"`.

Detailed instructions for the usage of `thresholdvalues.xlsx` is provided in the [*LifespanDesign*][3] module, where also more information on threshold values is provided. If the spreadsheet is accidentally deleted or irreparable, incorrect modifications were made, there is an offline backup copy available:\
`/RiverArchitect/LifespanDesign/.templates/thresholdvalues - Copy.xlsx`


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
[carley12]: https://www.sciencedirect.com/science/article/pii/S0169555X12003819
[wyrick14]: https://www.sciencedirect.com/science/article/pii/S0169555X14000099