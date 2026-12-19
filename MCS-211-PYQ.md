# **MCS-211 – Design and Analysis of Algorithms**


## **1. Algorithm Fundamentals and Analysis**

1. What is an algorithm? Explain its important characteristics with suitable examples.  
**Papers:** June 2023, June 2025.

2. What are the building blocks of an algorithm? Explain how to determine whether an algorithm is efficient.

**Paper:** December 2023.

3. What are asymptotic notations? Explain the different types with suitable examples.

**Papers:** June 2023, December 2023.

4. Define Big-O notation mathematically. Verify that the following function belongs to the given complexity class:

$$
f(n)=2n^2+3n+1
$$

Show that:

$$
f(n)=O(n^2)
$$

**Paper:** December 2021.

5. Define Big-Omega notation mathematically. Verify that:

$$
f(n)=3n^3+2n^2+1
$$

$$
g(n)=2n^2+3
$$

Show that:

$$
f(n)=\Omega(g(n))
$$

**Paper:** December 2022.

6. Differentiate between Big-O and Big-Omega notations with examples.

**Paper:** June 2026.

7. Define Big-Theta notation. Prove that:

$$
n^2+3\log n=\Theta(n^2)
$$

**Paper:** June 2025.

8. Arrange the following growth rates in increasing order:

$$
O(n^2),\ O(2^n),\ O(n\log n),\ O(1),\ O(\log n)
$$

**Paper:** December 2024.

9. What is the difference between best-case, worst-case and average-case analysis? Explain their importance with an example.

**Paper:** June 2024.

10. Use mathematical induction to prove:

$$
\sum_{i=1}^{n}i^2 = \frac{n(n+1)(2n+1)}{6}
$$

**Paper:** June 2024.

11. Prove using mathematical induction:

$$
1+2+3+\cdots+n = \frac{n(n+1)}{2}
$$

**Paper:** December 2023.

12. Prove that for all non-negative integers $n$:

$$
2^0+2^1+2^2+\cdots+2^n = 2^{n+1}-1
$$

**Paper:** June 2023.

## **2. Recurrence Relations and Master Theorem**

1. Solve the following recurrence relation using the Recursion Tree Method:

$$
T(n)=2T\left(\frac n2\right)+n
$$

**Papers:** June 2023, December 2023.

2. Solve the recurrence relation using the Recurrence Tree Method:

$$
T(n)=T\left(\frac n2\right)+2
$$

with:

$$
T(1)=1
$$

**Paper:** June 2026.

3. Solve the following recurrence using the substitution method:

$$
T(n)=2T\left(\frac n2\right)+n
$$

**Paper:** June 2023.

4. Solve the following recurrence relation:

$$
T(n)=T\left(\frac n2\right)+n
$$

with:

$$
T(1)=1
$$

**Paper:** June 2025.

5. Define the recurrence relation for Quick Sort and solve it using a recurrence tree.

**Paper:** December 2021.

6. Explain the Master Theorem. Describe all three cases and apply them to solve recurrence relations.

**Papers:** December 2021, December 2022, June 2023, December 2023, June 2025.

7. Apply the Master Theorem to find the asymptotic bounds:

$$
T(n)=4T\left(\frac n2\right)+n^2
$$

$$
T(n)=9T\left(\frac n3\right)+n
$$

**Paper:** December 2022.

8. Apply the Master Theorem to solve:

$$
T(n)=9T\left(\frac n3\right)
$$

**Paper:** June 2023.

## **3. Searching Algorithms**

1. Write the Linear Search algorithm. Analyse its best-case and worst-case time complexities.

**Papers:** June 2025, December 2023.

2. Explain Linear Search with an example. Discuss its best, worst and average cases.

**Paper:** December 2023.

3. Write the Binary Search algorithm. Analyse its best-case, worst-case and average-case time complexities.

**Papers:** June 2026, June 2025, December 2024.

4. Write a recursive Binary Search algorithm and analyse its worst-case complexity.

**Paper:** June 2024.

5. How many comparisons are required to perform Binary Search on a set containing 512 elements?

**Paper:** December 2022.

## **4. Sorting Algorithms**

### **4.1 Merge Sort**

1. Explain Merge Sort using the Divide and Conquer approach. Write its algorithm and analyse its best-case and worst-case time complexities.

**Papers:** December 2023, June 2025.

2. Apply Merge Sort to the following sequence:

$$
11,15,2,6,14,10,8,7,5,19,4
$$

**Paper:** June 2026.

3. Apply Merge Sort to:

$$
4,6,2,3,8,5,7,1
$$

**Paper:** December 2025.

4. Apply Merge Sort to:

$$
7,15,5,9,20,18,25,17,11
$$

**Paper:** December 2024.

### **4.2 Quick Sort**

1. Explain Quick Sort using the Divide and Conquer approach. Write its algorithm and analyse its best-case and worst-case time complexities.

**Papers:** June 2023, June 2025, December 2025.

2. Apply Quick Sort to:

$$
15,10,13,9,12,7
$$

**Paper:** June 2025.

3. Apply Quick Sort to:

$$
20,5,15,8,6,28
$$

**Paper:** December 2025.

4. Apply the partition procedure of Quick Sort to:

$$
[35,10,40,5,60,25,45,15]
$$

Show all intermediate steps.

**Paper:** December 2022.

### **4.3 Bubble Sort**

1. Write the Bubble Sort algorithm. Sort the following sequence and calculate the total number of comparisons:

$$
20,15,25,10,8,38,27,11
$$

**Paper:** December 2024.

### **4.4 Selection Sort**

1. Apply Selection Sort to the following sequence. Calculate the number of comparisons and copy operations:

$$
28,13,12,28,35,11,15,9,36
$$

**Paper:** June 2024.

### **4.5 Order Statistics**

1. Design a Divide and Conquer algorithm to find the $i^{th}$ smallest element in an array of size $n$. Trace the algorithm to find the third-smallest element in:

$$
A=(10,2,5,15,50,6,20,25)
$$

**Paper:** June 2024.

## **5. Mathematical Algorithms and Polynomial Evaluation**

### **5.1 Euclid's Algorithm**

1. Explain Euclid's algorithm for finding the GCD of two integers. Write the algorithm and demonstrate its working with an example.

**Papers:** December 2023, December 2024, June 2026.

2. Use Euclid's algorithm to calculate:

$$
\gcd(252,105)
$$

**Paper:** June 2026.

### **5.2 Horner's Rule**

1. Explain Horner's method of polynomial evaluation with an example. Discuss its time complexity and compare it with the brute-force method.

**Papers:** December 2023, December 2025, June 2026.

2. Evaluate the following polynomial at $x=3$ using Horner's rule:

$$
P(x)=5x^5+4x^4-3x^3-2x^2+9x+11
$$

Compare the computation with the brute-force method.

**Paper:** June 2026.

3. Evaluate the polynomial at $x=3$ using Horner's method. Calculate the number of loop executions, multiplications and additions.

$$
P(x)=6x^6+5x^5+4x^4-3x^3+8x-7
$$

**Paper:** December 2021.

4. Evaluate the following polynomial at $x=2$ using Horner's rule. Show all iterations.

$$
P(x)=3x^4+2x^3-5x+7
$$

**Paper:** June 2023.

5. Evaluate the following polynomial at $x=3$ using Horner's rule:

$$
P(x)=3x^2+5x+6
$$

**Paper:** December 2023.

### **5.3 Exponentiation**

1. Compute $x^{283}$ using the Left-to-Right Binary Exponentiation algorithm.

**Paper:** December 2024.

2. Multiply two numbers using Karatsuba's algorithm.

**Paper:** June 2024.

## **6. Matrix Algorithms and Dynamic Programming**

### **6.1 Matrix Chain Multiplication**

1. Explain the Matrix Chain Multiplication problem. Describe how Dynamic Programming and the Principle of Optimality are used to find the optimal parenthesization.

**Papers:** December 2023, December 2024, December 2025.

2. Find the optimal parenthesization for the following matrix dimensions:

$$
A_1=10\times15,\quad A_2=15\times25
$$

$$
A_3=25\times8,\quad A_4=8\times13
$$

**Paper:** June 2026.

3. Find the optimal parenthesization for:

$$
A(2,4),\ B(4,5),\ C(5,3),\ D(3,5)
$$

**Paper:** June 2025.

4. Find the optimal parenthesization for:

$$
M_1=15\times6,\quad M_2=6\times50
$$

$$
M_3=50\times9,\quad M_4=9\times12
$$

**Paper:** December 2024.

5. Find the optimal parenthesization of a matrix-chain product with dimensions:

$$
A_1=30\times35,\quad A_2=35\times15,\quad A_3=15\times5
$$

**Paper:** June 2023.

6. List all possible orders in which five matrices $M_1,M_2,M_3,M_4,M_5$ can be multiplied.

**Paper:** December 2021.

### **6.2 Strassen's Matrix Multiplication**

1. Explain Strassen's Matrix Multiplication algorithm and apply it to multiply the following matrices:

$$
A= \begin{bmatrix} 5&6\\ -4&3 \end{bmatrix}
$$

$$
B= \begin{bmatrix} -7&6\\ 5&9 \end{bmatrix}
$$

**Papers:** June 2024, June 2025.

### **6.3 Dynamic Programming**

1. What is Dynamic Programming? Explain the steps involved in the Dynamic Programming approach.

**Paper:** June 2023.

2. Explain the Principle of Optimality in Dynamic Programming with an example.

**Paper:** December 2022.

3. Explain how Dynamic Programming can be used to solve Matrix Chain Multiplication.

**Papers:** December 2024, December 2025.

4. A binomial coefficient is defined by the recurrence:

$$
C(n,0)=1,\qquad C(n,n)=1
$$

$$
C(n,k)=C(n-1,k)+C(n-1,k-1)
$$

- Write a recursive function to calculate $C(n,k)$.
    
- Design a Dynamic Programming algorithm to calculate $C(n,k)$.
    
- Compare their time requirements.
    

**Paper:** December 2024.

## **7. Greedy Algorithms and Knapsack Problems**

### **7.1 Greedy Method**

1. What is the Greedy approach to problem-solving? Explain how a Greedy algorithm works and describe its steps.

**Paper:** December 2023.

2. Define an optimization problem. Explain how Greedy algorithms are used to obtain optimal solutions.

**Paper:** December 2025.

### **7.2 Fractional Knapsack**

1. Define the Fractional Knapsack problem as an optimization problem. Write a Greedy algorithm to find an optimal solution and analyse its time complexity.

**Papers:** December 2021, June 2023, June 2025, December 2025.

2. Solve the following Fractional Knapsack problem using the Greedy algorithm:

Number of objects:

$$
n=5
$$

Capacity:

$$
W=15
$$

Profits:

$$
P=(15,30,40,35,55)
$$

Weights:

$$
W_i=(5,9,3,7,2)
$$

**Paper:** June 2026.

3. Solve the Fractional Knapsack problem:

Capacity:

$$
W=5\text{ kg}
$$

|Object|Weight|Profit|
|---|---|---|
|1|2|10|
|2|3|5|
|3|5|15|
|4|7|7|
|5|1|6|

**Paper:** June 2025.

4. Solve the following Fractional Knapsack problem:

Number of objects:

$$
n=7
$$

Capacity:

$$
W=5
$$

Weights:

$$
W_i=(2,3,5,7,1,4,1)
$$

Profits:

$$
P_i=(10,5,15,7,6,18,3)
$$

**Paper:** December 2024.

### **7.3 0/1 Knapsack**

1. Explain the 0/1 Knapsack problem and solve the following instance:

Number of objects:

$$
n=6
$$

Capacity:

$$
M=12
$$

Profits:

$$
P=(1,6,18,22,28,43)
$$

Weights:

$$
W=(1,2,5,6,7,10)
$$

**Paper:** June 2024.

### **7.4 Task Scheduling**

1. Describe Task Scheduling as an optimization problem. Explain the algorithm and write its pseudocode.

**Papers:** December 2021, December 2023.

2. Apply the Job Scheduling with Deadlines algorithm to maximise total profit:

|Job|Deadline|Profit|
|---|---|---|
|1|2|60|
|2|3|50|
|3|4|70|
|4|5|80|
|5|4|75|
|6|3|55|
|7|2|40|

**Paper:** December 2021.

3. Describe the Task Scheduling algorithm and calculate its complexity. Apply it to minimise the total time spent in the system:

|Job|Service time|
|---|---|
|1|10|
|2|15|
|3|8|
|4|12|
|5|6|

**Paper:** December 2022.

## **8. Graph Theory and Graph Representations**

### **8.1 Graph Fundamentals**

1. Explain the following graph-related terms with suitable diagrams:

- Subgraph
    
- Connected graph
    
- Adjacency matrix
    
- Directed Acyclic Graph $DAG$
    

**Paper:** December 2023.

2. What is an Adjacency Matrix? Construct the adjacency matrix for the given graph.

Graph Required

**Paper:** June 2025.

3. Explain how Adjacency Lists and Adjacency Matrices are constructed for a graph, with suitable examples.

**Papers:** December 2021, June 2023, June 2026.

4. Represent the given graph using an Adjacency List.

Graph Required

**Paper:** December 2025.

5. What are Strongly Connected Components? Explain with an example.

**Paper:** June 2023.

### **8.2 Breadth First Search $BFS$**

1. Explain the BFS algorithm with a suitable example.

**Paper:** December 2023.

2. Define a BFS tree. Perform BFS traversal of the given undirected graph starting from vertex $a$.

Graph Required

**Paper:** December 2024.

3. Perform BFS traversal of the given graph starting from node $a$.

Graph Required

**Paper:** December 2025.

4. Write the BFS and DFS algorithms. Explain their time complexities.

**Paper:** December 2025.

### **8.3 Depth First Search $DFS$**

1. Explain the DFS algorithm with a suitable example.

**Papers:** June 2023, December 2025.

2. Apply DFS to the given graph starting from vertex $V_1$. List the order in which the vertices are visited.

Graph Required

**Papers:** December 2021, June 2026.

3. Apply DFS to the given graph starting from vertex $A$. Find the traversal sequence.

Graph Required

**Paper:** December 2025.

4. Apply DFS to a complete graph containing four vertices and list the traversal order.

**Paper:** December 2022.

5. Analyse DFS complexity when a graph is represented using:

- Adjacency List
    
- Adjacency Matrix
    

**Paper:** December 2021.

6. Explain any three applications of DFS.

**Paper:** December 2024.

### **8.4 Topological Sorting**

1. Define Topological Sorting. Explain the algorithm and find the topological ordering of the given graph.

Graph Required

**Papers:** June 2024, June 2026.

2. Find the topological ordering of the following graph.

Graph Required

**Paper:** December 2024.

### **8.5 Minimum Spanning Tree $MST$**

1. What is a Minimum Spanning Tree? Explain the generic Minimum Cost Spanning Tree algorithm.

**Paper:** December 2023.

2. Explain Prim's algorithm for finding a Minimum Spanning Tree. Analyse its time complexity.

**Papers:** June 2023, June 2024, December 2025.

3. Apply Prim's algorithm to find the Minimum Spanning Tree of the given graph.

Graph Required

**Papers:** June 2023, June 2024, December 2022, December 2025.

4. Explain Kruskal's algorithm for Minimum Spanning Tree construction.

**Paper:** December 2025.

5. Apply Kruskal's algorithm to find the Minimum Cost Spanning Tree of the given graph.

Graph Required

**Papers:** June 2023, June 2026.

6. Explain the similarities between Dijkstra's Single Source Shortest Path algorithm and Prim's Minimum Spanning Tree algorithm.

**Paper:** December 2021.

## **9. Shortest Path Algorithms**

### **9.1 Dijkstra's Algorithm**

1. Write and explain Dijkstra's Single Source Shortest Path algorithm. Analyse its time complexity.

**Papers:** December 2023, December 2025.

2. Apply Dijkstra's algorithm to find the shortest distances from source vertex $a$ to all other vertices in the given graph. Show intermediate steps.

Graph Required

**Papers:** December 2022, December 2023, December 2024, December 2025.

3. Apply Dijkstra's algorithm to find the shortest paths from vertex $V_1$ to all other vertices.

Graph Required

**Paper:** December 2021.

4. What are the disadvantages of Dijkstra's algorithm? Explain any four.

**Paper:** December 2024.

5. Explain the important feature of Bellman-Ford's algorithm that is not supported by Dijkstra's algorithm.

**Paper:** December 2022.

### **9.2 Floyd-Warshall Algorithm**

1. What is the All-Pairs Shortest Path problem? Explain Floyd-Warshall's algorithm with a suitable example.

**Paper:** December 2023.

2. Apply Floyd-Warshall's algorithm to the given graph and calculate the matrix $D_2$.

Graph Required

**Papers:** December 2021, December 2022, December 2024.

3. Apply Floyd-Warshall's algorithm to find the shortest distance between every pair of vertices in the given directed weighted graph. Also analyse its time complexity.

Graph Required

**Paper:** June 2024.

4. Explain the working principle of Floyd-Warshall's algorithm.

**Paper:** June 2025.

### **9.3 Bellman-Ford Algorithm**

1. Explain Bellman-Ford's algorithm for finding shortest paths. Compare it with Dijkstra's algorithm.

**Papers:** June 2023, December 2022.

## **10. String Matching Algorithms**

1. What is the String Matching problem? Explain the Naive String Matching algorithm and derive its worst-case time complexity.

**Paper:** December 2021.

2. Explain the Rabin-Karp algorithm with a suitable example. Compare its performance with the Naive String Matching algorithm.

**Papers:** June 2023, June 2026.

3. Explain the Knuth-Morris-Pratt $KMP$ algorithm with a suitable example. Describe the construction of the LPS array.

**Papers:** December 2022, December 2023.

4. Explain the advantages of KMP compared with Naive and Rabin-Karp algorithms. Analyse its time complexity.

**Paper:** December 2022.

5. Explain the String Matching algorithm and derive its best-case time complexity.

**Paper:** June 2024.

6. Compare the following String Matching algorithms:

- Naive String Matching
    
- Rabin-Karp
    
- Knuth-Morris-Pratt
    

**Papers:** December 2021, December 2022, June 2023, December 2023, June 2024, June 2026.

## **11. Huffman Coding**

1. What is Huffman Coding? Explain the steps involved in constructing a Huffman tree with an example.

**Papers:** June 2023, December 2025.

2. Construct an optimal Huffman tree and generate Huffman codes for the following character frequencies. Show all intermediate steps.

|Character|Frequency|
|---|---|
|A|20|
|B|25|
|C|10|
|D|8|
|E|7|
|F|12|
|G|10|

**Paper:** June 2026.

3. Construct a Huffman tree for the following data:

|Character|Frequency|
|---|---|
|a|70|
|b|2|
|c|5|
|d|13|
|e|3|
|f|7|

**Paper:** December 2025.

4. Construct a Huffman tree for the following letter frequencies:

|Character|Frequency|
|---|---|
|a|65|
|b|3|
|c|4|
|d|10|
|e|3|
|f|6|

**Paper:** December 2024.

5. Construct an optimal Huffman tree and binary prefix codes for the following frequencies:

|Character|Frequency|
|---|---|
|A|15|
|B|6|
|C|7|
|D|5|
|E|12|
|I|13|
|Z|2|

**Paper:** December 2022.

## **12. Binary Search Trees**

1. Given three keys, construct all possible Binary Search Trees (BSTs):

$$
10,\ 50,\ 100
$$

**Paper:** June 2026.

2. Construct all possible Binary Search Trees consisting of three keys:

$$
10,\ 50,\ 90
$$

**Paper:** December 2025.

3. Write a recursive function to find the height of a Binary Tree. Analyse its running time.

**Paper:** December 2024.

## **13. Matrix and Other Graph-Based Algorithms**

1. Explain Warshall's algorithm and its working principle.

**Paper:** June 2025.

2. Explain the Ford-Fulkerson algorithm. Write pseudocode for finding maximum bipartite matching.

**Paper:** December 2022.

## **14. Computational Complexity and NP Problems**

1. What is the P class of problems? Explain with an example.

**Papers:** June 2026, June 2025, December 2025.

2. What is the NP class of problems? Explain with an example.

**Papers:** June 2026, June 2025.

3. Explain P, NP and NP-Complete classes of problems with suitable examples.

**Papers:** June 2023, December 2023, December 2025, December 2021.

4. Differentiate between NP-Hard and NP-Complete problems.

**Papers:** June 2024, June 2025.

5. Differentiate between NP-Complete and NP-Hard problems. Explain the CLIQUE and Vertex Cover problems.

**Paper:** June 2025.

6. What is the Boolean Satisfiability $SAT$ problem? Explain in detail.

**Paper:** December 2025.

7. Explain Cook-Levin's theorem on the CNF-Satisfiability problem with an example.

**Paper:** December 2022.

8. Explain the CNF-Satisfiability problem.

**Paper:** December 2023.

9. What are the key features of combinatorial problems? Describe and formulate three combinatorial problems.

**Paper:** December 2021.

10. Differentiate between deterministic and non-deterministic algorithms.

**Paper:** June 2023.

11. Differentiate between tractable and intractable problems.

**Paper:** December 2023.

12. Differentiate between optimization and decision problems with examples.

**Papers:** June 2023, December 2023.

13. Explain the Vertex Cover problem of a graph.

**Papers:** June 2023, June 2026.

14. Explain the CLIQUE problem and Vertex Cover problem.

**Papers:** June 2023, June 2025.

## **15. Advanced Algorithm Design Techniques**

1. Explain Backtracking with a suitable example.

**Papers:** June 2023, December 2025.

2. Explain Branch and Bound technique.

**Paper:** December 2025.

3. Design a state-space tree for the following Subset Sum problem:

$$
S=\{4,6,7,8\}
$$

Target:

$$
W=8
$$

Tree Diagram Required

**Paper:** June 2023.

4. Explain Approximation Algorithms and their applications.

**Papers:** December 2023, December 2025.

5. Write short notes on the following:

- Backtracking
    
- Branch and Bound
    
- Approximation Algorithms
    

**Paper:** December 2025.

6. Explain the difference between optimization and decision problems with suitable examples.

**Papers:** June 2023, December 2023.

7. Explain the important characteristics of combinatorial problems and formulate examples.

**Paper:** December 2021.

8. Explain the Deterministic and Non-deterministic algorithm models.

**Paper:** June 2023.

## **16. Graph Required – Complete Checklist**

This section collects the questions where you must refer to the actual graph, diagram or visual in the original question paper.

|Topic / Question|Question paper and year|
|---|---|
|Kruskal's MST construction|June 2023, June 2026|
|Prim's MST construction|December 2022, June 2023, June 2024, December 2025|
|DFS traversal from $V_1$|December 2021, June 2026|
|DFS traversal from $A$|December 2025|
|DFS traversal of complete graph with four vertices|December 2022|
|BFS traversal from $a$|December 2024, December 2025|
|Topological Sorting|December 2024, June 2024, June 2026|
|Adjacency Matrix construction|June 2025|
|Adjacency List construction|December 2025|
|Dijkstra's shortest path|December 2021, December 2022, December 2023, December 2024, December 2025|
|Floyd-Warshall and matrix $D_2$|December 2021, December 2022, December 2024|
|All-Pairs Shortest Path|June 2024|
|Subset Sum state-space tree|June 2023|
|Graph representations and connectivity diagrams|December 2023|

**Important:** The actual graph drawings are not reproduced in this question bank. You must refer to the original paper for the corresponding graph-based numerical problems.

## **17. Topics that appeared repeatedly**

These are useful topics to prioritise when preparing, based on their recurrence across the available papers.

|Topic|Recurrence across papers|
|---|---|
|Quick Sort|Very frequent|
|Merge Sort|Very frequent|
|Binary Search|Very frequent|
|Matrix Chain Multiplication|Very frequent|
|Fractional Knapsack|Very frequent|
|Dijkstra's Algorithm|Very frequent|
|DFS and BFS|Very frequent|
|Prim's and Kruskal's Algorithms|Very frequent|
|Master Theorem|Very frequent|
|P, NP and NP-Complete|Very frequent|
|Horner's Rule|Frequent|
|Huffman Coding|Frequent|
|Floyd-Warshall|Frequent|
|String Matching|Frequent|
|Asymptotic Notations|Frequent|

## **Notes about the source papers**

- The question bank covers the readable question papers from December 2021 through June 2026.
    
- The June 2022 pages in the supplied PDF appear blank, so I haven't attributed questions to that session.
    
- Questions with different numerical inputs have been retained as separate numerical exercises where useful.
    
- Questions that test essentially the same theory have been consolidated.
    
- Mathematical expressions have been converted into LaTeX notation.
    

**One distinction:** This is a consolidated question bank, not a prediction of the next examination. A topic appearing frequently does not guarantee that it will appear again.
