The Neo4j Graph Database provides an implementation of the OpenRDF Sail interface. You can access this implementation through Gremlin with the following Neo4j Sail functions. Please see [[Sesame Sail Quad Store]] for other Sail-based functions that you can use with Neo4j Sail.

# "Linked Data Sail Functions":#linkeddatasail_functions
# "MemoryStore Sail Functions":#memorystore_functions
# "NativeStore Sail Functions":#nativestore_functions
# "Neoj Sail Functions":#neo4jsail_functions
  ** @graph neo4jsail:open(string)@

h2(#neo4jsail_functions). Sail Functions

h3. Open @graph neo4jsail:open(string)@

This function opens a Neo4j Sail repository. The string parameter provided is the directory to load the Neo4j Sail repository from or to create a new Neo4j Sail repository if no such directory exists.

bc. gremlin> $_g := neo4jsail:open('/tmp/neo4jsail')
==>sailgraph[graphdatabasesail]