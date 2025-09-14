In [[Embedding SPARQL Queries]] I touch on the composition of graphs as sources for comprehensions.  It makes it clear that construction and manipulation of RDF graphs, queries and triples is a vital syntactic component that can greatly add to the ease of working with RDF.

Here's an example:

```csharp
rq1: query = <<{some query}>>;
rq2: query = <<{some other query}>>;

g1: graph = . . . ;
g2: graph = . . . ;
g3: graph = rq1 <- g1;
g4: graph = rq2 <- g2;
g5: graph = g3 + g4;
```