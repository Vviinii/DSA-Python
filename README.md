Drone Delivery Graph Planner
A graph-based drone delivery project built for Data Structures and Algorithms, focused on modeling delivery networks and solving routing problems with classic graph algorithms.

Overview
This project represents a drone delivery system as a weighted graph, where nodes model locations and edges model connections with relevant costs such as distance, energy use, or capacity.
 The implementation is designed to demonstrate how fundamental data structures and graph algorithms can be applied to a practical logistics scenario.

Features
Graph modeling using an adjacency-list structure for efficient storage and traversal.

JSON-based input format for creating and testing custom delivery networks.

Breadth-First Search (BFS) for reachability and traversal tasks.

Dijkstra’s algorithm for shortest-path routing.

Edmonds–Karp for maximum flow analysis in constrained networks.

Kruskal’s algorithm for minimum spanning tree construction.

Complexity-oriented design with attention to algorithm choice and performance trade-offs.

Project Structure
Typical files in the project include a graph model such as graph.py and an algorithm implementation module such as algorithms.py.
 The graph is commonly loaded from JSON input, then processed by the selected algorithm depending on the task being solved.

Algorithms Used
Algorithm	Purpose
BFS	Explore reachable nodes and perform unweighted traversal tasks.
Dijkstra	Compute shortest paths in weighted graphs.
Edmonds–Karp	Determine maximum flow in a capacity-constrained network.
Kruskal	Build a minimum spanning tree for efficient network connection planning.
Why This Project
This project combines theoretical DSA concepts with a concrete use case, making algorithms easier to understand in practice.
 It is useful as a course submission, a learning reference for graph algorithms, and a strong GitHub portfolio piece for algorithmic problem solving.

Getting Started
Clone the repository.

Open the project in Python.

Prepare a JSON graph input file.

Run the desired algorithm on the network.

Review the output and complexity behavior for different datasets.

Learning Goals
The project highlights graph representation, pathfinding, flow networks, spanning trees, and complexity analysis in one practical system.
 It also reinforces clean code structure by separating data modeling from algorithm logic.
