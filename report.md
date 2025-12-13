This is the report for the assignment for EPITA class Neutral Atom Computing in Practice.
# 1 - Understanding the problem
We begin by recalling the given problem, and try to find a suitable graph problem to model it.

A company comes with a map of antennas using a frequency to communicate. If 2 antennas are too close, they interfere with each other if they use the same frequency. We must therefore assign a frequency to each antenna, that will allow then to work correctly. We must also minimize the number of different frequencies used.

In the given data, 2 antennas are too close if they are neighbors in the graph. We can model the problem with a graph-coloring problem, where each node (antenna) needs a different color (frequency) from its neighbors. We can also say that an optimal k-coloring consists of k disjoint independent sets that cover all vertices. So we can look for the Maximum Independent Sets (MIS) using Pulser.

# 2- The algorithm
As said in the previous part, we will solve a problem of finding an MIS. We now need to design it in our user case. We will use pulser to put a qubit for each antenna in a register. If the antennas can interfere with each other in our problem, then the atoms representing them are within each other blockade radius. For example, if we look at the antennas 17, 18, 19 and 20, we get the following representation:
![[report 2025-12-12 07.47.59.excalidraw|1000]]
Where the circles drawn represent the half-blockade radius for each atom.

Given the nature of the problem, where interference is not only dependent on distance between nodes, but also on the terrain between them, and the relatively few number of antennas considered, we can use a drawing tool to manually position atoms. The approach is similar to the above representation, but for the whole graph. We can then approximate the coordinates of the atoms and save them in a json file for later use. These coordinates are loaded and checked for consistency with the problem data.

The final representation found is as such:
![[report 2025-12-12 07.55.12.excalidraw|1000]]
The colors were put to make it easier to read the representation. For the first version of the algorithm, running on the`MockDevice`, we don't take into account the minimum distance  between atoms or other hardware requirements. We will address this issue later in the assignment. For the same reason, we won't be running the algorithm on the whole graph at once.

For the first run, we decided to use the graphs and its 11 last nodes. The result obtained is as follow:
![[final_coloring_solution.png]]
The idea would be to run the algorithm on the rest of the graph, but the computational ressources available are not enough to realize this.