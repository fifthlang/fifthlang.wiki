# Representing RDF Resources and Making Statements About Them

What are the possible kinds of syntactic sugar that can be used in representing assertions?

## Functional Notation

```
f(a,b) ~> <a, f, b>

like(alice, bob)
```
## Notation 3

```
a f b, c .

~> <a,f,b> && <a,f,c>

alice like bob, charlie.
```
## Object Notation

```
a.f = b; ~> <a,f,b>

alice.like = bob;
```
## Combined Object & Functional

```
a.f(b); ~> <a,f,b>

alice.like(bob);
```

### Lowering the Assertion Syntax

Functional syntax means that as far as the parser and the AST are concerned, there need not be any difference between regular operations and those making assertions and retractions.  The only thing that marks an operation as being an assertion is the type of the thing having assertions made about it.

```
foo(bar, baz);
```

is an assertion about `bar`.  It could be translated into something of this sort:

```csharp
assert(default_context, bar, foo, baz);
```

So depending on the type checking results, a further modification might need to be made to ensure that the function calls are translated into assertions.

Do I need a signal to tell the type checker that we are not dealing with regular functions and object instances, but are instead working within the realm of RDF Class instances and predicates?

## Making Declarations

Some of the flavour of an RDFS property decl can be made in a class decl.  Consider this RDFS decl:

```turtle
PREFIX x: <http://www.example.org/exampleDocument#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
x:Person a rdfs:Class.

x:age rdfs:domain x:Person;
    rdfs:range xsd:Duration.
```

We could declare something that could be transformed into the above.

```csharp
alias x as <http://www.example.org/exampleDocument#>
alias xsd as <http://www.w3.org/2001/XMLSchema#>

class Person in x
{ 
    age: TimeSpan ;
}
```

there needs to be a way to know that TimeSpan is convertible into `<xsd:Duration>` and that the property definition needs to be asserted in the KG.
We could prefix the decl with something to indicate an asserted statement as well as a .NET auto property decl. 

```csharp
alias x as <http://www.example.org/exampleDocument#>
alias xsd as <http://www.w3.org/2001/XMLSchema#>

class Person in x
{ 
    claim age: TimeSpan ;
}
```
or perhaps surround it with a fence that says the same:

```csharp
alias x as <http://www.example.org/exampleDocument#>
alias xsd as <http://www.w3.org/2001/XMLSchema#>

class Person in x
{ 
    claim
    {
        age: TimeSpan ;
    }
}
```

Or perhaps being in a class that is `in x` is enough of a clue to indicate that everything said about the class is assertable.

So, an RDFS property declaration defines a `domain` and a `range`. In the case of a property declaration in fifth, the domain is given since it takes place within the body of the domain declaration. 

But say you wanted to be able to reuse properties from a class defined elsewhere. For example, the `foaf` ontology defines `givenName`, `lastName`, `mbox`, etc that I may wish to use on `Person`.  A common idiom within object-oriented programming languages is to use inheritance. But we could argue that there are too many other classes that could define this, as this is an open-world assumption. So we never know what other classes we would want to inherit from, or we might just say we have to allow multiple inheritance and pull in whatever classes we can. 

RDFF also allows you to define a property in isolation of any specific class by simply defining a `range`. You might define a property called `age`, separate from anything, just having a range and no domains, which is the equivalent of saying that anything can have this. In an object-oriented programming language, this might devolve to making the domain the `Object` class, which is the supertype of all classes. 

But maybe it would be better to simply say that regardless of what the object-oriented properties are of the class, you can make any knowledge graph assertions about an instance, and it will be recorded in the knowledge graph. So maybe we need syntax to be able to do that, and really there has got to be some sort of syntactic sugar over some standard functions. Maybe things like, if you have a triple where the subject or object is an assertable class, then that class is assumed to have a function `getURL(): IRI` that returns the fully qualified `IRI` of the _instance_ or the `type` and will supply that. 

Similarly, declaring or making a triple assertion can then become syntactic sugar for an RDF graph insertion statement. Maybe the embedding of RDF capabilities into a programming language is as simple as defining a few base class interfaces and some helper functions, and then having a language transformation interface that looks for clues about a thing being assertable, and basically adds a common interface to the basic class and a default implementation of a function on that interface that supplies the instance IRI. 

Then all you need is the assertion syntax, and you automatically have the ability to make assertions about objects, assign values in assertions, and enable expressions as the subjects of assertions. Maybe even have an expression type that resolves to the IRI of an instance in the knowledge graph. This might benefit from a simple keyword function, like `iriOf(eric)`.

```csharp
public class Person : IAssertable<Person>
{
    public Uri GetInstanceUri() => new Uri("http://...");
    public Uri GetTypeUri() => new Uri("http://...");
}
```

An assertion could also be a simple lowering transformation:

```csharp
public class Person : IAssertable<Person>
{
    public Uri GetInstanceUri() => new Uri("http://...");
    public Uri GetTypeUri() => new Uri("http://...");
    calulate_age(val: datetime): TimeSpan
    {
        return datetime.Now() - val;
    }
    foo(): void{
        eric: Person("eric", "morecambe");
        someGraph = <{
            d: datetime = new datetime(1926, 5, 14);
            eric.dob = d;
            eric.age = calculate_age(d);
        }>;
    }
}
```

The `<{` punctuation could act as a signal to start creating a graph (in memory). The assignment in the block is assumed to result in immediate assertions into the graph.

```csharp
var eric = new Person("eric", "morecambe");
IGraph g = new Graph();
{
    var d = new datetime(1926, 5, 14);
    eric.dob = d;
    IUriNode __eric_resource = g.CreateUriNode(UriFactory.Create(eric.GetInstanceUri())); 
    IUriNode __age_resource_ = g.CreateUriNode(addSegment(UriFactory.Create(eric.GetTypeUri(), "age"))); 
    IUriNode __dob_resource_ = g.CreateUriNode(addSegment(UriFactory.Create(eric.GetTypeUri(), "dob"))); 
    ILiteralNode __age_literal = g.CreateLiteralNode(calculate_age(d));
    g.Assert(new Triple(__eric_resource, __age_resource_, __age_literal));
    g.Assert(new Triple(__eric_resource, __dob_resource_, d);
}
someGraph.Merge(g);
```

This instantiates a new in-memory graph called `g` that receives a couple of triples.  That graph is merged into the pre-existing graph `someGraph`. In the scope opening after the tmp graph is created, there are assignments to objects as well (`eric.dob = d;`).  They will continue to have their effect.

### `with` syntax.

Just as turtle has a syntax for making repeated statements about the same subject:
```turtle
:eric :age 71;
    :dob "1926-05-17"^^xsd:date .
```

the `with` syntax can serve the same purpose:
```csharp
public class Person : IAssertable<Person>
{
    public Uri GetInstanceUri() => new Uri("http://...");
    public Uri GetTypeUri() => new Uri("http://...");
    calulate_age(val: datetime): TimeSpan
    {
        return datetime.Now() - val;
    }
    foo(): void{
        eric: Person("eric", "morecambe");
        someGraph = <{
            with eric
            {
                d: datetime = new datetime(1926, 5, 14);
                dob = d;
                age = calculate_age(d);
            }
        }>;
    }
}
```

I'm not sure it adds to readability and probably complicates everything.

## Problems with the Regular Object Accessor Syntax



## Conclusions

Since all assertions and retractions happen to some graph, it must be in scope:

```
  with alice:
      like(bob)    <-------assertion
      not like(charlie) <--retraction
```

by default, every method is enclosed in an implicit `with this:` that will make **it** the subject of all assertions/retractions.  All `with` statements within that scope will be relative to the outer scope.  So the above would be equivalent to:

```
  with this:
  with alice:
      like(bob)    <-------assertion
      not like(charlie) <--retraction
```
or
	```
	  with this.alice:
	  like(bob)    <-------assertion
	  not like(charlie) <--retraction
	```
An example of class structure:

```
  class Alice:
    def init(someone, somecar, some_book):
      like(someone)
      own(somecar)
      read(some_book)
  
  # need some way to distinguish between assertions and methods.  Here I use capitalisation
  def HasRead(some_book):
    read(some_book)
```

The nature of object orientation in this case is that the implicit subject of every assertion is `this`.  By convention we might be able to say that `this` equates to `Alice` in some way linking the scope to the resource identified by the class name.

This notation should distinguish between types and instances:

```turtle
	  class Person:
	    defp name, email, phone: int
	    - Create Alice from Person, Employee, Citizen
	    defp hobby: string
	    . . .
```

might equate to:

```turtle
	  Person a owl:Class.
	  name rdfs:domain Person; rdfs:range xsd:integer.
	  . . . 
```
      
%% vim: set ts=2 sw=2 tw=120 et foldmethod=syntax foldlevelstart=20 : %%