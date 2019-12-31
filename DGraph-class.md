This class implements the graph interface, representing a basic graph that contains edges and verticles.

### HashMap:

We wanted a data structure that will allow us to perform acts on the graph at O(1), so a hasp map was the ideal option, because each node has a unique key.
The hasp map contains all the nodes in the graph as values,
And their keys are the hasp map keys.

### Functions:

1.GetNode – a method that has a key as an argument, and returns the matching node, if there is any.

2.GetEdge – a method that has source and destination as arguments, and returns the edge that connects them, if there is any.

3.AddNode – a method that has a node_data object as an argument, and adds it to the graph, if there isn’t already a node with the same key.
Connect – a method that has source, destination and positive weight as arguments, and creates an edge between them with the given weight. 

4.GetV – a method that returns all the nodes in the graph, in form of a collection. 

5.GetE – a method that gets node key as an argument, and returns all the edges that goes out from this node, in form of a collection.

6.RemoveNode – a method that gets a node key as an argument, removing it from the graph if it exist, and also removing all the node’s associated edges.

7.RemoveEdge – a method that gets a source and destination as arguments and removing the edge between them, if it exist.

8.NodeSize – a method that returns the amount of the nodes in the graph.

9.EdgeSize – a method that returns the amount of edges in the graph.

10.GetMC – a method that return an int, representing the current states of the graph.
Iterator – a method that’s return an iterator that can loop on the hasp map values.
