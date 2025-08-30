---
id: ki9iklfgpufk89erdh155cf
title: Algorithm
desc: ''
updated: 1721628866820
created: 1721628866820
---

title:: fifthlang/destructuring/algorithm
tags: fifth, destructuring, algorithm

- ```go
  foo(b: Bar{baz: Age, bob: Height}): int {
    return baz;
  }
  ```
- should become
- ```go
  foo(b: Bar): int {
    baz: int = b.Age;
    bob: int = b.Height;
    return baz;
  }
  ```
- The Algorithm:
- ```
  for each DestructuringParamDecl d
  	x := d.Name
      for each bound variable 
      	create a var decl at start of body
          initialise var with value of full name of bound property 
  ```