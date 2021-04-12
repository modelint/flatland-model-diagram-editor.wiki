## What is an executable model markup file?

As a Flatland user you will want to specify your Executable UML models in a text file without any notation or graphical layout information. The model file specifies only the semantic and logical model content that would be true regardless of how you viewed the model.

This file will be parsed so that the content is available to Flatland for layout purposes. In fact, the parsed model data is available to any downstream process that has a use for the model information.

Once parsed, a python class combines the parsed model data with data parsed from a selected layout file (.mls) and drives the Flatland layout engine which, hopefully, produces diagram output in the form of a pdf (for now).

For now, only Executable UML class models are supported. And only the diagram content at that, so class and relationship descriptions are not yet integrated into the model content.

The executable model markup language does support a complete domain model with state diagrams, action language and everything, but we are only using it draw class diagrams for now. Consequently, this guide will limit the discussion to class diagrams only.

In this guide we will see how a subsystem class model can be described in terms of Executable UML classes, attributes, methods and relationships. We will also specify metadata such as author, title, document version, etc.

