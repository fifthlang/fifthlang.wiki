---
id: 98skm68co1t9gn1wph8qupn
title: Compilation Process
desc: ''
updated: 1721628866815
created: 1721628866815
---
- The Fifth Compilation process proceeds like this:
	- initial invocation
	- parse and process the shell arguments
	- compute names for temp IL or output files
	- Start Parsing the source file
		- load primitive types into type registry
		- register operators on the primitives
		- parse the source file to a Parse tree
		- convert the parse tree to an AST
		- Add common assembly references to output assembly (like mscorlib etc)
		- Add builtin functions to the list of functions found by the parser
		- link the AST tree vertically
		- split apart compound variables
		- gather and transform overloaded (multiclause) function definitions
		- look for more opportunities to link the AST tree vertically (with newly created functions)
		- build the symbol table
		- annotate AST nodes with type information (i.e. attaching [[me/projects/fifthlang/Type System/TypeId]]s registered in the type registry)
			- perform type checking
				- type lookup
				- operator [[coercion]]
	- Perform the Code Generation
		- create #CIL file for generation of intermediate code
		- run `ilasm` over the generated #CIL
-