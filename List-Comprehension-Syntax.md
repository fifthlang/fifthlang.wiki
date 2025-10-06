
 A sample:

```fifth
people: [Person] = [{ . . . }: Person from g4 + g5] ;
people2: [Person] = [{ . . . }: Person from g4 + g5 
  where g4 <- rq1 from g1, g5 <- rq2 from g2] ;
```

The list comprehension consists of these parts:
- projection declaration 
  a form of object initialiser statement
  `{Name = g1.Title}: InvoiceItem`
- generator source declarations
  Declaration of single variable containing an enumerable for the comprehension
  `from g1 <- getCartContents()
- generator filters
  Constraints on the possible values yield by the generator sources
  `where g1.UserId == "Eric", g1.Item.InStock == true`

in C# this would look like the following LINQ syntax:
```csharp
var gen1 = from g1 in getCartContents()
            where g1.UserId == "Eric" && g1.Item.InStock == true
            select new InvoiceItem {
                Name = g1.Title
            };
```
Which in turn lowers to:
```csharp
getCartContents()
    .Where(x => g1.UserId == "Eric" && 
                g1.Item.InStock == true)
    .Select(x => new InvoiceItem {
                Name = g1.Title
            });
```
Which in turn could be lowered to:
```csharp
getCartContents()
    .Where(SomeAnonymousStaticFunctions.Pred1)
    .Select(SomeAnonymousStaticFunctions.Proj1);
    
internal static class SomeAnonymousStaticFunctions
{
    static bool Pred1(CartItem g1)
    {
        return g1.UserId == "Eric" && g1.Item.InStock == true;
    }
    static InvoiceItem Proj1(CartItem g1)
    {
        return new InvoiceItem {
                Name = g1.Title
            };
    }
}
```

or

```csharp
var results = new List<InvoiceItem>();
var source = getCartContents();
while(source.MoveNext())
{
    CartItem g1 = source.Current;
    if(g1.UserId == "Eric" && g1.Item.InStock == true)
    {
        results.Add(new InvoiceItem {
                Name = g1.Title
            });
    }
}
```

 This lowering is much cleaner than the previous 2, requiring no type declarations use of lambdas, LINQ or method groups.  Does it lack any generality? No. 
 
 To reduce the possibility of symbol table pollution, this lowering could be encapsulated by a function, and at the site of the list comprehension the comprehension expression could be replaced by the function call expression instead.  Having the benefit of only using vanilla language structures means that comprehensions can be directly lowered with only the language features available right now.

Some of the original syntax that I envisaged involved having multiple generators separated by commas, and multiple predicates also separated by commas. The issue that this presents is what to do with the items in order to be able to run a **single** loop. The assumption is that they would either need to be zipped together, or a Cartesian product would need to be produced from all permutations of the elements of each generator.  This is the approach taken in the Erlang and Haskell programming languages, so is presumably considered common usage within the functional programming community.

Zip doesn't need special language accommodations the way a Cartesian product would since it can be provided as a built-in function over enumerables. It could be done explicitly by the user: `g <- zip(g1, g2)`.  So, In a sense, this is not really anything to do with list comprehensions at all. It is more about the construction of a generator to supply to a comprehension, meaning it doesn't need to be solved here. 

Cartesian products, on the other hand, would require multiple nested `for` loops to allow us to form each permutation. This obviously requires a different approach to lowering the comprehension into vanilla AST nodes.  But it is only a little more complicated than the base form having only one generator. In fact, the simple form is just a degenerate case of a Cartesian product over a single sequence.

```csharp
// invoiceItems: [InvoiceItem] = [{ . . . }: InvoiceItem 
// from g1 <- getCartItems(), g2 <- getStock() 
// where g1.UserId == "Eric", g2.InStock() == true] ;
var results = new List<InvoiceItem>();
var source1 = getCartContents();
while(source.MoveNext())
{
    CartItem g1 = source.Current;
    
    var source2 = getStock();
    while(source2.MoveNext())
    {
        StockItem g2 = source2.Current;
        
        if(g1.UserId == "Eric" && g1.Item.InStock == true)
        {
            results.Add(new InvoiceItem {
                    Name = g1.Title
                });
        }
    }
}
```

The question is, would this be helpful, intuitive, confusing, surprising? if not, then it might prove handy to support multiple generators after all.
