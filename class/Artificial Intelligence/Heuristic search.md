---
Class: "[[Artificial Intelligence]]"
---
---
## Index
- [[#Heuristic functions|Heuristic functions]]
	- [[#Heuristic functions#Properties|Properties]]
		- [[#Properties#Additional properties|Additional properties]]
	- [[#Heuristic functions#The eternal trade-off|The eternal trade-off]]
- [[#Greedy Best-First Search (GBFS)|Greedy Best-First Search (GBFS)]]
- [[#A*|A*]]
	- [[#A*#Variants|Variants]]
	- [[#A*#Provable performance? GBFS vs. A*|Provable performance? GBFS vs. A*]]
---
## Introduction
In the problem of finding a route from Saarbrucken to Bucharest, we can use various approaches. By using BFS would mean “look at all locations 10km distant from SB, look at all locations 20km distant from SB”, by using DFS “just keep choosing arbitrary roads, following through until you hit an ocean, then back up”.

Why don’t we try to use an algorithm that focuses on roads that go to the right direction? An algorithm of this kind is an **heuristic search**.

>[!tldr] Recall
>**Blind search** is a rigid procedure that uses the same expansion order no matter with problem it is applied to (no knowledge of the problem it is solving).

![[Pasted image 20261022193759.png|center|550]]

In the **heuristic search** the knowledge of expanding a state $s$ is given in the forma of a *heuristic function* $h(s)$, which estimates the cost of an optimal path from $s$ to the goal (search prefers to expand states $s$ with small $h(s)$). We could say that is a way of giving the computer knowledge about the problem it is solving, thereby reducing the number of stupid search steps.

>[!warning] Exhaustive search vs. sparse search
>- *exhaustive search* → systematically consider all possibilities; gives guarantees, but often difficult to find deep solutions (long plans)
>- *sparse search strategies* → disconsider some possibilities (at least initially); can go deep quickly, main categories are local search and Monte-Carlo tree search
>
>>[!info] Tree search vs. graph search
>>For the exhaustive search strategies, we consider graph search algorithms exclusively (i.e. we use duplicate elimination)
>>
>>There are also tree search versions of these algorithms. These are easier to understand, but aren’t used in practice (the search is memory-intensive anyway).

---
## Heuristic functions

>[!info] **Definition** (heuristic function)
>Let $\Theta=(S,A,c,T,I,S^{G})$ be a state space. A **heuristic function** for $\Theta$ is a function $h:S\to \mathbb{R}^{+}_{0}\cup \{\infty\}$ (we use $\infty$ for the cases where the goal states are not reachable from the current state).
>
>Its value $h(s)$ for a state $s$ is referred to as the state’s *heuristic value* or *$h$ value*. It’s an estimation of the cost of the path from $s\in S$ to $s'\in S^{G}$.

>[!info] **Definition** (remaning cost, $h^{*}$)
>Let $\Theta=(S,A,c,T,I,S^{G})$ be a state space. The **remaining cost** of $s \in S$ is the cost of an optimal plan for $s$, or $\infty$ if there exist no plan for $s$. The *perfect heuristic* for $\Theta$, written $h^{*}$, assigns every $s\in S$ its remaining cost as the heuristic value.
>
>It’s the exact cost of the path from $s\in S$ to $s'\in S^{G}$.

Heuristic functions $h$ estimate remaining cost $h^{*}$.

>[!note]
>The value of $h$ depends only on the state $s$, not on the search node (i.e., the path we took to reach $s$). I’ll sometimes abuse notation writing “$h(n)$” instead of “$h(n.State)$”.

### Properties

>[!info] **Definition** (Safe/Goal-Aware/Admissible/Consistent)
>Let $\Theta=(S,A,c,T,I,S^{G})$ be a state space and let $h$ be a heuristic for $\Theta$.
>
>The heuristic is called:
>- **safe** → if $\forall s\in S$, $h(s)=\infty$ implies $h^{*}(s)=\infty$ (it’s possible to safely prune useless states).
>- **goal-aware** → if $h(s)=0$ for all goal states $s\in S^{G}$
>- **admissible** → if $\forall s \in S,\,\,h(s)\leq h^{*}(s)$
>- **consistent** → if for all transitions $s\overset{a}{\to}s'$, $h(s)\leq h(s')+c(a)$
>
>>[!note] Clarification
>>The intuition for consistency if that no matter which action is performed, the difference between $h(s)$ (original state) and $h(s')$ can’t be more than the actual cost of the action $c(a)$ (upon taking a step with cost $c(a)$, its estimate does not decrease by more than $c(a)$).
>>
>>![[Pasted image 20261023165936.png|350]]

>[!info] **Proposition**
>1. If $h$ is admissible, then $h$ is goal-aware
>2. If $h$ is admissible, then $h$ is safe
>3. If $h$ is consistent and goal-aware, then $h$ is admissible
>
>>[!done] Proof
>>We need to show that $h(s)\leq h^{*}(s)$ for all $s$. For states $s$ where $h^{*}(s)=\infty$, this is trivial. For all other states, we show the claim by induction over the length of the cheapest path to a goal state.
>>
>>- base case ($s$ is a goal state) → $h(s)=0$ by goal awareness, so $h(s)\leq h^{*}=0$ as desired
>>- step case → assume the claim holds for all states $s'$ with a cheapest goal path of length $n$. Say $s$ has a cheapest goal path of length $n+1$, the first transition of which is $\overset{a}{s\to s'}$. By consistency, we have *(a)* $h(s)\leq h(s')+c(a)$. By construction, $s'$ has a cheapest goal path of length $n$ and thus, by induction hypothesis, *(b)* $h(s')\leq h^{*}(s')$. As $\overset{a}{s\to s'}$ starts a cheapest goal path, we furthermore have *(c)* $h^{*}(s)=h^{*}(s')+c(a)$. Inserting (b) into (a), we get $h(s)\leq h^{*}(s')+c(a)$. Inserting (c) into the latter, we get $h(s)\leq h^{*}(s)$ as desired. $\blacksquare$

>[!example]
>>[!question] Is $h=\text{straight line distance}$ safe/goal-aware/admissible/consistent?
>>All yes. Easy for goal-aware. Consistency: if you drive $100$km, then straight line distance can’t decrease by more than $100$km. Rest follows.
>
>>[!question] Is $h=\text{Manhattan distance in the 15-puzzle}$ safe/goal-aware/admissible/consistent?
>>All yes. Easy for goal-aware. Consistency: moving a tile can’t decrease $h$ by more than $1$. Rest follows.
>
>In practice, most heuristics are safe and goal-aware, and admissible heuristics are typically consistent.

#### Additional properties

>[!info] **Definition** (Domination)
>Let $\Theta=(S,A,c,T,I,S^{G})$ be a state space, and let $h$ and $h'$ be admissible heuristics for $\Theta$. We say that $h'$ **dominates** $h$ if $h\leq h'$ (i.e., $\forall s\in S$, $h(s)\leq h'(s)$).
>
>$h^{*}$ dominates every other admissible heuristic.
>
>>[!note] $h'$ dominates $h$ = “$h'$ provides a lower bound at least as good as $h$”
>
>>[!example] 15-Puzzle
>>- $h'$ = Manhattan Distance
>>- $h$ = misplaced tiles
>>
>>Each misplaced tiles accounts for at lest $1$ (typically more) in $h'$.

>[!info] **Definition** (Additivity)
>Let $\Theta=(S,A,c,T,I,S^{G})$ be a state space, and let $h_{1},\dots,h_{n}$ are **additive** if $h_{1}+\dots+h_{n}$ is admissible (i.e., $\forall s\in S$ we have $h_{1}(s)+\dots+h_{n}(s)\leq h^{*}(s)$).
>
>>[!note] An ensemble of heuristics is additive if its sum is admissible.
>
>>[!example] 15-Puzzle
>>$h_{1}$ considers only tiles $1\dots_{7}$, and $h_{2}$ considers only tiles $8\dots 15$. The two estimates are then “independent” (so additive).

### The eternal trade-off
In principle, the “estimation of the remaining cost” is an arbitrary function, in practice we want it to be **accurate** (a constant function $h(x)=0$ is not informative), i.e., close to the actual remaining cost.

We also want it to be **fast** (i.e. a small overhead for computing $h$).

Because this two properties clash (to be accurate we can’t be fast, and to be fast we can’t be accurate), we need to *trade off the accuracy of $h$* against the overhead for computing $h(s)$ on every search state $s$.

To achieve this goal, given a problem $\Pi$, a heuristic function $h$ for $\Pi$ can be obtained as goal distance within a *relaxed* (simplified) problem $\Pi'$.

>[!example]- $\Pi$: find a route from Saarbrucken to Edinburgh
>![[Pasted image 20261022201451.png|400]]
>
>Relaxed problem $\Pi'$ throw away the map
>![[Pasted image 20261022201538.png|400]]
>
>Heuristic function $h$: straight line distance
>![[Pasted image 20261022201611.png|400]]
>

>[!example]- $\Pi$: solve the 15-puzzle (1)
>![[Pasted image 20261022201700.png|500]]
>
>Relaxed problem $\Pi'$: don’t distinguish tiles 8-15
>![[Pasted image 20261022201736.png|500]]
>
>Heuristic function $h$: length of plan for reduced puzzle
>![[Pasted image 20261022201813.png|500]]

>[!example]- $\Pi$: solve the 15-puzzle (2)
>Relaxed problem $\Pi'$: allow to move each tile to any cell in a single move, regardless of the situation
>
> Heuristic function $h$: number of misplaced tiles (here 13)

>[!example]- $\Pi$: solve the 15-puzzle (3. Manhattan distance) 
>Relaxed Problem $\Pi'$: allow to move each tile to any neighbor cell, regardless of the situation.
>Heuristic function $h$: Manhattan distance (here 36)
>
>The **Manhattan distance** between two points is the sum of the absolute differences of their coordinates, i.e. the distance travelled when moving only horizontally and vertically (as along the streets of a grid, without diagonal moves). For the 15-puzzle is the sum, over all tiles (excluding the blank), of the Manhattan distance between the tile’s current position and its goal position. It is the exact solution cost of the relaxed problem in which every tile can move independently to any adjacent cell, and it is therefore admissible.

>[!bug] Heuristic function pitfalls: path planning
>In the problem of path planning the situation is not as easy as in the previous examples.
>
>![[Pasted image 20261023125438.png]]
>
>In this picture we can observe $h^{*}$ (the actual remaining cost from each cell, taking obstacles into account). So that $h^{*}(I)=24$.
>
>Let’s now try to apply the Manhattan Distance to the previous example
>
>![[Pasted image 20261023125814.png]]
>
>In this case the topology is quite easy, so the Manhattan Distance is quite informative (few obstacles so the $h$ values are close to $h^{*}$ values). Even tho, if we reach $(3,8)$ with $h(2,8)=10$ and instead of trying to go down towards the goal, we go right the path is going to be much longer despite the numbers are getting smaller.
>
>![[Pasted image 20261023130256.png]]
>
>In this case, the topology seems more difficult because there are obstacles that forces you to take longer paths. The formula for $h$ is the same, but right now many cells have an $h$ value much lower than $h^{*}$ because the right path is another one.
>
>The Manhattan Distance ignores the obstacles, so its quality depends on the topology of the problem. With appropriately chosen walls, the research is drawn towards cells that seems closer to the goal but are dead eends.

---
## Greedy Best-First Search (GBFS)

>[!important] Pseudocode
>$$
>\begin{array}{l}
>\textbf{function } \textit{GreedyBestFirstSearch}(\textit{problem}) \textbf{ returns } \text{a plan, or unsolvable} \\
>\quad \textit{node} \leftarrow \text{a node } n \text{ with } n.\textit{state} = \textit{problem.InitialState} \\
>\quad \textit{open} \leftarrow \text{a priority queue ordered by } \text{ascending } h\text{, only element } n \\
>\quad \textit{closed} \leftarrow \text{empty set of states} \\
>\quad \textbf{loop do} \\
>\qquad \textbf{if } \textit{Empty?(open)} \textbf{ then return } \text{unsolvable} \\
>\qquad n \leftarrow \textit{Pop(open)} \\
>\qquad \textbf{if } \textit{problem.GoalTest}(n.\textit{State}) \textbf{ then return } \textit{Plan}(n) \\
>\qquad \textit{closed} \leftarrow \textit{closed} \cup n.\text{State} \\
>\qquad \textbf{for each } \textit{action } a \textbf{ in } \textit{problem.Actions}(n.\textit{State}) \textbf{ do} \\
>\qquad\quad n' \leftarrow \textit{ChildNode}(\textit{problem}, n, a) \\
>\qquad\quad \textbf{if } n'.\text{State} \notin \textit{closed} \cup \text{States}(\textit{open}) \textbf{ then } \textit{Insert}(n', h(n'), \textit{open})
>\end{array}
>$$

In this case we have an open list ordered by ascending $h$, and the duplicates are checked at successor generation, against both the open list and the closed list.

Furthermore by construction in this algorithm, once a **goal state is added** to the open list it gets **immediately returned** because it’s the one with lower $h$ value ($=0$ if goal-aware), and if a state is already in `open` and is reached again with a lower $h$ value, the new node is discarded instead of replacing the old one, even though `open` is ordered by ascending $h$ and that state should gain priority.

>[!example] Route from Arad to Bucharest
>![[Pasted image 20261028152912.png]]
>
>In this map there are represented the cities with the actual distances between them. The heuristic in the following picture is the straight line distance between the city and Bucharest.
>
>![[Pasted image 20261028153809.png]]
>
>So the found path is:
>$$\text{Arad}\to \text{Sibiu}\to \text{Fagaras} \to \text{Bucharest}$$
>even if the optimal plan would be:
>$$\text{Arad}\to \text{Sibiu}\to \text{Rimnicu Vilcea}\to \text{Pitesti}\to \text{Bucharest}$$

>[!info] Guarantees
>- **completeness** → yes, thanks to duplicate elimination and our assumption that the state space is finite.
>- **optimality** → no ($h$ might lead us to Bucharest via Paris)
>
>>[!question] Would it be optimal if $h=h^{*}$?
>>GBFS ranks nodes by remaining cost only and ignores g (the cost already paid). A state can have a very low h\* but be reached through a very expensive action.
>>
>>Example (clean the pavement, the car is too expensive to pay off):
>>
>>| Plan | Buy | Clean | Total |
>>|---|---|---|---|
>>| Broom | 5 | 10 | **15** (optimal) |
>>| Sweeper car | 100 | 1 | 101 |
>>
>>- $h^*(\text{after broom}) = 10$, $h^*(\text{after car}) = 1$
>>- `open` is ordered by ascending $h$, so GBFS picks the car state and returns a plan of cost 101 instead of 15.
>>  
>>![[Pasted image 20261210172358.png|300]]

---
## A*

>[!important] Pseudocode
>$$
>\begin{array}{l}
>\textbf{function } \text{A}^*(\textit{problem}) \textbf{ returns } \text{a plan, or unsolvable} \\
>\quad \textit{node} \leftarrow \text{a node } n \text{ with } n.\textit{State} = \textit{problem.InitialState} \\
>\quad \textit{open} \leftarrow \text{a priority queue ordered by } \textcolor{red}{\text{ascending } g + h}\text{, only element } n \\
>\quad \textit{closed} \leftarrow \text{empty set of states} \\
>\quad \textbf{loop do} \\
>\qquad \textbf{if } \textit{Empty?(open)} \textbf{ then return } \text{unsolvable} \\
>\qquad n \leftarrow \textit{Pop(open)} \\
>\qquad \textbf{if } \textit{problem.GoalTest}(n.\textit{State}) \textbf{ then return } \textit{Plan}(n) \\
>\qquad \textit{closed} \leftarrow \textit{closed} \cup n.\text{State} \\
>\qquad \textbf{for each } \textit{action } a \textbf{ in } \textit{problem.Actions}(n.\textit{State}) \textbf{ do} \\
>\qquad\quad n' \leftarrow \textit{ChildNode}(\textit{problem}, n, a) \\
>\qquad\quad \textbf{if } \textcolor{red}{n'.\text{State} \notin \textit{closed} \cup \text{States}(\textit{open})} \textbf{ then} \\
>\qquad\qquad \textit{Insert}(n', \textcolor{red}{g(n') + h(n')}, \textit{open}) \\
>\qquad\quad \textbf{else if } \text{ex. } \textcolor{red}{n'' \in \textit{open} \text{ s.t. } n''.\text{State} = n'.\text{State} \text{ and } g(n') < g(n'')} \textbf{ then} \\
>\qquad\qquad \textcolor{red}{\text{replace } n'' \text{ in } \textit{open} \text{ with } n'}
>\end{array}
>$$

In this case we have an open list ordered by ascending $g+h$, and the duplicates are handled exactly as in uniform-cost search (nodes are replaced if a new cheaper path is found).

>[!example] Route from Arad to Bucharest
>![[Pasted image 20261028152912.png]]
>
>In this map there are represented the cities with the actual distances between them. The heuristic in the following picture is the straight line distance between the city and Bucharest. Compared to the example for GBFS we also count $g$
>
>![[Pasted image 20261028155946.png]]
>
>So the found path is:
>$$\text{Arad}\to \text{Sibiu}\to \text{Rimnicu}\to \text{Pitesti}\to \text{Bucharest}$$
>which is the optimal plan.

>[!into] **Theorem** (Optimality of $A^{*}$)
>Let $\Theta$ be a state space, and let $h$ be a heuristic function for $\Theta$. If $h$ is consistent and goal-aware, then the plan returned by $A^{*}$ (if any) is optimal
>
>>[!done] Proof
>>The idea to prove that $A^{*}$ is optimal is via a correspondence (reduction) to uniform-cost search.
>>
>>**Step 1 → Capture the heuristic function in terms of action costs**
>>
>>>[!info] **Definition** ($h$-weighted state space)
>>>Let $\Theta=(S,A,c,T,I,S^{G})$ be a state space, and let $h$ be a consistent and goal-aware heuristic function for $\Theta$. We define **$h$-weighted state space** as $\Theta^{h}=(S,A^{h},c^{h},T^{h},I,S^{G})$ where:
>>>- $A^{h}:=\{a[s,s']\mid a\in A,s\in S,s'\in S, (s,a,s')\in T\}$
>>>- $c^{h}:A^{h}\to \mathbb{R}^{+}_{0}$ is defined by $c^{h}(a[s,s']):=c(a)-[h(s)-h(s')]$
>>>- $T^{h}=\{(s,a[s,s'],s')\mid(s,a,s')\in T\}$
>>
>>>[!info] **Lemma**
>>>$c^{h}$ is a valid ($\geq 0$) cost function, $c(a)-[h(s)-h{s'}]\geq 0$
>>>
>>>>[!done] Proof
>>>>By consistency, $h(s)-h(s')\leq c(a)$. This implies the claim.
>>
>>>[!example] Finding a route from SB to Bucharest
>>>- states → $P$ (Paris), $SB$, $DD$ (Dresden), $B$ (Bucharest)
>>>- actions → $c(SB\to P)=400$, $c(SB\to DD)=650$, $c(DD\to B)=1500$
>>>- heuristic (straight line distance) → $h(P)=1900$, $h(SB)=1600$, $h(DD)=1200$
>>>
>>>$\Theta$ and $\Theta^{h}$:
>>>![[Pasted image 20261028170132.png]]
>>
>>**Step 2: Identify the correspondence**
>>>[!info] **Lemma** (A)
>>>$\Theta$ and $\Theta^{h}$ have the same optimal plans
>>>
>>>>[!done] Proof
>>>>Let $I=\overset{a_{1}}{s_{0}\to s_{1}},\dots,\overset{a_{n}}{s_{n-1}\to s_{n}}$ be a plan in $\Theta$, $s_{n}\in S^{G}$.
>>>>
>>>>The cost of the same plan in $\Theta^{h}$ is:
>>>>$$
>>>>\begin{align}
>>>>&[-h(s_{0})+c(a_{1})+\cancel{h(s_{1})}]+[\cancel{-h(s_{1})}+c(a_{2})+\cancel{h(s_{2})}]+ \\
>>>>&+\dots+[\cancel{-h(s_{n-1})}+c(a_{n})+h(s_{n})]= \\
>>>>&=\sum^{n}_{i=1}c(a_{i})-h(I)+h(s_{n})=\sum^{n}_{i=1}c(a_{i})-h(I)+0
>>>>\end{align}
>>>>$$
>>>>
>>>>Thus the cost of plans in $\Theta^{h}$ are those of $\Theta$, minus a constant. The claim follows. $\blacksquare$
>>
>>>[!info] **Lemma** (B)
>>>The search space of $A^{*}$ on $\Theta$ is isomorphic to that of uniform-cost search on $\Theta^{h}$
>>>
>>>>[!done] Proof
>>>>Let $I=\overset{a_{1}}{s_{0}\to s_{1}},\dots,\overset{a_{n}}{s_{n-1}\to s_{n}}$ be any path in $\Theta$.
>>>>
>>>>The $g+h$ value, used by $A^{*}$, is $\sum^{n}_{i=1}c(a_{i})+h(s_{n})$ ($s_{n}$ is not necessary in $S^{G}$).
>>>>
>>>>The $g$ value in $\Theta^{h}$, used in uniform-cost search on $\Theta^{h}$, is $\sum^{n}_{i=1}c(a_{i})-h(I)+h(s_{n})$ (same computations used in Lemma (A)).
>>>>
>>>>The difference $-h(I)$ is constant, so the ordering of the open list is the same.
>>
>>The full picture is that (B) states that $A^*$ on $\Theta$ behaves like UCS on $\Theta^h$, while (A) states that the optimal plans for $\Theta^h$ are also optimal in $\Theta$.
>>
>>>[!example] Finding a route from SB to Bucharest (continue)
>>>$A^{*}$ on $\Theta$ (left) and uniform-cost search on $\Theta^{h}$ (right)
>>>![[Pasted image 20261028173357.png]]
>>>
>>>The difference of the costs between the two sides remain always the same.
>>
>>**Step 3: Put the pieces together**
>>
>>Denote by $\Theta$ the state space of $\Pi$. Let $\overrightarrow{s}(A^{*},\Theta)$ be the plan returned by $A^{*}$ run on $\Theta$. Denote by $\overrightarrow{S}(UCS,\Theta^{h})$ the set of plan that could in principle be returned by uniform-cost search run on $\Theta^{h}$.
>>
>>By Lemma (B), $\overrightarrow{s}(A^{*}, \Theta)\in \overrightarrow{S}(UCS,\Theta^{h})$ (with an appropriate tie-breaking between nodes with identical $g$ value, uniform cost search will return $\overrightarrow{s}(A^{*}, \Theta)$).
>>
>>By optimality of uniform-cost search, every element of $\overrightarrow{S}(UCS,\Theta^{h})$ is an optimal plan for $\Theta^{h}$. Thus $\overrightarrow{s}(A^{*}, \Theta A)$ is an optimal plan for $\Theta^{h}$.
>>
>>Finally, with Lemma (A), this implies that $\overrightarrow{s}(A^{*}, \Theta)$ is an optimal plan for $\Theta$, which is what we needed to prove.
>>$\begin{flalign}&& \blacksquare\end{flalign}$

### Variants
Our variant of $A^{*}$ does duplicate elimination but not **re-opening**. Re-opening consists of checking, when generating a node $n$ containing state $s$ that is already in the closed list, whether the new path to $s$ is cheaper. If so, remove $s$ from the closed list and insert $n$ into the open list.

However with a consistent heuristic, this cannot happen so we don’t need re-opening to achieve optimality. Given an admissible but inconsistent $h$, if we either don’t use elimination at all, or use duplicate elimination with re-opening, then $A^{*}$ is optimal as well. Hence the well-known statement **“$A^{*}$ is optimal if $h$ is admissible”**

>[!warning]
>For our variant, being admissible is not enough for optimality. We need consistency.

### Provable performance? GBFS vs. A*
GBFS and $A^{*}$ share one weakness, but their characteristic failure modes are opposite.
- **shared** → both are guided by $h$, so a flat heuristic gives no guidance. With 0-cost actions $h^*$ is flat and both degrade to blind search.
- **ideal case $h = h^*$** → GBFS needs no extra condition, $A^{*}$ does.

|                       | GBFS                                                                    | A\*                                                                       |
| --------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Goal                  | just *reach* a goal                                                     | *prove* the plan is optimal                                               |
| With $h=h^*$, $c > 0$ | every $h$-decreasing step lies on an optimal path ⇒ any tie-break works | all nodes on optimal paths have $f = C^*$ ⇒ a plateau of equal candidates |
| Linear?               | yes                                                                     | only with tie-breaking by smaller $h$                                     |

GBFS's linearity is paid for with a possibly terrible plan; $A^{*}$’s extra work is the price of optimality, not a defect.

However if $h$ is “almost perfect” (i.e., $h^{*}(n)-h(n)\leq k$ for a constant $k$)
- GBFS ignores $g$, so a **local minimum** traps it: the dead-end street looks close to the goal, and it must fill the whole thing before escaping.
- A\* must expand every node with $f < C^*$. On an easy topology this is pure overhead (it searches the "upper right corner" GBFS skips).
- With a **bad heuristic**, $g$ becomes an advantage: as A\* goes deeper into the dead end, $g$ grows and $f$ worsens, so the dead end stops looking attractive. GBFS has no such brake.

**Rule of thumb:** good heuristic ⇒ GBFS tends to be faster; very bad heuristic ⇒ $g + h$ guides better and A\* wins.

>[!example] $A^{*}$ ($g+h$), “difficult topology”
>![[Pasted image 20261028192427.png]]

