The `color` keyword is optional and specifies a background color for your diagram. In addition to making your diagrams look extra awesome, there are some practical benefits to coloring your background.

1. You don't get bombarded with all those bright white pixels when your diagram is vividly displayed on an expansive monitor.
2. When you are working with several models, a color coding system can help you quickly identify a particular diagram.

That said, background colors are problematic when you go to print hardcopy (anyone still doing that these days?) No worries old-timers. There's a flatland [command line option](https://github.com/modelint/flatland-model-diagram-editor/wiki/Command-line-options) that will turn the background color off so that you don't need to order another expensive toner cartridge after your A1 size printout completes in about three days.

#### Syntax
    color <color_name>

where `<diagram_type>` is a name that may contain spaces. Supported types are `class`, `state machine`, `collaboration` and `domain`.

NOTE: So far, only `class` has been tested so please refrain from using the other types until each has been tested. We’ll keep you posted here and in the git hub readme file.

#### Example

	diagram state machine // We're drawing a state machine diagram!

#### Function

Specifies the type of diagram you are drawing. It should be consistent with the model file. So if the model file specifies a class diagram, the diagram type must be `class`.

#### Current support
Flatland currently supports the `class` diagram type only.

#### Developer extensions
Flatland was designed so that it can be extended to support a wide variety of node-connector diagram types if you supply your own model language/parser and a single python class to invoke the appropriate diagram node/connector creators.