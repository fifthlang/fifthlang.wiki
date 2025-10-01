The aim of "*Graph Restructuring Comprehensions*" is to combine a syntax similar to 5th's object destructuring (called 'restructuring' since we're building objects, not breaking them down), the query syntax from SPARQL and the list comprehension syntax to allow a seamless representation of the mapping between a result retrieved via a normal SPARQL query and the object properties of a sequence of object instances.  In practice, this may end up looking a lot like [Erlang List Comprehensions](https://www.erlang.org/doc/system/list_comprehensions.html). 

See also:
- [[lists]] for syntax related to comprehensions
- [[Embedding SPARQL Queries]] for syntax related to using SPARQL directly within source code.

## Tabular Queries

This fragment shows the construction of a list of instances of `Person`.

```sparql
[{
  Age = ?p,
  Name = ?s
 }: Person where <<{
  SELECT ?s ?p ?o
  WHERE
  {
    ?s :age ?o .
  }
}>> from store]
```

The data retrieved by the comprehension comes from the the triple store `store`.  
The SPARQL query sent to the store is:

```sparql
{
  SELECT ?s ?p ?o
  WHERE
  {
    ?s :age ?o .
  }
}
```

The result of such a query is a tabular result set, which can be mapped onto the properties of the object instances being created.

The restructuring syntax

```sparql
{
  Age = ?p,
  Name = ?s
 }: Person
```

Follows the 5th object instantiation syntax.  However, it allows the SPARQL variable syntax to be used to supply the property initialisation value expressions. 

## Graph Queries

Being graph-structured, a graph result set has no natural ordering to use to step through the results to instantiate objects and to pick values to assign to the instances' properties.  

In that case, the graph can be pulled back and stored into a `graph` object:

Consider this little query that builds a graph rather than a tabular result set.

```sparql
PREFIX foaf:   <http://xmlns.com/foaf/0.1/>
PREFIX org:    <http://example.com/ns#>
PREFIX x:    <http://example.com/x#>

CONSTRUCT { ?p x:name ?name; x:age ?age }
WHERE  { ?p org:uid ?name; foaf:age ?age }
```

we can build a `graph` object by running the query against a `store` or other `graph`.

```csharp
g: graph = <<{
  PREFIX foaf:   <http://xmlns.com/foaf/0.1/>
  PREFIX org:    <http://example.com/ns#>
  PREFIX x:    <http://example.com/x#>

  CONSTRUCT { ?p x:name ?name; x:age ?age }
  WHERE  { ?p org:uid ?name; foaf:age ?age }
}>> from store;
```

## Outstanding Questions

1. How do you do this recursively
2. How do you use this syntax to construct a single object using object instantiation syntax?
