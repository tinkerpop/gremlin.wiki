The general rule is to avoid "Groovy closures":http://groovy.codehaus.org/Closures if possible. While using Groovy closures may make a path expression easier to read, unfortunately, its slower than the corresponding Pipe. However, when no corresponding Pipe exists, then a closure is the appropriate solution.

For example, over the graph described in [[Defining a More Complex Property Graph]], the following expression evaluates in 85 milliseconds.

```text
g.V.outE[[label:'followed_by']].inV.outE[[label:'followed_by']].inV['name']
```

The equivalent closure-based representation takes 180 milliseconds.

```text
g.V.outE{it.label == 'followed_by'}.inV.outE{it.label == 'followed_by'}.inV['name']  
```

The segment @outE[[label:'followed_by']]@ is two pipes: @VertexEdgePipe@ and @LabelFilterPipe@. The segment, @outE{it.label == 'followed_by'}@ is two pipes: @VertexEdgePipe@ and @ClosureFilterPipe@. Every time an object enters a @ClosureFilterPipe@, the closure is evaluated (which is not represented in native Java, but instead, Groovy). The truth-value returned by the closure @{it.label == 'followed_by'}@ determines whether @it@ is passed to the next step or not.

