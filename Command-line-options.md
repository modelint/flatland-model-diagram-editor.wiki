## Basic command

```
flatland -m <model> -l <layout_sheet> [ -d <diagram> ]
```

### Example
```
% flatland -m aircraft.xmm -l aicraft_layout1.mls -d aircraft_class_diagram.pdf
```

### Arguments

`-m <model>`  Specifies the model

At this point Flatland supports only the .xmm (Executable Markup Model) format defined in this wiki. So only Executable UML models are supported out of the box. That said, Flatland is designed to support a variety of modeling languages. You will need to do a small amount of python programming to supply a scripting language and arpeggio peg parser for your modeling language. You will also need to write a draw engine population class. It's actually not that complicated and you can use the Executable Model Markup components as a guiding example.

`-l <layout_sheet>` The model layout sheet

This is a .mls (Model Layout Sheet) file that specifies your selected notation, sheet size and node and connector placement. This file format is not specific to any modeling language, so you can use it as is for all model files. Basically, it just knows how to place nodes and connectors in the Flatland grid.

`[-d <diagram>]`

This one is optional and will create or replace a local file named 'diagram.pdf' with your generated diagram if you leave it out. Otherwise, you can use this option to specify your own output diagram file name/path.

## Diagnostic options

`-G`

Extremely helpful when you are laying out a diagram. It paints a grid to aid you in specifying node and connector placements. I always start with this option on until I'm happy with the diagram and then remove it to provide the final output.

`-V`

Get the latest version of the tool

-N If you've done something wrong in your connector specifications and you aren't getting a diagram generated, you can try drawing only the nodes (classes, for example) to see if they are all in the right place. Mis-placed Nodes can cause all kinds of connector problems.
-R Rebuilds the database that Flatland uses to store style sheets, notation, etc. Ideally, you should never need this option since you get a newly rebuilt database each time you upgrade your package. But if things get weird, there's no harm in giving it a try.


