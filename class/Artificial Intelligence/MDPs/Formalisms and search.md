---
Class: "[[Artificial Intelligence]]"
Sem: WiSe 26/27
---
---
## Index
- [[#Introduction|Introduction]]
	- [[#Introduction#A Markov decision process|A Markov decision process]]
	- [[#Introduction#MDPs, more generally|MDPs, more generally]]
- [[#Discounted-reward MDPs (dMDPs)|Discounted-reward MDPs (dMDPs)]]
	- [[#Discounted-reward MDPs (dMDPs)#Action policies in dMDPs|Action policies in dMDPs]]
	- [[#Discounted-reward MDPs (dMDPs)#What's the objective?|What's the objective?]]
	- [[#Discounted-reward MDPs (dMDPs)#The policy-value function|The policy-value function]]
	- [[#Discounted-reward MDPs (dMDPs)#Optimal value function and optimal policy|Optimal value function and optimal policy]]
- [[#Value iteration (VI)|Value iteration (VI)]]
	- [[#Value iteration (VI)#The Bellman equation|The Bellman equation]]
		- [[#The Bellman equation#Uses of the Bellman equation|Uses of the Bellman equation]]
	- [[#Value iteration (VI)#The algorithm|The algorithm]]
	- [[#Value iteration (VI)#VI in the grid example|VI in the grid example]]
	- [[#Value iteration (VI)#Value iteration: discussion|Value iteration: discussion]]
- [[#Stochastic shortest path problems (SSPs)|Stochastic shortest path problems (SSPs)]]
	- [[#Stochastic shortest path problems (SSPs)#The policy-value function|The policy-value function]]
	- [[#Stochastic shortest path problems (SSPs)#Discussion|Discussion]]
	- [[#Stochastic shortest path problems (SSPs)#Value iteration in a smaller grid example|Value iteration in a smaller grid example]]
- [[#Heuristic search: LAO\*|Heuristic search: LAO\*]]
	- [[#Heuristic search: LAO\*#Before we begin|Before we begin]]
	- [[#Heuristic search: LAO\*#Heuristic functions in SSPs|Heuristic functions in SSPs]]
	- [[#Heuristic search: LAO\*#LAO\* overview|LAO\* overview]]
	- [[#Heuristic search: LAO\*#LAO\* concepts, precisely|LAO\* concepts, precisely]]
	- [[#Heuristic search: LAO\*#LAO\*|LAO\*]]
	- [[#Heuristic search: LAO\*#LAO\* properties|LAO\* properties]]
- [[#MCTS for SSPs|MCTS for SSPs]]
	- [[#MCTS for SSPs#Before we begin|Before we begin]]
	- [[#MCTS for SSPs#Reminder: MCTS|Reminder: MCTS]]
	- [[#MCTS for SSPs#What changes for SSPs|What changes for SSPs]]
	- [[#MCTS for SSPs#TreePolicy and Expand|TreePolicy and Expand]]
	- [[#MCTS for SSPs#RollOut and UpdatePath|RollOut and UpdatePath]]
---
## Introduction

| Environment class                       | Deterministic vs. stochastic | Single-agent vs. multi-agent |
| --------------------------------------- | ---------------------------- | ---------------------------- |
| Classical planning                      | deterministic                | single-agent                 |
| **Markov decision processes (MDPs)**    | **stochastic**               | **single-agent**             |
| Games (2-player, turn-taking, zero-sum) | deterministic                | multi-agent                  |

So MDPs keep a single agent, as in classical planning, but drop determinism: the outcome of an action is no longer certain.

### A Markov decision process
**Problem: racetrack game**

![[Pasted image 20261208214338.png|522]]

- starting from an **initial state** … (green line)
- … apply **actions** … (accelerate/decelerate)
- … under **noise** … (the road is slippery, actions may have no effect)
- … to receive **rewards** or reach a **goal** (red line)

The difference from classical planning is the noise: the same action in the same state can lead to different outcomes, each with some probability.

### MDPs, more generally
**Issues**:
- **what is a "plan" now?** → an **action policy**: we must specify a reaction to all possible things that may happen. A fixed sequence of actions is not enough, because we don't know in advance which state we will end up in
- **policy executions do not have a predefined end** (they are infinite), differently from classical plans ⇒ accumulated rewards or costs may **diverge**
- **there are more possible objectives**, including goal probability maximization, computing bounds on certain probabilities, etc.
- the literature contains many classes of MDPs and associated optimization objectives, and conditions that need to hold for those to make sense

>[!question] So what do we do here?
>We consider two classes of MDPs:
>- **discounted-reward MDPs (dMDPs)** → assume a discount factor $\gamma \in (0, 1)$ that prevents cumulative rewards from diverging
>- **stochastic shortest path problems (SSPs)** → the objective is to minimize the expected cost-to-goal (the most direct extension of classical planning)

>[!info]
>Action policies were already used in [[Sparse search|MCTS]] (sparse search) and in [[Learning|learning]] (chapter 13). There they were a form of search guidance or something to learn; here they are the **solution** itself, because in a stochastic environment a plan must say what to do in every state that may be reached.

---
## Discounted-reward MDPs (dMDPs)

>[!info] **Definition** (dMDP)
>A **discounted-reward Markov decision process (dMDP)** is a tuple $\Theta = (S, A, T, I, R, \gamma)$ where:
>- $S$ is a finite set of **states**. We denote by $\mathcal{D}(S)$ the set of probability distributions over $S$
>- $A$ is a finite set of **actions**. We denote by $A(s)$ the set of actions applicable to $s$; we require that $A(s) \neq \varnothing$ for all $s$. We denote by $\mathcal{D}(A)$ the set of probability distributions over $A$
>- $T : S \times A \rightharpoonup \mathcal{D}(S)$ is the **transition function**, a partial function mapping $(s, a)$ where $a \in A(s)$ to a **probability distribution over the possible outcome states**. We write $T(s, a, s')$ for $T(s, a)(s')$
>- $I$ is the **initial state**
>- $R : S \mapsto \mathbb{R}$ is the **reward function**
>- $\gamma \in (0, 1)$ is the **discount factor**

dMDPs are like state spaces in classical planning, but with:
- **probabilistic transitions** → applying $a$ in $23$ does not lead to one state, but to each $s'$ with probability $T(s, a, s')$
- **rewards instead of a goal** → each state gives a reward $R(s)$, and we want to collect as much as possible
- **a discount factor** $\gamma$ → rewards obtained later count less (to make them converge, otherwise when the action start looping in the final state, as $A(s)\neq \varnothing$, it would diverge)

>[!warning]
>Despite $\gamma \in (0, 1)$, the slides use $\gamma = 1$ for some simple example illustrations.

### Action policies in dMDPs

>[!info] **Definition** (Action policy)
>Let $\Theta = (S, A, T, I, R, \gamma)$ be a dMDP. An **action policy**, short **policy**, for $\Theta$ is a **partial** function $\pi : S \rightharpoonup A$, where $\pi(s) \in A(s)$ for every $s \in dom(\pi)$ ($dom(f)$ being the domain of function $f$).
>
>A **stochastic (action) policy** for $\Theta$ is a partial function $\hat{\pi} : S \rightharpoonup \mathcal{D}(A)$ where, for every $s \in dom(\pi)$, $\sum_{a \in A(s)} \hat{\pi}(s, a) = 1$ (denoting $\hat{\pi}(s)(a)$ as $\hat{\pi}(s, a)$).

- solutions to all classes of MDPs considered here are **non-stochastic** policies $\pi$. Stochastic policies $\hat{\pi}$ are considered only as a form of search guidance (as in MCTS)
- partial functions are permitted here, differently from [[Learning|classical planning]] (chap 13), because for MDPs a policy is the solution to a **single task**, rather than a generalizing solution. For that purpose $\pi$ need only be **closed**

>[!info] **Definition** (Closed policy, envelope)
>Let $\Theta$ be a dMDP, and $\pi$ a policy for $\Theta$. The states reachable in $\Theta$ from $s \in S$ under $\pi$ are denoted $S|_\pi(s)$. $\pi$ is **closed in $s$** if $dom(\pi) \supseteq S|_\pi(s)$.
>
>For such $\pi$, the **policy envelope** $\Theta|_\pi(s)$ is the sub-dMDP of $\Theta$ restricted to $S|_\pi(s)$ and the actions taken by $\pi$.

- **policy envelope** → the sub-space within which policy executions will move
- **solution for $\Theta$** → a policy closed in $I$ (acyclic plans in classical planning are a special case)

>[!note] Capiamo
>![[bangdesk.gif]]
>Una policy non deve dire cosa fare in **ogni** stato, ma solo in quelli in cui si può davvero finire seguendola. Partendo da $s$ e applicando $\pi$, le transizioni probabilistiche possono portare in vari stati: l'insieme di tutti quelli raggiungibili è $S|_\pi(s)$.
>
>Se $\pi$ è definita su tutti questi stati, è **closed**: qualunque cosa succeda, la policy sa sempre cosa fare. Gli stati irraggiungibili si possono ignorare.
>
>>[!example]- Closed policy
>>Siamo in A e la policy sceglie un'azione. Per via del rumore, quell'azione porta in B l'80% delle volte e in C il 20%. Da A si può quindi finire in B oppure in C, ma mai in D. Gli stati raggiungibili sono:
>>
>>$$S|_\pi(A) = \{A, B, C\}$$
>>
>>Adesso vediamo tre policy diverse.
>>
>>**Policy 1: definita su A, B, C (non su D).**  
>>$dom(\pi) = \{A, B, C\}$, che contiene $\{A, B, C\}$ → **closed in A\**. Comunque vada, la policy sa sempre cosa fare. Che non sia definita su D non importa, perché in D non ci si arriva.
>>
>>**Policy 2: definita solo su A e B.**  
>>$dom(\pi) = \{A, B\}$, che **non** contiene C → **non closed in A\**. Il 20% delle volte finisci in C e la policy non ti dice cosa fare. L'esecuzione si blocca, e il valore $V^\pi(A)$ non si può calcolare.
>>
>>**Policy 3: definita solo su A e B, in un mondo senza rumore** (l'azione porta sempre in B).  
>>Ora $S|_\pi(A) = \{A, B\}$, perché C non è più raggiungibile. $dom(\pi) = \{A, B\}$ lo contiene → **closed in A\**.

>[!example] Racetrack as a dMDP
>![[Pasted image 20261208214338.png|522]]
>
>- $S$ → map position $(x, y)$ × discrete velocity $(dx, dy)$, plus $\top$ finish, $\bot$ crash, $\dashv$ terminated
>- $A$ → $\{N, S, E, W, -\}$ (change the velocity in that direction, or keep it), all applicable in every state
>- $T$ → new velocity $(dx', dy')$ with probability $0.8$, previous $(dx, dy)$ with probability $0.2$ (the road is slippery: the action may have no effect); new $(x, y)$, or $\top$ or $\bot$, accordingly; from $\top$ and $\bot$ to $\dashv$; no effect in $\dashv$
>- $I$ → any position on the start line
>- $R$ → e.g. $R(\top) = 100$, $R(\bot) = -1000$
>- $\gamma$ → e.g. $0.9$

>[!example] Illustrative example: moving on a grid
>![[Pasted image 20261209204447.png]]
>
>- a $2 \times 3$ grid. In the top-left cell the only action is "Terminate"; elsewhere the actions are the four moves
>- reward $1$ in the top-left cell, $0$ everywhere else
>- the "Terminate" action leads to a state $\dashv$ outside the grid, which has $R(\dashv) = 0$ and which is **absorbing** (no action changes that state)
>- moving into a wall also leads to $\dashv$
>- the slides vary $T$ (the probability of moves working as desired) and $\gamma$
>
>>[!info] Capiamo
>>![[bangdesk.gif]]
>>**A cosa serve $\dashv$?** In un dMDP le esecuzioni non finiscono mai: ogni stato ha almeno un'azione applicabile ($A(s) \neq \emptyset$) e la policy continua sempre a sceglierne una. Però in molti problemi c'è un momento in cui "è finita" (traguardo, schianto, obiettivo raggiunto). $\dashv$ serve a modellarlo:
>>- è **assorbente** → qualunque azione ti lascia lì
>>- ha **reward $0$** → l'esecuzione continua all'infinito, ma aggiunge solo zeri alla somma. In pratica il conto si chiude
>>
>>**Perché serve "Terminate" nella griglia.** Senza $\dashv$, l'agente potrebbe restare nella cella con reward $1$ e incassarla a ogni passo: con $\gamma = 0.5$ il valore sarebbe $1 + 0.5 + 0.25 + \dots = 2$. Con "Terminate" la reward $1$ si prende **una volta solA\**, poi si va in $\dashv$: l'obiettivo è arrivarci, non restarci.
>>
>>**Perché anche i muri portano in $\dashv$.** È una scelta di modellazione: sbattere contro un muro fa finire l'esecuzione e perdere tutte le reward future. Per questo, nel caso stocastico, i valori scendono: ogni mossa ha una probabilità di finire contro un muro.
>>
>>Nel racetrack è lo stesso: $\top$ (traguardo, $100$) e $\bot$ (schianto, $-1000$) danno la loro reward e poi portano in $\dashv$.
>>
>>Anche $\dashv$ è raggiungibile, quindi una policy closed deve essere definita anche lì: basta un'azione qualsiasi, tanto non ha effetto.

### What's the objective?
How to evaluate a sequence of rewards $r_t, r_{t+1}, \dots$ obtained by following a policy?
- **immediate reward** at time $t$: $r_t$ → obviously inadequate (it ignores everything that comes after)
- **cumulative reward** at time $t$:
$$r_t + r_{t+1} + r_{t+2} + \dots = \sum_{i=0}^{\infty} r_{t+i} = \sum_{i \geq 0} r_{t+i}$$
→ diverges if a cycle in the policy envelope yields positive reward
- **cumulative finite-horizon reward** at time $t$:
$$r_t + r_{t+1} + \dots + r_{t+N} = \sum_{i=0}^{N} r_{t+i}$$
→ reward beyond $N$ steps is ignored
- **cumulative discounted reward** at time $t$ → **used in dMDPs**:
$$r_t + \gamma r_{t+1} + \gamma^2 r_{t+2} + \dots = \sum_{i \geq 0} \gamma^i r_{t+i}$$
→ guarantees convergence (the sum is always finite). The importance of events decreases exponentially over time

>[!info] Why the discounted sum is finite
>If all rewards satisfy $|r| \leq R_{max}$, then $\sum_{i \geq 0} \gamma^i |r_{t+i}| \leq R_{max} \sum_{i \geq 0} \gamma^i = \dfrac{R_{max}}{1 - \gamma}$, which is finite because $\gamma < 1$ (geometric series).

>[!example] Objectives in the grid example
>![[Pasted image 20261209204901.png|300]]
>
>Following the policy from the bottom-left cell: right, up, up, left, then terminate. The rewards are $r_t = r_{t+1} = r_{t+2} = r_{t+3} = 0$ and $r_{t+4} = 1$ (top-left cell), then $0$ forever.
>- immediate reward → $r_t = 0$
>- cumulative reward → $0 + 0 + 0 + 0 + 1 + 0 + \dots = 1$
>- cumulative finite-horizon reward → $0$ if $N < 4$, $1$ if $N \geq 4$
>- cumulative discounted reward with $\gamma = 0.5$ → $0 + \gamma 0 + \gamma^2 0 + \gamma^3 0 + \gamma^4 1 + \gamma^5 0 + \dots = \dfrac{1}{16}$

### The policy-value function
With probabilistic transitions, the same policy from the same state can produce **different** state sequences, hence different sums of rewards. So the value of a state is the **expectation** over such sequences.

>[!info] **Definition** (Value of a state under a policy)
>Given a dMDP $(S, A, T, I, R, \gamma)$, $s \in S$, and a policy $\pi$ closed in $s$, the **value of $s$ under $\pi$** is
>$$V^{\pi}(s) = \mathbb{E}\left[r_t + \gamma r_{t+1} + \gamma^2 r_{t+2} + \dots\right] = \mathbb{E}\left[\sum_{i \geq 0} \gamma^i r_{t+i}\right]$$
>where $r_{t+i} = R(s_{t+i})$ given a state sequence $s_t, s_{t+1}, \dots$ induced by $\pi$ and $T$ starting from $s = s_t$, and the expectation is over these sequences.

If $\pi$ is not closed in $s$, then the value under $\pi$ is **undefined** (the execution may reach a state where $\pi$ says nothing).

>[!example] Policy-value functions in the grid example
>![[Pasted image 20261209205756.png]]
>
>- $p^{right}$ → probability that the moving direction changes "to the right": the intended direction is rotated by $90°$ clockwise
>- "Terminate" and moves into a wall (including unintended ones) lead to $\dashv$ with $R(\dashv) = 0$
>
>Policy $\pi$: bottom-left → right; bottom-right, middle-right, middle-left → up; top-right → left; top-left → terminate.
>
>| Cell | $V^\pi$, $\gamma = 0.5$, $p^{right} = 0$ | $V^\pi$, $\gamma = 1$, $p^{right} = 0.5$ |
>|---|---|---|
>| top-left | $1$ | $1$ |
>| top-right | $\frac{1}{2}$ | $\frac{1}{2}$ |
>| middle-left | $\frac{1}{2}$ | $\frac{5}{8}$ |
>| middle-right | $\frac{1}{4}$ | $\frac{1}{4}$ |
>| bottom-left | $\frac{1}{16}$ | $\frac{1}{16}$ |
>| bottom-right | $\frac{1}{8}$ | $\frac{1}{8}$ |
>
>>[!note] Capiamo: come si calcolano i valori
>>![[bangdesk.gif]]
>>Si parte dalla cella del goal e si va all'indietro. Il valore di una cella è la sua reward più $\gamma$ volte il valore atteso della cella in cui si finisce:
>>$$V^\pi(s) = R(s) + \gamma \sum_{s'} T(s, \pi(s), s')\, V^\pi(s')$$
>>
>>**Caso deterministico** ($\gamma = 0.5$, $p^{right} = 0$): ogni mossa va dove deve.
>>- top-left: $1 + \gamma \cdot V(\dashv) = 1 + 0 = 1$
>>- top-right (←): $0 + 0.5 \cdot 1 = \frac{1}{2}$
>>- middle-left (↑): $0 + 0.5 \cdot 1 = \frac{1}{2}$
>>- middle-right (↑): $0 + 0.5 \cdot \frac{1}{2} = \frac{1}{4}$
>>- bottom-right (↑): $0 + 0.5 \cdot \frac{1}{4} = \frac{1}{8}$
>>- bottom-left (→): $0 + 0.5 \cdot \frac{1}{8} = \frac{1}{16}$
>>
>>**Caso stocastico** ($\gamma = 1$, $p^{right} = 0.5$): metà delle volte la mossa va dove deve, metà ruota di $90°$ in senso orario. Se la rotazione porta contro un muro, si finisce in $\dashv$ (valore $0$).
>>- top-right (←, la rotazione dà ↑ = muro): $0.5 \cdot 1 + 0.5 \cdot 0 = \frac{1}{2}$
>>- middle-right (↑, la rotazione dà → = muro): $0.5 \cdot \frac{1}{2} = \frac{1}{4}$
>>- bottom-right (↑, rotazione → = muro): $0.5 \cdot \frac{1}{4} = \frac{1}{8}$
>>- middle-left (↑, la rotazione dà → = middle-right): $0.5 \cdot 1 + 0.5 \cdot \frac{1}{4} = \frac{5}{8}$
>>- bottom-left (→, la rotazione dà ↓ = muro): $0.5 \cdot \frac{1}{8} = \frac{1}{16}$
>>
>>Con $\gamma = 1$ non c'è sconto, ma i valori scendono lo stesso perché ogni mossa ha il $50\%$ di probabilità di finire in $\dashv$.

^fe30e0

### Optimal value function and optimal policy

>[!info] **Definition** ($V^*$)
>Given a dMDP $(S, A, T, I, R, \gamma)$, the **optimal value function** $V^*$ is defined as
>$$V^*(s) = \max_{\pi \text{ closed in } s} V^{\pi}(s)$$

>[!info] **Theorem** ($V^*$ is finite)
>Given a dMDP $(S, A, T, I, R, \gamma)$, for every $s \in S$ it holds that $V^*(s) \in \mathbb{R}$.
>
>This holds thanks to $\gamma < 1$, which prevents divergence.

>[!info] **Definition** (Optimal policy)
>Given a dMDP $\Theta = (S, A, T, I, R, \gamma)$, a policy $\pi$ for $\Theta$ is **optimal** if $V^{\pi} = V^*$. We sometimes denote $\pi^*$ to indicate that a policy is optimal.

---
## Value iteration (VI)
### The Bellman equation

>[!info] **Theorem** (The Bellman equation)
>Given a dMDP $(S, A, T, I, R, \gamma)$, for every $s \in S$ it holds that
>$$V^*(s) = R(s) + \max_{a \in A(s)} \gamma \sum_{s'} T(s, a, s')\, V^*(s')$$
>
>>[!tldr]
>>Optimal state value = immediate reward + best action's (discounted) expected successor state value.

It is the same computation as $V^\pi$, but instead of the action fixed by a policy we try **every** action and take the best one.

#### Uses of the Bellman equation
- **Bellman state update** → given a value function $V$, set
$$V(s) \leftarrow R(s) + \max_{a \in A(s)} \gamma \sum_{s'} T(s, a, s')\, V(s')$$
Such updates (starting from any $V$) **converge to $V^*$**

- **compute an optimal policy** → we have
$$\pi^*(s) = \arg\max_{a \in A(s)} \gamma \sum_{s'} T(s, a, s')\, V^*(s')$$
i.e. in each state choose the action that achieves the max

- **Bellman operator** → given a value function $V$, the function $\mathcal{B}V$ is defined by
$$\mathcal{B}V(s) = R(s) + \max_{a \in A(s)} \gamma \sum_{s'} T(s, a, s')\, V(s') \quad \text{for all } s$$
It applies the Bellman state update to **all states in parallel**

>[!info] Terminology
>- **Bellman equation** → the property that $V^*$ satisfies (the equation of the theorem). $V^*$ appears on both sides, so it describes $V^*$ but cannot be used directly to compute it
>$$V^*(s) = R(s) + \max_{a} \gamma \sum_{s'} T(s, a, s')\, V^*(s')$$
>- **Bellman backup** (in the slides: *Bellman state update*) → the same formula used as an **assignment**, to update the value of **one** state from a current estimate $V$
>$$V(s) \leftarrow R(s) + \max_{a} \gamma \sum_{s'} T(s, a, s')\, V(s')$$
>- **Bellman operator** $\mathcal{B}$ → the Bellman backup applied to **all** states in parallel: $V' \leftarrow \mathcal{B}V$. This is what value iteration iterates
>
>Heuristic search (LAO*) uses Bellman backups only on **selected** states (asynchronous VI), instead of the full operator on all states.

>[!info] Capiamo
>![[bangdesk.gif]]
>La Bellman equation non si può risolvere direttamente: $V^*$ compare **da entrambi i lati** (per calcolare $V^*(s)$ servono i $V^*(s')$, che dipendono da altri $V^*$).
>
>L'idea è partire da una stima qualsiasi, metterla a destra dell'equazione e calcolare una stima migliore, poi ripetere. Dopo $k$ iterazioni, $V$ contiene il miglior valore ottenibile guardando $k$ passi avanti: ogni iterazione propaga l'informazione sulle reward di un passo in più all'indietro.

### The algorithm
**Iterate the Bellman operator**:

>[!important] Pseudocode
>$$
>\begin{array}{l}
>\textbf{function } {\color{yellow}\mathit{ValueIteration}}(\mathit{dMDP}, \epsilon) \textbf{ returns } \epsilon\text{-approximation of } V^* \\
>\quad \textbf{for each } s \in S \textbf{ do } V[s] \leftarrow R(s) \\
>\quad \textbf{repeat} \\
>\qquad V' \leftarrow \mathcal{B}V \\
>\qquad \delta \leftarrow 0 \\
>\qquad \textbf{for each } s \in S \textbf{ do} \\
>\qquad\quad \delta \leftarrow \max(\delta, |V'[s] - V[s]|) \\
>\qquad V \leftarrow V' \\
>\quad \textbf{until } \delta < \epsilon(1 - \gamma)/\gamma
>\end{array}
>$$
>
>where:
>- the current and next value functions are stored in arrays $V$, $V'$ (all states are updated with the **old** values, in parallel)
>- the initialization of $V$ can be arbitrary in principle
>- $\delta$ is the largest change of a state value in this iteration
>- one can show that, upon termination with $\delta < \epsilon(1-\gamma)/\gamma$, we have $|V^*(s) - V[s]| < \epsilon$ for all $s$
>- the same algorithm applies (with adaptations to the Bellman equation) to all classes of MDPs, including in particular SSPs

### VI in the grid example

>[!example] $\gamma = 0.5$, $p^{right} = 0$ (deterministic)
>![[Pasted image 20261209210906.png|500]]
>
>| Iteration | TL | TR | ML | MR | BL | BR |
>|---|---|---|---|---|---|---|
>| 0 ($V = R$) | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |
>| 1 | $1$ | $\frac{1}{2}$ | $\frac{1}{2}$ | $0$ | $0$ | $0$ |
>| 2 | $1$ | $\frac{1}{2}$ | $\frac{1}{2}$ | $\frac{1}{4}$ | $\frac{1}{4}$ | $0$ |
>| 3 $= \infty$ | $1$ | $\frac{1}{2}$ | $\frac{1}{2}$ | $\frac{1}{4}$ | $\frac{1}{4}$ | $\frac{1}{8}$ |
>
>The reward $1$ spreads from TL one step per iteration. After iteration 3 nothing changes anymore ($= \infty$): the values are $V^*$. Optimal $\pi$: TL terminate, TR ←, all the others ↑.

>[!example] $\gamma = 1$, $p^{right} = 0.5$ (stochastic)
>![[Pasted image 20261209211012.png|500]]
>
>| Iteration | TL | TR | ML | MR | BL | BR |
>|---|---|---|---|---|---|---|
>| 1 | $1$ | $\frac{1}{2}$ | $\frac{1}{2}$ | $0$ | $0$ | $0$ |
>| 2 | $1$ | $\frac{1}{2}$ | $\frac{1}{2}$ | $\frac{1}{2}$ | $\frac{1}{4}$ | $0$ |
>| 3 | $1$ | $\frac{3}{4}$ | $\frac{3}{4}$ | $\frac{1}{2}$ | $\frac{1}{4}$ | $\frac{3}{8}$ |
>| 4 | $1$ | $\frac{3}{4}$ | $\frac{3}{4}$ | $\frac{3}{4}$ | $\frac{9}{16}$ | $\frac{3}{8}$ |
>| $\infty$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
>
>Optimal $\pi$: TL terminate, TR ↓, ML ↑, MR ←, BL ↑, BR ←.
>
>>[!example]- Computazione usando $\gamma=0.5$ invece che $0$
>>![[Pasted image 20261209212742.png]]

>[!info] Capiamo: due calcoli dell'esempio stocastico
>![[bangdesk.gif]]
>Metà delle volte la mossa riesce, metà ruota di $90°$ in senso orario. I muri portano in $\dashv$ (valore $0$). In ogni cella si calcolano tutte le azioni e si prende il max.
>
>**Iterazione 2, MR** (valori dell'iterazione 1: TL $=1$, TR $= \frac{1}{2}$, ML $= \frac{1}{2}$, altre $0$):
>- ↑: riesce → TR, ruota → muro: $\frac{1}{2} \cdot \frac{1}{2} + \frac{1}{2} \cdot 0 = \frac{1}{4}$
>- ←: riesce → ML, ruota (↑) → TR: $\frac{1}{2} \cdot \frac{1}{2} + \frac{1}{2} \cdot \frac{1}{2} = \frac{1}{2}$
>- max $= \frac{1}{2}$
>
>**Iterazione 3, TR** (valori dell'iterazione 2: TL $= 1$, MR $= \frac{1}{2}$):
>- ←: riesce → TL, ruota (↑) → muro: $\frac{1}{2} \cdot 1 + \frac{1}{2} \cdot 0 = \frac{1}{2}$
>- ↓: riesce → MR, ruota (←) → TL: $\frac{1}{2} \cdot \frac{1}{2} + \frac{1}{2} \cdot 1 = \frac{3}{4}$
>- max $= \frac{3}{4}$, con ↓
>
>In TR conviene andare **giù**: andando a sinistra, se la mossa ruota si sbatte contro il muro, mentre andando giù, se ruota, si finisce proprio nel goal. La policy ottima sceglie in ogni cella una mossa che non può mai finire contro un muro, quindi prima o poi si arriva al goal con probabilità $1$. Con $\gamma = 1$ non c'è sconto, e tutti i valori convergono a $1$.
>
>A differenza dell'[[#^fe30e0|esempio di prima]], in questo caso non stiamo calcolando $V^{\pi}$ ma $V^{*}$. Con $\gamma = 1$ non c'è sconto, quindi il valore è la reward totale attesa: l'unica reward è il $1$ della cella TL, presa una volta sola, quindi $V^\pi(s)$ è la **probabilità di arrivare al goal** partendo da $s$. Per questo $V^*(s) = 1$ per tutti gli stati vuol dire che esiste una policy che, da qualunque cella, raggiunge il goal con probabilità $1$, cioè senza mai sbattere contro un muro.
>
>Questa lettura vale **solo con $\gamma = 1$**. Con $\gamma < 1$ il valore non misura **se** arrivi al goal, ma **quanto presto**: se ci arrivi dopo $k$ passi, la reward vale $\gamma^k$, quindi $V^\pi(s) = \mathbb{E}\big[\gamma^{\text{passi per arrivare al goal}}\big] < 1$ anche se il goal è raggiunto con certezza (in questo caso ci arriviamo dopo infiniti passi).
>
>Quindi: la possibilità di arrivare al goal con probabilità $1$ dipende dalle transizioni ($T$, $p^{right}$, muri), mentre il fatto che il valore sia proprio $1$ dipende da $\gamma = 1$.

### Value iteration: discussion
**Is VI a practical algorithm for solving MDPs?** Not really:
- it requires to loop over **all states** in $\Theta$
- multiple times, until convergence

→ This can work only if the MDP state space $\Theta$ is small.

**That said** (compared to classical planning):
- finding optimal policies for MDPs is very hard (one aspect: solution size, closed policy vs. path to goal)
- scalability is bad: often only "small" (millions of states) MDPs are feasible, even for algorithms much more clever than VI
- VI is very generally applicable, also beyond dMDPs as defined here

→ Nevertheless, there **are** algorithms that can find optimal policies **without** looking at all states in an MDP (heuristic search, see the LAO\* section).

---
## Stochastic shortest path problems (SSPs)

>[!info] **Definition** (SSP)
>A **stochastic shortest path problem (SSP)** is a tuple $\Theta = (S, A, c, T, I, S^G)$ where:
>- $S$ is a finite set of states, $A$ is a finite set of actions. We require that $A(s) \neq \emptyset$ for all $s$
>- $c : A \to \mathbb{R}^{+}$ is the **cost function** (strictly positive costs)
>- $T : S \times A \rightharpoonup \mathcal{D}(S)$ is the **transition function**, a partial function mapping $(s, a)$ where $a \in A(s)$ to a probability distribution over the possible outcome states. We require that $T(s^G, a, s^G) = 1$ for all $s^G \in S^G$ and $a \in A(s^G)$ (goal states are **absorbing**)
>- $I$ is the initial state, $S^G \subseteq S$ are the **goal states**
>
>We require that $\Theta$ is **dead-end free**, i.e. $S^G$ is reachable with non-zero probability from every $s \in S$.

SSPs are like state spaces in classical planning, but with probabilistic transitions. Strictly positive costs and dead-end freeness are needed for the expected cost to make sense (see next section).

Policy, stochastic policy, closed policy: exactly as for [[#Action policies in dMDPs|dMDPs]].

>[!tldr] dMDP vs. SSP
>| | dMDP | SSP |
>|---|---|---|
>| what we get | rewards $R(s)$ on states | costs $c(a)$ on actions |
>| objective | **maximize** the expected discounted reward | **minimize** the expected cost-to-goal |
>| end of execution | none (absorbing states like $\dashv$ are a modelling trick) | goal states $S^G$, absorbing |
>| why the sum is finite | discount $\gamma < 1$ | positive costs + dead-end freeness + reaching the goal |
>| discount | $\gamma \in (0, 1)$ | none |

### The policy-value function

>[!info] **Definition** (Value of a state under a policy)
>Given an SSP $(S, A, c, T, I, S^G)$, $s \in S$, and a policy $\pi$ closed in $s$, the **value of $s$ under $\pi$** is
>$$V^{\pi}(s) = \mathbb{E}\left[\sum_{i \geq 0} c_{t+i}\right]$$
>where $c_{t+i} = c(\pi(s_{t+i}))$ given a state sequence $s_t, s_{t+1}, \dots$ induced by $\pi$ and $T$ starting from $s = s_t$, the expectation is over these sequences, and if $s_{t+i} \in S^G$ then $c_{t+i} := 0$.
>
>The **optimal value** of $s$ is $V^*(s) = \min_{\pi \text{ closed in } s} V^{\pi}(s)$.

- as goal states are absorbing, once we reach the goal the costs are set to $0$ (the sum "stops")
- thanks to **dead-end freeness**, there exists a (closed) $\pi$ such that $V^{\pi}(s) \in \mathbb{R}$, so $V^*(s) \in \mathbb{R}$
- thanks to **strictly positive costs**, such a policy must reach $S^G$: it cannot avoid costs by forever traversing a $0$-cost circle in $\Theta|_\pi(s)$

>[!info] Bellman equation for SSPs
>For $s \notin S^G$ (special case: $V^*(s^G) = 0$ for $s^G \in S^G$):
>$$V^*(s) = \min_{a \in A(s)} c(a) + \sum_{s'} T(s, a, s')\, V^*(s')$$
>Optimal policy $\pi^*$, i.e. $V^{\pi^*} = V^*$:
>$$\pi^*(s) = \arg\min_{a \in A(s)} c(a) + \sum_{s'} T(s, a, s')\, V^*(s')$$

Compared to dMDPs: $\max$ becomes $\min$, the reward $R(s)$ becomes the action cost $c(a)$ (inside the $\min$, since it depends on the action), and there is no $\gamma$.

>[!note] Capiamo
>![[bangdesk.gif]]
>Perché servono le due condizioni?
>- **dead-end free** → da ogni stato il goal è raggiungibile con probabilità $> 0$. Senza questa condizione, da un dead-end non si arriva mai al goal e si pagano costi all'infinito, quindi $V^*$ sarebbe $\infty$
>- **costi strettamente positivi** → ogni azione costa qualcosa. Se ci fossero azioni a costo $0$, una policy potrebbe girare in un ciclo gratuito per sempre senza mai arrivare al goal, e avrebbe comunque costo finito (anche $0$). Con costi positivi l'unico modo di avere costo finito è **arrivare al goal**
>
>Nei dMDP la convergenza era garantita dallo sconto $\gamma$. Negli SSP non c'è sconto: la somma è finita perché prima o poi si arriva al goal, dove i costi diventano $0$.

### Discussion
**What to do if the problem at hand has dead-ends?**
- introduce an $a^{giveup}$ action which is always applicable, and enters a goal state
- for sufficiently large $c(a^{giveup})$, the policy will always prefer not to use $a^{giveup}$ if the goal can be reached without it

So the problem becomes dead-end free: from a dead-end the goal is still "reachable", at a very high price.

**How do dMDPs and SSPs relate to each other?** SSPs are more general:
- **rewards and costs are dual** → if one defines both as a function of the same arguments, e.g. state/action pairs in the policy execution, then they can be converted into each other (negative costs can be removed by adding a constant to all costs)
- **the discount factor $\gamma$ can be encoded in an SSP** → as a constant probability $1 - \gamma$, associated with every action application, of entering an absorbing "dead" state where no more rewards are obtained

>[!info] Why the discount is a probability of "dying"
>If at each step the execution stops with probability $1 - \gamma$, then the probability of still being alive after $i$ steps is $\gamma^i$. So the expected reward collected at step $i$ is $\gamma^i r_{t+i}$: exactly the discounted sum of a dMDP.

SSPs are frequently considered in AI planning. Discounted MDPs are the most common framework in the wider literature.

>[!example] Racetrack as an SSP
>![[Pasted image 20261208214338.png|522]]
>
>- $S$ → map position $(x, y)$ × discrete velocity $(dx, dy)$, plus $\top$ goal, $\bot$ crash
>- $A$ → $\{N, S, E, W, -, a^{giveup}\}$, all applicable in every state
>- $c$ → unit cost $1$ for every action, except $c(a^{giveup}) = 10^6$
>- $T$ → new velocity $(dx', dy')$ with probability $0.8$, previous $(dx, dy)$ with probability $0.2$; new $(x, y)$, or $\top$ or $\bot$, accordingly; $a^{giveup}$ leads to $S^G$
>- $I$ → any position on the start line
>- $S^G$ → $\{\top\}$
>
>Differences from the dMDP version: no rewards and no $\dashv$. The crash $\bot$ is a dead-end (it does not lead to the goal), and the only way out of it is $a^{giveup}$, which costs $10^6$. So crashing is heavily punished. Unit costs mean that $V^*(s)$ is the expected number of steps to the finish line.

>[!example] An SSP grid example
>![[Pasted image 20261226171929.png|458]]
>
>- the same $2 \times 3$ grid, but now the top-left cell is the **goal**
>- in addition, $a^{giveup}$ leads to the goal cell from any state. Unit costs, except $c(a^{giveup}) = 10^6$
>- moving into a wall leads to the crash state $\bot$
>- we set $p^{right} = 0.5$

### Value iteration in a smaller grid example
Same algorithm as for dMDPs, with the SSP Bellman equation:
$$V(s) \leftarrow \min_{a \in A(s)} c(a) + \sum_{s'} T(s, a, s')\, V(s') \qquad V(s^G) = 0$$

>[!example] $2 \times 2$ grid (TL goal), unit costs, $p^{right} = 0.5$
>![[Pasted image 20261226172116.png]]
>
>| Iteration | TL (goal) | TR | BL | BR |
>|---|---|---|---|---|
>| 0 | $0$ | $0$ | $0$ | $0$ |
>| 1 | $0$ | $1$ | $1$ | $1$ |
>| 2 | $0$ | $1.5$ | $1.5$ | $2$ |
>| 3 | $0$ | $2$ | $2$ | $2.5$ |
>| 4 | $0$ | $2.25$ | $2.25$ | $3$ |
>| $\infty$ | $0$ | $3$ | $3$ | $4$ |
>
>Optimal $\pi$: TR ↓, BL ↑, BR ←.
>
>>[!info]- Capiamo: i calcoli
>>![[bangdesk.gif]]
>>Metà delle volte la mossa riesce, metà ruota di $90°$ in senso orario. Ogni mossa costa $1$. Sbattere contro un muro porta in $\bot$, da cui si esce solo con $a^{giveup}$ ($10^6$): per questo le mosse che possono finire contro un muro non vengono mai scelte. La policy ottima usa solo mosse che restano nella griglia anche ruotando:
>>- TR ↓: riesce → BR, ruota (←) → TL (goal)
>>- BL ↑: riesce → TL (goal), ruota (→) → BR
>>- BR ←: riesce → BL, ruota (↑) → TR
>>
>>**Iterazione 2** (valori dell'iterazione 1: TR $=$ BL $=$ BR $= 1$):
>>- TR: $1 + \frac{1}{2} \cdot V(BR) + \frac{1}{2} \cdot V(TL) = 1 + \frac{1}{2} \cdot 1 + 0 = 1.5$
>>- BR: $1 + \frac{1}{2} \cdot V(BL) + \frac{1}{2} \cdot V(TR) = 1 + \frac{1}{2} + \frac{1}{2} = 2$
>>
>>**Valori limite (il trucchetto della lavagna)**: invece di iterare all'infinito, si fissa la policy ottima (le frecce della slide) e si scrive la Bellman equation usando **solo** l'azione della policy, senza il $\min$:
>>$$V^*(BL) = 1 + \tfrac{1}{2} \cdot 0 + \tfrac{1}{2} V^*(BR) \qquad V^*(TR) = 1 + \tfrac{1}{2} V^*(BR) + \tfrac{1}{2} \cdot 0$$
>>$$V^*(BR) = 1 + \tfrac{1}{2} V^*(BL) + \tfrac{1}{2} V^*(TR)$$
>>Sostituendo: $V^*(BR) = 1 + \frac{1}{2}\left(1 + \frac{1}{2} V^*(BR)\right) + \frac{1}{2}\left(1 + \frac{1}{2} V^*(BR)\right) = 2 + \frac{1}{2} V^*(BR)$, quindi $V^*(BR) = 4$ e $V^*(TR) = V^*(BL) = 3$. Sono i **passi attesi** per arrivare al goal (costi unitari).
>>
>>Funziona perché con la policy ottima vale $V^* = V^{\pi^*}$, e $V^{\pi^*}$ soddisfa equazioni **lineari** (senza $\min$), che si risolvono direttamente. Il limite: bisogna già conoscere la policy ottima. Con una policy non ottima si otterrebbe il suo $V^\pi$, non $V^*$.
>>
>>Differenza rispetto ai dMDP: si parte da $0$ e i valori **crescono** verso $V^*$. La stima iniziale è ottimista ("arrivare costa $0$"), e ogni iterazione aggiunge il costo di un passo in più.

>[!note] Capiamo
>![[bangdesk.gif]]
>**Perché negli SSP si inizializza a $0$?** Partendo da $V = 0$, il primo Bellman backup dà
>$$\min_a c(a) + \sum_{s'} T(s, a, s') \cdot 0 = \min_a c(a)$$
>cioè il costo minimo delle azioni applicabili (nella tabella: tutti $1$ all'iterazione 1). Inizializzare direttamente a $\min_a c(a)$ vorrebbe dire fare a mano la prima iterazione: non si risparmia niente, quindi si parte da $0$.
>
>È lo stesso nei dMDP: inizializzare con $R(s)$ (che dipende dallo stato, non è una costante) equivale a partire da $0$ e fare un backup, perché $R(s) + \max_a \gamma \sum_{s'} T(s, a, s') \cdot 0 = R(s)$.
>
>In più, negli SSP lo $0$ ha due vantaggi:
>- gli stati goal devono valere $0$ ($V^*(s^G) = 0$), quindi per loro è già il valore giusto
>- con costi positivi, $0$ è una **sottostimA\** di $V^*$, quindi i valori salgono verso $V^*$ a ogni iterazione ($0 \to 1 \to 1.5 \to 2 \to \dots \to 3$)
>
>L'inizializzazione può comunque essere arbitraria (VI converge lo stesso). Un'inizializzazione migliore di $0$ è un'euristica $h$: è l'idea della heuristic search.

---
## Heuristic search: LAO\*
### Before we begin
**Heuristic search for SSPs** (the basic idea):
- **heuristic function** = initialization of the value function $V$
- **heuristic search** = **asynchronous VI**: employ Bellman state-value updates individually on **selected** states, instead of on all states at every iteration

**Algorithms**: quite a lot out there.
- **systematic** algorithms (extension of A\*) → LAO\* and variants thereof
- **sampling-based** algorithms → RTDP, labeled RTDP, …
- **depth-first** algorithms → heuristic dynamic programming, learning DFS, …

Here we consider only **LAO\***, as it's the most similar to the heuristic search algorithms seen for classical planning.

### Heuristic functions in SSPs

>[!info] **Definition** (Heuristic function)
>Given an SSP $(S, A, c, T, I, S^G)$, a **heuristic function**, short **heuristic**, for $\Theta$ is a function $h : S \to \mathbb{R}^{+}_{0}$.

$h(s)$ estimates $V^*(s)$, i.e. the expected cost-to-goal from $s$.

>[!info] **Definition** ($h$ properties)
>Given an SSP $(S, A, c, T, I, S^G)$ and a heuristic $h$ for $\Theta$. The heuristic is called:
>- **goal-aware** if $h(s) = 0$ for $s^G \in S^G$
>- **admissible** if $h(s) \leq V^*(s)$ for $s \in S$
>- **consistent** if $h(s) \leq c(a) + \sum_{s'} T(s, a, s')\, h(s')$ for $s \notin S^G$, $a \in A(s)$

Same properties as in classical planning, where the successor value $h(s')$ is replaced by its **expectation** over the outcomes of $a$.

**The Bellman operator**:
$$\mathcal{B}V(s) = \min_{a \in A(s)} c(a) + \sum_{s'} T(s, a, s')\, V(s') \quad \text{for } s \notin S^G$$
→ consistency is equivalent to $h(s) \leq \mathcal{B}h(s)$ for $s \notin S^G$ (the inequality must hold for every action, hence also for the minimizing one)

>[!info] Notation (not defined explicitly in the slides)
>- $\mathcal{B}h$ → the Bellman operator applied to $V := h$ (a heuristic is a value function too): $\mathcal{B}h(s) = \min_{a} c(a) + \sum_{s'} T(s, a, s')\, h(s')$, i.e. one backup that looks one step ahead and trusts $h$ on the successors
>- $\mathcal{B}^k h$ → $\mathcal{B}$ applied $k$ times: $\mathcal{B}^2 h = \mathcal{B}(\mathcal{B}h)$, … This is iteration $k$ of VI starting from $V = h$
>- $\lim_{k \to \infty} \mathcal{B}^k h = V^*$ → VI converges to $V^*$ from any starting $V$, in particular from $h$

>[!info] **Proposition**
>If $h$ is consistent and goal-aware, then $h$ is admissible.
>
>**Proof**: by prerequisite, $h \leq \mathcal{B}h$; and $\mathcal{B}h$ is again consistent because
>$$\mathcal{B}h(s) = c(a) + \sum_{s'} T(s, a, s')\, h(s') \leq c(a) + \sum_{s'} T(s, a, s')\, \mathcal{B}h(s')$$
>Hence:
>$$h(s) \leq \mathcal{B}h(s) \leq \mathcal{B}^2 h(s) \leq \dots \leq \lim_{k \to \infty} \mathcal{B}^k h(s) = V^*(s) \quad \text{for } s \notin S^G$$

>[!note] Capiamo
>![[bangdesk.gif]]
>Applicare $\mathcal{B}$ a $h$ è come fare un'iterazione di value iteration partendo da $h$. Se $h$ è consistente, ogni iterazione non può abbassare i valori ($h \leq \mathcal{B}h$), ma solo alzarli o lasciarli uguali. La value iteration converge a $V^*$, quindi partendo da $h$ si sale fino a $V^*$: $h$ era già sotto $V^*$ fin dall'inizio, cioè è ammissibile.

### LAO\* overview
**Concepts**:
- **generated states** in the forward search process → $Gen$
- **explicit graph** $\theta^{Gen}$ → the sub-SSP restricted to $Gen$, where the **open** states $s$ are set to have value $h(s)$
- **best partial solution** $\theta^{Gen}|_{\pi^{*Gen}}(I)$ → the policy envelope of the optimal policy $\pi^{*Gen}$ for $\theta^{Gen}$

**Algorithm**:
1. $Gen \leftarrow \{I\}$
2. expand a non-goal open state of $\theta^{Gen}|_{\pi^{*Gen}}(I)$, adding its successor states to $Gen$
3. run VI on $\theta^{Gen}$, updating $\pi^{*Gen}$ and $\theta^{Gen}|_{\pi^{*Gen}}(I)$
4. if $\theta^{Gen}|_{\pi^{*Gen}}(I)$ has a non-goal open state then go to 2, else terminate

>[!note] Capiamo
>![[bangdesk.gif]]
>L'idea è quella di A\*: non guardare tutti gli stati, ma solo quelli che servono.
>- si costruisce un pezzo dello spazio degli stati ($Gen$), partendo da $I$
>- gli stati non ancora espansi (**open**) vengono trattati come se fossero dei goal, con costo rimanente stimato $h(s)$
>- su questo pezzo piccolo si fa **VI**, e si trova la policy migliore **per quello che si sa finora** ($\pi^{*Gen}$)
>- si guarda dove porta questa policy (il suo envelope): se può finire in uno stato open, quello stato va espanso, perché la sua stima $h$ potrebbe essere sbagliata
>- quando l'envelope della policy migliore contiene solo stati espansi o goal, ci si ferma
>
>Differenza con A\*: in A\* si espande un nodo alla volta lungo il **percorso** migliore. Qui la soluzione è una **policy**, che a causa delle transizioni probabilistiche può portare in più stati, quindi si guarda tutto l'envelope.

### LAO\* concepts, precisely

>[!info] **Definition** (Explicit graph in LAO\*)
>Given an SSP $(S, A, c, T, I, S^G)$ and sets of states $Gen \ni I$ and $Open \subseteq Gen$, the **explicit graph** w.r.t. $Gen$ and $Open$ is the SSP
>$$\theta^{Gen} = (Gen, A, c, T|_{Gen \times A}, I, (S^G \cap Gen) \cup Open)$$

Open states are goal states. In particular, they are absorbing (as in the [[#Stochastic shortest path problems (SSPs)|SSP definition]]).

>[!info] **Definition** ($V^\pi$ and $V^*$ in the explicit graph)
>Given an explicit graph $\theta^{Gen} = (Gen, A, c, T|_{Gen \times A}, I, (S^G \cap Gen) \cup Open)$, a heuristic $h$, $s \in Gen$, and a policy $\pi$ for $\theta^{Gen}$ closed in $s$, the value of $s$ under $\pi$ is
>$$V^{\pi}(s) = \mathbb{E}\left[\sum_{i \geq 0} c_{t+i}\right]$$
>where $c_{t+i} = c(\pi(s_{t+i}))$ given a state sequence $s_t, s_{t+1}, \dots$ induced by $\pi$ and $T|_{Gen \times A}$ starting from $s = s_t$, the expectation is over these sequences, and **if $s_{t+i} \in Open$ then $c_{t+i} := h(s_{t+i})$** and $c_{t+j} := 0$ for $j > i$. The optimal value of $s$ is $V^{*Gen}(s) = \min_{\pi \text{ closed in } s} V^{\pi}(s)$.

- open states $s$ are handled as a special case of goal states, with value $h(s)$: reaching them "costs" $h(s)$, and then the execution stops
- the best partial solution in LAO\* is the envelope $\theta^{Gen}|_{\pi^{*Gen}}(I)$ of $\pi^{*Gen}$ (see the [[#Action policies in dMDPs|policy envelope definition]])

### LAO\*

>[!important] Pseudocode
>$$
>\begin{array}{l}
>\textbf{function } {\color{yellow}\mathit{LAO}^*}(\mathit{SSP}\ \Theta = (S, A, c, T, I, S^G)) \textbf{ returns } \text{an optimal policy for } \Theta \\
>\quad Gen \leftarrow \{I\} \\
>\quad Open \leftarrow \{I\} \\
>\quad \textbf{while } \theta^{Gen}|_{\pi^{*Gen}}(I) \text{ contains } s \in Open \setminus S^G \textbf{ do} \\
>\qquad Open \leftarrow Open \setminus \{s\} \\
>\qquad \textbf{for each } a \in A(s) \text{ and } s' \text{ s.t. } T(s, a, s') > 0 \text{ and } s' \notin Gen \textbf{ do} \\
>\qquad\quad Gen \leftarrow Gen \cup \{s'\} \\
>\qquad\quad Open \leftarrow Open \cup \{s'\} \\
>\qquad \text{run VI on } \theta^{Gen}, \text{ updating } \pi^{*Gen} \text{ and } \theta^{Gen}|_{\pi^{*Gen}}(I) \\
>\quad \textbf{return } \pi^{*Gen}
>\end{array}
>$$
>
>where:
>- $Open$ always contains the non-expanded states in $Gen$
>- most of the work is done in creating $\theta^{Gen}$, and computing $\pi^{*Gen}$ and $\theta^{Gen}|_{\pi^{*Gen}}(I)$
>- **duplicates** (states $s'$ already contained in $Gen$) are not re-inserted (in particular, not into $Open$)
>- $\Theta$ as input is a notation convenience: LAO\* only needs the simulator API (applicable actions and successor states with their probabilities)

>[!example] The grid example again
>![[Pasted image 20261226195824.png]]
>
>Initial values = $h$: TL $0$, TR $1$, ML $1$, MR $2$, BL $2$, BR $3$.
>
>**Step 1: expand ML ($I$)**. Successors TL, MR, BL become open. VI on $\theta^{Gen}$ (open states have fixed value $h$):
>- ML ↑: $1 + \frac{1}{2} V(TL) + \frac{1}{2} V(MR) = 1 + 0 + \frac{1}{2} \cdot 2 = 2$
>- the envelope of ↑ contains MR (open) → **expand MR**
>
>>[!info]- Scelta azione ottimale
>>|Azione in ML|Se riesce|Se ruota|Costo atteso|
>>|---|---|---|---|
>>|↑|TL (0)|→ MR (2)|$1 + \frac{1}{2} \cdot 0 + \frac{1}{2} \cdot 2 = \mathbf{2}$|
>>|→|MR (2)|↓ BL (2)|$1 + 1 + 1 = 3$|
>>|↓|BL (2)|← muro|enorme|
>>|←|muro|↑ TL (0)|enorme|
>>
>>Il minimo è ↑, quindi $\pi(ML) = ↑$ e $V(ML) = 2$. Seguendo ↑ si può finire in MR, che è open, quindi **si espande MR**.
>
>
>**Step 2: expand MR**. TR, BR become open. VI:
>- MR ←: $1 + \frac{1}{2} V(ML) + \frac{1}{2} V(TR)$, with $V(TR) = h(TR) = 1$
>- ML ↑: $1 + \frac{1}{2} \cdot 0 + \frac{1}{2} V(MR)$
>- solving: $V(ML) = \frac{7}{3}$, $V(MR) = \frac{8}{3}$
>- the envelope contains TR (open) → **expand TR**
>
>>[!info]- Scelta azione ottimale
>>|Stato|Azione|Se riesce|Se ruota|Costo atteso|
>> |---|---|---|---|---|
>> |MR|←|ML ($\frac{7}{3}$)|↑ TR (1)|$1 + \frac{7}{6} + \frac{1}{2} = \mathbf{\frac{8}{3}}$|
>> |MR|↓|BR (3)|← ML ($\frac{7}{3}$)|$1 + \frac{3}{2} + \frac{7}{6} = \frac{11}{3}$|
>> |MR|↑, →||finiscono contro un muro|enorme|
>> |ML|↑|TL (0)|→ MR ($\frac{8}{3}$)|$1 + \frac{4}{3} = \mathbf{\frac{7}{3}}$|
>> |ML|→|MR ($\frac{8}{3}$)|↓ BL (2)|$1 + \frac{4}{3} + 1 = \frac{10}{3}$|
>>
>> Quindi $\pi(MR) = ←$ e $\pi(ML) = ↑$. Seguendo ← da MR si può finire in TR (open), quindi **si espande TR**.
>
>**Step 3: expand TR**. Its successors are already in $Gen$. VI:
>- TR ↓: $1 + \frac{1}{2} V(MR) + \frac{1}{2} \cdot 0$
>- MR ←: $1 + \frac{1}{2} V(ML) + \frac{1}{2} V(TR)$
>- ML ↑: $1 + \frac{1}{2} V(MR)$
>- solving: $V(ML) = V(TR) = 3$, $V(MR) = 4$
>- the envelope $\{ML, TL, MR, TR\}$ contains no non-goal open state → **terminate**
>
>BL and BR were generated but **never expanded**, and their values are still $h$: the optimal policy from $I$ never goes there. This is the gain over VI, which would update all states at every iteration.

>[!example] Another example
>![[Pasted image 20261226214021.png]]
>Each action succeeds only half of the times, so for a state $s$ with action $a$ leading to $s'$:
>$$V(s) = 1 + \tfrac{1}{2} V(s') + \tfrac{1}{2} V(s) \;\Rightarrow\; V(s) = 2 + V(s')$$
>Each step costs $2$ in expectation.
>- **start**: $V(1) = h(1) = 3$
>- **expand 1**: N leads to 2 ($h = 2$) → $V(1) = 2 + 2 = 4$
>- **expand 2**: E leads to 3 ($h = 1$) → $V(2) = 2 + 1 = 3$, $V(1) = 2 + 3 = 5$
>- **expand 3**: E leads to 4 (goal, $0$) → $V(3) = 2$, $V(2) = 4$, $V(1) = 6$ → terminate
>
>At every step the value of the start state **increases**, from the optimistic estimate $3$ towards the true $V^*(1) = 6$ (3 steps × 2 expected attempts each). State 8 is generated but never expanded.

### LAO\* properties
Assuming that VI converges to exactly $V^*$ (or using an algorithm, like policy iteration, which does converge to exactly $V^*$):

>[!info] **Theorem** (Optimality of LAO\*)
>Let $\Theta = (S, A, c, T, I, S^G)$ be an SSP, and let $h$ be a heuristic function for $\Theta$. If $h$ is admissible, then:
>1. $V^{*Gen}(s) \leq V^*(s)$ for every $s$, throughout the algorithm
>2. $V^{*Gen}(s) = V^*(s)$ for every $s$ in $\theta^{Gen}|_{\pi^{*Gen}}(I)$ upon termination
>3. LAO\* terminates after a finite number of iterations
>
>In particular, the policy returned by LAO\* is optimal.

**Notes**:
- why is an admissible $h$ enough, rather than a consistent $h$? Is "node re-opening" somehow done? Yes: if $s$ is reached by a better path later on, then that path is contained in $\theta^{Gen}$ and taken into account by VI
- in VI, it is enough to consider states with a path of optimal actions to the expanded state $s$ (else, their value cannot have changed)
- no need to re-initialize VI in each iteration, we can start from the previous values. If $h$ is consistent then these will monotonically increase towards $V^*$

>[!info] Capiamo
>![[bangdesk.gif]]
>Perché LAO\* è ottimo? Con $h$ ammissibile, gli stati open hanno un valore **ottimista** (sottostima del costo vero). Quindi ogni policy che passa per stati open sembra al massimo **più conveniente** di quanto sia davvero (punto 1: $V^{*Gen} \leq V^*$). Quando la policy migliore non passa più per nessuno stato open, il suo valore è **esatto**, perché usa solo stati espansi e goal veri. Le alternative, che passano per stati open, sembrano costare almeno quanto lei pur essendo ottimiste: in realtà costano ancora di più. Quindi la policy trovata è davvero ottima. È lo stesso ragionamento per cui A\* con $h$ ammissibile restituisce un percorso ottimo.

---
## MCTS for SSPs
### Before we begin
**MCTS for different MDP classes**:
- MCTS is a flexible **algorithm scheme**: it is easy to adapt to many kinds of environments and planning objectives
- here: an adaptation for **SSPs**
- a similar adaptation can be done for dMDPs as well (→ chapter 16)

**MCTS rollout termination** (see also chapter 5):
- MCTS works best if **rollouts are always short**, i.e. every path ends in a terminal state after a small number of steps
- intrinsic in most games (e.g. Go, Chess), but not in general
- $IsTerminal()$ → define for the application/context, e.g. $s$ is a goal state or $A(s) = \emptyset$
- $Horizon()$ → can be used if sensible, e.g. in classical as well as MDP planning

### Reminder: MCTS
See [[Sparse search|MCTS in sparse search]]. In each iteration:
1. **tree policy** traverses the current tree from the root $n_0$ to a leaf $n_L$ (a node that has at least one non-expanded action)
2. **expand** an arbitrary non-expanded action in $n_L$, yielding a new node $n'_L$ added to the tree
3. perform a sample run from $n'_L$, using a **rollout policy**, up to a terminal node $n_T$
4. update visit counts $N(n, a)$ and average action-rewards $Q(n, a)$ on the path from $n'_L$ to $n_0$, with the reward $r$ obtained in $n_T$

### What changes for SSPs
In classical planning an action has one outcome. Now:
- actions have a **probability distribution over outcome states**
- every time we apply an action, we **sample** from that distribution

So the overall pseudo-code stays the same (with $n_L.State \notin S^G$ as the terminal test), and only $TreePolicy()$, $ExpandOne()$ and $RollOut()$ have to be adapted.

>[!important] Pseudocode (overall)
>$$
>\begin{array}{l}
>\textbf{function } {\color{yellow}\mathit{MCTS}}(\mathit{SSP}\ \Theta = (S, A, c, T, I, S^G), s) \textbf{ returns } a \in A(s) \\
>\quad n_0 \leftarrow \text{node with } n_0.\mathit{State} = s \\
>\quad \mathit{MCTStree} \leftarrow \text{tree containing only } n_0 \\
>\quad \textbf{for each } a \in A(n_0.\mathit{State}) \textbf{ do} \\
>\qquad Q(n_0, a) \leftarrow 0,\ N(n_0, a) \leftarrow 0 \\
>\quad \textbf{while } \text{time limit not reached } \textbf{do} \\
>\qquad n_L \leftarrow \mathit{TreePolicy}(\Theta, \mathit{MCTStree}, n_0) \\
>\qquad \textbf{if } n_L.\mathit{State} \notin S^G \textbf{ then} \\
>\qquad\quad n'_L \leftarrow \mathit{ExpandOne}(\Theta, \mathit{MCTStree}, n_L) \\
>\qquad\quad n_T \leftarrow \mathit{RollOut}(\Theta, n'_L) \\
>\qquad \textbf{else} \\
>\qquad\quad n'_L \leftarrow \text{parent of } n_L \text{ in } \mathit{MCTStree},\ n_T \leftarrow n_L \\
>\qquad \mathit{UpdatePath}(\mathit{MCTStree}, n'_L, n_T) \\
>\quad \textbf{return } \arg\max_{a \in A(n_0.\mathit{State})} Q(n_0, a)
>\end{array}
>$$
>
>$\Theta$ as input is a notation convenience: MCTS only needs the **simulator API** (applicable actions, sampling an outcome).

### TreePolicy and Expand

>[!important] Pseudocode
>$$
>\begin{array}{l}
>\textbf{function } {\color{yellow}\mathit{TreePolicy}}(\Theta, \mathit{MCTStree}, n) \textbf{ returns } \text{a node} \\
>\quad \textbf{loop do} \\
>\qquad \textbf{if } n.\mathit{State} \in S^G \textbf{ then return } n \\
>\qquad \textbf{if } \text{ex. } a \in A(n.\mathit{State}) \text{ s.t. not ex. } n' \text{ with } (n, a, n') \in \mathit{MCTStree} \textbf{ then return } n \\
>\qquad a \leftarrow \mathit{Select}(\mathit{MCTStree}, n) \\
>\qquad n \leftarrow {\color{red} n' \text{ sampled from } T(n.\mathit{State}, a)} \quad {\color{red}\text{// sample } s'\text{; } n' \text{ corresponding node}} \\
>\\
>\textbf{function } {\color{yellow}\mathit{ExpandOne}}(\Theta, \mathit{MCTStree}, n) \textbf{ returns } \text{a node} \\
>\quad \text{arbitrarily choose } a \in A(n.\mathit{State}) \text{ s.t. not ex. } n' \text{ with } (n, a, n') \in \mathit{MCTStree} \\
>\quad {\color{red}\textbf{for each } s' \text{ s.t. } T(n.\mathit{State}, a, s') > 0 \textbf{ do}} \\
>\qquad n' \leftarrow \text{node with } n'.\mathit{State} = s' \\
>\qquad \text{add } (n, a, n') \text{ to } \mathit{MCTStree} \\
>\qquad \textbf{for each } \text{action } a' \in A(n'.\mathit{State}) \textbf{ do} \\
>\qquad\quad Q(n', a') \leftarrow 0 \\
>\qquad\quad N(n', a') \leftarrow 0 \\
>\quad \textbf{return } {\color{red} n' \text{ sampled from } T(n.\mathit{State}, a)}
>\end{array}
>$$
>
>where:
>- **TreePolicy** → $Select$ still chooses an **action** (balancing exploration and exploitation), but then the next node is not determined: the outcome $s'$ is **sampled** from $T$, and we move to the corresponding child
>- **ExpandOne** → expanding an action adds **one child per possible outcome** $s'$ (all those with $T > 0$), not just one. Then it returns one of them, sampled from $T$

>[!info] Capiamo
>![[bangdesk.gif]]
>Nel planning classico ogni azione ha **un** figlio: $(n, a, n')$ con $n'$ unico. Qui un'azione può portare in più stati, quindi nell'albero l'azione $a$ ha **tanti figli** quanti sono i suoi esiti possibili. $Select$ sceglie *quale azione* provare, ma *dove si finisce* lo decide il caso, campionando da $T$, esattamente come succederebbe eseguendo davvero l'azione.
>
>Le probabilità non compaiono mai esplicitamente nei calcoli: entrano attraverso il **campionamento ripetuto**. Gli esiti più probabili vengono campionati più spesso, quindi pesano di più nelle medie $Q(n, a)$.

### RollOut and UpdatePath

>[!important] Pseudocode
>$$
>\begin{array}{l}
>\textbf{function } {\color{yellow}\mathit{RollOut}}(\Theta, n) \textbf{ returns } \text{a node} \\
>\quad d \leftarrow 0 \\
>\quad \textbf{loop do} \\
>\qquad \textbf{if } n.\mathit{State} \in S^G \textbf{ then return } n \\
>\qquad \textbf{if } d = \mathit{Horizon}() \textbf{ then return } n \\
>\qquad \text{uniformly sample } a \in A(n.\mathit{State}) \\
>\qquad n \leftarrow {\color{red} n' \text{ sampled from } T(n.\mathit{State}, a)} \\
>\qquad d \leftarrow d + 1 \\
>\\
>\textbf{function } {\color{yellow}\mathit{UpdatePath}}(\mathit{MCTStree}, n, n_T) \quad {\color{red}\text{// no changes}} \\
>\quad \textbf{while } n \text{ is not NULL } \textbf{do} \\
>\qquad \ldots \\
>\qquad Q(n, a) \leftarrow Q(n, a) + \mathit{Reward}(n, \ldots, n_T) \\
>\qquad \ldots
>\end{array}
>$$

- $Reward(n, \dots, n_T)$ → like in cost-optimal planning: if $n_T$ is a goal then $-1 \cdot$ sum of action costs on the path $n, \dots, n_T$, else a high negative number
- the **expectation over costs** comes in through the **repeated sampling** of outcome states from $T$

>[!info]
>MCTS maximizes $Q$, while SSPs minimize costs: this is why the reward is the **negative** cost. The final $\arg\max_a Q(n_0, a)$ chooses the action with the lowest estimated expected cost.

>[!example] Very simple path planning
>![[Pasted image 20261226215244.png|397]]
>
>**Setup**
>- $2 \times 2$ grid: $I$ in A1, goal $G$ in A2, B2 blocked
>- terminal states: A2, B1, and the failed terminal state $\bot$
>- terminal reward: A2 → $(-1) \cdot \sum$ action costs, B1 → $-10$, $\bot$ → $-20$
>- actions: only S, E. Unit costs (i.e. costs $1$). Each action **succeeds with probability $0.5$**, else goes to $\bot$
>- $Expand$: chooses S, E in this order for each state
>- $RollOut$: random
>- $Select$: guided, $Q(n, a) + c\,\dfrac{\hat{\pi}_{tree}(n.State, a)}{N(n, a)}$ with $c = 10$ and $\hat{\pi}_{tree}$: S $\mapsto 0.75$, E $\mapsto 0.25$ in all states
>
>From A1: S leads to B1 (reward $-10$) or $\bot$ ($-20$); E leads to A2 (reward $-1$, one action of cost $1$) or $\bot$ ($-20$). All successors are terminal, so the rollouts end immediately.
>
>**The blackboard run**
>
>![[Pasted image 20261226215155.png]]
>
>| It. | TreePolicy → Expand | Sampled outcome | $r$ | Updates |
>|---|---|---|---|---|
>| I | A1 has free actions → expand S (adds B1 and $\bot$) | B1 | $-10$ | $Q(A1,S) = -10$, $N(A1,S) = 1$ |
>| II | A1 still has E free → expand E (adds A2 and $\bot$) | A2 | $-1$ | $Q(A1,E) = -1$, $N(A1,E) = 1$ |
>
>**Iteration III**: A1 is complete, so $Select$ chooses:
>$$SelVal(A1, S) = -10 + 10 \cdot \frac{0.75}{1} = -2.5 \qquad SelVal(A1, E) = -1 + 10 \cdot \frac{0.25}{1} = 1.5$$
>→ **E** is selected, even though $\hat{\pi}_{tree}$ prefers S: the observed reward of E is much better than that of S.
>
>**True expected values**: $Q^*(A1, S) = 0.5 \cdot (-10) + 0.5 \cdot (-20) = -15$ and $Q^*(A1, E) = 0.5 \cdot (-1) + 0.5 \cdot (-20) = -10.5$, so E is indeed the better action.
>
>>[!warning] An unlucky run
>>Outcomes are sampled, so other runs differ. Suppose that in iteration II the sampled outcome of E is $\bot$ instead of A2:
>>
>>| It. | Choice | Sampled outcome | $r$ | Updates |
>>|---|---|---|---|---|
>>| II | expand E | $\bot$ | $-20$ | $Q(A1,E) = -20$, $N = 1$ |
>>| III | Select: S $= -10 + \frac{7.5}{1} = -2.5$, E $= -20 + \frac{2.5}{1} = -17.5$ → **S** | $\bot$ | $-20$ | $Q(A1,S) = -15$, $N = 2$ |
>>| IV | Select: S $= -15 + \frac{7.5}{2} = -11.25$, E $= -17.5$ → **S** | B1 | $-10$ | $Q(A1,S) \approx -13.3$, $N = 3$ |
>>
>>E is stuck at $-17.5$, while S stays around $-15$ plus its bonus. With this $Select$ (no $\ln N(n)$ term, as in chapter 5) the bonus of E never grows, so E is never tried again and MCTS returns **S**: the wrong action.
>>
>>With stochastic outcomes, a single unlucky sample can hide the best action: $Select$ needs **sufficient exploration**.
