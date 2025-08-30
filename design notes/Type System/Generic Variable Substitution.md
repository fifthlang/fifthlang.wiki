---
title: Generic Variable Substitution
tags:
  - problem
  - fifth/typesystem
  - solved
project: fifthlang
solution: Conversion of the AST model (and IL AST) to use immutable record types, and reconstruct a copy of the AST type on visitation
---

- PROBLEM
	- I need a nice clean elegant and simple way to perform variable substitution
- KNOWN
	- The current approach, using tables of string substitutions and a visitor, seems a little fiddly and arbitrary
- QUESTIONS
	- [ ] Are there any mutating alternatives to the visitor pattern?
- IDEAS
	- Part of the issue is that the visitor pattern is based on the idea that we work with the AST tree _as it is_ rather than how it should be. What's needed is to be able to transform in  the process of visiting a node.  i.e. we pass in a node to the visitor, but that's not necessarily what we get out,.  That model is fundamentally incompatible with the visitor pattern, since the visitor is part of the call chain, and is thus unable to replace itself.
		- What's required in this case, is an AST aware tree version of the Map function.
- TESTS
	- [x] Something that would help to falsify a hypothesis (or not)
- TASKS
	- [x] Something that must be done to achieve a test
