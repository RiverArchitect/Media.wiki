River Builder
=============
- [Introduction](#rbintro)
- [Create Input Files](#cinp)
- [Select Input Files](#sinp)
- [Run](#run)
- [Output](#output)
- [Working principles](#prin)

***

# Introduction to River Builder <a name="rbintro"></a>

[River Builder][rb] is originally an [R](https://www.r-project.org/) package [available on CRAN](https://cran.r-project.org/web/packages/RiverBuilder/index.html). This [R](https://www.r-project.org/) package emulates near-census natural rivers as a function of site-specific, reach-averaged, geometric parameters. Pasternack et al. ([2018a][pasternack18a], [2018b][pasternack18b]) introduce the ecomorphological and river classification principles implemented in [*River Builder*][rb]. 
The geometric parameters consitute synthetic river valleys, which represent nature-like alluvial channel beds and floodplains. The conceptual approach for designing synthetic river valleys with *River Builder* is described by [Brown and Pasternack (2019)][brown19] and [Brown et al. (2014)][brown14].

![rbillu](http://pasternack.ucdavis.edu/application/files/thumbnails/large/6315/5940/6557/S5tweak_v2.jpg)
*Synthetic river valley created with [River Builder][rb] (soource: Gregory B. Pasternack).*

The synthetic river valley concept produces geodata that can be imported in GIS software (see above illustration), but without reference to real world coordinates and hydraulic boundary conditions.
The boundary conditions for *River Builder* are defined by a user-defined input file and *River Architect* enables the creation of such input files with graphical support. As a result, *River Builder* can be run within *River Architect* (therefore [`rpy2`](Installation#req) is required).
We are working on automating the creation of input files in *River Architect* to the extent that synthetic valleys can be translated into real world coordinates and reflect hydraulic conditions of real rivers.

# Create Input Files <a name="cinp"></a>
text

# Select Input Files <a name="sinp"></a>
text

# Run River Builder within River Architect <a name="run"></a>
*River Architect* uses the [`rpy2`](https://rpy2.readthedocs.io/) package to load [*River Builder*][rb] (also refer to the [*River Architect* installation instructions](Installation#req)).

# Output <a name="output"></a>
text

# Working principles <a name="prin"></a>
text

[brown14]: http://www.sciencedirect.com/science/article/pii/S0169555X14001081
[brown19]: http://www.sciencedirect.com/science/article/pii/S0012825218306160
[pasternack13b]: https://onlinelibrary.wiley.com/doi/abs/10.1002/9781118526576.ch20
[pasternack18a]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.4411
[pasternack18b]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.4410

[rb]: http://pasternack.ucdavis.edu/research/model-codes/river-builder