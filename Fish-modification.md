Habitat Evaluation (Fish and code modification)
==================

- [Introduction to Habitat Suitability evaluation](HabitatEvaluation#heintro)
- [Quick GUIde to habitat suitability evaluation](HabitatEvaluation#hequick)
  * [Main window set-up and run](HabitatEvaluation#hegui)
  * [Input: Fish](HabitatEvaluation#hefish)
  * [Input: Combine methods (of habitat suitability rasters)](HabitatEvaluation#hecombine)
  * [Input: Define computation boundaries](HabitatEvaluation#hebound)
  * [Input: HHSI](HabitatEvaluation#hemakehsi)
  * [Input: Cover HSI](HabitatEvaluation#hemakecovhsi)
  * [Combine habitat suitability rasters](HabitatEvaluation#herunchsi)
  * [Calculate AUA](HabitatEvaluation#herunaua)
  * [Output and application in stream restoration projects](HabitatEvaluation#heoutput)
  * [Quit module and logfile](HabitatEvaluation#hequit)
- [Working principles](Habitat-working-principles#heprin)
  * [Cover HSI: Substrate](Habitat-working-principles#subshsi)
  * [Cover HSI: Boulder](Habitat-working-principles#bouhsi)
  * [Cover HSI: Cobble](Habitat-working-principles#cobhsi)
  * [Cover HSI: Streamwood](Habitat-working-principles#woohsi)
  * [Cover HSI: Vegetation](Habitat-working-principles#veghsi)
  * [Cover HSI combination methods](Habitat-working-principles#hecombinecov)
  * [Usable habitat area calculation](Habitat-working-principles#hewuamethods)
- **Modify Fish Template (Code modification and structure of Fish.xlsx)**
***

# Code modification: Changing the structure of Fish.xlsx<a name="hecode"></a>

The `Fish.xlsx` workbook is read by the `Fish` class stored in `cFish.py`. The start rows for reading velocity, depth, substrate, mineral cover and vegetation cover habitat suitability curves from the workbook are hard-coded in the `self.parameter_rows` dictionary of the `Fish` class. If rows were deleted or inserted, `self.parameter_rows` needs to be adapted.

-   `"u": row - row` needs to correspond to the row number where the flow velocity-related habitat suitability curve starts.

-   `"h": row - row` needs to correspond to the row number where the flow depth-related habitat suitability curve starts.

-   `"substrate": row - row` needs to correspond to the row number where the substrate-related (*D*) habitat suitability curve starts.

-   `"cov_min": row - row` needs to correspond to the row number where the mineral cover (cobbles and boulders)-related habitat suitability curve starts.

-   `"cov_veg": row - row` needs to correspond to the row number where the vegetation cover (plants and wood)-related habitat suitability curve starts.

The insertion or deletion of rows can be easily and robustly adapted by changing the above dictionary items.\
However, changing or deleting columns is more complex because the module is coded in a manner that it can theoretically read an infinite number of fish species, but always limited to the same number of lifestages.
Preferably omit non-relevant lifestages (do not put any number). Otherwise, change the code where read columns are relative incremental increases of numeric column values, starting at `self.species_row = 2`. For example, the `"spawning"` lifestage is at first place, and therefore, its relative column is `1`. The `"fry"` lifestage is at second place but it needs to jump over an extra column. Therefore, the relative column of `"fry"` is `3`, the relative column of `"juvenile"` is `5`, and the relative column of `"adult"` is `7`. If another lifestage is used for any fish species, it needs to match one of the before mentioned stored in the `self.ls_col_add` dictionary of the `Fish` class. For example, the base scenario uses *Lamprey* fish and an `"ammocoetes"` lifestage instead of `"fry"`. Therefore, the entry `{"ammocoetes": 3}` needs to be added to `self.ls_col_add`.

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