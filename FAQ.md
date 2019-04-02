Frequently Asked Questions (FAQ) {#part:faq}
================================

-   **How can I change map styles?**\
    Map styles are controlled by settings made in `.mxd` layout files.
    Template layout files are stored in different locations for each
    module and pointers to rasters or shapefiles should be modified in
    these templates before mapping functions are executed.

    -   `LifespanDesign`:\
        -- Map layout templates are stored in
        `/RiverArchitect/LifespanDesign/Output/Mapping/.ReferenceLayouts/`.\
        -- Mapping functions use the file `legend.ServerStyle`, which is
        located in the `.ReferenceLay outs` folder. Contrary to `.style`
        files, the `.ServerStyle` file is required because
        `arcpy`-Python uses *ArcGIS Engine*, rather than *ArcGIS
        Desktop*. Own `.style` files can be created using *ArcMap*'s
        `Customize > Style Manager`. From the `Style Manager`, load the
        `LifespanDesign` `legend.style` file from the
        `.ReferenceLayouts` folder. Go to *LegendItems* and double-click
        on *LYRlfstyle*. The LifespanDesign module's mapping function
        accounts for font (size) changes made in the *Label Symbol* or
        *Description Symbol*. For more guidance on creating styles,
        [click
        here](http://desktop.arcgis.com/en/arcmap/latest/map/styles-and-symbols/creating-new-styles.htm).
        Next, save (or export) the `.style` file and convert it to a
        `.ServerStyle` file using `MakeServerStyleSet.exe`, which is
        typically located in
        `C:/Program Files (x86)/ArcGIS/Desktop10.x/bin/`. Note that
        `MakeSer verStyleSet.exe` and the `.style` should to be located
        in the same folder. Finally, rename the new file to
        `legend.ServerStyle` and paste it in
        `/RiverArchitect/LifespanDesign/ Output/Mapping/.ReferenceLayouts/`.\
        -- More descriptions in
        Sec. [\[sec:lfrun\]](#sec:lfrun){reference-type="ref"
        reference="sec:lfrun"}.\

    -   `MaxLifespan`: see
        Sec. [\[sec:actoutmaps\]](#sec:actoutmaps){reference-type="ref"
        reference="sec:actoutmaps"}.

    -   `ModifyTerrain`: see
        Sec. [\[sec:mtlyt\]](#sec:mtlyt){reference-type="ref"
        reference="sec:mtlyt"}.

    -   `HabitatEvaluation`: No mapping function implemented. For
        mapping *CHSI* rasters, create own `.mxd` layout files.

    -   `ProjectMaker`: see
        Sec. [\[sec:pmmaps\]](#sec:pmmaps){reference-type="ref"
        reference="sec:pmmaps"}.

-   **What is a *condition*?**\
    A *condition* refers to a planning state that is typically
    characterized by a 4-digits year indicator, followed by a layer
    specifier. *Condition*al Rasters are stored in
    `RiverArchitect /01Conditions/`. For more information, refer to
    Sec. [\[sec:input\]](#sec:input){reference-type="ref"
    reference="sec:input"}.
