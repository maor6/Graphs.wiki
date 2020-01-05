The program consist of several classes and intefaces. we will explain the three main packeges - 

**The data stracture-**

DGraph class that implements the interface "graph" and create a directional weighted graph. The class has a road-system or communication network in mind - and should support a large number of nodes (over 100,000). 
The implementation based on two HashMaps to sure compact representation with a relatively short run time.
The class support the set of operations applicable on a graphs such as - remove node/edge , add node/edge , get the numbers of nodes/edges and more.

Node class that implements the interface "node_data" and create Node and the set of operations applicable on a node (vertex) in a directional weighted graph.

Edge class that implements the interface "edge_data" and create edge and the set of operations applicable on a directional edge(src,dest) in a directional weighted graph.

**The algorithems-**

Graph_Algo class that implements the interface "graph_algorithms" and consist of "regular" Graph Theory algorithms including:

1. save graph.
2. load graph.
3. chack if the graph is strongly connected.
4. find the shortest path between 2 nodes and the cost of it.
5. find the relatively short path which visit each node in a targets List.
6. deep copy of graph - used for the algorithms (for not to change the originl graph).

**GUI-**

To show the graphs and the resault of the algorithms , we use StdDraw and the class Graph_GUI.
you can save graph, load another, or run the algorithms in a pressing a button. 
the graph will be displayed in a simple and easy way.

**More-**

The program include more packeges:
Tests- we use Junit in our tests for test and review all the functions in the program- optimally.
utils-contains auiliary classes for the program , and StdDraw class for the graphical window.