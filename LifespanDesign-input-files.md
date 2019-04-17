***
[Feature lifespan and design assessment module][3]
======================================

- [Introduction to lifespan and design mapping][3]
- [Quick GUIde to lifespan and design maps][3]
- [Parameter hypothesis](LifespanDesign-parameters)
- [River design and restoration features](River-design-features)
- **Input definition files**
  * [Raster data](#inpfile)
  * [Mapping](#inmaps)
- [Code extension and modification](LifespanDesign-code)

***

# Input definition files<a name="inp"></a>

## Raster data <a name="inpfile"></a>

The file `input_definitions.inp` is stored on the directory `/.templates/`. `input_definitions.inp` contains information about lifespan duration and raster names, which link to Rasters containing spatial information as described on the [Parameters](LifespanDesign-parameters) page. The order of definitions and lines must not be changed to ensure the proper functioning of the module. Enter or change information in the corresponding lines, only between the "=" and the "*\#*" signs (the input routines uses these signs as start and end identifiers for relevant information). The following definitions apply line by line:

|Line No.| [Par.](#par) | Description|
|:-------|:-------------|:-----------|
| Lines 1-3 | None |Do not change|
| Line  4 | Return periods | Comma-separated list of flood discharge return periods corresponding to the hydraulic rasters; i.e., the first entry after ``='' corresponds to the return period of the first velocity and flow depth raster (Lines 11 and 12, respectively)|
| Lines 5-7 | None |Do not change|
| Line  8 | CHSI | One raster name of spatial composite Habitat Suitability Indexes |
| Line  9 | DoD  | Comma-separated list of two (first = scour, second = fill) DEM of Differences rasters; if one raster is missing, replace it by double quotation marks, for example scour is missing: `... = "", dodFill # ...`|
| Line 10 | det  | One raster name defining the detrended DEM raster|
| Line 11 | u	| Comma-separated list defining flow velocity rasters corresponding to discharge return periods (Line4); replace missing rasters by double quotation marks, for example, when `u` rasters of a return period list of five entries are not available for entries 2 and 4, `... = u001k, "", u003k, "", u005k # ...`. However, ensure that at least two `u` rasters are defined. The `00xk` identifier relates to the underlying discharge in thousand cfs or m<sup>3</sup>/s. Smaller discharges are written without `k`. For example, a velocity raster related to a discharge of 110423 cfs (or m<sup>3</sup>/s) is named `u110k`, and a velocity raster related to a discharge of 544.4 cfs (or m<sup>3</sup>/s) is named `u544`.|
| Line 12 | h	| Comma-separated list defining flow depth rasters corresponding to discharge return periods (Line 4); replace missing rasters by double quotation marks, for example, when `h` rasters of a return period list of six entries are not available for entries 2, 3 and 5, type `... = h001k, "", "", h004k, "", h006k # ...`. Ensure that at least two `h` rasters are defined. The `00xk` identifier relates to the underlying discharge in thousand cfs or m<sup>3</sup>/s. Smaller discharges are written without `u`. For example, a flow depth raster related to a discharge of 110423 cfs (or m<sup>3</sup>/s) is named `h110k`, and a flow depth raster related to a discharge of 544.4 cfs (or m<sup>3</sup>/s) is named `h544`.|
| Line 13 | Grains| One raster name defining the raster containing mean grain diameters (pay attention on raster units: use feet for U.S. customary and m for S.I.)|
| Line 14 | mu  | One raster name delineating morphological units according to the definitions in Sec. \ref{sec:par}|
| Line 15 | d2w | One raster name defining the depth to groundwater table|
| Line 16 | DEM | One raster name defining the digital elevation model|
| Line 17 | sidech | One raster name delineating appropriate sites for side channels|
| Line 18 | wild | One raster name for the spatial confinement of the feature analysis of 0/nodata (= off) and 1 (= on) values for any purpose (wildcard raster)|

The module produces results based on the available information only, where any raster name can be substituted with double quotation marks. However, this lack of information reduces the accuracy of final lifespan and design maps. No maps are produced for a feature where the information is insufficient for the analysis. The required information for every feature corresponds to the definitions in the input file.

## Mapping<a name="inmaps"></a>

The file `mapping.inp` defines map center points, extents (*dx* and *dy* in ft or m) and scales (scale has no effect currently). `mapping.inp` is stored on the directory `/.templates/` and directly accessible from the code directory via the link `MapLayouts.lnk`.\
The extent of the map determines the map scale, where the corresponding *dx* and *dy* values define the map width and height in ft or m, respectively. The layout templates (`.mxd` in the directory `.../Output/Mapping/.Reference Layouts/` define the paper size, which is by default "ANSI E landscape" (width = 44 inches, height = 34 inches).\
The map focus is defined page-wise in `mapping.inp` from Line 8 onward. Existing pages can be removed by simply deleting the line. Additional pages can be added by inserting or appending a new line below Line 8, which needs to begin with the keyword "`Page`" and *x* and *y* need to be stated in brackets, separated by a comma without any white space.\
Good practice for changing the map layouts starts with opening the `find_center_points.mxd` layout from `.../Output/Mapping/.ReferenceLayouts/`. Zoom to new focus point using, for example, *ArcGIS* `Go To XY` function from the `Tools` toolbar or freehand to any convenient extent. Use *ArcGIS* `Info` cursor and click in the center of the reticule to obtain the current center point. Write new center point coordinates for the desired page number in `mapping.inp`.\
For retrieving the extent, in *ArcGIS* Desktop, go to the `View` menu, click on `Data Frame Properties...` and go to the `Data Frame` tab. In the `Extent` box, click on the scroll-down menu and choose `Fixed Extent`. Subtracting the `Right` value from the `Left` value defines *dx* (Line 3 in `mapping.inp`) and subtracting the `Top` value from the `Bottom` value defines *dy* (Line 4 in `mapping.inp`).\
The function uses these definitions for zooming to each point defined below Line 8 in `mapping.inp`, cropping the map to the defined extents and exporting each page to a `PDF` map bundle containing as many pages as there are defined in `mapping.inp`.\
The program uses the reference coordinate system and projection defined in the layout templates (`.mxd`) (i.e., coordinate definitions in `mapping.inp` and `.mxd` files need to refer to the same coordinate system and projection).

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