Welcome to the [River Architect](https://github.com/sschwindt/RiverArchitect/tree/master/images/logo.png) Wiki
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
**Lifespan maps** indicate the expected longevity of restoration
features as a function of terrain change, morphological characteristics,
and 2D hydrodynamic modeling results. **Design maps** are a side product
of lifespan mapping and indicate required feature dimensions for
stability, such as the minimum required size of angular boulders to
avoid their mobilization during floods [see
Part [\[part:lf\]](#part:lf){reference-type="ref" reference="part:lf"}
and @schwindt19a].\
**Best lifespan maps** result from the comparison of lifespan and design
maps of multiple restoration features and assign features with the
highest longevity to each pixel of a raster. Thus, the *Action Planner*
module assess optimum features as a function of highest lifespans among
comparable feature groups such as terraforming or vegetation planting
species(see Part [\[part:ap\]](#part:ap){reference-type="ref"
reference="part:ap"}).\
The **Modify Terrain** module prepares DEMs of particular reaches for or
after the virtual application of stream restoration features. Moreover,
this module can compare \"exiting\" (pre-project) and \"with
implementation\" (post-feature application) Rasters to determine
required earth movement (terraforming) works (see
Part [\[part:mt\]](#part:mt){reference-type="ref"
reference="part:mt"}).\
The **Habitat Evaluation** module applies a user-defined set of
discharges for the spatial evaluation of the habitat suitability index
(HSI). The hydraulic habitat suitability results from 2D hydrodynamic
numerical model outputs of flow depth and velocity. In addition, the
option \"cover\" can be used to assess cobble, boulder, vegetation and
streamwood habitats (see
Part [\[part:he\]](#part:he){reference-type="ref"
reference="part:he"}).\
The **Project Maker** module evaluates the costs for gained area in
usable habitat for target fish species and lifestages. A unit cost
workbook provides relevant costs and the gain in usable habitat area
results from the *Habitat Evaluation* module. The usage of the *Project
Maker* module is explained in Part
 [\[part:pm\]](#part:pm){reference-type="ref" reference="part:pm"}.\
A set of **Tools** provides console Python scripts to generate required
input files and to support terraforming drawing efforts.\
Fig. [[flowchart\]](#fig:flowchart){reference-type="ref"
reference="fig:flowchart"} shows a flowchart for the application of
*River Architect*'s modules and external input data for designing
habitat enhancement projects. The modules and tool-scripts can also be
individually applied for other purposes than suggested in the
flowchart.\

[Flowchart for designing habitat enhancing stream restoration projects
with the *River Architect*'s modules.[[flowchart\]]{#fig:flowchart
label="fig:flowchart"}](https://github.com/sschwindt/RiverArchitect/tree/master/images/flowchart.pdf){width="1.0\columnwidth"}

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
        Sec. [5](#sec:input){reference-type="ref"
        reference="sec:input"});

    -   A substrate map (`dmean` for metric or `dmeanft` for U.S.
        customary units); relevant methods are described in @detert18
        [@staehly17; @jackson13];

    -   Datasets that can be used to assess design feature stability,
        such as side channel design criteria (e.g.,
        Sec. [\[sec:sidechnl\]](#sec:sidechnl){reference-type="ref"
        reference="sec:sidechnl"});

    -   Terrain change Rasters [Topographic Change Detection or DEM
        differencing according to @wyrick16];

    -   A depth to groundwater table Raster (see *River Architect*'s
        *Tools*);

    -   A morphological unit Raster [see *River Architect*'s *Tools*
        applying methods from @wyrick14b].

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

The working principles of the *LifespanDesign*, *MaxLifespan*,
*ModifyTerrain*, *HabitatEvaluation*, and *ProjectMaker* modules are
explained in chapters [\[part:lf\]](#part:lf){reference-type="ref"
reference="part:lf"}, [\[part:ap\]](#part:ap){reference-type="ref"
reference="part:ap"}, [\[part:mt\]](#part:mt){reference-type="ref"
reference="part:mt"}, [\[part:he\]](#part:he){reference-type="ref"
reference="part:he"}, and [\[part:pm\]](#part:pm){reference-type="ref"
reference="part:pm"}, respectively. The differentiation between
terraforming (framework), planting and other bioengineering, and
maintenance features is described in
Sec. [4](#sec:featoverview){reference-type="ref"
reference="sec:featoverview"}. The correct installation of the *River
Architect* package and setting the good code environment is explained in
the following Sec. [2](#sec:req){reference-type="ref"
reference="sec:req"}.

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



