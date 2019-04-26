Habitat Evaluation (Working principles)
==================

- [Introduction to Habitat Suitability evaluation](HabitatEvaluation#heintro)
- [Quick GUIde to habitat suitability evaluation](HabitatEvaluation#hequick)
  * [Main window set-up and run](#main-window-set-up-and-run)
  * [Input: Fish](HabitatEvaluation#hefish)
  * [Input: Combine methods (of habitat suitability rasters)](HabitatEvaluation#hecombine)
  * [Input: Define computation boundaries](HabitatEvaluation#hebound)
  * [Input: HHSI](HabitatEvaluation#hemakehsi)
  * [Input: Cover HSI](HabitatEvaluation#hemakecovhsi)
  * [Combine habitat suitability rasters](HabitatEvaluation#herunchsi)
  * [Calculate AUA](HabitatEvaluation#herunaua)
  * [Output and application in stream restoration projects](HabitatEvaluation#heoutput)
  * [Quit module and logfile](HabitatEvaluation#quit-module-and-logfile)
- **Working principles**
  * [Cover HSI: Substrate](Habitat-working-principles#subshsi)
  * [Cover HSI: Boulder](Habitat-working-principles#bouhsi)
  * [Cover HSI: Cobble](Habitat-working-principles#cobhsi)
  * [Cover HSI: Streamwood](Habitat-working-principles#woohsi)
  * [Cover HSI: Vegetation](Habitat-working-principles#veghsi)
  * [Cover HSI combination methods](Habitat-working-principles#hecombinecov)
  * [Usable habitat area calculation](Habitat-working-principles#hewuamethods)
- [Code modification: Changing the structure of Fish.xlsx](Fish-modification#hecode)

***

# Working principles<a name="heprin"></a>

## Cover HSI: Substrate<a name="subshsi"></a>

A `dmean` raster is needed in the `RiverArchitect/01_Conditions/condition/` folder. If this box is checked,
a `substrate_hsi` raster is created in `RiverArchitect/HabitatEvaluation/HSI/condition/`. The applied Habitat
Suitability Curves can be adapted by clicking on the `Edit HSCs` button.

## Cover HSI: Boulder<a name="bouhsi"></a>

A `boulder` shapefile containing polygons with boulder sizes (diameters) needs to be available in `RiverArchitect/HabitatEvaluation/Cover/condition/`. The polygons need to be manually delineated for the entire region of interest. The module will convert boulder size information into a raster and retain boulders with a size larger than a threshold value. Areas, where the boulder presence covers more than 30\% of the surface get assigned an HSI value of 0.5. Both the 30\% surface ratio and the associated HSI of 0.5 can be changed for every [fish species and lifestage](HabitatEvaluation#hefish).

## Cover HSI: Cobble<a name="cobhsi"></a>

A `cobble` raster containing substrate sizes (cobble diameters) needs to be available in `RiverArchitect/HabitatEvaluation/HSI/condition/`. The module will evaluate the percentage of area that is covered with cobble larger than a threshold value (grain size). Areas, where the percentage area covers more than 30\% of the surface get assigned an HSI value of 0.3. Both the 30\% surface ratio and the associated HSI of 0.3 can be changed for every [fish species and lifestage](HabitatEvaluation#hefish).


## Cover HSI: Streamwood<a name="woohsi"></a>

A `streamwood` shapefile containing polygons with single wood elements needs to be available in `RiverArchitect/HabitatEvaluation/HSI/condition/`. The module draws polygons with a user-defined radius around the streamwood polygons and
assigns a value of `1` to these polygons. The new polygons are converted into a raster and an HSI value of 0.3 is assigned to `1`-pixels. The user-defined radius and the associated HSI of 0.3 can be changed for every [fish species and lifestage](HabitatEvaluation#hefish).


## Cover HSI: Vegetation<a name="veghsi"></a>

A `plantings` shapefile containing polygons with single plants needs to be available in `RiverArchitect/HabitatEvaluation/HSI/condition/`. The module draws polygons with a user-defined radius around the plant polygons and assigns a value of `1` to these polygons. The new polygons are converted into a raster and an HSI value of 0.3 is assigned to `1`/pixels. The user-defined radius and the associated HSI of 0.3 can be changed for every [fish species and lifestage](HabitatEvaluation#hefish).


## Cover HSI combination methods<a name="hecombinecov"></a>

The cover rasters are combined by selecting the maximum value of the superposition of applied cover types: `covHSI
= arcpy.sa.Float(arcpy.sa.CellStatistics(applied_covers, ”MAXIMUM”, ”DATA”))`, where `applied_covers` is a list of `arcpy.Raster()`s of applied cover types.

## Usable habitat area calculation<a name="hewuamethods"></a>

The usable area is measured by converting *cHSI* rasters to polygon shapefiles using `arcpy.RasterToPolygon_conversion(cHSI, polygon_shp, ”NO_SIMPLIFY”)`. The area of single polygons is calculated by `arcpy.CalculateGeometryAttributes_management(polygon_shp, geometry_property=[["F_AREA", "AREA"]], area_unit=self.area_unit)`. The polygon areas are summed up in a loop over the polygons (`with arcpy.da.UpdateCursor(polygon_shp, ”F_AREA”)as cursor: for row in cursor: area += float (row[0])`). The `area` variable contains the usable habitat area for every discharge-related *cHSI* raster and it is eventually written in column `G` of `condition_fil.xlsx`.
