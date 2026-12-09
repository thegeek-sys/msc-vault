---
Class: "[[Artificial Intelligence]]"
Sem: WiSe 26/27
---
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
>>$dom(\pi) = \{A, B, C\}$, che contiene $\{A, B, C\}$ → **closed in A**. Comunque vada, la policy sa sempre cosa fare. Che non sia definita su D non importa, perché in D non ci si arriva.
>>
>>**Policy 2: definita solo su A e B.**  
>>$dom(\pi) = \{A, B\}$, che **non** contiene C → **non closed in A**. Il 20% delle volte finisci in C e la policy non ti dice cosa fare. L'esecuzione si blocca, e il valore $V^\pi(A)$ non si può calcolare.
>>
>>**Policy 3: definita solo su A e B, in un mondo senza rumore** (l'azione porta sempre in B).  
>>Ora $S|_\pi(A) = \{A, B\}$, perché C non è più raggiungibile. $dom(\pi) = \{A, B\}$ lo contiene → **closed in A**.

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
>>**Perché serve "Terminate" nella griglia.** Senza $\dashv$, l'agente potrebbe restare nella cella con reward $1$ e incassarla a ogni passo: con $\gamma = 0.5$ il valore sarebbe $1 + 0.5 + 0.25 + \dots = 2$. Con "Terminate" la reward $1$ si prende **una volta sola**, poi si va in $\dashv$: l'obiettivo è arrivarci, non restarci.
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

→ Nevertheless, there **are** algorithms that can find optimal policies **without** looking at all states in an MDP (heuristic search, see the LAO* section).