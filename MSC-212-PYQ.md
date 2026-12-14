
# **1. Mathematical Logic and Propositional Logic**

## **1.1 Propositions, Truth Tables and Logical Equivalence**

1. What is a proposition? Explain with a suitable example.

2. Construct truth tables for the following logical expressions:

- $(P \land Q) \rightarrow (P \lor Q)$
    
- $(P \land Q) \lor \neg P$
    
- $p \oplus (q \land r) \rightarrow (\neg p \lor q) \leftrightarrow (p \land r)$
    
- $p \rightarrow (q \land \neg r) \leftrightarrow (r \oplus q)$
    

3. Verify whether the following expressions are tautologies or contradictions:

- $(p \rightarrow q) \leftrightarrow (\neg p \lor q)$
    
- $[(p \rightarrow q) \land \neg q] \rightarrow \neg p$
    
- $a \land b \land \neg a$
    

4. Check whether the following expressions are logically equivalent:

$$
(\neg p \lor q) \quad \text{and} \quad (p \rightarrow q)
$$

5. Prove the following logical equivalence without using a truth table:

$$
(p \rightarrow q)\land(p\rightarrow\neg r) \equiv \neg(p\land(q\lor r))
$$

6. Prove the following equivalence:

$$
p\leftrightarrow q \equiv (\neg p\lor q)\land(p\land\neg q)
$$

7. Given two propositions, determine whether they are logically equivalent by constructing their truth tables.

8. Write a compound proposition from a given statement and prove that it is a tautology using logical equivalence laws.

9. Explain the precedence rules of logical operators and construct a truth table for a given compound expression.

## **1.2 Logical Laws and Boolean Algebra**

10. State and prove De Morgan's laws using truth tables:

$$
\neg(A\lor B)=\neg A\land\neg B
$$

$$
\neg(A\land B)=\neg A\lor\neg B
$$

11. Explain De Morgan's laws for both propositional logic and predicate logic.

12. What are the five laws of Boolean algebra? Explain them.

13. Reduce the following Boolean expression to its simplest form:

$$
(X_1\land X_2)\land(X_1\land X_2')
$$

14. Determine whether two given Boolean expressions are equivalent over the two-element Boolean algebra:

$$
B=\{0,1\}
$$

15. Explain Conjunctive Normal Form $CNF$ with a suitable example.

16. Explain Disjunctive Normal Form $DNF$ with a suitable example.

17. Differentiate between propositional logic and predicate logic.

18. Represent propositions and their negations using logical quantifiers. Interpret the negations in words.

Examples:

- The magician can fool all the people all the time.
    
- Every real number is the square of some real number.
    
- There is a lawyer who never tells a lie.
    

19. Explain the following operations using switches and write their truth tables:
	
	- Conjunction $AND$
	    
	- Disjunction $OR$
	    
	- Negation $NOT$
    

20. Derive an AND gate from a NOR gate using De Morgan's law.

## **1.3 Logic Circuits**

21. Construct the logic circuit and obtain the truth table for:

$$
X_1\lor(X_2'\land X_3)
$$

22. Construct the logic circuit and truth table for:

$$
X_1'\land(X_2\lor X_3')
$$

23. Draw the logic circuit and truth table for:

$$
(X_1'\land X_2\land X_3') \lor ((X_2'\lor X_1)\land X_3)
$$

24. Draw the Boolean circuit for:

$$
(a'\lor(b\land c'))\land(b\lor d')
$$

25. Design a Boolean circuit from a given input-output truth table.

26. Given a logic circuit, determine the Boolean expression for its output.
    ![[Pasted image 20261214182749.png]]

# **2. Set Theory**

## **2.1 Basic Set Operations**

27. Explain the following set operations with suitable examples and Venn diagrams:

- Union
    
- Intersection
    
- Difference
    
- Complement
    
- Symmetric difference
    

28. Given two sets, calculate their symmetric difference and verify that symmetric difference is commutative.

$$
A\triangle B=(A-B)\cup(B-A)
$$

29. Find the complement of a given set.

Example:

$$
A=\{x\mid x\text{ is an even number}\}
$$

30. Represent the set of all odd numbers and the set of natural numbers whose squares are greater than 26 using mathematical notation.

31. Given two sets, find their Cartesian product:

$$
A\times B,\quad A\times A,\quad A\times\varnothing
$$

32. What is a power set? Find the power set of:

$$
A=\{a,b,c,d\}
$$

33. Prove that if a set $A$ contains $n$ elements, then its power set contains $2^n$ elements.

$$
|P(A)|=2^n
$$

34. Determine the recurrence relation and iterative relation for the power set $P(S)$ of a set $S$.

## **2.2 Relations and Functions**

35. Differentiate between a relation and a function. Is every relation a function? Justify with an example.

36. Explain the conditions for a relation to be an equivalence relation.

37. Explain symmetric relations with suitable examples.

38. Define the following terms in the context of functions:

- Domain
    
- Codomain
    
- Range
    

39. Explain surjective functions with suitable examples.

40. Find the inverse of the following functions:

$$
f(x)=x^3-3
$$

$$
f(x)=\frac{x-2}{x-3}
$$

41. Given two functions, find their composition:

$$
(f\circ g)(x),\quad(g\circ f)(x)
$$

42. Given two functions, find their product and quotient:

$$
(fg)(x),\quad \left(\frac{f}{g}\right)(x)
$$

# **3. Mathematical Proof and Induction**

43. Explain the principle of mathematical induction with a suitable example.

44. Using mathematical induction, prove:

$$
1+2+3+\cdots+n=\frac{n(n+1)}{2}
$$

45. Using mathematical induction, prove:

$$
1^2+2^2+3^2+\cdots+n^2 = \frac{n(n+1)(2n+1)}{6}
$$

46. Using mathematical induction, prove:

$$
2^n>n^3,\qquad n\geq 10
$$

47. Using mathematical induction, verify:

$$
T_n=2^n-1,\qquad n\geq1
$$

Given:

$$
T_n=2T_{n-1}+1,\qquad T_1=1
$$

48. Prove that the square root of an integer is irrational using proof by contradiction.

The question papers include:

$$
\sqrt{2},\quad\sqrt{3},\quad\sqrt{5},\quad\sqrt{7},\quad\sqrt{17}
$$

49. Prove using the direct proof method that the square of an even integer is an even integer.

50. Prove that a given logical expression is a tautology using logical equivalence laws without using a truth table.

# **4. Recurrence Relations and Sequences**

51. What is a recurrence relation? Explain its importance in Computer Science with suitable examples.

52. Define the following terms of a recurrence relation:

- Order
    
- Degree
    

Find the order and degree of given recurrence relations.

53. Solve the following recurrence relations:

**A.**

$$
T(n)=2T(n-1)-1,\qquad T(1)=3
$$

**B.**

$$
T(n)=2T(n-1)+1,\qquad T(1)=1
$$

**C.**

$$
S_n=2S_{n-1},\qquad S_0=1
$$

54. Using the given recurrence relation, show that:

$$
b_n=nb_{n-1},\qquad b_1=1
$$

implies:

$$
b_n=n!
$$

55. Given the recurrence relation:

$$
C_n=C_{n-1}+(n-1),\qquad C_1=0
$$

Show that:

$$
C_n=\frac{n(n-1)}{2}
$$

56. Given the recurrence relation for the number of comparisons required to sort a list of $n$ integers, determine its recurrence and iterative relations.

$$
C_n=C_{n-1}+(n-1)
$$

57. Generate the recurrence relation for the Fibonacci series. Find its first five terms and explain its importance in Computer Science.

58. Explain Fibonacci numbers and their recurrence relation.

59. Given a recurrence relation, verify that a specified closed-form expression is its solution.

Example:

$$
a_n=\frac{n^3}{2}-\frac{n^2}{2}
$$

with the recurrence relation:

$$
a_n=2a_{n/2}+2
$$

where $n$ is a power of 2 and $a_2=1$.

60. Find the recurrence relation for the number of rounds in a knockout tennis tournament involving:

$$
n=2^k
$$

players.

61. Explain the Tower of Hanoi problem and derive the recurrence relation required to solve it.

62. Explain the principle of optimality and state its satisfiability condition.

63. What is Dynamic Programming? Explain the four major steps involved in dynamic programming.

64. Define Stirling numbers of the second kind. Calculate:

$$
S(3,2),\quad S(4,2)
$$

# **5. Counting Techniques and Combinatorics**

## **5.1 Fundamental Counting Principles**

65. Explain the multiplication principle with a suitable example.

66. Explain the addition principle with a suitable example.

67. Differentiate between permutation and combination.

68. Solve counting problems using the multiplication and addition principles.

69. How many words of length $n$ can be formed using an alphabet containing $m$ letters?

$$
m^n
$$

70. Find the number of three-letter words that can be formed using the English alphabet:

- Without additional restrictions.
    
- Having a vowel in the middle position.
    
- Ending with a specified letter.
    

71. Find the number of two-digit even numbers that can be formed using the digits $1,2,3,4,5$, if repetition is allowed.

72. Find how many four-digit numbers are even.

## **5.2 Permutations and Arrangements**

73. How many different permutations are possible of all the letters of the word:

$$
\text{ASSESSES}
$$

74. How many ways can the letters of the word ALGORITHM be arranged if the vowels $A,O,I$ must always appear together?

75. Given five red balls and three blue balls, how many different arrangements can be made in a row?

76. A box contains three red, three blue and four white balls. In how many ways can eight balls be drawn one at a time if order is important?

77. Given six flags of different colours, how many different signals can be generated using two flags, one below the other?

78. Find the number of integer solutions of:

$$
x_1+x_2+x_3+x_4=7
$$

subject to:

$$
x_i\geq0
$$

79. Explain the meaning of distribution of objects with a suitable example.

80. In how many ways can 20 employees be assembled into three groups?

## **5.3 Circular Arrangements**

81. Find the number of distinct ways to seat $n$ persons around a round table.

82. If there are seven men and five women, how many circular arrangements are possible in which women do not sit adjacent to each other?

83. Five married couples are to sit around a round table such that neither two men nor two women sit together. Find the number of possible arrangements.

84. Find the number of ways to arrange nine persons around a round table.

## **5.4 Selection Problems**

85. From a group of 35 persons, select two persons as Chairman and Vice-Chairman. Find the number of possible ways.

86. A committee consisting of two male and two female workers is to be selected from eight male and nine female workers. Find the number of possible committees.

87. Three teams have 4, 5 and 6 members respectively. Select two persons from the same team as Captain and Vice-Captain. Find the number of possible ways.

## **5.5 Pigeonhole Principle**

88. State and explain the Pigeonhole Principle with a suitable example.

89. State the Generalized Pigeonhole Principle.

90. Differentiate between the Pigeonhole Principle and the Generalized Pigeonhole Principle.

91. Using the Pigeonhole Principle, show that in a group of 30 people, five people can always be found who were born on the same day of the week.

92. Using the Pigeonhole Principle, prove that among five points chosen within or on the boundary of an equilateral triangle of side one metre, two points must be at a distance of at most:

$$
\frac{1}{2}\text{ metre}
$$

93. Given ten different positive integers less than 107, use the Pigeonhole Principle to show that there exist two disjoint subsets having the same sum.

## **5.6 Inclusion-Exclusion Principle**

94. State and explain the Inclusion-Exclusion Principle with a suitable example.

95. Discuss the application of the Inclusion-Exclusion Principle in counting surjective functions.

96. Explain the application of the Inclusion-Exclusion Principle in finding the number of derangements with a suitable example.

# **6. Probability**

97. Define probability and solve problems involving mutually exclusive events.

98. Suppose $A$ and $B$ are mutually exclusive events such that:

$$
P(A)=0.3,\qquad P(B)=0.4
$$

Find the probability that:

- $A$ or $B$ occurs.
    
- Either $A$ or $B$ does not occur.
    

99. A die is rolled once. Find the probabilities of:

- Getting an odd number.
    
- Getting at least 2.
    
- Getting at most 2.
    
- Getting at least 7.
    

100. Find the probability that an integer between 1 and 1000 is divisible by neither 2, 3 nor 5.

# **7. Graph Theory**

## **7.1 Basic Graph Concepts**

101. Define a graph and explain its basic terminology with suitable examples.

102. Explain the following graph-related terms with diagrams and examples:

- Vertex
    
- Edge
    
- Degree of a vertex
    
- Order of a graph
    
- Regular graph
    
- Complete graph
    
- Digraph
    
- Star topology
    

103. What is a subgraph? Explain subgraph and spanning subgraph with suitable examples.

104. What is a spanning tree? Can a graph have a unique spanning tree? Draw three spanning trees for a given graph.
     ![[Pasted image 20261214182627.png]]

105. Explain the terms tree and forest in the context of graphs with suitable examples.

106. Find the complement of a given graph.
     ![[Pasted image 20261214182721.png]]

107. Construct three subgraphs of the complete graph $K_4$.

108. Draw a hypercube graph $Q_3$, also called the cubical hypercube.

## **7.2 Graph Isomorphism**

109. What are isomorphic graphs? Explain the conditions required for two graphs to be isomorphic with a suitable example.

110. Given two graphs $G_1$ and $G_2$, determine whether they are isomorphic. Explain how you arrived at your answer.
     ![[Pasted image 20261214182652.png]]

## **7.3 Bipartite Graphs**

111. What is a bipartite graph? Explain with a suitable example.

112. Discuss the real-life applications of bipartite graphs.

113. Show that the cycle graph $C_6$ is bipartite.
     
     ![[Pasted image 20261214182558.png]]

114. Is the subgraph of a bipartite graph also bipartite? Give reasons.

115. In a bipartite graph, sets $A$ and $B$ contain a specified number of vertices. Find the maximum possible number of edges.

Example:

$$
|A|=5,\qquad |B|=6
$$

116. Given a bipartite graph with two vertex sets, determine whether it is a complete bipartite graph.

Example:

$$
|A|=6,\qquad |B|=7,\qquad |E|=15
$$

## **7.4 Walks, Paths, Circuits and Cycles**

117. Explain the following terms in graph theory with suitable diagrams and examples:

- Walk
    
- Trail
    
- Path
    
- Open trail
    
- Circuit
    
- Cycle
    

118. Differentiate between a path, circuit and cycle.

119. Explain the difference between an Eulerian graph and an Eulerian circuit.

## **7.5 Eulerian Graphs**

120. What is an Eulerian graph? Explain with a suitable diagram.

121. Differentiate between an Eulerian graph and an Eulerian circuit. Find an Eulerian circuit in a given graph, if it exists.
     
     ![[Pasted image 20261214182327.png]]

122. State and explain the conditions for a graph to be Eulerian.

123. Prove that a given graph is Eulerian by producing an Eulerian circuit.

124. Determine whether the complete graph $K_5$ is Eulerian. Explain why or why not.

125. Determine whether a given graph has an Eulerian circuit. If yes, find the circuit; otherwise, explain why not.

## **7.6 Hamiltonian Graphs**

126. What is a Hamiltonian graph? Explain with a suitable example.

127. Differentiate between Eulerian graphs and Hamiltonian graphs.

128. Is an Eulerian graph necessarily Hamiltonian? Give reasons.

129. Is a Hamiltonian graph necessarily Eulerian? Give reasons.

130. Check whether the cycle graph $C_5$ is Hamiltonian.

131. Explain Dirac's criterion and Ore's criterion for determining whether a graph is Hamiltonian.

132. Explain Hamiltonian graphs along with Dirac's and Ore's criteria.

## **7.7 Graph Connectivity and Other Concepts**

133. Define vertex connectivity and vertex cutset of a graph. Find both for a given graph.
     ![[Pasted image 20261214182212.png]]

134. Explain edge connectivity and edge traceability.

135. What is a planar graph? Explain with a suitable example.

136. Explain vertex colouring and find the chromatic number of a given graph.
     ![[Pasted image 20261214182457.png]]

137. What is the chromatic number of a graph? Draw a graph having chromatic number five.

138. Given a graph with five vertices and edges:

$$
(1,2),(2,3),(3,4),(4,5),(5,1)
$$

Determine whether the vertices can be coloured using three colours such that no two adjacent vertices have the same colour.

139. Explain the map colouring problem with a suitable example.

140. What is the Vertex Cover Problem? Explain with a suitable example.

## **7.8 Travelling Salesman Problem**

141. State and explain the Travelling Salesman Problem with a suitable example.

# **8. Formal Languages and Finite Automata**

## **8.1 Regular Expressions and Kleene Closure**

142. What is a regular expression? Explain with a suitable example.

143. Explain the rules used to develop a regular expression.

144. Define Kleene closure (Kleene star). Explain with a suitable example.

145. Find the Kleene closure for the following sets of alphabets:

$$
\Sigma=\{0,1\}
$$

$$
\Sigma=\{aa,b\}
$$

$$
\Sigma=\{a,ba\}
$$

146. Find the Kleene closure of the language:

$$
L=\{a,aa,aaa\}
$$

Write the set of strings in $L^*$.

147. Find a regular expression describing the following languages:

$$
L=\{aa,aba,abba,abbba,\ldots\}
$$

$$
L=\{a,b,c\}
$$

$$
L=\{\lambda,a,abb,abbbb,\ldots\}
$$

148. Prove that:

$$
S^*=(S^*)^*=S^{**}
$$

where $S$ is a set of strings.

## **8.2 Finite Automata**

149. What is a Finite Automaton? Why is it needed? Explain how a finite automaton is represented with a suitable example.

150. Explain the following components of a finite automaton:

$$
M=(Q,\Sigma,\delta,q_0,F)
$$

Explain the meaning of each symbol.

151. Differentiate between Deterministic Finite Automata $DFA$ and Non-Deterministic Finite Automata $NFA$.

152. What is a Non-Deterministic Finite Automaton? Explain with an example.

153. Given a finite automaton:

- Construct its state transition table.
    
- Find the corresponding regular expression.
    
- Determine whether a specified input string is accepted.
  ![[Pasted image 20261214182252.png]]
  
    

154. Construct a finite automaton that accepts only the following words and no other words:

$$
\{baa,ab,abb\}
$$

Also write the corresponding regular expression.

155. Given a DFA that recognizes a language $L$, construct a DFA that recognizes the complement of $L$.

156. What are the values of $Q,\Sigma,\delta,q_0,F$ for a given finite automaton?

157. Give one string accepted and one string not accepted by a given finite automaton.

158. Explain Finite Automata and Regular Expressions with suitable examples.

## **8.3 Moore and Mealy Machines**

159. What is a Moore Machine? Explain with a suitable example.

160. What is a Mealy Machine? Explain with a suitable example.

161. Differentiate between Moore Machines and Mealy Machines.

# **9. Turing Machines and Computability**

162. What is a Turing Machine? Explain its working with the help of a block diagram.

163. Discuss the constituent components of a Turing Machine.

164. Explain the six-tuple representation of a Turing Machine (Half State Version).

165. What is a Non-Deterministic Turing Machine? Explain briefly.

166. Define Turing Acceptable Language and Turing Decidable Language. Differentiate between them.

167. What is an undecidable problem? Explain with a suitable example.

168. Explain the Halting Problem in the context of Turing Machines.

169. Explain the relationship between the Halting Problem and undecidable problems.

170. Suppose an algorithm does not run on a Turing Machine for arbitrary amounts of space and time. What does this statement imply?

171. Define the following complexity classes with suitable examples:

	- P Class
	    
	- NP Class
	    

# **10. Algorithms and Computational Techniques**

172. What is the Floyd-Warshall Algorithm? Write its pseudocode and explain its working strategy with a suitable example.

173. Apply the Floyd-Warshall Algorithm to find the shortest paths in a given weighted graph, starting from vertex 1.
     ![[Pasted image 20261214182531.png]]
     

174. Discuss the situations in which the Floyd-Warshall Algorithm gives the best result.

175. What is the Divide-and-Conquer approach? Explain how it is used to implement Binary Search on a sorted list.

176. Explain the Dynamic Programming approach and its four major steps.

# **11. Additional Mathematical and Discrete Mathematics Topics**

177. What are the conditions for the Principle of Optimality to be satisfied?

178. Explain the application of mathematical recurrence relations in Computer Science.

179. Explain the concept of derangements with a suitable example.

180. Define the following and explain their applications:

	- Surjective functions
	    
	- Stirling numbers of the second kind
	    
	- Vertex Cover Problem
	    

