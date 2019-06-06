Seasonal Habitat Area Calculator (SHArC)
==================

- [Introduction to Habitat Suitability evaluation](#introduction-to-habitat-suitability-evaluation)
- [Quick GUIde to habitat suitability evaluation](#hequick)
  * [Main window set-up and run](#main-window-set-up-and-run)
  * [Input: Fish](#hefish)
  * [Input: Define computation boundaries](#hebound)
  * [Input: HHSI](#hemakehsi)
  * [Input: Cover HSI](#hemakecovhsi)
  * [Input: Combine methods (of habitat suitability rasters)](#hecombine)
  * [Combine habitat suitability rasters](#herunchsi)
  * [Calculate AUA](#herunaua)
  * [Output and application in stream restoration projects](#heoutput)
  * [Quit module and logfile](#quit-module-and-logfile)
- [Working principles](Habitat-working-principles#heprin)
  * [Cover HSI: Substrate](Habitat-working-principles#subshsi)
  * [Cover HSI: Boulder](Habitat-working-principles#bouhsi)
  * [Cover HSI: Cobble](Habitat-working-principles#cobhsi)
  * [Cover HSI: Streamwood](Habitat-working-principles#woohsi)
  * [Cover HSI: Vegetation](Habitat-working-principles#veghsi)
  * [Cover HSI combination methods](Habitat-working-principles#hecombinecov)
  * [Usable habitat area calculation](Habitat-working-principles#hewuamethods)
- [Modify Fish Template (Code modification)](Fish-modification#hecode)

***

# Introduction to Habitat Suitability evaluation<a name="heintro"></a>

The *HabitatEvaluation* module creates habitat suitability index (*HSI*) rasters for various fish species and combines multiple HSI rasters into a composite habitat suitability index raster (*cHSI* or *CSI*). The habitat suitability index ranges between 0.0 and 1.0, according to [Bovee (1986)][bovee86]. It uses a threshold value for defining valuable habitat, which is initially set to 0.4 (i.e., *HSI* values between 0.0 and 0.4 or `NoData` are considered as *"non-habitat"* and values between 0.4 and 1.0 correspond to valuable habitat). 
A minimum of three normal discharges within the seasonal flow duration curve should be analyzed (e.g., the *Q<sub>300</sub>*, *Q<sub>200</sub>* and *Q<sub>100</sub>* denote the flows that are exceeded during 300, 200 and 100 days per year, respectively). The module's [*HHSI* (Hydraulic Habitat Suitability Index) raster generator](#hemakehsi) provides routines to produce seasonal flow duration curves from discharge series. The *HabitatEvaluation* module uses the resulting seasonal flow exceedance probabilities that are associated with the *cHSI* rasters for summing up the surface where the *cHSI* is larger than the threshold value. This surface corresponds to the [**A**nnually **U**sable habitat **A**rea (**AUA**)](#herunaua) in \[m<sup>2</sup> per year\] or \[acres per year\]. *Note* that **annually refers to the seasonal duration of a fish-lifestage presence period** (see [Fish-lifestage definitions](#hefish)). The module writes relevant flows, exceedance properties and the AUA to `condition` related spreadsheets in the `HabitatEvaluation/AUA/` directory. This Wiki pages is organized as follows:

 - [Quick Guide](#hequick) to the application of the GUI.

 - [Working principles](Habitat-working-principles#heprin) of the habitat assessment.

 - [Modify Fish templates (Code modification possibilities)](Fish-mdoficiation#hecode).

*Note that the HabitatEvaluation module has no mapping function. cHSI rasters may be mapped with the project assessment templates of the ProjectMaker module.*


# Quick GUIde to habitat suitability evaluation<a name="hequick"></a>

## Main window set-up and run<a name="hegui"></a>

The below figure shows the *HabitatEvaluation* GUI at start-up.

![guihe](https://github.com/sschwindt/RiverArchitect/raw/master/images/gui_start_he.PNG)


To begin a habitat evaluation, the module first requires a definition of relevant fish species and lifestages that it [reads from a workbook](#hefish).
Second, [hydraulic habitat suitability rasters](#hemakehsi) and related discharge exceedance probabilities need to be calculated. The latter step creates habitat conditions, which can now be selected. Once a habitat condition is selected, the next step [combines flow depth and velocity habitat suitability rasters](#herunchsi). Finally, [**AUA** is computed](#herunaua) based on combined habitat suitability rasters, with or without *cover*.


## Input: Fish<a name="hefish"></a>

The `Set fish` menu enables the definition of flow depth and velocity dependent habitat suitability curves. The `DEFINE FISH SPECIES` menu entry opens the `Fish.xlsx` workbook, which is located in `HabitatEvaluation/.templates/`. The `Fish.xlsx` workbook contains the definition of fish species names (rows 2 to 4) and up to four lifestages per species. For every lifestage, a preference season and piece-wise linear habitat suitability curves can be entered:

![hefish](https://github.com/sschwindt/RiverArchitect/raw/master/images/RA_HE_fish_xlsx.png)

- Season start in row 6 (*DD*-*MMM*, e.g., 15-Mar). *Note that Office programs will automatically add a year, too. Just ignore the year added, because River Architect only reads the month and day.*

- Season end in row 7 (*DD*-*MMM*, e.g., 15-Mar). 

- Flow velocity *u* in row 9 to 36.

- Flow depth *h* in row 38 to 70.

- Substrate (grain size) *D* in row 72 to 79.

- Cover (minerals) in row 81 to 82. `Min`*\%* describes the minimum surface occupation of either `Cobble` or `Boulder` that is required to improve habitat by a HSI value.

- Cover (vegetative) in row 84 to 85. `Rad.` defines the radius around single `Plants` or `Wood` placements, where habitat improves by an HSI value.

The `Season start` and `Season end` dates are important in the flow duration generation for *HHSI* curves. For the consideration of entire hydrological years, define `Season start` as `1-Oct` and `Season end` as `30-Sep`. However, consider that fish grows and a lifestage (e.g., juvenile) may not be relevant for the entire year (that means: possibly not use the entire year).

Ensure the application of the correct unit system; the drop down menu in the `Fish.xlsx` workbook automatically sets the units of flow velocity *u*, flow depth *h*, grain size *D*, and delineation radius *Rad* around polygons. The radius *Rad* describes the *"effect"* perimeter of boulders, plants and / or wood that is drawn around the delineated polygons.

The base scenario provides habitat suitability curves for four sample fish species. More fish species can easily be appended by copy-pasting the template frame (area in thick borders in the `template` sheet) after the last defined fish species. For example, if another fish species is added to the base scenario, cells `C2` to `J85` from the `template` sheet are copied and pasted at cell `AI2` in the `fish` sheet. However, the number of lifestages per fish species and the above-stated rows need
to be respected when entering piece-wise linear habitat suitability functions.\
The structure of `Fish.xlsx` must not be modified (inserting or deleting rows or columns), unless the module's source code is also changed (not recommended). If the structure is changed anyway, the module needs to be modified as explained in the [code section](Fish-modification#hecode).\
Note that any relevant species-lifestage needs to have at least one entry for the velocity habitat suitability curve, as the module uses this first data cell in every column to verify if it contains data or not. For example, if a substrate habitat suitability curve is given, but the velocity habitat suitability curve is left blank, the concerned lifestage will not be considered relevant.\
The module uses the piece-wise linear curves of habitat suitability indices to interpolate the HSI value of raster pixels. For example, if a velocity raster's pixel has a value of 0.51 (fps or m/s), the module looks up the HSI values related to the next smaller provided value (e.g., 0.5 fps or m/s) and the next higher value (e.g., 0.6 fps or m/s) and linearly interpolates the habitat suitability index for 0.51 (fps or m/s).


## Input: Define computation boundaries<a name="hebound"></a>

A boundary shapefile (polygon) can be selected to limit the calculation extents and assessment of the Annually Usable habitat Area AUA. Typically, that shapefile should be stored in `RiverArchitect/01_Conditions/CONDITION/boundary.shp` and it should contain one valid rectangle with an `Id` field value of `1` for that rectangle in the `Attribute table`.

## Input: HHSI<a name="hemakehsi"></a>

Before habitat suitability rasters can be calculated, at least one fish species/lifestage needs to be selected (multiple selection is possible) because *HabitatEvaluation* will only use hydraulic rasters that are relevant to the selected fish-lifestage (see [*Season start* and *Season end* in *Fish.xlsx*](#hefish)).\

With at least one fish species-lifestage selected, HSI rasters can be generated by clicking on the `Generate HSI rasters` menu and `Flow depth and velocity HSI`. A new window opens and first asks for a discharge (or flow) duration curve:

![hefish](https://github.com/sschwindt/RiverArchitect/raw/master/images/exp_HE_subgui.PNG)

A flow duration curve can be generated from any discharge series by clicking on the `Optional: Generate flow duration curve (.XLSX)` button. The flow duration curve generation asks for a **discharge series workbook** with the following characteristics.

- The file ending must be `.xlsx`
- Column `A` must contain dates, where 
	+ row `1` is the header (i.e., `A1 = "Date"`), 
	+ row `2` indicates the date units (i.e., `A2 = "(DD-MM-YY)"`), and 
	+ date series must be entered from row `3` onward (i.e., dates in the format `A3 = 5-Sep-03` or `A4 = 9/5/2003`).
- Column `B` must contain mean daily flows, where 
	+ row `1` is the header (i.e., `B1 = "Mean daily"`), 
	+ row `2` indicates the date units (i.e., `B2 = "(CFS)"` or `B2 = "(CMS)"), and 
	+ mean annual flows must be entered from row `3` onward (i.e., dates in the format `B3 = 59.3` or `B4 = 79`).
	
*River Architect* comes with an example flow series file ([`RiverArchitect/HabitatEvaluation/FlowDurationCurves/flow_series_example_data.xlsx`](https://github.com/sschwindt/RiverArchitect_development/raw/master/HabitatEvaluation/FlowDurationCurves/flow_series_example_data.xlsx)) that can serve as template. The flow duration curve generation only considers discharges observed within the seasons defined in [`RiverArchitect/HabitatEvaluation/.templates/Fish.xlsx`](#hefish). For the consideration of completed hydrology years, define `Season start` as `1-Oct` and `Season end` as `30-Sep`.


In the process of *HHSI* raster generation, the produced flow duration curves can (must) be used by clicking the `i) Select flow duration curve (.XLSX)` button, which button opens the file explorer in `HabitatEvaluation/FlowDurationCurves/`. An example flow duration curve is provided in [`RiverArchitect/HabitatEvaluation/FlowDurationCurves/flow_duration_example.xlsx`](https://github.com/sschwindt/RiverArchitect_development/raw/master/HabitatEvaluation/FlowDurationCurves/flow_duration_example.xlsx).
Any flow duration workbook can have at maximum mean daily 365 discharges (for 365 days per year - leap years are automatically excluded) listed in column `B`, starting at row 2 in descending order. The discharges need to be positive float numbers. The associated exceedance durations (days per year) are stated in column `C`.

Second, hydraulic habitat conditions need to be selected. *River Architect* looks up available hydraulic habitat conditions in `RiverArchitect/01_Conditions/`. After highlighting (click) one of the available hydraulic conditions, a click on the `Confirm selection` button generates a workbook in `RiverArchitect/HabitatEvaluation/AUA/` with the name `condition_fil.xlsx` for each previously selected fish. The `fil` string abbreviates the selected fish species and lifestage, where `fi` represents the first two letters of the fish species and `l` the first letter of the fish lifestage. Existing workbooks for the same condition and fish are renamed (`old` gets appended to the file name). Older `...old.xlsx` workbooks are overwritten.\
The generated `condition_fil.xlsx` can be opened by clicking on the `Optional: View discharge dependency file` button. If opened, close this workbook before continuing. Until here, only the columns `B` to `E` should contain values, which constitute the plotted flow duration curve.\
Finally, a click on `Run (generate habitat condition)` launches the calculation of hydraulic habitat suitability index (HHSI) rasters, which are created in `RiverArchitect/HabitatEvaluation/HSI/CONDITION/`. The window starts flashing when the calculation finished. For returning to the main window (it partially freezes while the HHSI window is open), click on the `RETURN` button.

## Input: Cover HSI<a name="hemakecovhsi"></a>

As before, at least one fish species/lifestage needs to be selected (multiple selection is possible). The cover HSI raster generation can be limited to a user-defined flow region by selecting one of the `hxxx` raster names in the `2) Define flow region` frame. However, the later combination of the cover HSI rasters with the HHSI (hydraulic HSI) rasters will automatically limit the usable habitat area to wetted pixels only. Thus, the most pertinent choice here is selecting `all terrain`. Click on `Confirm selection` to do so.\
Relevant cover types can be selected by checking the according checkboxes, where the geofiles are required to be stored in
`RiverArchitect/01_Conditions/CONDITION/` apply the cover types: 

-   Substrate: A `dmean` (S.I. /metric units) or `dmean_ft` (U.S. customary units) raster is required (see [Signposts](https://github.com/sschwindt/RiverArchitect/wiki/Signposts#input-file-preparation)).

-   Boulders: A `boulders.shp` polygon shapefile is required; the polygons delineating boulders need to have an `Short Integer`-type  field called `cover` in the (`Attributes table`) and the `cover` field value of polygons is `1`.

-   Cobbles: A `dmean` (S.I. /metric units) or `dmean_ft` (U.S. customary units) raster is required (see [Signposts](https://github.com/sschwindt/RiverArchitect/wiki/Signposts#input-file-preparation)). Cobble is defined, where the `dmean...` raster indicates grain sizes between 0.064 m and 0.256 m.

-   Plants: A `plants.shp` polygon shapefile is required; the polygons delineating boulders need to have an `Short Integer`-type field called `cover` in the (`Attributes table`) and the `cover` field value of polygons is `1`.

-   Wood: A `wood.shp` polygon shapefile is required; the polygons delineating boulders need to have an `Short Integer`-type field called `cover` in the (`Attributes table`) and the `cover` field value of polygons is `1`.

The geofiles are used with the habitat suitability (curve) definitions in the `Fish.xlsx` workbook (tab `fish`), which is located in `HabitatEvaluation/.templates/`.\
*HINT:* The applicable cover types are limited to the terms "Substrate", "Boulders", "Cobbles", "Plants", and "Wood".
Bridge piers or other structural turbulence objects may constitute other cover types that are not explicitly implemented in the *HabitatEvaluation* module. However, may cover types can be associated with similar effects as the implemented cover types. Thus, other cover types can be added as polygons in the shapefiles for "Boulders", "Plants", or "Wood" cover types.


## Input: Combine methods (of habitat suitability rasters)<a name="hecombine"></a>

The module provides the options of either using the geometric mean or the product to combine depth and velocity rasters (and eventually cover rasters). The following formulae are implemented to combine a depth HSI raster *DHSI* with a velocity HSI raster *VHSI* to a *cHSI* raster **if no cover applies**:

Geometric mean: *cHSI = (DHSI · VHSI)<sup>1/2</sup>*\
Product: *cHSI = DHSI · VHSI*


**If** a **cover** HSI raster *covHSI* is used, the following formulae **apply**:

Geometric mean: *cHSI = (DHSI · VHSI · covHSI)<sup>1/3</sup>*\
Product: *cHSI = DHSI · VHSI · covHSI*

The cover HSI raster *covHSI* represents the maximum pixel values of applied [cover types](#hecombinecov).


## Combine habitat suitability rasters<a name="herunchsi"></a>

Back in the main window, select one available habitat condition (3) and confirm the selection. The available habitat conditions refer to the conditions created with the [`Generate HSI rasters` routines](#hemakehsi). Confirming the selection activates the `Combine HSI rasters ...` buttons for launching the combination of HSI rasters. The [HSI rasters can be combined](#hecombine) either using the geometric mean or as their product by (un-)checking one of the checkboxes above the `Combine HSI rasters ...` buttons. The default [combine method](#hecombine) is `Geometric mean`.\
Two combination buttons are available: a) `WITHOUT COVER` and b) `WITH COVER`. Additional habitat in terms of turbulent eddies created by cobbles, boulders, submerged plants and streamwood is not well determined by 2D numerical models. `COVER` adds additional habitat as a function of the relative cobble or boulder surface and the proximity of plants or streamwood. This method values artificially placed cobbles, boulders, submerged plants and streamwood in stream restoration projects. However, the gain in AUA by using `COVER` methods is not satisfactory and the automation requires considerable efforts regarding the manual delineation of stream restoration elements. Therefore, the `WITH COVER` routines are currently only implemented as development elements without effective functionality. Currently, use the `Combine HSI rasters WITHOUT COVER` button to create *cHSI* rasters, which are produced in `RiverArchitect/HabitatEvaluation/CHSI/habitat_condition/no_cover/`.



## Calculate AUA<a name="herunaua"></a>

The `Usable Area Analysis ...` buttons launch the [calculation of annually (seasonal) usable habitat area](#herunchsi) based on the combined habitat suitability index (*cHSI*). Usable (habitat) area is defined as the surface where *cHSI* (or *CSI*) pixel values are larger than the `AUA threshold` *&theta;*. Annual usable area (AUA) is defined as the sum of usable habitat areas of *cHSI* of relevant discharges multiplied with the relative presence (*p<sub>Qk</sub>*). Relevant discharges occur every year during the fish-lifestage presence season that is defined by the [*Season start* and *Season end* taggs in *Fish.xlsx*](#hefish). Thus, *AUA* as the sum of discharge-related weighted usable habitat area is:

*AUA = &Sigma;p<sub>Qk</sub></sub> \[ &Sigma;<sub>pixels</sub>cHSI > &theta;\] · p<sub>Qk</sub>*

By default, this threshold value *&theta;* is 0.4 (i.e., the routine sums up the surface of pixels where the *cHSI* is larger than 0.4. The threshold value can be changed by clicking on the `Set AUA threshold` button. *p<sub>Qk</sub>* denotes the relative seasonal presence of a discretized discharge *Q<sub>k</sub>* that is associated with a set of hydraulic rasters (flow depth and velocity). The below figure illustrates the AUA integration scheme based on the application of four discharges (1000, 2000, 3000, and 4000 m<sup>3</sup>/s or cfs), if a fish-lifestage season was present during the entire year (365 days - *not realistic, but good for an example*).

![auaint](https://github.com/sschwindt/RiverArchitect/raw/master/images/RA_HE_integration.png)

Launch the AUA calculation by clicking on `Usable Area Analysis ...`. As before, only the `WITHOUT COVER` option effectively calculates the usable habitat area, which is saved as raster in `RiverArchitect/Habitat Evaluation/AUA/Rasters/habitat_condition/no_cover/`. AUA is calculated in the [previously created workbook](#hemakehsi) (`RiverArchitect/HabitatEvaluation/AUA/CONDITION_fil.xlsx`). The `Usable Area Analysis ...` routine fills column `F` in the workbook, which automatically calculates column `G`: AUA per discharge. The *Total AUA* value in cell `J2` is the sum of column `G`.

## Output and application in stream restoration projects<a name="heoutput"></a>

### Rasters<a name="heoutputhhsi"></a>

The module creates *HHSI* rasters for the selected `condition` in the folder `RiverArchitect/HabitatEvaluation/HSI/CONDITION/`, where depth *HSI* rasters are named `dsi_filqqqqqq` and velocity HSI rasters are named `vsi_filqqqqqq`. The `qqqqqq` string refers to the discharge that is derived from the name of flow depth rasters stored in `RiverArchitect/01_Conditions/CONDITION/`. Please note, that the maximum discharge that can be handled is 999999 cfs or 999999 m<sup>3</sup>/s because of
the maximum length of raster file names (if GRID rasters are used).\
*CSI* or *cHSI* rasters are created in `RiverArchitect/HabitatEvaluation/CHSI/CONDITION/`.\
Rasters with relevant information for usable habitat area are created in `RiverArchitect/HabitatEvaluation/AUA/habitat_condition/`. The raster statistics correspond to the numbers written to column `F` in `RiverArchitect/HabitatEvaluation/AUA/CONDITION_fil.xlsx`.\

### Workbooks for stream restoration<a name="heoutwork"></a>

The `RiverArchitect/HabitatEvaluation/AUA/CONDITION_fil.xlsx` workbook contains the key outputs of this module. The usable habitat area, related to analyzed discharges, in column `G` and their sum (AUA) in cell `J2` are important figures for comparing two situations (`conditions`).\
For example, a relevant question can be "What was the annually usable habitat area for juvenile Chinook salmon in the year 2008 compared with 2014?" Comparing both the AUA in `2008_chj.xlsx` and the AUA in `2014_chj.xlsx` answers the question.\
Another relevant question is "How much did terraforming increase AUA?". To answer this question, the habitat conditions of a (hydraulic) `condition` need to be evaluated based on 2D hydrodynamic model outputs for multiple discharges within the annual flow duration curve. Then, layer 1 terraforming features (see [Signposts][2] and the [*ModifyTerrain*][5] module) need to be implemented into the DEM of the `CONDITION`. The 2D hydrodynamic model needs to be re-run using the modified DEM and the same set of multiple annual flow duration discharges. Based on the sets of hydraulic rasters (flow depth and velocity), the *HabitatEvaluation* module can compute the AUA for both conditions and selected fish species (e.g., AUA of a 2014 DEM for juvenile Chinook salmon is originally calculated in `2014_chj.xlsx` and the AUA of the modified (terraformed) 2014 DEM will be contained in `2014_lyr10_chj.xlsx`). Comparing the `J2` cells of both workbooks reveals the net gain in AUA. When multiple restoration variants have to be compared, the net gain in AUA of all variants can be vetted against construction costs to obtain a price in terms of US\$ per acre (or m<sup>2</sup>) gain in AUA.

## Quit module and logfile<a name="hequit"></a>

The best option to quit the module is the `Close` dropdown menu if no background processes are going on (see terminal messages), where also the processing `logfile.log` can (should) be opened and reviewed for any error messages.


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

[bovee86]: https://pubs.er.usgs.gov/publication/70121265
[bywater15]: http://dx.doi.org/10.1002/2014WR016641
[carley12]: https://www.sciencedirect.com/science/article/pii/S0169555X12003819
[friedman99]: http://dx.doi.org/10.1002/(SICI)1099-1646(199909/10)15:5<463::AID-RRR559>3.0.CO;2-Z
[gaeuman08]: http://odp.trrp.net/DataPort/doc.php?id=346
[glenn15]: https://doi.org/10.1201/b18359
[jablkowski17]: http://www.sciencedirect.com/science/article/pii/S0169555X1730274X
[kui16a]: http://www.sciencedirect.com/science/article/pii/S0378112716300123
[lange05]: https://www.ethz.ch/content/dam/ethz/special-interest/baug/vaw/vaw-dam/documents/das-institut/mitteilungen/2000-2009/188.pdf
[manningsn]: https://en.wikipedia.org/wiki/Manning_formula#Manning_coefficient_of_roughness
[maynord08]: https://ascelibrary.org/doi/10.1061/9780784408148.apb
[ock13]: https://www.jstage.jst.go.jp/article/hrl/7/3/7_54/_article
[pasquale14]: http://dx.doi.org/10.1002/hyp.9993
[pasternack10a]: http://calag.ucanr.edu/archive/?article=ca.v064n02p69
[polzin06]: https://link.springer.com/article/10.1672/0277-5212(2006)26%5B965:EDSSSA%5D2.0.CO;2
[ruiz16b]: https://www.sciencedirect.com/science/article/pii/S0169555X15002019?via%3Dihub
[schwindt19]: https://www.sciencedirect.com/science/article/pii/S0301479718312751
[stromberg93]: http://www.jstor.org/stable/41712765
[usace00]: https://www.publications.usace.army.mil/Portals/76/Publications/EngineerManuals/EM_1110-2-1913.pdf
[vandenderen17]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.4267
[weber17]: http://www.sciencedirect.com/science/article/pii/S0169555X16309862
[wilcox13]: http://dx.doi.org/10.1002/wrcr.20256
[wyrick14]: https://www.sciencedirect.com/science/article/pii/S0169555X14000099
[wyrick16]: https://onlinelibrary.wiley.com/doi/full/10.1002/esp.3854

