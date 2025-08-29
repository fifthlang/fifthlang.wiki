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

### Sugaring the Syntax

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