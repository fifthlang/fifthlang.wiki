# Lists

I envisage a syntax very similar to the Haskell or [Erlang list comprehension](https://www.erlang.org/doc/system/list_comprehensions.html) syntaxes:

## Type Declaration

```fifth
xs: int[];
```

## List Literals

```fifth
xs = [1, 2, 3, 4, 5];
```

## List Comprehensions

```fifth
ys: [int] = [x in xs # x % 2 == 0];
```

The list comprehension can be directly translated into normal LINQ syntax on a regular `List<T>`.  With a little effort, so can the array syntax.  There's also no real reason why we can't have comprehensions on arrays either.
