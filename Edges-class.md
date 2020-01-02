This class represent an edge between two nodes with a specific direction.

### Parameters: 

1.Int src : the key of the source node of this edge.

2.Int dest: the key of the destination node of this edge.

3.Int tag: temporal data, used in specific algorithms as a marker.

4.Double weight – represent how much it ‘costs’ to cross this edge.

5.String info: temporal data string, used in specific algorithms to store dynamic info.

### Constructors:

1.Default constructor: creates a default edge with resets parameters.

2.Full constructor: constructor that gets all the parameters as arguments and create an edge by them.

3.Copy constructor: gets an edge as an arguments and create a copied version of this edge.

### Getters&Setters

Simple getters and setters for the parameters.
![edge](https://user-images.githubusercontent.com/57085913/71680975-3375f680-2d94-11ea-8478-09216d2ac44e.png)