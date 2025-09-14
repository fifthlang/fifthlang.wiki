While thinking about [[Graph Restructuring Comprehensions]] I touched on SPARQL queries a few times.  A natural pattern started to arise within statements like these:

```sparql
g: graph = <<{
  PREFIX foaf:   <http://xmlns.com/foaf/0.1/>
  PREFIX org:    <http://example.com/ns#>
  PREFIX x:    <http://example.com/x#>

  CONSTRUCT { ?p x:name ?name; x:age ?age }
  WHERE  { ?p org:uid ?name; foaf:age ?age }
}>> from store;
```

The syntax:

```csharp
<<{some query}>> from store
```