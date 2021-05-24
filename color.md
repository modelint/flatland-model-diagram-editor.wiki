The `color` keyword is optional and specifies a background color for your diagram. In addition to making your diagrams look extra awesome, there are some practical benefits to coloring your background.

1. You don't get bombarded with all those bright white pixels when your diagram is vividly displayed on an expansive monitor.
2. When you are working with several models, a color coding system can help you quickly identify a particular diagram.

That said, background colors are problematic when you go to print hardcopy (anyone still doing that these days?) No worries old-timers. There's a flatland [command line option](https://github.com/modelint/flatland-model-diagram-editor/wiki/Command-line-options) that will turn the background color off so that you don't need to order another expensive toner cartridge after your A1 size printout completes in about three days.

#### Syntax
    color <color_name>

where `<color_name>` is a flatland defined color. Leon Starr has carefully handpicked and named all the colors you need and you can get a list of them via the command line. You don't like Leon's selection?!! Unfortunately you will have to make do until the YAML configuration interface is available at which point you will be able to create your own palettes. (Or if you are feeling adventurous, edit the color_instances.py module in the flatland/database/population directory wherever you have the app installed. Don't worry, YAML goodies are coming.