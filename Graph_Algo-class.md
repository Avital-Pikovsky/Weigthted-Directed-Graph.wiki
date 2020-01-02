This class implemets graph_algorithms. Contains a set of algorithems and methods that can be performed on a given graph.

### Parameter:

graph g - the algorithems will perform on this graph. 

### Constructors:
1.Default constructor - creates a default Graph_Algo object.

2.Constructor(graph) - constructor that gets a graph as an argument and creating a new Graph_Algo with this graph.


### Functions:

1.Init(graph) - a method thats initialize this graph_algo graph with the given graph.

2.Init (file) - a method that’s initialize this graph from a txt. file.

3.Save - a method that’s save this graph as a txt. File.

4.Set tag - a private method that sets all the node tags on this graph to 0.

5.isConnect - a method that checks if the graph is connected, meaning that from every node there is a way to all the other nodes.

6.shortestPathDist - a method that calculate the shortest path from given source point to given destination point, in form of the lowest total weight.
This function's algorithm is base on the [Dijkastra algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).

7.STPD - a private method that use recursion to move on the whole graph, and check all the routes between the nodes. Used a side function for the shortest path methods.

8.shortestPath - same as the shortestPathDist, the only difference is that this method returns a list of node_data that represent the actual shortest way between the source node to the destination node.

9.TSP - a method that gets a list of node_data representing some nodes from the graph, and finds the shortest route that visits all this list nodes.

10.Copy - a method that creates a copied version of this graph_algo.

![star](https://user-images.githubusercontent.com/57085913/71643316-f5f46900-2cc0-11ea-9470-06cecc612914.png)
