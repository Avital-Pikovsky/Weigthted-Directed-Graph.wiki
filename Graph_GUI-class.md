This class contains methods that can paint a graph to the screen, using StdDraw class and JFrame.

### Parameters:

1.Graph_Algo gra.

2.Graph g.

### Constructors: 

1.Default constructor - creates a default Graph_GUI object, and connecting all his parameters.

2.Constructor(graph) - constructor that gets a graph as an argument and creating a new Graph_GUI with this graph.

### Functions:

1.Init - a method that initialize this Graph_GUI from a graph.

2.Init (file) - a method that initialize this Graph_GUI from a txt. file.

3.Draw all- the main pain function, calls all the ‘mini paint’ methods in order to paint the whole graph.

4.Draw canvas - a method that set the size and scales of the graph by the nodes locations.

5.Draw nodes - a method that loops on the graph nodes and paint each one on the screen.

6.draw edges - a method that loops on the graph edges and paint each one to the screen, with a marker of the edge destination.

7.Get algo - returns this Graph_GUI graph_algo.

8.Get dgraph - return this Graph_GUI graph.


![fox](https://user-images.githubusercontent.com/57085913/71643325-10c6dd80-2cc1-11ea-8077-320ff3f6bfe4.png)