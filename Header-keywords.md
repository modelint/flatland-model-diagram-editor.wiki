## Header keywords

The header is a set of keywords and arguments that must appear above the node and connector content in your layout file. Each keyword may appear only once. Some keywords are required while others are optional. If you leave out an optional keyword, default argument values will be applied. Here is an example header with the complete set of keywords.

	diagram class
	notation Starr
	presentation default
	orientation landscape
	sheet D
	padding l130 b230 t10 r10 // left, bottom, top, right diagram
	frame TRI MBSE
	frame_presentation default

The `presentation`, `padding`, `frame` and `frame_presentation` keywords are all optional.