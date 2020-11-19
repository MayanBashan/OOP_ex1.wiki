# Home

### Overview

This project contains the following classes and methods, which represents an undirected and weighted graph:

#### WGraph_DS class
    Constructores.
    public node_info getNode(int key);
    public void addNode(int key);
    public void connect(int node1, int node2, double w);
    public Collection<node_info> getV();
    public Collection<node_info> getV(int node_id);
    public node_info removeNode(int key);
    public void removeEdge(int node1, int node2);
    public int nodeSize();
    public int edgeSize();
    public int getMC();
    public boolean equals(Object o);

#### WGraph_Algo class
    Constructores.
    public void init(weighted_graph g);
    public weighted_graph get_graph();
    public weighted_graph copy();
    public boolean isConnected();
    public double shortestPathDist(int src, int dest);
    public List<node_info> shortestPath(int src, int dest);
    public boolean save(String file);
    public boolean load(String file);
    public boolean equals(Object o);
    public int hashCode();

