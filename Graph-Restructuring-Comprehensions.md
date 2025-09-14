The aim of "*Graph Restructuring Comprehensions*" is to combine a syntax similar to 5th's object destructuring (called 'restructuring' since we're building objects, not breaking them down), the query syntax from SPARQL and the list comprehension syntax to allow a seamless representation of the mapping between a result retrieved via a normal SPARQL query and the object properties of a sequence of object instances.  In practice, this may end up looking a lot like [Erlang List Comprehensions](https://www.erlang.org/doc/system/list_comprehensions.html). See [[lists]] for more discussions.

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
