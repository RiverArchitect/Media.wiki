# Getting started
***
- [Prepare file structure](#rastruct)
- [Program environment setup and batchfile modification](#raenv)
- [Welcome GUI](#welcomegui)
- [Conditions, input Rasters and folder management](#conditions)
- [Define River Reaches](#define)
***

## Prepare file structure<a name="rastruct"></a>

Start with copying the template file structure (which may correspond to a `New River` - folder) in *River Architect* and to rename the copy corresponding to the name of the analyzed river.


## Program environment setup and batchfile modification<a name="raenv"></a>

The package is designed for an ArcGIS Python **x64** interpreter (ArcGIS 10.5 or higher -- older versions use the standard ArcGIS `python.exe`). Not that the sample files were generated with ArcGIS 10.6 and require that version. The appropriate Windows (x64) `python` interpreter is typically stored in `"C:\Python27\ ArcGISx64XX.X\python.exe"`. Please note the importance of using the **x64** version: The 32-bit version will result in `ERROR 999998: Unexpected Error`.\
Before launching the *River Architect* package for the first time, the batch files need to be adapted to the system environment. On **Windows**, set the batch file environment as follows:

1.  Right-click on `Start_River_Architect.bat` and choose *Edit* (*with Texteditor*) or *Open with \...* and choose a *Texteditor* software.

2.  Check, and if necessary, replace the path to the good python interpreter:\
    *Default:* `"C:\Python27\ArcGISx64XX.X\python.exe"`

3.  The string `\%cd\%` automatically points to the folder where the GUI is located.

4.  Save `LAUNCHRiver ArchitectWINx64.bat` and close *Texteditor*.

5.  Set default application to open input file type documents ([`*.inp` files](LifespanDesign-input-files)):\
    *Go to folder `...\River Architect\LifespanDesign\.templates\` and right-click on `mapping.inp` to access the menu `Open with ...`. Choose any text editor, such as `Notepad`, `Texteditor` or `Notepad++` and click `OK`*.

Apply the procedure repetitively to the `LAUNCH_Windows_x64.bat`-files stored in the module sub-folders for setting individual launches. Adapt the directories of the GUI creator according to the corresponding module GUI maker ending on `...gui.py`.\
There is no standard easy way to import ArcGIS' `arcpy` package in Python running on UNIX platforms (Apple or Linux). Future versions of *River Architect* aim at using other packages for geodata processing, which will also run on UNIX platforms (we are currently experimenting with `gdal` and `qgis.core`).\
After editing the batch files, launch *River Architect* by double-clicking on `Start_River_Architect.bat`.

## Welcome GUI<a name="welcomegui"></a>

*River Architect* starts in a GUI that is stored in `river_architect_gui.py`. The GUI contains five buttons to launch one
of the package modules. The main window will close once one of the modules is selected. The options of the module GUIs are described in the corresponding chapters (see "Quick GUIde to ...").\
Alternatively, modules can be individually launched by double-clicking on the `LAUNCH_Windows_x64.bat` in the module folders. Moreover, the lifespan and design map module can be executed as a standalone python script.

![ragui](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start.PNG)

# Conditions, input Rasters and folder management<a name="conditions"></a>

A *condition* folder filled with Rasters corresponding to the analyzed situation needs to be prepared in `RiverArchitect /01_Conditions/` folder. For example, if feature lifespans need to be assessed based on the situation in the year 2008, the condition folder name is `2008` and the Raster input folder is `/01_Conditions/2008/`. The `condition` name may NOT include any SPACE character and the initial condition should start with a 4-digit year.\
The five modules provide options to process input data according to the defined starting condition year. The modules create output folders beginning with the 4-digit year and automatically append [feature layer](River-design-features) and [reach](ModifyTerrain#mtsetreaches) information.\
The input Rasters need to be in **GeoTIFF** (*.tif*) format, notably, a `raster_name.tif` file. _Note that River Architect is designed to also handle Esri's GRID format, but the primary raster file type should be GeoTIFF_. Depth Raster names must start with `h` and velocity Raster names must start with `u`, followed by a three digit discharge `QQQ`, which is independent of the unit system. If the discharge is larger than 1000 m³/s (or 1000 cfs), the letter `k` must be appended. For example, a flow depth Raster associated with a discharge of 55 m³/s needs to be called `h055.tif` and a velocity Raster associated with a discharge of 11000 m³/s needs to be called `u011k.tif`. Likewise, a flow depth Raster associated with a discharge of 55 cfs needs to be called `h055.tif`. Thus, the Raster names ignore discharge digits after the decimal point for discharges smaller than 1000 m³/s or cfs and three digits to the left of the decimal point for discharges larger than 1000 m³/s or cfs. Moreover, every flow depth Raster requires a matching velocity Raster and vice verse; e.g., `h055.tif` requires a Raster called `u055.tif`.\
The package does not consider pixels with `noData` values and *River Architect* has its own routines to handle `noData` during the calculation. To ensure computation stability and pertinence, the hydraulic input Rasters (flow depth and flow velocity) need to be fitted manually to assign zero values to `noData` pixels, even in the absence of water. This can be achieved with the following formula either in python using the `arcpy.sa` package or in *ArcGIS* Desktop using the `Raster Calculator` (for discharges larger than 1000 m³/s or cfs and for flow depth and velocity):\

```python
Con((IsNull(”hXXXk.tif”)== 1), (IsNull(”hXXXk.tif”)∗ 0), Float(”hXXXk.tif”)) for flow depth and Con((IsNull(”uXXXk.tif”)== 1), (IsNull(”uXXXk.tif”)∗ 0), Float(”uXXXk.tif”))
```

The `XXX` values indicate that the formulae need to be applied to all `h` and `u` Rasters.\
Relevant Raster names for calculation are defined in an input file ([`.inp`](LifespanDesign-input-files)) of the [*LifespanDesign*][3] module (input section see for details and definitions). More Rasters indicating morphological units (e.g., [Wyrick and Pasternack 2014][wyrick14]) or topographic change (e.g., [Carley et al. 2012][carley12]) as well as a detrended digital elevation model (DEM), surface grain size estimate and a depth to groundwater Raster are (optionally) required. The input preparation [*Tools*][8] `maked2w.py`, `makedet.py` and `makemu.py` can be used to generate depth to groundwater, detrended DEM and morpholoical units Rasters, respectively.\
A sample case is provided with the *River Architect* installation files. The input files of the sample case (defined in the [*.inp* files](LifespanDesign-input-files)) represent a patch of the lower Yuba River in 2008. The sample case includes a set of Rasters for flood scenarios corresponding to flood return periods of <1.0 year, 1.2 years, 2.5 years, 4.7 years and 12.7 years, as well as a couple of annual discharges for habitat assessments. The below listed Rasters are available in GeoTIFF format in `01_Conditions/2008_rrr/` for the sample case `condition` = `2008_rrr`. *Italic font* indicates *optional* Rasters, which are, however, recommended to use because they significantly increase the pertinence of lifespan maps; Rasters written in **bold font** font are **required** for *River Architect* to work. The Raster names correspond to the above-described naming conventions.\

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

Some parameters, such as the dimensionless bed shear stress or the mobile grain size, can be directly computed from the flow velocity, depth, and present grain size. Additional input Rasters could be used for every parameter to shorten calculation duration, but this approach required large storage capacity on the hard disk and it is less flexible regarding computation methods. Therefore, the *River Architect* uses its own routines for calculating parameters such as the dimensionless bed shear stress or mobile grain sizes.

# <a name="define"></a>River Reach Definitions<a name="introsetreaches">

Particular rivers or reaches for the analysis can be defined from the [*LifespanDesign*][3] and [*ModifyTerrain*][5] GUIs, referring to:\
`ModifyTerrain/.templates/computationextents.xlsx`\
The [*ModifyTerrain*][5] and [*LifespanDesign*][3] modules provide options for reach differentiation and limit calculations to defined particular reaches. These limitations are automatically used by the other modules.
This subdivision of the computation domain enables the analysis of up to eight reaches per copy of *River Architect*. The below figure illustrates the workbook spreadsheet for reach delineation.
![reache](https://github.com/sschwindt/RiverArchitect/raw/master/images/computation_extents_illu.jpg)
Changes can be effected by clicking on the `Reaches` dropdown menu and then `DEFINE REACHES`, or directly in the folder `ModifyTerrain/.templates/`.

If the workbook is accidentally deleted or irreparable, incorrect modifications were made, there is an offline backup copy available:\
`ModifyTerrain/.templates/computatio_nextents - Copy.xlsx`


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