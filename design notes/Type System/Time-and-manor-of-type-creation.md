---
title: Time-and-manor-of-type-creation
tags:
  - problem
  - unsolved
  - fifthlang
  - design
solution: ...
project: fifthlang
date: 2024-09-04
parent: "[[meta/tables-of-contents/Problems|Problems]]"
---
# Time-and-manor-of-type-creation

## PROBLEM

- Type creation always seems to have not enough data, or to happen too late. What is a better design that will assist with the process of AST building and type inference?

## REQUIREMENTS

- Easy to create a type that persists for the whole compilation process
- Registration of .NET primitive types
- simple type identifiers are all that are passed around and used to identify types
- richer source of type info is quick to lookup.
- reverse lookup of typeId given name and/or other type information.
## ISSUES

- type IDs can be dispensed easily through the use of the `TypeId` type, and `InterlockedIncrement`.
- Gradual filling in of the blanks during type checking and type inference requires the recreation of the type as new properties are added to it. 
- `FifthType` is part of the AST hierarchy, not information about it
- All elements of the AST hierarchy must have a type, even if it doesn't make sense. The only things that should have their own types are:
    - ClassDefs
    - Expressions
- Nominal type systems get by with string comparisons/hashing. A typeid is really just a convenient way of achieving the same thing.
- Registration of regular .NET types, as though they were from the fifth type system
## QUESTIONS

- [ ] A sequence of things that you don't know (but need to)

## REFERENCES

- [Algebraic data type - Wikipedia](https://en.wikipedia.org/wiki/Algebraic_data_type)
- https://langdev.stackexchange.com/a/431/6261
- [domn1995/dunet: C# discriminated union source generator (github.com)](https://github.com/domn1995/dunet)
    - ![[assets/Pasted image 20241012071209.png]]
    ```csharp
    string GetName(FifthType<int> ft)
        => ft.Match(
            primitive => "primitive " + primitive.innerType.ToString(),
            netType => ".NET type " + netType.theType.Name,
            type1 => ".Internal Type " + type1.Name
        );
    ```
- [csharp-uniontypes/docs/tutorial.md at main · johnazariah/csharp-uniontypes (github.com)](https://github.com/johnazariah/csharp-uniontypes/blob/main/docs/tutorial.md)

## IDEAS

- TypeIDs are introduced as properties into the AST hierarchy as they are needed
- Only TypeIds are used to adorn things, not the full type
- FifthType is removed from the AST Hierarchy
- The following Sum Type representation of the types of types looks like it could work nicely:

```csharp
[Union]
partial record FifthType
{
    partial record NoType();
    /// <summary>
    /// Type of some reference to a .NET type
    /// </summary>
    partial record NetType(System.Type TheType);
    /// <summary>
    /// Type of a User Defined Type
    /// </summary>
    partial record TUDType(int TypeId, string Name);

    /// <summary>
    /// Type of a function from some sequence of types to some type
    /// </summary>
    partial record TFunc(List<FifthType> ParamTypes, Maybe<FifthType> ResultType);

    /// <summary>
    /// type of an array of things
    /// </summary>
    partial record TArrayOf(FifthType ElementType);

    /// <summary>
    /// type of a list of things
    /// </summary>
    partial record TListOf(FifthType ElementType);

    public required TypeId TypeId { get; init; }
}

[Union]
partial record Maybe<T>
{
    partial record Some(T Value);
    partial record None();
}
```
At the outset, all things are assigned a FifthType.NoType, and after type-checking they can be assigned on of the others.  The Maybe Monad is used to represent that the return type of a function is optional.
## Outline of the Solution

The lifecycle of a type in the compiler follows a path a little like this:
1. (during AST building) we get a hint of the type in the form of a string mentioned in something like a `variableDecl` or `propertyDef`.
    1. (the first time) a symbol table entry is created for the type and for the thing being declared.
2. (later on during AST Building) we come upon the user defined type definition for the type (as a `ClassDef`)
    1. The symbol table entry is created, but so is an entry in the `TypeRegistry` linked to the FQ Name of the type
3. (during type inference, and after initial AST construction) we assign a `TypeId`  to all expressions and `functionDef`s
    1. The `TypeRegistry` should be complete, by this point, so anything not found is an error.
    2. All type-unresolved symbols in each scope's `SymbolTable` are looked for in the `TypeRegistry`.
    3. The `TypeId` of the found Registry entry are assigned to the AST element referenced by the `SymTabEntry`.
    4. The `TypeId` is subsequently changed if any implicit type coercions are required/found
4. (during type checking) we validate that all operations on the type are permissible in the circumstances
    1. For each function call identified in a `functionCallExp` or (binary or unary) expression, there should be one function that has the type signature needed to perform the operation.   If there is not, then it is either an `UndefinedOperationException` (if less) and `AmbiguousCallException` (if more)
