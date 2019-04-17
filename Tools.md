# Additional River Architect Tools

In brief: Commandline scripts for creating input rasters for `conditions`.

***

Beyond the fully automated generation of many Raster and shapefile types for stream design and restoration, an additional Toolbox is available that helps to prepare input files such as detrended digital elevation models, depth to groundwater Rasters or flow duration curves. Moreover, routines for the hydraulic design of pool-riffle sequences or flood analysis are available, where the flood analysis applies to the U.S. Army Corps of Engineers' [`HEC-SPP`][hecspp] software. The *Tools* routines are located in `RiverArchitect/Tools/`. Using the tool routines (*Python* files)requires basic knowledge of *Python* and manual modifications of particular codes.

# Scripts

## Main Tool scripts

Run the following scripts with Esri's *Python* environment (typically: `C:/Python27/ArcGISx6410.X`)

 - `make_annualpeak.py` prepares required input data for statistic flow analyses and with the U.S. Army Corps of Engineers' [`HEC-SPP`][hecspp] software.

 - `make_d2w.py` calculates depth to groundwater Rasters (uses `cDepth2Groundwater.py`).

 - `make_det.py` calculates detrended DEM Rasters (uses `cDetrendedDEM.py`).

 - `make_flowduration.py` creates flow duration curves (annual averages) for the assessment of AUA.

 - `make_mu.py` calculates instream morphological unit Rasters (uses `cMorphUnit.py`).

 - `morphologydesigner.py` creates design tables for self-sustaining pool-riffle channels (uses `cHydraulic.py` and `cPoolRiffle.py`).

 - `run_make_….bat` are a batchfiles that run `make_….py` on Windows x64.

 - `run_morphology_designer.bat` is a batchfiles that runs `morphology_designer.py` on Windows x64.
 

## Class and Function files

The code execution depends on the following folders and scripts:

 - `.templates` folder contains a template workbooks for multiple purposes.

 - `Products` folder contains results of any script in this folder.

 - `cDepth2Groundwater.py` provides routines for calculating depth to groundwater Rasters.

 - `cDetrendedDEM.py` provides routines for generating detrended DEM Rasters.

 - `cHydraulic.py` contains a class with routines for calculating cross-section-averaged flow characteristics.

 - `cInputOutput.py` contains classes required for reading and writing data, as well as calculation progress logging.

 - `cMorphUnit.py` provides routines for calculating instream morphological units ([Wyrick and Pasternack 2014][wyrick14b]).

 - `cPoolRiffle.py` provides routines for designing self-sustaining pool-riffle channels.

 - `fTools.py` is a set of functions used by other Python applications within this folder.
 

# Make Morphological Unit Rasters

The `make_mu.py` script calculates instream morphological unit Rasters according to [Wyrick and Pasternack (2014)][wyrick14].  The script requires:

 -  `cMorphUnit.py`;
 -  A flow velocity raster of the average annual low discharge;
 -  A flow depth raster of the average annual low discharge.


# Make Depth to Groundwater Rasters
The `make_d2w.py` script calculates a depth to the groundwater DEM.  The script requires:

The script requires:

 -  `cDepth2Groundwater.py`
 -  A terrain DEM (or DTM)
 -  A low-level discharge Raster.
 
The low-level discharge raster should correspond to the minimum annual flow, based on the assumption that the groundwater table in the vicinity of the river corresponds to its water surface elevation, and that the minimum annual discharge marks the moment of highest water stress for plants.

# Make Detrended DEM Rasters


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