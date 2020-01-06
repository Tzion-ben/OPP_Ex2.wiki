This class implements the graph_aAgorithms interface:This interface represents the "regular" Graph Theory algorithms including:

## That class include the following methods:
- init(graph g): this method Initializing graphAlgo from graph type DGraph.
- init(String file_name): this method Initializing graphAlgo from csv file that holding a graph type DGraph.
- save(String file_name): this method is saving the graph to csv file.
- isConnected:  this method is checking if the directional graph is strongly connect or not by the method of DFS traversal on the graph recursively.
- shortestPathDist: this method return the length of the shortest path between src to dest, if the path is does not exist it's returns infinity (double). 
- shortestPath: this method returns a List of all the nodes (vertices) that include in the shortest path from src to dest,
this method base on the dijkstra algorithm, if it not  not exist it returns null.
- TSP: this method computes a relatively short path which visit each node in the targets List, if the targets are invlid
it returns null.
- copy: this method create a deep copy of the graph.
- DFSRec: this private method is run on every neighbors of the node by the dest id of all the edges of the specific node, and tag all the neighbors with '1' that mean this node was visited so at the end if all the nodes tags will be 1 the graph is strongly connected  | tag==0 :NOT VISETED ,tag==1 :VISETED.
- transpozeGraph: this private method return the transpose graph the this graph.
- zeroAllTags:  this private method sets all the w at the graph to zero before started to check at the method isConnectd.
- infinityAllWeight: this private method sets all the Weight at the graph to infinity before started to check at the method the shortest path.
- setsAllInfo: this private method sets all the info at the graph vertesis to the string with the number of the node id for help find the path at the method shortest.
- findMinWeight:  this private method find the vertex with the minimum Weight at all the graph.
- DFSRecForWeight: this private method is run on every neighbors of the node and if the wight of the neighbors nodes of this node is bigger then the wight of the edge to this node and the wight of the src node so it changes it to the wight of the edge and the src node (based on the Dijkstra Algorithm). In every iteration the  method calculates the smallest vertex and move from that vertex so on and recursvly calculates all weight of his neighbors and then take the smallest vertex again and so on Info of the dest vertex is full with the shortest path, if found more sorter then reset the info | tag==0 :NOT VISETED ,tag==1 :VISETED.
- 

