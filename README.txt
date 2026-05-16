This is a website to visualize an algorithm that draws a graph neatly. If you have ever used mermaid diagrams or graphviz's dot before, then a variant of this algorithm is used there. It was introduced by Kozo Sugiyama in 1981 and the approach is also called layered-graph drawing.

There are a few general approaches to drawing graphs. We will take graphviz/dot as an example as it's popular in linux-based environments. One is the aforementioned dot which we will discuss today, based on Sugiyama. Then there are force/energy-based techniques such as neato and fdp/sfdp that are similar to running a physics simulation. Finally there is a radial layout named twopi where the graph branches radially outward from the centre, and a circular-based layout named circo where all vertices lie on a circle. Out of all of these, only dot (Sugiyama) pays attention to the direction of the arrows, which is why it's important for showing heirarchies where parent-children relationships are key. (For example, a flowchart for an algorithm).

There are other drawing algorithms that pay attention to heirarchy but usually do not apply to all graphs, for example, only applying to trees or certain acyclic graphs. Sugiyama on the other hand is a general graph algorithm that can accept any graph. The implementation shown today is simple compared to more professional options such as graphviz, though, so the resultant graph can be confusing for some complex inputs.

Sugiyama happens in 5 steps:
Step 1 removes cycles in the graph so we can later assume that a layer's neighbours only belong to the layers below it. In order to remove cycles, it reverses some of the edges in the graph. We highlight these in red, and if there are both backwards and forwards edges, we gray out the edge. The general problem of reversing the least number of edges is difficult in itself (NP-hard) but we use a simple heuristic based on depth-first-search.

Step 2 breaks the graph into layers (approximating y-coordinate). This is by fixing either the global sources or global sinks to have layer number zero, and then for each edge seeing the longest path to those fixed vertices and setting that as the layer number. Here we set the sources to have layer number zero.

Step 3 inserts dummy nodes. This is because it's difficult to handle long edges that cover multiple layers. It's simpler if we break down all long edges into primitive edges that only cross one layer. There are also different approaches to this, for example if the heights of the objects are different then the dummy node insertion algorithm can take this into account along with adding new layers. But the heights of our nodes in this website are the same so this step is simple.

Step 4 reorders the layers (approximating x-coordinate) in order to minimize edges crossing each other. This is also NP-hard in general but we use a simple approach where we assign the x coordinate to be the average of its neighbours. This is called the barycentric heuristic. A similar heuristic uses the median of the neighbours.

Step 5 finally sets the final x/y positions and uses the dummy node positions to build a spline. A spline is a way to efficiently draw a curve in computer graphics by using the dummy nodes as guide points. In a professional/real-world graph visualizer, you would see some more complexity here. For example, edges can be bundled together in large diagrams.

More information can be found from:
	- Sugiyama et al.'s original paper (1981) - "Methods for Visual Understanding of Hierarchical System Structures" - https://ieeexplore.ieee.org/document/4308636
	- To see further improvements on the base technique, see the original paper introducing graphviz's dot by Gansner et al. (1993) - "A Technique for Drawing Directed Graphs" - https://graphviz.org/documentation/TSE93.pdf
	- Wikipedia - https://en.wikipedia.org/wiki/Layered_graph_drawing

This website also visualizes Dijkstra's algorithm, updating in real time while vertices/edges are added/moved (Sugiyama is real-time as well).
