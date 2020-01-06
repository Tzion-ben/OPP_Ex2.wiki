This class implements the graph interface:The graph interface represents a directional weighted graph.
The interface has a road-system or communication network in mind - and should support a large number of nodes (over 100,000).

_The Dgraph's edges and nodes are based on the HashMap Data Structure:_
## That class include the following methods:
- GetNode: this method returns the specific vertex by his id in O(1).
- GetEdge: this method returns a specific edge with unique source and destination in O(1).
- AddNode: this method add a node to the graph.
- Connect: this method is create a new edge between some source noce to some destination node.
- GetV: This method return a pointer (shallow copy) for the collection representing all the nodes in the graph. 
- GetE: This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node). 
- RemoveNode: this method removes all the edges the goes from the vertex in O(1) and then runs in O(n) on the all other vertices and remove all the edges from all the vertices that there destination is the vertex that the method will remove.
- RemoveEdge: this method will remove the edge iff it exists and return it's data, if not, it will return null.
- NodeSize: this method returns the number of the vertices in the graph.
- EdgeSize: this method returns the number of the edges in the directional graph.
- GetMC: this method return the number of changes at the graph.
- equals: this method checking if two graphs are equal.