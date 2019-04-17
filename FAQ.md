Frequently Asked Questions (FAQ)
================================

For any non-answered question or other issues, explore the [Troubleshooting Wiki][10].

-   **How can I change map styles?**\
    Map styles are controlled by settings made in `.mxd` layout files. Template layout files are stored in different locations for each module and pointers to rasters or shapefiles should be modified in these templates before mapping functions are executed.

    -   [*LifespanDesign*][3]:
        + Map layout templates are stored in `/RiverArchitect/LifespanDesign/Output/Mapping/.ReferenceLayouts/`.
        + Mapping functions use the file `legend.ServerStyle`, which is located in the `.ReferenceLayouts` folder. Contrary to `.style` files, the `.ServerStyle` file is required because `arcpy`-Python uses *ArcGIS Engine*, rather than *ArcGIS Desktop*. Own `.style` files can be created using *ArcMap*'s `Customize -> Style Manager`. From the `Style Manager`, load the `LifespanDesign`'s `legend.style` file from the `.ReferenceLayouts` folder. Go to *LegendItems* and double-click on *LYR_lf_ style*. The *LifespanDesign* module's mapping function accounts for font (size) changes made in the *Label Symbol* or *Description Symbol*. For more guidance on creating styles, [click here](http://desktop.arcgis.com/en/arcmap/latest/map/styles-and-symbols/creating-new-styles.htm). Next, save (or export) the `.style` file and convert it to a `.ServerStyle` file using `MakeServerStyleSet.exe`, which is typically located in `C:/Program Files (x86)/ArcGIS/Desktop10.x/bin/`. Note that `MakeServerStyleSet.exe` and the `.style` should to be located in the same folder. Finally, rename the new file to `legend.ServerStyle` and paste it in `/RiverArchitect/LifespanDesign/ Output/Mapping/.ReferenceLayouts/`.
        + More descriptions in the [*LifespanDesign* Wiki][(LifespanDesign#run).

    -   [*MaxLifespan*][4]: see [*Output maps*](MaxLifespan#actoutmaps) section.

    -   [*ModifyTerrain*][5]: see [*Output maps and layouts*](ModifyTerrain#layouts-and-maps) section.

    -   [*HabitatEvaluation*][6]: No mapping function implemented. For mapping *cHSI* rasters, create new `.mxd` layout files.

    -   [*ProjectMaker*][7]: see [*Output maps*](ProjectMaker#pmmaps) section.

-   **What is a *condition*?**\
    A *condition* refers to a planning state that is typically characterized by a 4-digits year indicator, followed by a layer specifier. *Condition*al Rasters (*GeoTIFF* format) are stored in `RiverArchitect /01_Conditions/`. For more information, refer to [Signposts](Signposts#conditions).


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