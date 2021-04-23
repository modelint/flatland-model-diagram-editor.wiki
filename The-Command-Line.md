## Basic command

```
% flatland -m <model> -l <layout_sheet> [ -d <diagram> ]
```


<layout_sheet> is a Flatland model layout sheet with a .mls extension
For now, <model> is an Executable Model Markup File with a .xmm extension (see wiki for this file's internal structure)
If you don't supply the name of a pdf file, a 'diagram.pdf' file will be created in the local directory if a diagram is successfully generated.

_I say 'for now' since Flatland is designed to support a variety of modeling languages. You will need to do a small amount of python programming to supply your own scripting language, parser and draw engine population class. It's actually not that complicated and you can use the Executable Model Markup components as an example._

## Options

-G Extremely helpful when you are laying out a diagram. It paints a grid to aid you in specifying node and connector placements. I always start with this option on until I'm happy with the diagram and then remove it to provide the final output.
-V Get the latest version of the tool
-N If you've done something wrong in your connector specifications and you aren't getting a diagram generated, you can try drawing only the nodes (classes, for example) to see if they are all in the right place. Mis-placed Nodes can cause all kinds of connector problems.
-R Rebuilds the database that Flatland uses to store style sheets, notation, etc. Ideally, you should never need this option since you get a newly rebuilt database each time you upgrade your package. But if things get weird, there's no harm in giving it a try.


