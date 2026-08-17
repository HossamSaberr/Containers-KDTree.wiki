*GSoC 2026, Data Structures and Benchmarking for Pharo, K-D Tree*

Our new for the project: `CTKDTree`, a K-D tree for spatial and nearest-neighbor queries. Same format as the B+ tree post: what it does, how I tested it, what the numbers actually looked like.

## Why This Needs Its Own Structure

Quick context on why I couldn't just reuse the B+ tree for this. Every structure I've built so far leans on one thing: keys have a total order, so you can always ask "is this bigger or smaller" and throw away half the search space. That falls apart with coordinates. `(3, 9)` isn't bigger or smaller than `(7, 2)`. Whether it's closer to some query point depends on distance across every axis at once. Sort by X and you learn nothing about Y. A hash map keyed on exact coordinates only tells you if a point exists, not which one is nearest.

Without an index, "find the nearest point to Q" means computing the distance to every point and keeping the minimum, O(N) per query. Fine for a few thousand points. Not fine for what this is actually meant for, point clouds and location datasets in the 50,000 to 100,000+ range, queried thousands of times per run.

Same VM angle as the B+ tree post too: distance calculations in Pharo can allocate intermediate numeric objects depending on how the math is written, so a brute-force scan isn't just slow, it can also be generating a pile of garbage on every query, not just burning cycles.

## How It Actually Works

A K-D tree gets the "throw away half the search space" property back by partitioning space instead of sorting values. Each level splits on one axis, cycling through dimensions as it goes down: root splits on X, its children split on Y, then back to X, wrapping around for however many dimensions the data has. Every point divides its subtree into "less than" and "greater than or equal" along that one axis only. Recursively, that carves space into nested rectangles.

Nearest-neighbor search runs in two passes. First you descend like a BST, picking whichever child's region contains the query point, until you hit a leaf. That gives an initial best-distance guess. Then you backtrack up the tree, and at every node you ask one cheap question: could the branch I didn't visit possibly have something closer than my current best? That's just comparing your best distance against the perpendicular distance to that node's splitting plane, one subtraction. If the plane is farther away than your best distance, skip the whole subtree. It's provably irrelevant.

That pruning is what makes nearest-neighbor search substantially cheaper than a full O(N) scan on typical low-dimensional data, since most branches never get visited at all. `nearest:k:` does the same thing with a bounded priority queue of size K instead of tracking one best distance.

```smalltalk
"Initialize a 3D tree for spatial mapping"
tree := CTKDTree new dimensions: 3.

"Add points in O(log N)"
tree add: #(2 3 5).
tree add: #(9 6 1).

"Find the single nearest neighbor in O(log N)"
tree nearest: #(9 2 1).

"Find the 5 nearest neighbors, sorted by distance"
tree nearest: #(9 2 1) k: 5.

"Exact membership check in O(log N)"
tree includes: #(2 3 5).
```

| Operation | Average Time | Space |
| :--- | :--- | :--- |
| `addAll:` (bulk build) | O(N log N) | O(N) |
| `add:` | O(log N) | O(1) per node |
| `includes:` | O(log N) | O(1) |
| `nearest:` | O(log N) | O(1) |
| `nearest:k:` | O(log N) | O(K) |

One thing worth flagging up front: `CTKDTree` doesn't rebalance itself. Those O(log N) numbers assume a reasonably randomized insertion order. Feed it pre-sorted data and it degrades toward a linked list, and search degrades toward O(N) right along with it. For a static dataset, `addAll:` on randomized data is the right call, not a sorted stream.

## Benchmark Setup

Same pipeline as the B+ tree work: ReBench, 30 invocations per benchmark, Pharo 14+. One real change this time: I'm capturing actual GC time (`fullGCTime + incrementalGCTime`) per run instead of just allocation totals. The B+ tree numbers could only show allocation and left GC pressure as an inference I couldn't back up. This time I have the real number instead of a guess.

Five benchmarks cover what this structure actually gets used for: bulk insert, single-nearest queries, K-nearest queries, and two workload-shaped tests, location lookups against a 2D grid and a robotics-style sweep against a 3D point cloud.

## The Numbers

| Benchmark | Workload | Mean Execution Time | GC Time |
| :--- | :--- | :--- | :--- |
| Robotics | 1,000 queries vs. 50,000-point 3D map | 13.516 ± 1.203 ms | 0.267 ms |
| Location Services | 5,000 queries vs. 100,000-point 2D grid | 41.510 ± 2.571 ms | 3.000 ms |
| Nearest Query | 10,000 single-nearest queries vs. 100,000-point grid | 49.026 ± 1.205 ms | 3.033 ms |
| Insert | 100,000 bulk insertions | 97.333 ± 7.292 ms | 18.600 ms |
| Nearest-K Query | 10,000 queries, K=5, vs. 100,000-point grid | 115.131 ± 3.258 ms | 9.000 ms |

<img width="800" height="500" alt="workload_performance" src="https://github.com/user-attachments/assets/0cc74d3a-97f7-4bff-9bd1-118c0359633f" />

Reads stay cheap. The robotics case works out to about 0.0135 ms per query, and even 10,000 single-nearest queries against a 100k-point grid finish under 50 ms with only 3 ms of that being GC.

Insert and K-nearest cost more, and the GC column shows exactly why. Insert allocates a new node object per point, so bulk-loading 100,000 points means 100,000 new heap objects, no way around that with this design. K-nearest keeps a live priority queue of K candidates per query instead of tracking a single number, so there's more live state per lookup. Both are still well under linear in practice, but they're the two I'd watch if a workload scales up further.

## The Curse of Dimensionality

The pruning trick depends on splitting planes actually eliminating chunks of the search space. Add more dimensions and each individual cut removes proportionally less volume, so more branches survive the "could this be closer" check and get visited anyway. I measured this directly: 50,000 points, trees built at increasing dimensionality, 1,000 nearest-neighbor queries against each.

| Dimensions | Mean Execution Time | Std Dev | GC Time (avg) |
| :--- | :--- | :--- | :--- |
| 2 | 4.107 ms | 0.229 | 0.000 ms |
| 3 | 9.730 ms | 1.546 | 1.200 ms |
| 5 | 50.423 ms | 3.323 | 1.700 ms |
| 8 | 519.763 ms | 26.898 | 1.400 ms |
| 10 | 1923.344 ms | 39.387 | 3.700 ms |

<img width="800" height="500" alt="dimensionality_curve" src="https://github.com/user-attachments/assets/b3417567-1513-4815-942e-cd3a065de74b" />

Going from 2 dimensions to 10 is a 5x increase in axes and roughly a 468x increase in execution time. At the higher dimensions tested here, the pruning becomes much less effective and the search starts behaving increasingly like a linear scan, because in high-dimensional space almost every splitting plane ends up close enough to the query to force a visit anyway.

So: `CTKDTree` is a solid fit for the 2D/3D data it's meant for, maps, point clouds, robotics. At the double-digit dimensionalities I actually tested here, it's a poor fit and something else is probably the better call. That's not a bug in this implementation, it's just geometry not cooperating anymore.

## K and GC, Separately

I also swept K from 1 to 100 against a fixed 100,000-point 2D grid, to see how the bounded priority queue behind `nearest:k:` actually scales.

| K | Mean Execution Time | Std Dev | GC Time (avg) |
| :--- | :--- | :--- | :--- |
| 1 | 5.669 ms | 0.620 | 0.000 ms |
| 5 | 11.394 ms | 2.197 | 1.200 ms |
| 10 | 16.366 ms | 1.838 | 1.900 ms |
| 25 | 29.607 ms | 0.435 | 3.900 ms |
| 50 | 48.101 ms | 1.190 | 3.400 ms |
| 100 | 87.204 ms | 0.496 | 5.500 ms |

<img width="800" height="500" alt="knn_scalability_gc" src="https://github.com/user-attachments/assets/f8ab065d-14e3-4e9b-8f3a-3817320c18af" />

Much friendlier curve than dimensionality. 100x more neighbors requested only costs about 15x more time, and it stays close to linear across the whole range. Makes sense: each extra neighbor is one more comparison against a fixed-size queue, and sometimes an eviction, not a new branch of search. GC time grows too, since a bigger K means more live state per query, but it stays in the low single digits even at K=100.

Dimensionality is the thing that actually breaks this structure. K scaling is just fine.

## Wrapping Up

Brute-force nearest-neighbor only looks simple because "check every point" is easy to describe. It stops being fast the moment the dataset or the query volume gets real. Partitioning space by alternating axes and pruning branches the geometry rules out gets this back to O(log N) on average. And now that I'm actually measuring GC time instead of inferring it, I can say the GC cost stays low too, even under insert-heavy and K-nearest-heavy workloads.

The dimensionality numbers are the honest part of this post. This structure is good at what it's built for, 2D/3D spatial data, and it's not secretly good at everything else. Past single digits of dimensions, you need a different tool.

Code's at the [Containers-KDTree repo](https://github.com/pharo-containers/Containers-KDTree) if you want to look at it or run this yourself.
