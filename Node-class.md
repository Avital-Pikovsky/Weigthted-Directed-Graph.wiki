This class implements the interface node_data, and represent a node with a key.



### Parameters:

1.Int key - the id of the node.

2.Int tag - temporal data, used in specific algorithms as a marker.

3.Double weight -  temporal data double, used in specific algorithms to store dynamic info.

4.Location - the location of the node as a point.

5.String info - temporal data string, used in specific algorithms to store dynamic info.


### Constructors:


1.Default constructor - creates the default constructor with reset parameters.

2.Full constructor - constructor that gets all the parameters as arguments and create a node by them.

3.Copy constructor - gets a node as an arguments and create a copied version of this node.


### HashMap:
We wanted a data structure that will allow us to perform acts on the graph at O(1), so a hasp map was the ideal option, because each node has a unique key.

The hash map contains all the edges that goes out from a specific node as values and the keys are the destination node's key.


### Getters&Setters
Simple getters and setters for the parameters.

![WhatsApp Image 2020-01-02 at 19 27 51](https://user-images.githubusercontent.com/57085913/71681814-67eab200-2d96-11ea-98c1-fba4bfd95cda.jpeg)
