The Blueprints interface provides a removeEdge method that Gremlin can call.

For example, say we need to delete all 'DEPENDS_ON' edges from the tail vertices of the incoming edges of vertex 4883:

g.v(4883).inE.outV.outE("DEPENDS_ON").each{ g.removeEdge(it) }
