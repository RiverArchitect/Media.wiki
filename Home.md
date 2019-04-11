Welcome to the River Architect ![logo](https://github.com/sschwindt/RiverArchitect/raw/master/images/logo_small.ico) Wiki
==============================
**Table of Contents**
1. [Install River Architect][1]
1. [Getting started, terminology and signposts][2]
1. Modules
   * [Lifespan mapping with the `LifespanDesign` module][3]
   * [Identification of best-performing design features with the `MaxLifespan` module][4]
   * [Modify terrain and quantify terraforming with the `ModifyTerrain` module][5]
   * [Assess habitat with the `HabitatEvaluation` module][6]
   * [Make shovel-ready project plans and tables with the `ProjektMaker` module][7]
   * [`Tools` prepare input fils][8]
1. [FAQ][9]
1. [Troubleshooting and Error message handling][10]

***

*River Architect* serves for the GIS-based planning of habitat enhancing
stream restoration features regarding their lifespans, design
characteristics, optimum placement in the terrain, and ecological
benefit. A main graphical user interface (GUI) provides five modules for
generating lifespan and design maps, action (optimum lifespan) maps,
terrain modification (terraforming) assessment of digital elevation
models (DEM), habitat evaluation, and project cost-benefit analyses.\
[**Lifespan maps**][3] indicate the expected longevity of restoration
features as a function of terrain change, morphological characteristics,
and 2D hydrodynamic modeling results. **Design maps** are a side product
of [lifespan mapping][3] and indicate required feature dimensions for
stability, such as the minimum required size of angular boulders to
avoid their mobilization during floods (more information in [Schwindt et al.2019][11]).\
**Best lifespan maps** result from the comparison of lifespan and design
maps of multiple restoration features and assign features with the
highest longevity to each pixel of a raster. Thus, the [**Max Lifespan**][4]
module assess optimum features as a function of highest lifespans among
comparable feature groups such as terraforming or vegetation planting
species.\
The [**Modify Terrain**][5] module prepares DEMs of particular reaches for or
after the virtual application of stream restoration features. Moreover,
this module can compare \"exiting\" (pre-project) and \"with
implementation\" (post-feature application) Rasters to determine
required earth movement (terraforming) works.\
The [**Habitat Evaluation**][6] module applies a user-defined set of
discharges for the spatial evaluation of the habitat suitability index
(HSI). The hydraulic habitat suitability results from 2D hydrodynamic
numerical model outputs of flow depth and velocity. In addition, the
option \"cover\" can be used to assess cobble, boulder, vegetation and
streamwood habitats.\
The [**Project Maker**][7] module evaluates the costs for gained area in
usable habitat for target fish species and lifestages. A unit cost
workbook provides relevant costs and the gain in usable habitat area
results from the *Habitat Evaluation* module.\
A set of [**Tools**][8] provides console Python scripts to generate required
input files and to support terraforming drawing efforts.\
The flowchart below illustrates the application principle of
*River Architect*'s modules and external input data for designing
river modification and habitat enhancing projects. The modules and tool-scripts can also be
individually applied for other purposes than suggested in the
flowchart.\

![flowchart](https://github.com/sschwindt/RiverArchitect/raw/master/images/flowchart.png)

The procedure of project design following the flowchart involves the
following steps:

1.  Generate a terrain elevation model (DEM).

2.  Determine relevant discharges for 2D hydrodynamic modeling:

    -   At least three annual discharges describing the \"most of the
        time\" - situation of the considered river for habitat
        evaluation assessments. *River Architect*'s *Tools* contain
        scripts for generating flow duration curves from gaging station
        data.

    -   At least three flood discharges against which potential
        restoration features have to withstand (determine lifespan
        intersects).

3.  Run a 2D hydrodynamic model (steady) with all determined discharges
    to generate hydraulic snap-shots of the river.

4.  Compile a raster database of existing (pre-project) river
    conditions, including:

    -   A detrended digital elevation model (see *River Architect*'s
        *Tools*);

    -   Flow depth and velocity for multiple discharges Rasters from 2D
        hydrodynamic modeling (see
        Sec. [5](#sec:input){reference-type="ref"
        reference="sec:input"});

    -   A substrate map (`dmean` for metric or `dmeanft` for U.S.
        customary units); relevant methods are described in [Detert et al. (2018)][12]; [Stähly et al. (2017)][13]; and [Jackson et al. (2013)][14];

    -   Datasets that can be used to assess design feature stability,
        such as side channel design criteria (see descriptions of the [LifespanDesign module][3]);

    -   Terrain change Rasters (Topographic Change Detection or DEM
        differencing according to [Wyrick and Pasternack 2016][15]);

    -   A depth to groundwater table Raster (see *River Architect*'s
        *Tools*);

    -   A morphological unit Raster (see *River Architect*'s *Tools*
        applying methods from [Wyrick and Pasternack (2014)][16]).

5.  Apply *LifespanDesign* module to framework (terraforming) features.

6.  *LifespanDesign* maps and expert assessment serve for the
    identification of relevant terraforming features.

7.  Iterative terraforming application (if relevant):

    -   Use the *ModifyTerrain* module for systematic terrain grading or
        broaden the river bed, however, adaptations are required and
        computer-aided design must be manually applied to modify the
        existing (pre-project) DEM, where the *Tools* provide assistance
        for designing self-sustaining pool-riffle channels.

    -   Re-compile the flow depth an velocity maps (re-run 2D model)
        with the modified DEM, where the *Tools* provide routines for
        converting between raster types.

    -   Verify the suitability of the modified DEM (e.g., barrier height
        to ensure flood safety); if the verification show weaknesses,
        adapt the terraforming and re-compile the flow depth and
        velocity maps until terraforming is satisfactory.

    -   Use the *ModifyTerrain* module for comparing pre- and post
        project DEMs to determine required excavation and fill volumes.

8.  Apply the *LifespanDesign* module to vegetation plantings and
    (other) bioengineering features based on the terraformed DEM (or the
    original DEM if no terraforming applies).

9.  Use the *MaxLifespan* module to identify best performing (highest
    lifespan) vegetation plantings and bioengineering features.

10. If the soils are too coarse, apply the maintenance feature of
    \"incorporate fine sediment in soils\" to ensure that planned
    vegetation plantings can grow.

11. If gravel augmentation methods are applicable: Consecutively apply
    the *LifespanDesign* and *MaxLifespan* module to maintenance
    features to foster self-sustaining, artificially created
    morphological patterns within the terraforming process.\
    If gravel is added in-stream, re-run the numerical model for the
    assessment of gravel stability with the *LifespanDesign* module and
    the combined habitat suitability with the *HabitatEvaluation* module
    to compare the Annually Usable habitat Area before and after stream
    restoration.

12. Use the *HabitatEvaluation* to assess the \"existing\" (pre-project)
    and \"with implementation\" (post-project) habitat suitability in
    terms of annually usable habitat area (AUA).

13. Use the *ProjectMaker* to calculate costs, net gain in AUA, and
    their ratio as a metric defining the project trade-off.

The working principles of the [*LifespanDesign*][3], [*MaxLifespan*][4],
[*ModifyTerrain*][5], [*HabitatEvaluation*][6], and [*ProjectMaker*][7] modules are
explained in their own Wiki pages. The differentiation between terraforming (framework), planting and other bioengineering, and maintenance features is described on [Signposts pages][2], where also file organization and environement of *River Architect* are explained.

***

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
[11]: https://www.sciencedirect.com/science/article/pii/S0301479718312751
[12]: http://www.sciencedirect.com/science/article/pii/S1001627918300350
[13]: https://ascelibrary.org/doi/abs/10.1061/%28ASCE%29HY.1943-7900.0001286
[14]: http://www.yubaaccordrmt.com/Annual$\%$20Reports/Mapping$\%$20and$\%$20Modeling/LYRsubstrate20131218.pdf
[15]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.3854
[16]: http://www.sciencedirect.com/science/article/pii/S0169555X14000099


