Habitat Evaluation {#part:he}
==================

## Introduction to Habitat Suitability evaluation {#sec:heintro}

The *HabitatEvaluation* module creates habitat suitability index (HSI)
rasters for various fish species and combines multiple HSI rasters into
a composite habitat suitability index raster (cHSI or CSI). The habitat
suitability index ranges between 0.0 and 1.0, according to @bovee86. It
uses a threshold value for defining valuable habitat, which is initially
set to 0.4; i.e., HSI values between 0.0 and 0.4 or `NoData` are
considered as \"non-habitat\" and values between 0.4 and 1.0 correspond
to valuable habitat. Currently, only hydraulic habitat suitability
rasters can be calculated based on flow depth and velocity rasters for
multiple discharges. A minimum of three normal discharges within the
annual flow duration curve should be analyzed, e.g., the $Q_{300}$,
$Q_{200}$ and $Q_{100}$, which denote the flows that are exceeded during
300, 200 and 100 days per year, respectively. The *River Architect
Tools* (Sec. [\[sec:tools\]](#sec:tools){reference-type="ref"
reference="sec:tools"}) provide the routine to produce flow duration
curves if required. *HabitatEvaluation* uses the annual flow exceedance
probabilities that are associated with the cHSI rasters for summing up
the surface where the cHSI is larger than the threshold value. This
surface corresponds to the Annually Usable habitat Area (AUA) in
\[yd$^2$ per year\] or \[m$^2$ per year\]. The module writes relevant
flows, exceedance properties and the AUA to `condition` related
spreadsheets in the `HabitatEvaluation/AUA/` directory. The next
sections explain the module usage:\

l L0.9\
Section [2](#sec:hequick){reference-type="ref" reference="sec:hequick"}:
& Quick Guide to the application of the GUI.\
Section [3](#sec:heprin){reference-type="ref" reference="sec:heprin"}: &
Working principles of the module.\
Section [4](#sec:hecode){reference-type="ref" reference="sec:hecode"}: &
Descriptions of code modification possibilities.\
\

# Quick GUIde to habitat suitability evaluation {#sec:hequick}

## Main window set-up and run

Fig. [[gui\_start\_he\]](#fig:gui_start_he){reference-type="ref"
reference="fig:gui_start_he"} shows the *HabitatEvaluation* GUI at
start-up. First, the module requires a definition of relevant fish and
lifestages that it reads from a workbook (see
Sec. [2.2](#sec:hefish){reference-type="ref" reference="sec:hefish"}).
Second, hydraulic habitat suitability rasters and related discharge
exceedance probabilities need to be calculated
(Sec. [2.5](#sec:hemakehsi){reference-type="ref"
reference="sec:hemakehsi"}). This last step creates habitat conditions,
which can be selected in the third step. Step four combines flow depth
and velocity habitat suitability rasters
(Sec. [2.7](#sec:herunchsi){reference-type="ref"
reference="sec:herunchsi"}). Step five computes the AUA
(Sec. [2.8](#sec:herunaua){reference-type="ref"
reference="sec:herunaua"}).

[GUI start up window. [[gui_start_he\]]{#fig:gui_start_he
label="fig:gui_start_he"}](https://github.com/sschwindt/RiverArchitect/tree/master/images/gui_start_he.PNG){width="0.7\columnwidth"}

## Input: Fish {#sec:hefish}

The menu enables the definition of flow depth and velocity dependent
habitat suitability curves. The menu entry opens the `Fish.xlsx`
workbook, which is located in `HabitatEvaluation/.templates/`. The
`Fish.xlsx` workbook contains the definition of fish species names
(rows 2 to 4) and up to four lifestages per species. For every
lifestage, piece-wise linear habitat suitability curves can be entered
as a function of the following parameters:

-   Flow velocity $u$ in row 7 to 34.

-   Flow depth $h$ in row 36 to 68.

-   Substrate (grain size) $D$ in row 70 to 77.

-   Cover (minerals) in row 79 to 80. `Min`$\%$ describes the minimum
    surface occupation of either `Cobble` or `Boulder` that is required
    to improve habitat by a HSI value.

-   Cover (vegetative) in row 82 to 83. `Rad.` defines the radius around
    single `Plants` or `Wood` placements, where habitat improves by a
    HSI value.

Ensure the application of the correct unit system; the drop down menu in
the `Fish.xlsx` workbook automatically sets the units of flow
velocity $u$, flow depth $h$, grain size $D$, and delineation
radius $Rad$ around polygons. The radius $Rad$ describes the \"impact\"
perimeter of boulders, plants and / or wood that is drawn around the
delineated polygons.

The base scenario provides habitat suitability curves for four sample
fish species. More fish species can easily be appended by copy-pasting
the template frame (area in thick borders in the `template` sheet) after
the last defined fish species. For example, if another fish species is
added to the base scenario, cells `C2` to `J83` from the `template`
sheet are copied and pasted at cell `AI2` in the `fish` sheet. However,
the number of lifestages per fish species and the above-stated rows need
to be respected when entering piece-wise linear habitat suitability
functions.\
The structure of `Fish.xlsx` must not be modified (inserting or deleting
rows or columns), unless the module's source code is also changed (not
recommended). If the structure is changed anyway, the module needs to be
modified as explained in Sec. [4](#sec:hecode){reference-type="ref"
reference="sec:hecode"}.\
Note that any relevant species-lifestage needs to have at least one
entry for the velocity habitat suitability curve, as the module uses
this first data cell in every column to verify if it contains data or
not. For example, if a substrate habitat suitability curve is given, but
the velocity habitat suitability curve is left blank, the concerned
lifestage will not be considered relevant.\
The module uses the piece-wise linear curves of habitat suitability
indices to interpolate the HSI value of raster pixels. For example, if a
velocity raster's pixel has a value of 0.51 (fps or m/s), the module
looks up the HSI values related to the next smaller provided value
(e.g., 0.5 fps or m/s) and the next higher value (e.g., 0.6 fps or m/s)
and linearly interpolates the habitat suitability index for 0.51 (fps or
m/s).

## Input: Combine methods (habitat suitability rasters {#sec:hecombine}

The module provides the options of either using the geometric mean or
the product to combine depth and velocity rasters (and eventually cover
rasters). The following formulae are implemented to combine a depth HSI
raster $DHSI$ with a velocity HSI raster $VHSI$ to a $cHSI$ raster.

&& & cHSI =& & &\
& & & cHSI =& DHSI VHSI & &

If a cover HSI raster $covHSI$ is used, the following formulae apply:

&& & cHSI =& & &\
& & & cHSI =& DHSI VHSI covHSI & &

The cover HSI raster $covHSI$ represents the maximum pixel values of
applied cover types (see
Sec. [3.6](#sec:hecombinecov){reference-type="ref"
reference="sec:hecombinecov"} for details).

## Input: Define computation boundaries {#sec:hebound}

A boundary shapefile (polygon) can be selected to limit the calculation
extents and assessment of the Annually Usable habitat Area AUA.
Typically, that shapefile should be stored in
`.../01Conditions/condition/boundary.shp` and it should contain one
valid rectangle with an `Id` field value of `1` for that rectangle in
the `Attribute table`.

## Input: HHSI {#sec:hemakehsi}

Before habitat suitability rasters can be calculated, at least one fish
species/lifestage needs to be selected (multiple selection is possible).
Then, HSI rasters can be generated by clicking on the
`Generate HSI rasters` menu and `Flow depth and velocity HSI`. A new
window opens and first asks for a discharge (or flow) duration curve.
Clicking the associated button opens the file explorer in
`HabitatEvaluation/FlowDurationCurves/`, where workbooks containing flow
duration curves are located. A new flow duration curve can be generated
with the routine of *River Architect*'s *Tools*
(Sec. [\[sec:tools\]](#sec:tools){reference-type="ref"
reference="sec:tools"}) and using `flowdurationtemplate.xlsx`. Any flow
duration workbook needs 365 discharges (for 365 days per year) listed in
column `B`, starting at row 2 in descending order. The discharges need
to be positive float numbers. The associated exceedance durations (days
per year) are stated in column `C`.\
Second, hydraulic habitat conditions need to be selected. The module
looks up available hydraulic habitat conditions in
`RiverArchitect/01Conditions/`. After highlighting (click) one of the
available hydraulic conditions, a click on the `Confirm selection`
button generates a workbook in `RiverArchitect/Habitat Evaluation/AUA/`
with the name `conditionfil.xlsx` for each previously selected fish. The
`fil` string abbreviates the selected fish species and lifestage, where
`fi` represents the first two letters of the fish species and `l` the
first letter of the fish lifestage. Existing workbooks for the same
condition and fish are renamed (`old` gets appended to the file name).
Older `...old.xlsx` workbooks are overwritten.\
The generated `conditionfil.xlsx` can be opened by clicking on the
`Optional: View discharge dependency file` button. If opened, close this
workbook before continuing. Until here, only the columns `B` to `E`
should contain values, which constitute the plotted flow duration
curve.\
Finally, a click on `Run (generate habitat condition)` launches the
calculation of hydraulic habitat suitability index (HHSI) rasters, which
are created in `RiverArchitect/HabitatEvaluation/HSI/con- dition/`. The
window starts flashing when the calculation finished. For returning to
the main window (it partially freezes while the HHSI window is open),
click on the `RETURN` button.

## Input: Cover HSI {#sec:hemakecovhsi}

As before, at least one fish species/lifestage needs to be selected
(multiple selection is possible). The cover HSI raster generation can be
limited to a user-defined flow region by selecting one of the `hxxx`
raster names in the section. However, the later combination of the cover
HSI rasters with the HHSI (hydraulic HSI) rasters will automatically
limit the usable habitat area to wetted pixels only. Thus, the most
pertinent choice here is selecting `all terrain`. Click on
`Confirm selection` to do so.\
Relevant cover types can be selected by checking the according
checkboxes, where the geofiles are required to be stored in
`01Conditions/condition` apply the cover types:

-   Substrate: A `dmean` (S.I. /metric units) or `dmeanft` (U.S.
    customary units) raster is required, see details in
    Sec. [\[sec:input\]](#sec:input){reference-type="ref"
    reference="sec:input"}.

-   Boulders: A `boulders.shp` polygon shapefile is required; the
    polygons delineating boulders need to have an `Short Integer`-type
    field called `cover` in the (`Attributes table`) and the `cover`
    field value of polygons is `1`.

-   Cobbles: A `dmean` (S.I. /metric units) or `dmeanft` (U.S. customary
    units) raster is required, see details in
    Sec. [\[sec:input\]](#sec:input){reference-type="ref"
    reference="sec:input"}. Cobble is defined, where the `dmean...`
    raster indicates grain sizes between 0.064 m and 0.256 m.

-   Plants: A `plants.shp` polygon shapefile is required; the polygons
    delineating boulders need to have an `Short Integer`-type field
    called `cover` in the (`Attributes table`) and the `cover` field
    value of polygons is `1`.

-   Wood: A `wood.shp` polygon shapefile is required; the polygons
    delineating boulders need to have an `Short Integer`-type field
    called `cover` in the (`Attributes table`) and the `cover` field
    value of polygons is `1`.

The geofiles are used with the habitat suitability (curve) definitions
in the `Fish.xlsx` workbook (tab `fish`), which is located in
`HabitatEvaluation/.templates/`.\
*HINT:* The applicable cover types are limited to the terms
\"Substrate\", \"Boulders\", \"Cobbles\", \"Plants\", and \"Wood\".
Bridge piers or other structural turbulence objects may constitute other
cover types that are not explicitly implemented in the
*HabitatEvaluation* module. However, may cover types can be associated
with similar effects as the implemented cover types. Thus, other cover
types can be added as polygons in the shapefiles for \"Boulders\",
\"Plants\", or \"Wood\" cover types.

## Combine habitat suitability rasters {#sec:herunchsi}

Back in the main window, select one available habitat condition (3) and
confirm the selection. The available habitat conditions refer to the
conditions created with the `Generate HSI rasters` routines
(Sec. [2.5](#sec:hemakehsi){reference-type="ref"
reference="sec:hemakehsi"}). Confirming the selection activates the
`Combine HSI rasters ...` buttons for launching the combination of HSI
rasters. The HSI rasters can be combined either using the geometric mean
or as their product by (un-)checking one of the checkboxes above the
`Combine HSI rasters ...` buttons. The default combine method is
`Geometric mean`. For more details, see
Sec. [2.3](#sec:hecombine){reference-type="ref"
reference="sec:hecombine"}.\
Two combination buttons are available: a) `WITHOUT COVER` and
b) `WITH COVER`. Additional habitat in terms of turbulent eddies created
by cobbles, boulders, submerged plants and streamwood is not well
determined by 2D numerical models. `COVER` adds additional habitat as a
function of the relative cobble or boulder surface and the proximity of
plants or streamwood. This method values artificially placed cobbles,
boulders, submerged plants and streamwood in stream restoration
projects. However, the gain in AUA by using `COVER` methods is not
satisfactory and the automation requires considerable efforts regarding
the manual delineation of stream restoration elements. Therefore, the
`WITH COVER` routines are currently only implemented as development
elements without effective functionality. Currently, use the
`Combine HSI rasters WITHOUT COVER` button to create cHSI rasters, which
are produced in
`RiverArchitect/HabitatEvaluation/CHSI/habitatcondition/nocover/`.

## Calculate AUA {#sec:herunaua}

The `Usable Area Analysis ...` buttons launch the calculation of usable
habitat area based on the combined habitat suitability index (cHSI)
rasters (Sec. [2.7](#sec:herunchsi){reference-type="ref"
reference="sec:herunchsi"}). Usable (habitat) area is defined as the
surface where cHSI (or CSI) pixel values are larger than the
`AUA threshold` $\theta$:

$\mbox{AUA}&  =& \sum^{p_{Qn}}_{p_{Qi}}{\left[\sum{pixels\left(cHSI > \theta \right)}\right]\cdot p_{Qk}} &  \mbox{\hspace{8.0cm}} &$

By default, this threshold value $\theta$ is 0.4; i.e., the routine sums
up the surface of pixels where the cHSI is larger than 0.4. The
threshold value can be changed by clicking on the `Set AUA threshold`
button. $p_{Qk}$ denotes the annual persistence of a discharge $Q_k$
that is associated with a set of hydraulic rasters (flow depth and
velocity).\
Launch the AUA calculation by clicking on `Usable Area Analysis ...`. As
before, only the `WITHOUT COVER` option effectively calculates the
usable habitat area, which is saved as raster in
`RiverArchitect/Habitat Evaluation/AUA/Rasters/habitatcondition/nocover/`.
AUA is calculated in the previously created
`RiverArchitect/HabitatEvaluation/AUA/conditionfil.xlsx` workbook (Sec.
[2.5](#sec:hemakehsi){reference-type="ref" reference="sec:hemakehsi"}).
The `Usable Area Analysis ...` routine fills column `F` in the workbook,
which automatically calculates column `G`: AUA per discharge. The *Total
AUA* value in cell `J2` is the sum of column `G`.

## Output and application in stream restoration projects {#sec:heoutput}

### Rasters {#sec:heoutputhhsi}

The module creates HHSI rasters for the selected `condition` in the
folder `RiverArchitect/HabitatEvalua tion/HSI/condition/`, where depth
HSI rasters are named `dsifilqqqqqq` and velocity HSI rasters are named
`vsifilqqqqqq`. The `qqqqqq` string refers to the discharge that is
derived from the name of flow depth rasters stored in
`RiverArchitect/01Conditions/condition/`. Please note, that the maximum
discharge that can be handled is 999999 cfs or 999999 m$^3$/s because of
the maximum length of raster file names.\
CSI or cHSI rasters are created in
`RiverArchitect/HabitatEvaluation/CHSI/condition/`.\
Rasters with relevant information for usable habitat area are created in
`RiverArchitect/HabitatEvaluation/AUA/habitatcondition/`. The raster
statistics correspond to the numbers written to column `F` in
`RiverArchi tect/HabitatEvaluation/AUA/conditionfil.xlsx`.\

### Workbooks for stream restoration {#sec:heoutwork}

The `RiverArchitect/HabitatEvaluation/AUA/conditionfil.xlsx` workbook
contains the key outputs of this module. The usable habitat area,
related to analyzed discharges, in column `G` and their sum (AUA) in
cell `J2` are important figures for comparing two situations
(`conditions`).\
For example, a relevant question can be \"What was the annually usable
habitat area for juvenile Chinook salmon in the year 2008 compared with
2014?\" Comparing both the AUA in `2008chj.xlsx` and the AUA in
`2014chj.xlsx` answers the question.\
Another relevant question is \"How much did terraforming increase
AUA?\". To answer this question, the habitat conditions of a (hydraulic)
`condition` need to be evaluated based on 2D hydrodynamic model outputs
for multiple discharges within the annual flow duration curve. Then,
layer 1 features, as described in
Sec. [\[sec:req\]](#sec:req){reference-type="ref" reference="sec:req"}
and the *ModifyTerrain* module, need to be implemented into the DEM of
the `condition`. The 2D hydrodynamic model needs to be re-run using the
modified DEM and the same set of multiple annual flow duration
discharges. Based on the sets of hydraulic rasters (flow depth and
velocity), the *HabitatEvaluation* module can compute the AUA for both
conditions and selected fish species, e.g., AUA of a 2014 DEM for
juvenile Chinook salmon is originally calculated in `2014chj` and the
AUA of the modified (terraformed) 2014 DEM will be contained in
`2014lyr10chj`. Comparing the `J2` cells of both workbooks reveals the
net gain in AUA. When multiple restoration variants have to be compared,
the net gain in AUA of all variants can be vetted against construction
costs to obtain a price in terms of US $\$$ per yd$^2$ (or m$^2$) gain
in AUA.

## Quit module and logfile

The best option to quit the module is the `Close` dropdown menu if no
background processes are going on (see terminal messages), where also
the processing `habitatevaluation.log` logfile can be opened and
reviewed for any error messages.

# Working principles {#sec:heprin}

## Cover HSI: Substrate {#sec:subshsi}

A `dmean` raster is needed in the
`RiverArchitect/01Conditions/condition/` folder. If this box is checked,
a `substratehsi` raster is created in
`RiverArchitect/HabitatEvaluation/HSI/condit ion/`. The applied Habitat
Suitability Curves can be adapted by clicking on the `Edit HSCs` button.

## Cover HSI: Boulder {#sec:bouhsi}

A `boulder` shapefile containing polygons with boulder sizes (diameters)
needs to be available in
`RiverArchite ct/HabitatEvaluation/Cover/condition/`. The polygons need
to be manually delineated for the entire region of interest. The module
will convert boulder size information into a raster and retain boulders
with a size larger than a threshold value. Areas, where the boulder
presence covers more than 30 $\%$ of the surface get assigned an HSI
value of 0.5. Both the 30 $\%$ surface ratio and the associated HSI of
0.5 can be changed for every fish species and lifestage
(Sec. [2.2](#sec:hefish){reference-type="ref" reference="sec:hefish"}).

## Cover HSI: Cobble {#sec:cobhsi}

A `cobble` raster containing substrate sizes (cobble diameters) needs to
be available in `RiverArchitect/Habi tatEvaluation/HSI/condition/`. The
module will evaluate the percentage of area that is covered with cobble
larger than a threshold value (grain size). Areas, where the percentage
area covers more than 30 $\%$ of the surface get assigned an HSI value
of 0.3. Both the 30 $\%$ surface ratio and the associated HSI of 0.3 can
be changed for every fish species and lifestage
(Sec. [2.2](#sec:hefish){reference-type="ref" reference="sec:hefish"}).

## Cover HSI: Streamwood {#sec:woohsi}

A `streamwood` shapefile containing polygons with single wood elements
needs to be available in
`RiverArchitect /HabitatEvaluation/HSI/condition/`. The module draws
polygons with a user-defined radius around the streamwood polygons and
assigns a value of `1` to these polygons. The new polygons are converted
into a raster and an HSI value of 0.3 is assigned to `1` pixels. The
user-defined radius and the associated HSI of 0.3 can be changed for
every fish species and lifestage
(Sec. [2.2](#sec:hefish){reference-type="ref" reference="sec:hefish"}).

## Cover HSI: Vegetation {#sec:veghsi}

A `plantings` shapefile containing polygons with single plants needs to
be available in `RiverArchitect/HabitatEvaluation/HSI/condition/`. The
module draws polygons with a user-defined radius around the plant
polygons and assigns a value of `1` to these polygons. The new polygons
are converted into a raster and an HSI value of 0.3 is assigned to
`1` pixels. The user-defined radius and the associated HSI of 0.3 can be
changed for every fish species and lifestage
(Sec. [2.2](#sec:hefish){reference-type="ref" reference="sec:hefish"}).

## Cover HSI combination methods {#sec:hecombinecov}

The cover rasters are combined by selecting the maximum value of the
superposition of applied cover types: , where is a list of of applied
cover types.

## Usable habitat area calculation {#sec:hewuamethods}

The usable area is measured by converting cHSI rasters to polygon
shapefiles using . The area of single polygons is calculated by . The
polygon areas are summed up in a loop over the polygons (\
). The variable contains the usable habitat area for every
discharge-related cHSI raster and it is eventually written in column `G`
of `conditionfil.xlsx`.

# Code modification: Changing the structure of Fish.xlsx {#sec:hecode}

The `Fish.xlsx` workbook is read by the class stored in `cFish.py`. The
start rows for reading velocity, depth, substrate, mineral cover and
vegetation cover habitat suitability curves from the workbook are hard
coded in the dictionary of the class. If rows were deleted or inserted,
the need to be adapted.

-   -- needs to correspond to the row number where the flow velocity
    related habitat suitability curve starts.

-   -- needs to correspond to the row number where the flow depth
    related habitat suitability curve starts.

-   -- needs to correspond to the row number where the substrate related
    ($D$) habitat suitability curve starts.

-   -- needs to correspond to the row number where the mineral cover
    (cobbles and boulders) related habitat suitability curve starts.

-   -- needs to correspond to the row number where the vegetation cover
    (plants and wood) related habitat suitability curve starts.

The insertion or deletion of rows can be easily and robustly adapted by
changing the above dictionary items.\
However, changing or deleting columns is more complex because the module
is coded in a manner that it can theoretically read an infinite number
of fish species, but always limited to the same number of lifestages.
Preferably omit non-relevant lifestages (do not put any number).
Otherwise, change the code where read columns are relative incremental
increases of numeric column values, starting at . For example, the
lifestage is at first place, and therefore, its relative column is . The
lifestage is at second place but it needs to jump over an extra column.
Therefore, the relative column of is , the relative column of is and the
relative column of is . If another lifestage is used for any fish
species, it needs to match one of the before mentioned stored in the
dictionary of the class. For example, the base scenario uses *Lamprey*
fish and a lifestage instead of . Therefore, the entry needs to be added
to .
