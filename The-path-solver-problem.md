Hugrade allows to create bidirected graph with negative weights. These features can be a problem when executing path solving algorithms (Dijkstra, A*...).

For this reason, the **Path solver** window offers some options to choose the right strategy with which run a proper solver.

![](https://github.com/ianovir/hugrade/blob/main/wiki/pics/path_solver.jpg)

Keep in mind that most of the path solvers ignore edges having source and destination to the same node.

## The bidirected edges problem
When two nodes `A` and `B` are linked by two edges `A->B` and `B->A`, the following approaches are considered when solving a path:
- `LIGHTEST`: edge with the lightest weight is chosen
- `HEAVIEST`: edge with the heaviest weight is chosen
- `DIRECT`: The edge connecting specific source (`A`) and destination (`B`) is chosen

## Negative weights problem
When two nodes `A` and `B` are linked by an edge `A->B` with negative weight `w`, the following approaches are considered when solving a path:
- `ABSOLUTE`: weight is considered as absolute value 
- `ZERO`: weight is considered as 0 (ignore weight)
- `AS_IS`: do not change negative weights (for algorithms supporting negative edges)
