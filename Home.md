Welcome to the River Architect ![logo](https://github.com/sschwindt/RiverArchitect/raw/master/images/logo_small.ico) Wiki
======================================================
<details><summary> Table of Contents </summary><p>

1. [Setup River Architect][1]
   - [Installation](Installation#started)
   - [Program file structure](Installation#structure)
   - [Setup code environment](Installation#raenv)
   - [Requirements](Installation#req)
   - [Logfiles](Installation#logs)
1. [Get started, terminology and signposts][2]
   - [Welcome and **Condition** creation](Signposts#getstarted)
   - [Manage *Conditions* and folders](Signposts#conditions)
   - [Geofile conventions](Signposts#terms)
   - [Prepare input Rasters](Signposts#inputs)
   - [River **Reach** definitions](Signposts#introsetreaches)
1. Modules
   - Lifespan mapping with the [`LifespanDesign` module][3]
     * [Parameter hypothesis](LifespanDesign-parameters)
     * [River design and restoration **features**](River-design-features)
     * [Input definition files](LifespanDesign-input-files)
     * [Code extension and modification](LifespanDesign-code)
   - Identification of best-performing design features with the [`MaxLifespan` module][4]
     * [Quick GUIde](MaxLifespan#actgui)
     * [Working principles](MaxLifespan#actprin)
     * [Code extension and modification](MaxLifespan#actcode)
   - Modify terrain and quantify terraforming with the [`ModifyTerrain` module][5]
     * [Quick GUIde](ModifyTerrain#mtgui)
     * [**Reach definitions**](ModifyTerrain#mtsetreaches)
     * [Working principles](ModifyTerrain#mtprin)
     * [Code extension and modification](ModifyTerrain#mtcode)
   - Assess habitat with the [`HabitatEvaluation` module][6]
     * [Quick GUIde](HabitatEvaluation#hegui)
     * [Working principles](Habitat-working-principles#heprin)
     * [Predefined **Fish** species](HabitatEvaluation#hefish)
     * [Edit Fish template](Fish-modification#hecode)
   - Make eco-morphological assessments of river conditions with the [`EcoMorphology` module][60]
     * Implementation pending.
   - Make shovel-ready project plans and tables with the [`ProjektMaker` module][7]
     * [Quick GUIde](ProjectMaker#pmquick)
     * [**Cost** quantity assessment](ProjectMaker#pmcq)
     * [Ecological benefit assessment (Calculate **AUA**)](ProjectMaker#pmaua)
   - [`Tools`][8] prepare input files
     * [Morphological Unit raster preparation](Tools#make-morphological-unit-rasters)
     * [Depth to Groundwater raster preparation](Tools#make-depth-to-groundwater-rasters)
     * [Detrended DEM preparation](Tools#make-detrended-dem-rasters)
1. [FAQ][9]
1. [Troubleshooting and Error message handling][10]
     * [How to troubleshoot](Troubleshooting#howto)
     * [Error messages](Troubleshooting#error-messages)
     * [Warning messages](Troubleshooting#warning-messages)

</p></details>

***

[*River Architect*](https://github.com/sschwindt/RiverArchitect/raw/master/docs/RiverArchitect.pdf) serves for the GIS-based planning of habitat enhancing river design features regarding their lifespans, parametric characteristics, optimum placement in the terrain, and ecological benefit. A main graphical user interface (GUI) provides five modules for generating lifespan and design maps, action (optimum lifespan) maps, terrain modification (terraforming) assessment of digital elevation models (DEM), habitat evaluation, and project cost-benefit analyses.\
[**Lifespan maps**][3] indicate the expected longevity of restoration features as a function of terrain change, morphological characteristics, and 2D hydrodynamic modeling results. **Design maps** are a side product of [lifespan mapping][3] and indicate required feature dimensions for stability, such as the minimum required size of angular boulders to avoid their mobilization during floods (more information in [Schwindt et al.2019][11]).\
**Best lifespan maps** result from the comparison of lifespan and design maps of multiple restoration features and assign features with the highest longevity to each pixel of a raster. Thus, the [**Max Lifespan**][4] module assess optimum features as a function of highest lifespans among comparable feature groups such as terraforming or vegetation planting species.\
The [**Modify Terrain**][5] module prepares DEMs of particular reaches for or after the virtual application of stream restoration features. Moreover, this module can compare \"exiting\" (pre-project) and \"with implementation\" (post-feature application) Rasters to determine required earth movement (terraforming) works.\
The [**Habitat Evaluation**][6] module applies a user-defined set of discharges for the spatial evaluation of the habitat suitability index (*HSI*). The hydraulic habitat suitability results from 2D hydrodynamic numerical model outputs of flow depth and velocity. In addition, the option \"cover\" can be used to assess cobble, boulder, vegetation and streamwood habitats.\
The [**Project Maker**][7] module evaluates the costs for gained area in usable habitat for target fish species and lifestages. A unit cost workbook provides relevant costs and the gain in usable habitat area results from the *Habitat Evaluation* module.\
A set of [**Tools**][8] provides console Python scripts to generate required input files and to support terraforming drawing efforts.\
The flowchart below illustrates the application principle of *River Architect*'s modules and external input data for designing river modification and habitat enhancing projects. The modules and tool-scripts can also be individually applied for other purposes than suggested in the flowchart.

![flowchart](https://github.com/sschwindt/RiverArchitect/raw/master/images/flowchart.png)

The procedure of project design following the flowchart involves the following steps:

1.  Generate a terrain elevation model (DEM).

2.  Determine relevant discharges for 2D hydrodynamic modeling:

    -   At least three annual discharges describing the \"most of the time\" - situation of the considered river for habitat evaluation assessments. *River Architect*'s *Tools* contain scripts for generating flow duration curves from gaging station data.

    -   At least three flood discharges against which potential [restoration features](River-design-features) have to withstand (determine lifespan intersects).

3.  Run a 2D hydrodynamic model (steady) with all determined discharges to generate hydraulic snap-shots of the river.

4.  Compile a raster database of existing (pre-project) river conditions, including (see [details](Signposts#conditions)):

    -   A detrended digital elevation model (see *River Architect*'s *Tools*);

    -   Flow depth and velocity for multiple discharges Rasters from 2D hydrodynamic modeling (see [Signposts](Signposts#conditions));

    -   A substrate map (`dmean` for metric or `dmean_ft` for U.S. customary units); relevant methods are described in [Detert et al. (2018)][12]; [Stähly et al. (2017)][13]; and [Jackson et al. (2013)][14];

    -   Datasets that can be used to assess design feature stability, such as [side channel design criteria](River-design-features#sidechnl);

    -   Terrain change Rasters (Topographic Change Detection or DEM differencing according to [Wyrick and Pasternack 2016][15]);

    -   A depth to groundwater table Raster (see *River Architect*'s [*Tools*][8]);

    -   A morphological unit Raster (see *River Architect*'s [*Tools*][8] applying methods from [Wyrick and Pasternack (2014)][16]).

5.  Apply [*LifespanDesign*][3] module to [framework (terraforming) features](River-design-features#featoverview).

6.  *LifespanDesign* maps and expert assessment serve for the identification of relevant [framework (terraforming) features](River-design-features#featoverview).

7.  Iterative terraforming application (if relevant):

    -   Use the [*ModifyTerrain*][5] module for systematic terrain [grading](River-design-features#grading) or [broaden the river bed](River-design-features#berms), however, adaptations are required and computer-aided design must be manually applied to modify the existing (pre-project) DEM, where the [*Tools*][8] provide assistance for designing self-sustaining pool-riffle channels.

    -   Re-compile the flow depth an velocity maps (re-run 2D model) with the modified DEM, where the *Tools* provide routines for converting between raster types.

    -   Verify the suitability of the modified DEM (e.g., barrier height to ensure flood safety); if the verification show weaknesses, adapt the terraforming and re-compile the flow depth and  velocity maps until terraforming is satisfactory.

    -   Use the *ModifyTerrain* module for comparing pre- and post-project DEMs to determine required excavation and fill volumes.

8.  Apply the [*LifespanDesign*][3] module to [vegetation plantings](River-design-features#plants) and [(other) bioengineering features](River-design-features#bioeng) based on the terraformed DEM (or the original DEM if no terraforming applies).

9.  Use the [*MaxLifespan*][4] module to identify best performing (highest  lifespan) [vegetation plantings](River-design-features#plants) and [(other) bioengineering features](River-design-features#bioeng).

10. If the soils are too coarse, apply the maintenance feature of ["incorporate fine sediment in soils"](River-design-features#finesed) to ensure that planned vegetation plantings can grow.

11. If gravel augmentation methods are applicable: Consecutively apply the [*LifespanDesign*][3] and [*MaxLifespan*][4] modules to [maintenance / connectivity features](River-design-features#featoverview) to foster self-sustaining, artificially created morphological patterns within the terraforming process.\
    If gravel is added in-stream, re-run the numerical model for the assessment of [gravel stability](River-design-features#rocks) with the [*LifespanDesign*][3] module and the combined habitat suitability with the [*HabitatEvaluation*][6] module to compare the **A**nnually **U**sable habitat **A**rea (**AUA**) before and after restoration.

12. Use the [*HabitatEvaluation*][6] to assess the *"existing"* (pre-project) and *"with implementation"* (post-project) habitat suitability in terms of annually usable habitat area (AUA).

13. Use the [*ProjectMaker*] to calculate costs, net gain in AUA, and their ratio as a metric defining the project trade-off.

The working principles of the [*LifespanDesign*][3], [*MaxLifespan*][4], [*ModifyTerrain*][5], [*HabitatEvaluation*][6], and [*ProjectMaker*][7] modules are explained on their own Wiki pages. The differentiation between [terraforming (framework)](River-design-features#featoverview), [vegetation plantings and other bioengineering](River-design-features#featoverview), and [connectivity/maintenance features](River-design-features#featoverview) is described within the [LifespanDesign Wiki](River-design-features). The [[Signposts]] Wiki describes the file organization and environment of *River Architect*.

***

[1]: https://github.com/sschwindt/RiverArchitect/wiki/Installation
[2]: https://github.com/sschwindt/RiverArchitect/wiki/Signposts
[3]: https://github.com/sschwindt/RiverArchitect/wiki/LifespanDesign
[4]: https://github.com/sschwindt/RiverArchitect/wiki/MaxLifespan
[5]: https://github.com/sschwindt/RiverArchitect/wiki/ModifyTerrain
[6]: https://github.com/sschwindt/RiverArchitect/wiki/HabitatEvaluation
[60]: https://github.com/sschwindt/RiverArchitect/wiki/EcoMorphology
[7]: https://github.com/sschwindt/RiverArchitect/wiki/ProjectMaker
[8]: https://github.com/sschwindt/RiverArchitect/wiki/Tools
[9]: https://github.com/sschwindt/RiverArchitect/wiki/FAQ
[10]: https://github.com/sschwindt/RiverArchitect/wiki/Troubleshooting
[11]: https://www.sciencedirect.com/science/article/pii/S0301479718312751
[12]: http://www.sciencedirect.com/science/article/pii/S1001627918300350
[13]: https://ascelibrary.org/doi/abs/10.1061/%28ASCE%29HY.1943-7900.0001286
[14]: http://www.yubaaccordrmt.com/Annual$\%$20Reports/Mapping$\%$20and$\%$20Modeling/LYRsubstrate20131218.pdf
[15]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.3854
[16]: http://www.sciencedirect.com/science/article/pii/S0169555X14000099
