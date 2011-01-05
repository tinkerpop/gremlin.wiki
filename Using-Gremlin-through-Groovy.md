Gremlin works by using the "metaprogramming":http://en.wikipedia.org/wiki/Metaprogramming facilities provided by "Groovy":http://groovy.codehaus.org/. There is single Groovy class called @Gremlin.groovy@. If that class is constructed, then it appends particular properties and methods to various @MetaClass@ objects. Thus, to use Gremlin while in Groovy, simple construct @Gremlin.groovy@.

```java
new Gremlin();
```