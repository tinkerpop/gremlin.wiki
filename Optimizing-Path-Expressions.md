The general rule is to avoid "Groovy closures":http://groovy.codehaus.org/Closures if possible. While using Groovy closures may make a path expression more expressive, unfortunately, its slower than the corresponding Pipe. However, when no corresponding Pipe exists, then a closure is the appropriate solution.

For example, over the graph described in [[Defining a More Complex Property Graph]], the following expression evaluates in 85 milliseconds.

```java
g.V.outE[[label:'followed_by']].inV.outE[[label:'followed_by']].inV['name']
```

The equivalent closure-based representation takes 180 milliseconds.

```java
g.V.outE{it.label == 'followed_by'}.inV.outE{it.label == 'followed_by'}.inV['name']  
```
