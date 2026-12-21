 # Project Report
 
> **How to use this template**
>
> - Fill in this file as you finish each phase. You submit the whole file once, after Phase 4.
> - **No changes to the template are allowed** except in the places marked for entering your answers.
> - The only exception is tables: you may **add rows** to a table when you need more rows than the template provides (copy an existing row). Do not add columns and do not change the header row.
> - In the results tables, write numbers only (or the word `TIMEOUT`), with no units and no commas. Running times are in **milliseconds**.
> - **Images are not allowed. Links are not allowed** anywhere except in Section 1.7 (Resources).
> - Write instances as text. For example, describe a graph by listing its vertices and edges:
>
> ```
> Vertices: A B C D
> Edges:    A-B  A-C  B-C  C-D
> ```
> Here is another example (a tree):
>
> ```
> start
> +-- take item A
> |   +-- take item B   [PRUNED: weight 12 exceeds capacity 10]
> |   +-- skip item B   -> value 6
> +-- skip item A
>     +-- take item B   -> value 5
>     +-- skip item B   -> value 0
> ```
 
## Report Integrity
 
> Your report will be processed using scripts. Therefore, its structure must be maintained. To check if your report is well-structured according to the above guidelines, use the automated validator (link provided in the requirements document).
 
## Team Information
 
| Field | Value |
|---|---|
| Team number | 48 |
| Problem (general name) | Graph Coloring |
 
| Member | Name | Student ID |
|---|---|---|
| 1 | Krystl Ammary | 20230542 |
| 2 | Zein Al-Majali | 20230185 |
| 3 | Thafer Alkilani  | 20240369 |
| 4 | Ayman Karaki | 20210279 |
 
 
## `PHASE 1: Problem Definition`
 
### 1.1 Problem Description
 
> What is the problem? Give a clear and concise description in your own words.
 
```
Given an undirected graph G=(V,E) and must assign a color to every vertex so that:
       1. Every vertex has a color.
       2. Adjacent vertices must have different colors.
       3. The total number of distinct colors used must be as small as possible.
```
 
### 1.2 Input
 
> What are the inputs to the problem? List each one with a short description.
 
```
- Integer n: the number of vertices, labeled 0,1,...,n-1.
- Integer m: number of edges.
- List of m edges: each given as a pair (u,v) with u≠v, meaning vertices u and v are connected with undirected edge.
```
 
### 1.3 Required Output
 
> What must an algorithm for this problem output, and what is being minimized or maximized?
 
```
- Array c[] of size V(number of vertices), where c[i] holds the integer color assigned to vertex i.
- List of colors used.
- Integer k: number of colors used which should be as small as possible 
```
 
### 1.4 Constraints
 
> What conditions must a solution satisfy to be valid?
 
```
- 1≤n≤30000
- 0≤m≤n(n-1)/2: no loops, no multiple edges and undirected complete graph
- Every vertex must receive exactly one color
- For every edge (u,v): c(u)≠c(v)
```
 
### 1.5 Example
 
#### 1.5.1 Instance
 
> Give one small instance of the problem.
 
```
- n=5, vertices A, B, C, D, E (A=0...E=4)
- Edges: A-B, A-C, B-C, B-D, C-D, D-E 
```
 
#### 1.5.2 A Valid Solution
 
> Give a solution to the instance above that is valid but not optimal, and explain why it is valid.
 
> **Valid solution and explanation:**
```
A=1, B=2, C=3, D=4, E=1
Every edge has different endpoint color
```
 
> **Value of this solution (a number only):**
```
4
```
 
#### 1.5.3 An Optimal Solution
 
> Give an optimal solution to the instance above, and explain why no valid solution is better.
 
> **Optimal solution and explanation:**
```
A=1, B=2, C=3, D=1, E=2
A, B, C form a triangle, so at least 3 colors are needed. The coloring above uses 3 and is valid: D is adjacent only to B(2), C(3) and E, so it can reuses color 1. E is adjacent to D(1), so it takes color 2.
```
 
> **Optimal value (a number only):**
```
3
```
 
### 1.6 Applications
 
> Briefly discuss common applications or real-world uses of the problem.
 
```
1. University Exam Scheduling:
  Suppose a university has five courses. Some students take more than one of these courses. If two courses share students, their exam cannot be held at the same time. The goal is to schedule every course while minimizing the total number of time slots.

2. Map coloring:
  Giving neighboring regions different colors.

3. Wireless frequency assignment:
  Avoiding interference between nearby transmitters
```
 
### 1.7 Resources
 
> List here the resources you used to learn about the problem. Include the URLs of the web pages, books, and videos you referred to.
 
```
- https://www.researchgate.net/publication/221434585_Applications_of_Graph_Coloring
```
 
---
 
## `PHASE 2: Heuristic Solutions`
 
### 2.1 Greedy Algorithm 1
 
#### 2.1.1 Greedy Strategy
 
> Give the algorithm a short name, then define and explain its greedy strategy: what choice does it make at each step, and based on what information?
 
> **Strategy name:**
```
Greedy Coloring
```
 
> **Strategy description:**
```
The Greedy Graph Coloring algorithm colors the vertices of an undirected graph one at a time, following a predetermined vertex order. At each step, it assigns the smallest available color that has not been already assigned to any previously colored neighbor of the current vertex.

Step 1: Choose an order in which the vertices will be processed.
Step 2: Start with the first vertex and assign it color 1.
Step 3: For each subsequent vertex, examine its already-colored neighbors.
Step 4: Identify the colors that are unavailable because they are used by those neighbors.
Step 5: Assign the smallest positive integer color that is not available.
Step 6: Continue until every vertex has been colored.
```
 
#### 2.1.2 Example
 
> Give an example instance for which the algorithm finds the optimal solution. Show step by step how the algorithm builds its solution.
 
> **Example instance:**
```
Vertices: A, B, C, D, E
Edges: A-B, A-C, C-B, B-D, C-D, D-E
```
 
> **Optimal solution found by the algorithm:**
```
A=1
B=2
C=3
D=1
E=2
```
 
> **Value of this solution (a number only):**
```
3
```
 
> **Step-by-step trace of the algorithm:**
```
STEP 1: A  no colored neighbors           -> A = 1
STEP 2: B  colored neighbors: A(1)        -> B = 2
STEP 3: C  colored neighbors: A(1), (B)   -> C = 3
STEP 4: D  colored neighbors: B(2), C(3)  -> D = 1
STEP 5: E  colored neighbors: D(1)        -> E = 2
RESULT: 3 colors  A, B, C form a triangle, so 3 is optimal
```
 
#### 2.1.3 Counterexample
 
> Give an instance on which the algorithm does not produce an optimal solution. Show the algorithm's solution and an optimal solution, and provide a step by step trace for how the algorithm builds its solution.
 
> **Counterexample instance:**
```
Vertices: A, B, C, D
Edges: A-B, B-C, C-D
```
 
> **Solution found by the algorithm:**
```
A=1
B=2
C=3
D=1
```
 
> **Value of the algorithm's solution (a number only):**
```
3
```
 
> **Optimal solution:**
```
A=1
B=2
C=1
D=2
```
 
> **Optimal value (a number only):**
```
2
```
 
> **Step-by-step trace of the algorithm:**
```
ORDER: A, D, B, C
STEP 1: A  no colored neighbors                           -> A = 1
STEP 2: D  neighbor c is uncolored                        -> D = 1
STEP 3: B  colored neighbors: A(1)                        -> B = 2
STEP 4: C  colored neighbors: B(2), D(1) colors 1, 2 used -> C = 3
RESULT: 3 colors, but the path is bipartite, so 2 is enough
The bad order let the two endpoints share color 1, which then blocked both colors for C.
```
 
#### 2.1.4 Algorithm Pseudocode
 
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
GREEDY( G , ordered):
 for each vertex v in ordered:
  used ← { color[u] : u ∈ N(v), u already colored}
  c ← 1
  while c used: c ← c+1
  color[v] ← c
 return color
```
 
#### 2.1.5 Algorithm Implementation
 
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
pair<vector<int>, int> greedy1(const Graph& G, const vector<int>& ordered) {
    int n = G.size(), k = 0;
    vector<int> color(n, 0), used(n + 2, -1);   // used[c] == v  <=>  a neighbor of v has color c
    for (int v : ordered) {
        for (int u : G[v])
            if (color[u] != 0) used[color[u]] = v;
        int c = 1;
        while (used[c] == v) c++;
        color[v] = c;
        k = max(k, c);
    }
    return {color, k};
}
```
 
#### 2.1.6 Time Complexity
 
> State the best-case and worst-case time complexity. Express your answer in terms of the input parameters from Section 1.2. For each case, describe the kind of input that causes it and justify the complexity.
 
> **Best-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n)
```
 
> **Best case: the kind of input that causes it, and the justification:**
```
Occurs when the graph has no edge (m=0). Every vertex is colored 1 immediately, because the loop over its neighbors is empty and the search for a free color stops at the first color. The algorithm only visit the n vertices.
```
 
> **Worst-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n + m)
```
 
> **Worst case: the kind of input that causes it, and the justification:**
```
Occurs when the graph is dense. Every vertex marks the colors of all its neighbors (each edge is looked at twice in total), and the search for a free color takes at most deg(v) + 1 steps, so the total work is O(n + m). For a complete graph m = n(n-1)/2, so the running time is O(n^2).
```
 
### 2.2 Greedy Algorithm 2
 
#### 2.2.1 Greedy Strategy
 
> Give the algorithm a short name, then define and explain its greedy strategy: what choice does it make at each step, and based on what information?
 
> **Strategy name:**
```
Welsh-Powell
```
 
> **Strategy description:**
```
Welsh-Powell is a greedy graph coloring algorithm that colors the graph one color class at a time, always starting with the vertices that have the most neighbors. The idea is that high-degree vertices have the most conflicts, so they are the hardest to place and should be colored while many colors are still available.

1- calculate degree of each vertex
2- sort all vertices from highest to lowest degree (ties can be sorted using other methods such as alphabetical order)
3- set an initial color c=1.
4- Go through the sorted list one-by-one, color with c each uncolored vertex that is not adjacent to a vertex that is already colored c.
5- once you finish the list, repeat step 4 with a new c=c+1.
6- stop the algorithm once all the vertices are colored. 
```
 
#### 2.2.2 Example
 
> Give an example instance for which the algorithm finds the optimal solution. Show step by step how the algorithm builds its solution.
 
> **Example instance:**
```
Vertices: A, B, C, D, E
Edges: A-B, A-C, B-C, B-D, C-D, D-E   6-edges
```
 
> **Optimal solution found by the algorithm:**
```
color1:{B,E}
color2:{C}
color3:{A,D}
```
 
> **Value of this solution (a number only):**
```
3
```
 
> **Step-by-step trace of the algorithm:**
```
1. Calculate the degrees of all the vertices {B, C, D, A, E}
2. Color B the color1, since C,D and A are adjacent to B we do not color them and color E with color1.
3. Color C color2, since A and D are adjacent to C we do not color them.
4. Moving to the next vertex A we color it color3 and since D is not adjacent to A we also color it the same color.
```
 
#### 2.2.3 Counterexample
 
> Give an instance on which the algorithm does not produce an optimal solution. Show the algorithm's solution and an optimal solution, and provide a step by step trace for how the algorithm builds its solution.
 
> **Counterexample instance:**
```
Vertices: A, B, C, D, E, F
Edges: A-D, A-F, B-C, B-E, C-F, D-E   6-edges 
```
 
> **Solution found by the algorithm:**
```
color1: {A,B}
color2: {C,D}
color3: {E,F}
```
 
> **Value of the algorithm's solution (a number only):**
```
3
```
 
> **Optimal solution:**
```
color1: {A,C,E}
color2: {B,D,F}
```
 
> **Optimal value (a number only):**
```
2
```
 
> **Step-by-step trace of the algorithm:**
```
1. Calculate the degrees of all vertices {A, B, C, D, E, F}
2. Starting with A color it color1, since B is not adjacent also color it color 1 then skip the rest since they are adjacent to A and B.
3. C is given color2, since D is not adjacent we also give it the same color  and skip the rest as they are adjacent or already colored.
4. Color E and F color3 as they are  not adjacent to each other.
```
 
#### 2.2.4 Algorithm Pseudocode
 
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
WELSH-POWELL(G = (V, E)):
    n <- |V|
    for each vertex v in V:
        deg[v] <- number of neighbors of v
        color[v] <- 0                      

    order <- vertices of V sorted by deg descending 

    c <- 0
    uncolored <- n
    while uncolored > 0:
        c <- c + 1
        for each vertex v in V:
            blocked[v] <- false           
        for each vertex v in order:
            if color[v] = 0 and blocked[v] = false:
                color[v] <- c
                uncolored <- uncolored - 1
                for each neighbor u of v:
                    blocked[u] <- true
    return color, c                        

```
 
#### 2.2.5 Algorithm Implementation
 
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
pair<vector<int>, int> welsh_powell(const vector<vector<int>>& adj) {
   int n = adj.size();

   vector<int> deg(n);
   for(int v = 0; v < n; v++) deg[v] = adj[v].size();

   vector<int> order(n);
   iota(order.begin(), order.end(), 0);
   stable_sort(order.begin(), order.end(), [&](int a,int b) {return deg[a] > deg[b];});

   vector<int> color(n, 0);
   vector<char> blocked(n, 0);
   int c= 0, uncolored = n;

   while(uncolored > 0){
      c++;
      fill(blocked.begin(), blocked.end(), 0);

      for(int v : order) {
         if(color[v] == 0 && !blocked[v]) {
            color[v] = c;
            uncolored--;
            for(int u : adj[v]) blocked[u] = 1;
         }
      }
   }
   return {color, c};
}
```
 
#### 2.2.6 Time Complexity
 
> State the best-case and worst-case time complexity. Express your answer in terms of the input parameters from Section 1.2. For each case, describe the kind of input that causes it and justify the complexity. 

> **Best-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n log n)
```
 
> **Best case: the kind of input that causes it, and the justification:**
```
Occurs when the graph has no edges or only needs one color.
```
 
> **Worst-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n^2)
```
 
> **Worst case: the kind of input that causes it, and the justification:**
```
Occurs when a graph is dense or when every vertex has a different color.
```
 
### 2.3 Greedy Algorithm 3
 
#### 2.3.1 Greedy Strategy
 
> Give the algorithm a short name, then define and explain its greedy strategy: what choice does it make at each step, and based on what information?
 
> **Strategy name:**
```
DSatur Algorithm
```
 
> **Strategy description:**
```
The DSatur algorithm (Degree of Saturation) is a heuristic (next vertex is picked every iteration) graph coloring algorithm. With the twist of prioritizing saturation of vertices to pick the next vertex each iteration.

1. Saturation Degree: The saturation degree of an uncolored vertex is the number of different colors already used by its already-colored neighboring vertices.
2. Vertex Selection: At each step, DSatur chooses the uncolored vertex with the highest saturation degree.
3. Tie-Breaking: If a tie occurs (two or more vertices have the same maximum saturation degree), the algorithm breaks the tie by choosing the vertex with the highest overall degree (the most uncolored/total neighbors). NOTE: In the first iteration, where there are no colored vertices, it simply picks one of the highest-degree vertices.
4. Color Assignment: It assigns the lowest-indexed color available that has not been used by any of the vertex's immediate neighbors.
5. Iteration: It repeats this process until all vertices in the graph are colored.
```
 
#### 2.3.2 Example
 
> Give an example instance for which the algorithm finds the optimal solution. Show step by step how the algorithm builds its solution.
 
> **Example instance:**
```
Vertices: A, B, C, D
Edges: (A,C), (A,D), (B,C), (B,D). [complete bipartite graph]
```
 
> **Optimal solution found by the algorithm:**
```
2 colors
A = 1
B = 1
C = 2
D = 2
```
 
> **Value of this solution (a number only):**
```
2
```
 
> **Step-by-step trace of the algorithm:**
```
1- Calculate the degree of all vertices and pick one of the highest. (They all have equal degree, so I picked vertex A alphabetically)
2- A is colored 1
3- Update saturation (C and D both see A, so they have saturation 1)
4- Next iteration; C and D both have the highest saturation and the same degree, so C is picked alphabetically.
5- C is colored 2, since it is adjacent to A(Color 1)
6- Update saturation (B is 1 since it sees C, but D stays 1)
7- Next iteration; B and D both have the highest saturation and the same degree, so B is picked alphabetically.
8- B is colored 1, since it is the lowest index
9- Update saturation (Nothing changes, D stays 1)
10- Next iteration; D is the only option left
11- D is colored 2, since it is adjacent to B(Color 1)
```
 
#### 2.3.3 Counterexample
 
> Give an instance on which the algorithm does not produce an optimal solution. Show the algorithm's solution and an optimal solution, and provide a step by step trace for how the algorithm builds its solution.
 
> **Counterexample instance:**
```
Vertices: A,B,C,D,E,F,G
Edges: (A,B),(A,D),(A,F),(B,C),(B,E),(B,G),(C,E),(C,G),(D,F),(D,G),(E,F)
```
 
> **Solution found by the algorithm:**
```
4 colors
A = 2
B = 1
C = 2
D = 3
E = 3
F = 1
G = 4
```
 
> **Value of the algorithm's solution (a number only):**
```
4
```
 
> **Optimal solution:**
```
3 colors
A = 1
B = 2
C = 3
D = 2
E = 1
F = 3
G = 1
```
 
> **Optimal value (a number only):**
```
3
```
 
> **Step-by-step trace of the algorithm:**
```
1. Calculate the degree of all vertices. B has degree 4, while all other vertices have degree 3. Pick B.
2. B is colored 1.
3. Update saturation (A, C, E, and G all see B, so they have saturation 1).
4. Next iteration; A, C, E, and G all have the highest saturation and the same degree, so A is picked alphabetically.
5. A is colored 2, since it is adjacent to B (Color 1).
6. Update saturation (D and F now have saturation 1 because they see A).
7. Next iteration; C, E, and G have saturation 1, and D and F also have saturation 1. All have degree 3, so C is picked alphabetically.
8. C is colored 2, since B already has Color 1.
9. Update saturation (E and G now have saturation 2 because they see both B and C).
10. Next iteration; E and G have the highest saturation (2) and the same degree, so E is picked alphabetically.
11. E is colored 3, since it is adjacent to B (Color 1) and C (Color 2).
12. Update saturation (F now has saturation 2 because it sees A (Color 2) and E (Color 3)).
13. Next iteration; F and G both have the highest saturation (2) and the same degree, so F is picked alphabetically.
14. F is colored 1, since its colored neighbors have Colors 2 and 3.
15. Update saturation (D now has saturation 2 because it sees A (Color 2) and F (Color 1)).
16. Next iteration; D and G both have the highest saturation (2) and the same degree, so D is picked alphabetically.
17. D is colored 3, since its colored neighbors have Colors 1 and 2.
18. Update saturation (G now has saturation 3 because it sees B (Color 1), C (Color 2), and D (Color 3)).
19. Next iteration; G is the only remaining vertex.
20. G is colored 4, since its neighbors already use Colors 1, 2, and 3.
```
 
#### 2.3.4 Algorithm Pseudocode
 
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
DSatur(G):
    for each vertex v in Graph:
        color[v] <- 0
        saturation[v] <- 0
        degree[v] <- number of neighbors of v

    while there are uncolored vertices:
        v <- uncolored vertex with the highest saturation
        if tie:
            choose the vertex with the highest degree
        if tie:
            choose alphabetically

        c <- 1
        while c is used by a colored neighbor of v:
            c <- c + 1

        color[v] <- c

        for each uncolored neighbor u of v:
            saturation[u] = number of distinct colors among colored neighbors of u
    color <- max color among vertices 
    return color
```
 
#### 2.3.5 Algorithm Implementation
 
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
pair<vector<int>, int> DSatur(const vector<vector<int>>& adj) {
    int n = adj.size();
    vector<int> color(n, 0);
    vector<int> degree(n, 0);
    vector<int> saturation(n, 0);
    vector<set<int>> neighborColors(n);

    for (int v = 0; v < n; v++) degree[v] = adj[v].size();

    priority_queue<tuple<int, int, int>> pq;

    for (int i = 0; i < n; i++)
        pq.push({0, degree[i], -i});

    int maxColor = 0;

    while (!pq.empty()) {
        int id = get<2>(pq.top());
        pq.pop();

        int v = -id;

        if (color[v] != 0)
            continue;

        int c = 1;

        while (neighborColors[v].count(c))
            c++;

        color[v] = c;
        maxColor = max(maxColor, c);

        for (int u : adj[v]) {
            if (color[u] == 0) {
                neighborColors[u].insert(c);
                saturation[u] = neighborColors[u].size();

                pq.push({saturation[u], degree[u], -u});
            }
        }
    }
    return {color, maxColor};
}
```
 
#### 2.3.6 Time Complexity
 
> State the best-case and worst-case time complexity. Express your answer in terms of the input parameters from Section 1.2. For each case, describe the kind of input that causes it and justify the complexity. 
 
> **Best-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(nlog(n) + m)
```
 
> **Best case: the kind of input that causes it, and the justification:**
```
Highly sparse graphs, where few saturation updates occur per scan, so very few priority updates.
```
 
> **Worst-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(mlog(n)), where m is approximately equal to n^2
```
 
> **Worst case: the kind of input that causes it, and the justification:**
```
A highly dense graph with many saturation updates per scan, where every evaluation results in a priority update.
```
 
## `PHASE 3: Exact Solutions`
 
### 3.1 Brute-Force Algorithm

> Remember that a brute-force algorithm enumerates all candidate solutions without any pruning of the search tree.
 
#### 3.1.1 Implementation
 
> **Note**. Include in your implementation a counter for the number of times the recursive function is called. This should count every visited node in the search tree, including the root.
>
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
#include <vector>
using namespace std;

int bfN;                        // number of vertices
vector<int> bfU, bfV;           // edge i connects bfU[i] and bfV[i]
int bfColor[1000], bfBestColor[1000];
int bfBestK;
long long bfCalls;

void bfSolve(int v) {
    bfCalls++;
    if (v == bfN) {
        for (int i = 0; i < (int)bfU.size(); i++) {
            if (bfColor[bfU[i]] == bfColor[bfV[i]]) return;
        }
        bool seen[1001] = {false};
        int k = 0;
        for (int i = 0; i < bfN; i++) {
            if (!seen[bfColor[i]]) { seen[bfColor[i]] = true; k++; }
        }
        if (k < bfBestK) {
            bfBestK = k;
            for (int i = 0; i < bfN; i++) bfBestColor[i] = bfColor[i];
        }
        return;
    }
    for (int c = 1; c <= bfN; c++) {
        bfColor[v] = c;
        bfSolve(v + 1);
    }
    bfColor[v] = 0;
}

void runBruteForce() {
    for (int i = 0; i < bfN; i++) bfColor[i] = 0;
    bfBestK = bfN + 1;
    bfCalls = 0;
    bfSolve(0);
}
```
 
#### 3.1.2 Time Complexity
 
> State the best-case and worst-case time complexity. Express your answer in terms of the input parameters from Section 1.2. For each case, describe the kind of input that causes it and justify the complexity. 
 
> **Best-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n^n)
```
 
> **Best case: the kind of input that causes it, and the justification:**
```
A dense graph. The tree always has O(n^n) nodes, and most leaves fail the edge check on one of the first edges, so a leaf costs O(1) on average.
```
 
> **Worst-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n^n * (n+m))
```
 
> **Worst case: the kind of input that causes it, and the justification:**
```
A sparse graph. The tree still has n^n leaves, and since almost every coloring is valid, each leaf scans all m edges and counts the colors, costing O(n + m).
```
 
### 3.2 Enhancement 1
 
#### 3.2.1 Enhancement Strategy
 
> State the technique (Backtracking or Branch and Bound). Explain the strategy, how it reduces the work done by brute force, and why it still guarantees an optimal solution.
 
```
Backtracking. Brute force checks the edges only after all vertices are colored. Backtracking checks after each assignment and abandons the branch as soon as a vertex has the same color as an already-colored neighbor, skipping all its descendants. It stays optimal because the pruned branches contain only invalid colorings, so every valid coloring is still considered.
```
 
#### 3.2.2 Example
 
> Give a small instance and explain how the enhancement works on it. Follow the steps given below. Choose an instance small enough that the brute-force search tree has **15-40 nodes**.
>
> **Tree drawing**. Refer to the instructions at the top for an example of how to draw the tree. The displayed tree nodes should correspond to the recursive calls your code makes.
 
> **Example instance:**
```
Vertices: A B C
Edges:    A-B  B-C
Colors available: 1, 2, 3
```
 
> **Search Tree of the Brute-Force Algorithm:**
 
```
start
+-- A=1
|   +-- B=1
|   |   +-- C=1   -> invalid
|   |   +-- C=2   -> invalid
|   |   +-- C=3   -> invalid
|   +-- B=2
|   |   +-- C=1   -> valid, 2 colors
|   |   +-- C=2   -> invalid
|   |   +-- C=3   -> valid, 3 colors
|   +-- B=3
|       +-- C=1   -> valid, 2 colors
|       +-- C=2   -> valid, 3 colors
|       +-- C=3   -> invalid
+-- A=2
|   +-- B=1
|   |   +-- C=1   -> invalid
|   |   +-- C=2   -> valid, 2 colors
|   |   +-- C=3   -> valid, 3 colors
|   +-- B=2
|   |   +-- C=1   -> invalid
|   |   +-- C=2   -> invalid
|   |   +-- C=3   -> invalid
|   +-- B=3
|       +-- C=1   -> valid, 3 colors
|       +-- C=2   -> valid, 2 colors
|       +-- C=3   -> invalid
+-- A=3
    +-- B=1
    |   +-- C=1   -> invalid
    |   +-- C=2   -> valid, 3 colors
    |   +-- C=3   -> valid, 2 colors
    +-- B=2
    |   +-- C=1   -> valid, 3 colors
    |   +-- C=2   -> invalid
    |   +-- C=3   -> valid, 2 colors
    +-- B=3
        +-- C=1   -> invalid
        +-- C=2   -> invalid
        +-- C=3   -> invalid
```
 
> **Search Tree of the Enhanced Algorithm:**
 
> Mark every pruned branch with `[PRUNED: reason]` as shown in the example at the beginning of this report.
 
```
start
+-- A=1
|   +-- B=1   [PRUNED: B adjacent to A, both color 1]
|   +-- B=2
|   |   +-- C=1   -> valid, 2 colors
|   |   +-- C=2   [PRUNED: C adjacent to B, both color 2]
|   |   +-- C=3   -> valid, 3 colors
|   +-- B=3
|       +-- C=1   -> valid, 2 colors
|       +-- C=2   -> valid, 3 colors
|       +-- C=3   [PRUNED: C adjacent to B, both color 3]
+-- A=2
|   +-- B=1
|   |   +-- C=1   [PRUNED: C adjacent to B, both color 1]
|   |   +-- C=2   -> valid, 2 colors
|   |   +-- C=3   -> valid, 3 colors
|   +-- B=2   [PRUNED: B adjacent to A, both color 2]
|   +-- B=3
|       +-- C=1   -> valid, 3 colors
|       +-- C=2   -> valid, 2 colors
|       +-- C=3   [PRUNED: C adjacent to B, both color 3]
+-- A=3
    +-- B=1
    |   +-- C=1   [PRUNED: C adjacent to B, both color 1]
    |   +-- C=2   -> valid, 3 colors
    |   +-- C=3   -> valid, 2 colors
    +-- B=2
    |   +-- C=1   -> valid, 3 colors
    |   +-- C=2   [PRUNED: C adjacent to B, both color 2]
    |   +-- C=3   -> valid, 2 colors
    +-- B=3   [PRUNED: B adjacent to A, both color 3]
```
 
#### 3.2.3 Implementation
 
> **Note**. Include in your implementation a counter for the number of times the recursive function is called. This should count every visited node in the search tree, including the root and a node that is pruned right after it is entered.
>
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
#include <vector>
using namespace std;

int btN;
vector<int> btAdj[1000];        // btAdj[v] = list of neighbors of v
int btColor[1000], btBestColor[1000];
int btBestK;
long long btCalls;

int btCount(int upTo) {
    bool seen[1001] = {false};
    int k = 0;
    for (int i = 0; i < upTo; i++) {
        if (!seen[btColor[i]]) { seen[btColor[i]] = true; k++; }
    }
    return k;
}

void btSolve(int v) {
    btCalls++;
    if (v > 0) {
        int w = v - 1;
        for (int u : btAdj[w]) {
            if (u < w && btColor[u] == btColor[w]) return;
        }
    }
    if (v == btN) {
        int k = btCount(btN);
        if (k < btBestK) {
            btBestK = k;
            for (int i = 0; i < btN; i++) btBestColor[i] = btColor[i];
        }
        return;
    }
    for (int c = 1; c <= btN; c++) {
        btColor[v] = c;
        btSolve(v + 1);
    }
    btColor[v] = 0;
}

void runBacktracking() {
    for (int i = 0; i < btN; i++) btColor[i] = 0;
    btBestK = btN + 1;
    btCalls = 0;
    btSolve(0);
}
```
 
#### 3.2.4 Time Complexity
 
> State the best-case and worst-case time complexity. Express your answer in terms of the input parameters from Section 1.2. For each case, describe the kind of input that causes it and justify the complexity. 
 
> **Best-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n^2 * n!)
```
 
> **Best case: the kind of input that causes it, and the justification:**
```
A complete graph. Every vertex must get a different color, so only n!/(n-j+1)! partial colorings survive at depth j. The tree has about n * n! nodes, and each node's conflict check costs O(n).
```
 
> **Worst-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n^n * n)
```
 
> **Worst case: the kind of input that causes it, and the justification:**
```
A graph with no edges. Nothing is ever pruned, so the tree still has n^n leaves, and each leaf costs O(n) to count the colors.
```
 
### 3.3 Enhancement 2
 
#### 3.3.1 Enhancement Strategy
 
> State the technique (Backtracking or Branch and Bound). Explain the strategy, how it reduces the work done by brute force, and why it still guarantees an optimal solution.
 
```
Technique: Branch and Bound. Like backtracking, it abandons a branch when a vertex gets the same color as a colored neighbor. It also keeps the fewest colors found so far as an upper bound and abandons any branch that already uses that many, since it cannot do better. It stays optimal because the abandoned branches are either invalid or cannot beat the best solution.
```
 
#### 3.3.2 Example
 
> Give a small instance and explain how the enhancement works on it. Follow the steps given below. Choose an instance small enough that the brute-force search tree has **15-40 nodes**.
>
> **Tree drawing**. Refer to the instructions at the top for an example of how to draw the tree. The displayed tree nodes should correspond to the recursive calls your code makes.
 
> **Example instance:**
```
Vertices: A B C
Edges:    A-B  B-C
Colors available: 1, 2, 3
```
 
> **Search Tree of the Brute-Force Algorithm:**
 
```
start
+-- A=1
|   +-- B=1
|   |   +-- C=1   -> invalid
|   |   +-- C=2   -> invalid
|   |   +-- C=3   -> invalid
|   +-- B=2
|   |   +-- C=1   -> valid, 2 colors
|   |   +-- C=2   -> invalid
|   |   +-- C=3   -> valid, 3 colors
|   +-- B=3
|       +-- C=1   -> valid, 2 colors
|       +-- C=2   -> valid, 3 colors
|       +-- C=3   -> invalid
+-- A=2
|   +-- B=1
|   |   +-- C=1   -> invalid
|   |   +-- C=2   -> valid, 2 colors
|   |   +-- C=3   -> valid, 3 colors
|   +-- B=2
|   |   +-- C=1   -> invalid
|   |   +-- C=2   -> invalid
|   |   +-- C=3   -> invalid
|   +-- B=3
|       +-- C=1   -> valid, 3 colors
|       +-- C=2   -> valid, 2 colors
|       +-- C=3   -> invalid
+-- A=3
    +-- B=1
    |   +-- C=1   -> invalid
    |   +-- C=2   -> valid, 3 colors
    |   +-- C=3   -> valid, 2 colors
    +-- B=2
    |   +-- C=1   -> valid, 3 colors
    |   +-- C=2   -> invalid
    |   +-- C=3   -> valid, 2 colors
    +-- B=3
        +-- C=1   -> invalid
        +-- C=2   -> invalid
        +-- C=3   -> invalid
```
 
> **Search Tree of the Enhanced Algorithm:**
 
> Mark every pruned branch with `[PRUNED: reason]` as shown in the example at the beginning of this report.
 
```
start
+-- A=1
|   +-- B=1   [PRUNED: B adjacent to A, both color 1]
|   +-- B=2
|   |   +-- C=1   -> valid, 2 colors (new best)
|   |   +-- C=2   [PRUNED: C adjacent to B, both color 2]
|   |   +-- C=3   [PRUNED: 3 colors already used, best is 2]
|   +-- B=3   [PRUNED: 2 colors already used, best is 2]
+-- A=2
|   +-- B=1   [PRUNED: 2 colors already used, best is 2]
|   +-- B=2   [PRUNED: B adjacent to A, both color 2]
|   +-- B=3   [PRUNED: 2 colors already used, best is 2]
+-- A=3
    +-- B=1   [PRUNED: 2 colors already used, best is 2]
    +-- B=2   [PRUNED: 2 colors already used, best is 2]
    +-- B=3   [PRUNED: B adjacent to A, both color 3]
```
 
#### 3.3.3 Implementation
 
> **Note**. Include in your implementation a counter for the number of times the recursive function is called. This should count every visited node in the search tree, including the root and a node that is pruned right after it is entered.
>
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
 
```
#include <vector>
using namespace std;

int bbN;
vector<int> bbAdj[1000];
int bbColor[1000], bbBestColor[1000];
int bbBestK;
long long bbCalls;

int bbCount(int upTo) {
    bool seen[1001] = {false};
    int k = 0;
    for (int i = 0; i < upTo; i++) {
        if (!seen[bbColor[i]]) { seen[bbColor[i]] = true; k++; }
    }
    return k;
}

void bbSolve(int v) {
    bbCalls++;
    if (v > 0) {
        int w = v - 1;
        for (int u : bbAdj[w]) {
            if (u < w && bbColor[u] == bbColor[w]) return;
        }
    }
    int kNow = bbCount(v);
    if (kNow >= bbBestK) return;
    if (v == bbN) {
        bbBestK = kNow;
        for (int i = 0; i < bbN; i++) bbBestColor[i] = bbColor[i];
        return;
    }
    for (int c = 1; c <= bbN; c++) {
        bbColor[v] = c;
        bbSolve(v + 1);
    }
    bbColor[v] = 0;
}

void runBranchBound() {
    for (int i = 0; i < bbN; i++) bbColor[i] = 0;
    bbBestK = bbN + 1;
    bbCalls = 0;
    bbSolve(0);
}
```
 
#### 3.3.4 Time Complexity
 
> State the best-case and worst-case time complexity. Express your answer in terms of the input parameters from Section 1.2. For each case, describe the kind of input that causes it and justify the complexity. 
 
> **Best-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n^3)
```
 
> **Best case: the kind of input that causes it, and the justification:**
```
A graph with no edges. The first branch followed uses 1 color, which becomes the best. Every other node already uses at least 1 color, so it is abandoned as soon as it is entered. The tree has about n^2 nodes, and each node costs O(n) to count the colors used.
```
 
> **Worst-case complexity (Big-O expression only, for example `O(n log n)`):**
```
O(n^n * n)
```
 
> **Worst case: the kind of input that causes it, and the justification:**
```
A graph where the first colorings found use many more colors than the optimum, so the bound rarely applies. It never visits more nodes than backtracking, so the worst case is the same as backtracking's.
```
 
## `PHASE 4: Experimental Comparison`
 
### 4.1 Experimental Setup
 
#### 4.1.1 Experimental environment
 
> Whose computer did you use? List the team member's name. If someone else's computer was used or you used a cloud service, explain so.
```
Zein Al-Majali
```
 
> What are the specifications of the environment you used? Write **UNKNOWN** if the RAM type or size are unknown.
 
| Item | Value |
|---|---|
| CPU type and speed | Processor	Intel(R) Core(TM) i5-10210U CPU @ 1.60GHz, 2112 Mhz, 4 Core(s), 8 Logical Processor(s) |
| RAM type and size | 8 GB DDR4 |
| OS name and version | Microsoft Windows 11 Home,	10.0.26300 Build 26300|
| Programming language and version | C++17, g++.exe (Rev7, Built by MSYS2 project) 16.2.0, compiled with -O2 |
 
#### 4.1.2 Input Parameters
 
> List every parameter of your problem's input, one per row. For each parameter, pick one of the following roles:
> - `Input size (n)`: Exactly one parameter can have this role. This should be the main input parameter affecting the running time of your algorithms.
> - `Tied to n`: A parameter whose value will be tied to the value of `n`. For example, if `n` is the number of vertices in a graph, you can have the number of edges always be `4n`, `n/2`, or `2n`, etc.
> - `Random`: This is a parameter whose value will be randomly generated in a range independent of `n`.
> - `Fixed`: This is a parameter whose value will not change.
>
> *Note*. You are NOT allowed to use the character "|" inside the table. For example, write `number of edges = 3n`, not `|E| = 3n`.
 
| Parameter | Role | Value or formula |
|---|---|---|
| Number of vertices (n) | Input size (n) | Varies according to the experiment |
| Number of edges (m) | Tied to n| floor(n(n-1)/4)|
|Edge selection| Random| Randomly selected distinct vertex pairs|
|Graph type | fixed| Simple undirected graph|
 
#### 4.1.3 Instance Generation
 
> Describe how your generator produces a random instance for a given `n`.
```
The instance generator produces a random simple undirected graph for a given number of vertices n. The vertices are labeled 0 to n-1 and the number of edges is m = floor(n(n-1)/4), which is about 50% of the maximum possible number of edges. All vertex pairs (u,v) with u < v are scanned once, and each pair is selected with probability (number of edges still needed) / (number of pairs still left). This selects exactly m distinct pairs, uniformly at random, so the graph has no self-loops and no duplicate edges. The random generator is the 64-bit Mersenne Twister with seed n*1000 + r, where r = 0..4 is the repetition number, so every algorithm receives the same 5 instances for each n.
```
 
> Provide your implementation for the generator.
>
> **Warning.** Your answer must not contain any line that starts with three backticks. If you copy code from a website or an AI tool, delete such lines (they usually appear just before and just after the code).
```
using Graph = vector<vector<int>>;   // adjacency lists

Graph generateRandomGraph(int n, uint64_t seed) {
    mt19937_64 rng(seed);
    long long pairs = (long long)n * (n - 1) / 2;
    long long need = pairs / 2;
    Graph g(n);
    for (auto& a : g) a.reserve(n / 2 + (int)(4 * sqrt((double)n)) + 4);
    for (int u = 0; u < n && need > 0; u++)
        for (int v = u + 1; v < n && need > 0; v++, pairs--)
            if ((long long)(rng() % (uint64_t)pairs) < need) {
                g[u].push_back(v);
                g[v].push_back(u);
                need--;
            }
    return g;
}
static uint64_t seedFor(int n, int r) { return (uint64_t)n * 1000ULL + r; }
```
 
#### 4.1.4 Factors Affecting Running Time
 
> List the factors, other than the input size, that can affect the running time of your algorithms, one per row.
>
> *Note*. You are NOT allowed to use the character "|" inside the table. Describe quantities in words, for example `number of edges`, not `|E|`.
 
| Factor | Algorithms affected | Explanation |
|---|---|---|
| Graph density | All six algorithms | More edges increase the number of adjacency checks and potential conflicts. |
|Vertex ordering | Greedy 1, Greedy 2, Backtracking, Branch and Bound | The order in which vertices are processed affects color assignment and search-tree exploration. |
| Degree distribution | Welsh-Powell, DSatur | The distribution of vertex degrees affects vertex selection.|
|Saturation degree | DSatur | The number of distinct neighboring colors affects vertex selection and priority updates.|
| Number of required colors | All six algorithms | Graph requiring more colors can increase color-selection and search complexity|
| Effectiveness of pruning | Backtracking, Branch and Bound | Early detection of invalid or non-promising branches reduces the number of recursive calls.|
|Quality of the current upper bound| Branch and Bound| A smaller upper bound allows more branches to be eliminated.|
 
#### 4.1.5 Input Sizes
 
> You need to generate two types of instances: *small* and *large*.
 
> The **small** instances should start with an `n` value that leads the brute-force algorithm to finish in a few milliseconds. Include at least 4 values for which **all the three exact algorithms** complete in <= 10s. Include another 1-4 values for which **at least one exact algorithm** completes in <= 10s. Provide below all the values of `n` you used.
>
> **Format:** write the values on one line, smallest first, separated by single spaces. For example: `10 12 14 16 18`
 
```
6 7 8 9 10 12 14 16
```

> The **large** instances are chosen separately for each greedy algorithm, as follows.
> - For each greedy algorithm, find 3 input sizes `n`, `2n` and `4n` on which the algorithm takes >= 5 milliseconds and <= 10 seconds. You can reuse the same input sizes for multiple algorithms.
> - Combine the input sizes of all three algorithms into one list without duplicates (3 to 9 values).
>
> **Format:** write the values on one line, smallest first, separated by single spaces. For example: `1000 2000 4000 12000 24000 48000`
 
```
400 800 1600 6400 12800 25600
```
 
### 4.2 Comparing the Greedy Algorithms
 
#### Table 4.2a: Running time of the greedy algorithms (ms)
 
> - Use the **large** set.
> - Run every greedy algorithm on every value of `n` in the set, and add rows so that the table has exactly one row per value.
> - Each experiment should be **repeated 5 times** with different instances of the same size. Report the **average** running time of the 5 runs in the table.
> - If **any** of the 5 runs exceeds 10 seconds, stop it and write `TIMEOUT` for that `n`. You do not need to run the algorithm on larger values of `n` (just write `TIMEOUT`).
 
| n | Greedy 1 | Greedy 2 | Greedy 3 |
|---|---|---|---|
| 400 | 0.087 | 0.116 | 12.299 |
| 800 | 0.279 | 0.355 | 47.438 |
| 1600 | 1.009 | 1.131 | 211.866 |
| 6400 | 14.020 | 15.633 | 7927.325 |
| 12800 | 56.679 | 62.408 | TIMEOUT |
| 25600 | 227.948 | 245.717 | TIMEOUT |
 
 
#### Predicted and observed growth when `n` doubles

> For each greedy algorithm, state the three input sizes (`n`, `2n`, `4n`) you chose for it in Section 4.1.5, and use their rows in Table 4.2a to *discuss* whether the observed growth in running time is consistent with the complexity analysis you did in Phase 2.
 
```
Greedy 1 (n = 6400, 12800, 25600): the worst-case analysis from Phase 2 is O(n + m), and in our instances m = floor(n(n-1)/4) is about n^2/4, so m quadruples every time n doubles and dominates the time. The prediction is a ratio of about 4. Observed: 56.679 / 14.020 = 4.04 and 227.948 / 56.679 = 4.02. This is consistent with the analysis.

Greedy 2, Welsh-Powell (n = 6400, 12800, 25600): the worst case from Phase 2 is O(n^2) (about n/12 color classes, each needing a pass over the n vertices, plus the m edge visits), which also predicts a ratio of about 4. Observed: 62.408 / 15.633 = 3.99 and 245.717 / 62.408 = 3.94. This is consistent with the analysis.

Greedy 3, DSatur (n = 400, 800, 1600): the worst case from Phase 2 is O(m log n). With m about n^2/4 the predicted ratios are 4.47 (400 to 800) and 4.42 (800 to 1600). Observed: 47.438 / 12.299 = 3.86 and 211.866 / 47.438 = 4.47. This is consistent with the analysis; the first ratio is a little low, probably because 12 ms is short enough to be affected by timer noise and caching. The growth continues at larger sizes: 7927.325 ms at n = 6400, and TIMEOUT at 12800 and 25600.

The small differences from the predicted ratios come from cache and memory effects and normal timing noise on a laptop.
```
 
#### Table 4.2b: Approximation Ratio of the greedy algorithms

> **Approximation Ratio**. This is a measure of how good the solution found by the greedy algorithm is. It is computed as follows:
>
> `ratio = MAX{greedy/optimal, optimal/greedy}`
>
> **Rules:**
> - Use the **small** set.
> - Report ratios with 3 decimal values.
> - Provide three rows per value of `n`, one for each greedy algorithm. Write the value of `n` in all three rows.
> - Each experiment should be **repeated 5 times** with different instances of the same size.
 
| n | Algorithm | Average ratio | Worst ratio |
|---|---|---|---|
| 6 | Greedy 1 | 1.000 | 1.000 |
| 6 | Greedy 2 | 1.000 | 1.000 |
| 6 | Greedy 3 | 1.000 | 1.000 |
| 7 | Greedy 1 | 1.067 | 1.333 |
| 7 | Greedy 2 | 1.000 | 1.000 |
| 7 | Greedy 3 | 1.000 | 1.000 |
| 8 | Greedy 1 | 1.067 | 1.333 |
| 8 | Greedy 2 | 1.000 | 1.000 |
| 8 | Greedy 3 | 1.000 | 1.000 |
| 9 | Greedy 1 | 1.067 | 1.333 |
| 9 | Greedy 2 | 1.067 | 1.333 |
| 9 | Greedy 3 | 1.000 | 1.000 |
| 10 | Greedy 1 | 1.100 | 1.250 |
| 10 | Greedy 2 | 1.000 | 1.000 |
| 10 | Greedy 3 | 1.000 | 1.000 |
| 12 | Greedy 1 | 1.090 | 1.250 |
| 12 | Greedy 2 | 1.050 | 1.250 |
| 12 | Greedy 3 | 1.000 | 1.000 |
| 14 | Greedy 1 | 1.090 | 1.250 |
| 14 | Greedy 2 | 1.090 | 1.250 |
| 14 | Greedy 3 | 1.050 | 1.250 |
| 16 | Greedy 1 | 1.200 | 1.200 |
| 16 | Greedy 2 | 1.000 | 1.000 |
| 16 | Greedy 3 | 1.000 | 1.000 |
 
#### Question 4.2.1
 
> Which greedy algorithm is the most accurate? Explain why its strategy works better on your instances.
 
```
Greedy 3 (DSatur) is the most accurate. Its average ratio is 1.000 for every n in the small set except n = 14 (1.050), and its worst ratio is never above 1.250. Welsh-Powell (Greedy 2) has average ratios up to 1.090 (n = 14) and a worst ratio of 1.333 (n = 9). First-fit (Greedy 1) is the least accurate, with average ratios up to 1.200 (n = 16) and a worst ratio of 1.333 (n = 7, 8 and 9).

Why DSatur works better: first-fit colors the vertices in a fixed order that ignores the graph, so it can give two non-adjacent vertices the same color early, which later blocks colors for a vertex that is adjacent to both (as in the path counterexample of 2.1.3). Welsh-Powell uses the degree, but only the initial degree, and it never looks at which colors the neighbors already have. DSatur always picks the vertex that is the most constrained at that moment, the one whose neighbors already use the most different colors, and colors it while it still has options. The vertices that are most likely to force a new color are colored first. On our dense graphs, where most vertices end up constrained, this strategy found the optimal number of colors in almost every instance. It is also the slowest of the three, as shown in Table 4.2a.
```
 
### 4.3 Comparing the Exact Algorithms
 
> - Use the **small** set.
> - Each experiment should be **repeated 5 times** with different instances of the same size. Report the **average** of the 5 runs in Tables 4.3a and 4.3b.
> - If **any** of the 5 runs exceeds 10 seconds, stop it and write `TIMEOUT` for that `n`.
 
#### Table 4.3a: Running time of the exact algorithms (ms)
 
| n | Brute force | Enhancement 1 | Enhancement 2 |
|---|---|---|---|
| 6 | 0.687 | 0.610 | 0.019 |
| 7 | 11.282 | 9.119 | 0.307 |
| 8 | 215.194 | 156.131 | 0.279 |
| 9 | 4998.926 | 2051.841 | 2.077 |
| 10 | TIMEOUT | TIMEOUT | 4.405 |
| 12 | TIMEOUT | TIMEOUT | 270.763 |
| 14 | TIMEOUT | TIMEOUT | 1918.303 |
| 16 | TIMEOUT | TIMEOUT | 2160.525 |
 
#### Table 4.3b: Number of tree nodes visited
 
| n | Brute force | Enhancement 1 | Enhancement 2 |
|---|---|---|---|
| 6 | 55987 | 25617 | 713 |
| 7 | 960800 | 350123 | 10227 |
| 8 | 19173961 | 4602479 | 12491 |
| 9 | 435848050 | 85057786 | 80490 |
| 10 | TIMEOUT | TIMEOUT | 180249 |
| 12 | TIMEOUT | TIMEOUT | 12038300 |
| 14 | TIMEOUT | TIMEOUT | 83575961 |
| 16 | TIMEOUT | TIMEOUT | 88846011 |
 
#### Predicted and observed growth when `n` increases
 
> Use Table 4.3a to *discuss* whether the observed growth in the running time of the **brute-force algorithm** is consistent with the complexity analysis you did in Phase 3. The two enhancements are covered in Question 4.3.2.
 
```
Brute force enumerates every assignment of n colors to n vertices, so the search tree has 1 + n + n^2 + ... + n^n nodes. Going from n to n+1 should multiply the running time by about (n+1)^(n+1) / n^n. Observed ratios from Table 4.3a against this prediction:
- n 6 to 7: observed 16.43, predicted 17.65 (nodes 55987 to 960800)
- n 7 to 8: observed 19.07, predicted 20.37 (nodes 960800 to 19173961)
- n 8 to 9: observed 23.23, predicted 23.09 (nodes 19173961 to 435848050)

Node growth of the enhancements (observed ratio of average nodes, n to n+1):
- Enhancement 1, n 6 to 7: 13.67
- Enhancement 1, n 7 to 8: 13.15
- Enhancement 1, n 8 to 9: 18.48
- Enhancement 2, n 6 to 7: 14.35
- Enhancement 2, n 7 to 8: 1.22
- Enhancement 2, n 8 to 9: 6.44
- Enhancement 2, n 9 to 10: 2.24
- Enhancement 2, n 10 to 11: 39.78
- Enhancement 2, n 11 to 12: 1.68
- Enhancement 2, n 12 to 13: 0.27
- Enhancement 2, n 13 to 14: 25.37
- Enhancement 2, n 14 to 15: 0.60
- Enhancement 2, n 15 to 16: 1.78
The observed growth is very close to the Phase 3 analysis of O(n^n) for dense graphs, where an invalid leaf is rejected after checking only a few edges. The node counts confirm it: 9^9 = 387,420,489, and the tree with n = 9 has 435,848,050 nodes. For n = 10 the time would be about 25 times that of n = 9, which is more than 120 seconds, so the TIMEOUT at n = 10 is expected.
```
 
 
#### Correctness Check
 
> Answer Yes or No in the table. If any answer is No, then you have a bug in your implementation.
 
| Check | Result (Yes/No) |
|---|---|
| All exact algorithms that finished returned the same optimal value on every instance | Yes |
| No greedy algorithm returned a value better than the optimal value on any instance | Yes |
 
#### Question 4.3.1
 
> Which enhancement is more effective? Explain why, referring to how each one prunes the search tree.
 
```
Enhancement 2 (branch and bound) is far more effective.

Enhancement 1 (backtracking) prunes only when the vertex just colored has the same color as an already-colored neighbor. Every branch it keeps is a valid partial coloring, so it still explores all valid colorings, including colorings that use many colors and colorings that are just renamings of each other. Brute force has no pruning and checks the edges only at the leaves.

Enhancement 2 does the same conflict check and adds a bound: it also abandons a branch as soon as the number of colors already used is at least the best solution found so far, because that branch cannot give a better answer. After the first good solution is found, only colorings that use fewer colors than the current best are explored, so most of the tree is cut near the root.

The data confirm it. At n = 9 the average number of visited nodes is 435,848,050 for brute force, 85,057,786 for backtracking and 80,490 for branch and bound (about 1,057 times fewer than backtracking). The running times at n = 9 are 4998.926 ms, 2051.841 ms and 2.077 ms (about 988 times faster than backtracking). Brute force and backtracking both finish only up to n = 9 and TIMEOUT at n = 10, while branch and bound finishes up to n = 16.
```
 
#### Question 4.3.2
 
> Is the observed growth of each enhancement close to its worst-case complexity? Explain the difference.
 
```
No, the observed growth of both enhancements is clearly below their worst-case complexity of O(n^n * n).

Enhancement 1 (backtracking): the average number of nodes grows by factors of 13.67 (n 6 to 7), 13.15 (7 to 8) and 18.48 (8 to 9), while the n^n growth would give 17.65, 20.37 and 23.09. The worst case happens when there are no edges, because then no branch is ever pruned and all n^n leaves are visited. Our graphs have half of all possible edges, so a conflict appears quickly in most branches and large parts of the tree are cut. The growth is still very fast (more than 13 times per added vertex), because the number of valid colorings itself grows super-exponentially.

Enhancement 2 (branch and bound): from n = 10 (180,249 nodes) to n = 16 (88,846,011 nodes) the number of nodes grows by a total factor of about 493 over 6 steps, which is about 2.8 per added vertex. This is far below n^n. The bound keeps the search to colorings that use fewer colors than the best found so far, and the optimal number of colors in our instances is small (4 or 5 colors for n from 10 to 16). Its growth is also irregular: for example the average nodes dropped by a factor of 0.27 from n = 12 to 13 and by 0.60 from n = 14 to 15, and jumped by 39.78 from n = 10 to 11. The reason is that the number of visited nodes depends on the optimal value of each instance and on how early the search finds an optimal coloring, and not only on n. The worst case for branch and bound needs a graph where good solutions are found only at the very end and almost nothing is pruned, which does not happen on random graphs of this density.
```
 
### 4.4 Comparing the Greedy and Exact Algorithms
 
#### Table 4.4: Summary of all six algorithms

> **Note.** To find the largest `n` solved in <= 10s, you might need to generate data that is not in your *small* or *large* sets.
 
| Algorithm | Largest `n` solved in <= 10s |
|---|---|
| Brute force | 9 |
| Enhancement 1 | 9 |
| Enhancement 2 | 16 |
| Greedy 1 | 30000 |
| Greedy 2 | 30000 |
| Greedy 3 | 6400 |
 
#### Question 4.4.1
 
> Based on Tables 4.2b and 4.4, which algorithm would you use for which input sizes, and why?
 
```
For n up to 16, use Enhancement 2 (branch and bound). It is the only exact algorithm that finishes for n > 9 (Table 4.4) and takes about 2.2 seconds at n = 16 (Table 4.3a). It returns the optimal number of colors, which the greedy algorithms do not always do: their worst ratios in Table 4.2b reach 1.333.

For n larger than 16 and up to about 6400, use Greedy 3 (DSatur). Exact search is no longer possible, and DSatur had the best ratios in Table 4.2b (1.000 on all sizes except n = 14, where it is 1.050). The limit is time: it needs 7927.325 ms at n = 6400, and it timed out at n = 12800, so 6400 is the largest size it solves in 10 seconds (Table 4.4).

For n above 6400, or when speed matters, use Greedy 2 (Welsh-Powell). It took 245.717 ms at n = 25600 and solved n = 30000 in 10 seconds. It is as fast as first-fit (15.633 ms and 14.020 ms at n = 6400), and it is more accurate: its average ratio is at most 1.090 against up to 1.200 for first-fit, so Greedy 1 is not needed unless the vertex order is fixed on purpose. The value 30000 in Table 4.4 for Greedy 1 and Greedy 2 is the largest size we tested, limited by the memory needed to store the graph, not by the 10 seconds limit.

Table 4.2b only covers n up to 16, because the optimal value is not known for larger graphs, so the accuracy of the greedy algorithms on large inputs is not measured here.
```
