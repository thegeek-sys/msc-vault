---
Class: "[[Artificial Intelligence]]"
Sem: WiSe 26/27
---
---
## Index
- [[#Introduction|Introduction]]
	- [[#Introduction#What to learn?|What to learn?]]
- [[#Generalization|Generalization]]
	- [[#Generalization#Per-task learning|Per-task learning]]
	- [[#Generalization#Per-domain learning|Per-domain learning]]
	- [[#Generalization#Forms of generalization in symbolic planning|Forms of generalization in symbolic planning]]
- [[#Learning heuristic functions|Learning heuristic functions]]
	- [[#Learning heuristic functions#Training data generation: a closer look|Training data generation: a closer look]]
- [[#Example approach|Example approach]]
	- [[#Example approach#Heuristic value representation|Heuristic value representation]]
	- [[#Example approach#NN hyperparameters|NN hyperparameters]]
	- [[#Example approach#Training data selection|Training data selection]]
	- [[#Example approach#Comparison to the teacher: GBFS with $h^{NN}$ vs. $h^{FF}$|Comparison to the teacher: GBFS with $h^{NN}$ vs. $h^{FF}$]]
- [[#Learning action policies|Learning action policies]]
	- [[#Learning action policies#Action policies|Action policies]]
	- [[#Learning action policies#Stochastic action policies and ensuring applicability|Stochastic action policies and ensuring applicability]]
	- [[#Learning action policies#Wrap-up|Wrap-up]]
- [[#ASNets|ASNets]]
	- [[#ASNets#Key observation|Key observation]]
	- [[#ASNets#ASNet structure|ASNet structure]]
	- [[#ASNets#Action modules|Action modules]]
	- [[#ASNets#Fact modules|Fact modules]]
	- [[#ASNets#ASNet hyperparameters|ASNet hyperparameters]]
	- [[#ASNets#Results snapshot|Results snapshot]]
- [[#Summary|Summary]]
---
## Introduction
What makes it **easy** is that we already have tools that compute (optimal) plans from the symbolic model. So the training data can be generated automatically, which is perfect for **supervised learning**: the planner acts as the **teacher**.

What makes it **hard** is the level of generality required. In ML, and in particular in RL, we usually assume a fixed environment and a fixed goal for the agent. In symbolic planning, instead, we ideally want **fully general** tools that work on any problem.

### What to learn?
There are two natural candidates:
- **heuristic functions** → instead of deriving $h$ from relaxations of the symbolic model, we can **learn** $h$ from training data
- **action policies** → a function $\pi$ from states to actions, i.e. a universal plan telling us what to do in any state
---
## Generalization
When we learn a heuristic $h$ or a policy $\pi$ for planning, the key question is: **on which states and tasks should the learned function work?** The answer defines the *generalization* capability we require.

### Per-task learning
**Minimal generalization capability** (when learning $h$ or $\pi$):
- generalize over all states $s$ in $\Theta_\Pi$ (the state space of $\Pi$) → we need to be able to apply $h$ / $\pi$ to **arbitrary states**, not only to the ones seen during training
- RL generally addresses this same setting (one fixed environment, learn to act in any of its states)
- in symbolic planning, however, we can do **much** more

### Per-domain learning
The **domain** (variable schemas and action schemas) is common to **all** its tasks, which are called **instances**. Each instance only changes the objects, the initial state and the goal. So we can learn something that works for the whole domain → **per-domain learning**.

>[!example]
>A per-domain heuristic for Blocksworld must work for an instance with 3 blocks and goal "$a$ on $b$ on $c$", but also for an instance with 50 blocks and a completely different goal, even if it was never seen during training. The number of objects changes, so even the number of variables $|V|$ and actions $|A|$ of the grounded task changes.

### Forms of generalization in symbolic planning
**The generalization hierarchy** (from easiest to hardest):
1. **Per-task** → fix the task (domain, objects, initial state, goal)
	- generalization over $s \in \Theta_\Pi$ (fixed task, but the states may be up to $\prod_{v \in V} |D_v|$)
2. **Per-task and goal** → fix the task except for the goal (domain, objects, initial state)
	- generalization over $s \in \Theta_{\Pi'}$ for all $\Pi'$ that differ from $\Pi$ only in the goal
3. **Per-domain** → fix only the domain (variable schemas, action schemas)
	- generalization over $s \in \Theta_\Pi$ for all $\Pi$ that are instances of the domain

Each level includes the previous one: what is fixed becomes less and less, so the learned function must work on more and more situations.

>[!summary] Domain vs. instance vs. task (FDR)
>An FDR task is $\Pi = (V, A, c, I, G)$, where $V$ is a set of state variables, each $v \in V$ with a finite **value set** $D_v$ (in FDR it is usually called the *domain* of $v$, not to be confused with the planning domain).
>
>- **domain** → general description, parametrized by objects $x, y$:
>	- which **kinds** of variables exist (*variable schemas*): $pos(x)$ = where block $x$ is, $clear(x) \in \{\top, \bot\}$
>	- how actions work (*action schemas*: preconditions, effects, costs), e.g. $move(x, y)$: pre $pos(x) = \text{table}$, $clear(x) = \top$, $clear(y) = \top$; eff $pos(x) = y$, $clear(y) = \bot$
>	- common to **all** instances
>- **instance** → the concrete situation: which **objects** exist, the initial state $I$ and the goal $G$
>- **grounding** → instantiate the schemas with all the objects, obtaining the concrete $V$ and $A$
>
>>[!example]
>>| | 3 blocks $\{a, b, c\}$ | 50 blocks |
>>|---|---|---|
>>| variable schemas | $pos(x)$, $clear(x)$ → $2$ | $2$ |
>>| variables $V$ | $pos(a), pos(b), pos(c)$, $clear(a), clear(b), clear(c)$ → $6$ | $100$ |
>>| value set of $pos(x)$ | $\{\text{table}\} \cup$ the other blocks, e.g. $D_{pos(a)} = \{\text{table}, b, c\}$ → $3$ values | $50$ values |
>>| actions $move(x, y)$ | $3 \cdot 2 = 6$ | $50 \cdot 49 = 2450$ |
>>
>>The schemas are identical (each schema generates one variable per object), but with more objects there are **more variables**, their **value sets are larger**, and there are **more actions**.
>
>**What is fixed at each level of generalization**
>
>| | Per-task | Per-task and goal | Per-domain |
>|---|---|---|---|
>| variable schemas, action schemas, costs | fixed | fixed | fixed |
>| objects (→ variables $V$, value sets $D_v$, actions $A$) | fixed | fixed | **vary** |
>| initial state $I$ | fixed | fixed | **varies** |
>| goal $G$ | fixed | **varies** | **varies** |
>| state $s$ where $h$ / $\pi$ is applied | **varies** | **varies** | **varies** |
>
>The jump from per-task-and-goal to per-domain is the hardest because the objects change: the task changes **size** (number of variables, size of their value sets, number of actions), so the learned function must accept inputs of different dimensions.

---
## Learning heuristic functions

>[!info] **Definition** (Supervised learning of heuristic functions)
>$$v = h(s, W)$$
>where:
>- $v$ is the (output) *heuristic value*
>- $s$ is the (input) *state*
>- $W$ are the *weights*, i.e. the parameters of the ML model
>
>Learning means adjusting the weights $W$ based on the training data $\mathcal{T} = \{(s_1, v_1), \dots, (s_N, v_N)\}$, so as to predict the output of $h^{*}$.
>
>>[!tldr]
>>- **training data** → example state/value pairs $(s_i, v_i)$ where $v_i = h^{*}(s_i)$, i.e. the cost of an optimal plan from $s_i$ to the goal
>>- **goal** → given new states $s \notin \{s_1, \dots, s_N\}$, predict $v = h^{*}(s)$, i.e. we want $h(s, W) = h^{*}(s)$

Since $v$ is a number, this is a **regression** problem (e.g. trained with the squared error).

>[!info]
>Training data can be generated by off-the-shelf **optimal planners**: run an optimal planner (e.g. A\* with an admissible and consistent heuristic) from $s_i$, and the cost of the plan it returns is exactly $h^{*}(s_i)$. So, unlike in many ML applications, we don't need humans to label the data.

### Training data generation: a closer look
**Training data generation scheme**, one for each level of the hierarchy:
1. generate $\mathcal{T}$ for $\Pi$, **sampling states**
2. generate $\mathcal{T}$ for $\Pi$, with states extended with "goal-predicates" (e.g. $\text{is-goal-on}(A, B)$). Sample **combinations of states and goals**.
3. generate $\mathcal{T}$ for **small example instances** $\Pi$. Sample combinations of instance size, states, and goals

where:
- *goal-predicates (2)* → if the goal can change, $h$ must know which goal it is estimating the distance to: the same state can be close to one goal and far from another. So the input is not just the state, but the state plus a description of the goal (e.g. $\text{is-goal-on}(A, B)$ is true if "$A$ on $B$" is part of the goal)
- *small instances (3)* → optimal planners can only solve small instances, so $h^{*}$ can be computed only for those. The learned $h$ must then generalize to larger instances never seen during training

>[!warning]
>Many **hyperparameters** regarding how to sample: how many states, which states (random? along optimal plans?), which goals, which instance sizes, … The choice strongly affects what the model learns.

---
## Example approach
- **generalization level** → fixed instance (per-task)
- **teacher planner** → GBFS with $h^{FF}$ 
- **training data generation** → random walk from the initial state $I$ to some state $s$ (this only produces a varied starting state, the goal $G$ stays the same), run the teacher planner from $s$ to $G$, select all states $s_i$ along the plan found, with $v_i$ = remaining plan length (cost of the plan from $s_i$ to $G$); this corresponds to “entire-plan” in [[#Training data selection]].
- **model** → $h^{NN}$, a feed-forward NN. The input is a vector of Booleans (the facts of the state, $1$ if true and $0$ if false). The hidden layer sizes scale in equal steps from $|\text{input}|$ to $|\text{output}|$
- **loss** → mean squared error, in mini-batch training (for all output representations, see next section)
- **evaluation** → in terms of **coverage**, i.e. the percentage of benchmark tasks solved by search using the learned heuristic

>[!warning]
>The teacher is GBFS with $h^{FF}$, which is **not** an optimal planner. So the labels $v_i$ are the lengths of the plans it finds, not exactly $h^{*}(s_i)$.
>
>>[!question] We are trying to learn an heuristic, why don’t we just use $h^{FF}$ as teach planner?
>>Because in this case the NN will just learn how to imitate $h^{FF}$, and in the best case scenario it would become equal to $h^{FF}$ but much slower to compute.
>
>The learned $h^{NN}$ approximates "what the teacher would do", which is cheaper to compute and still good enough for satisficing planning.

>[!info] Capiamo
>![[bangdesk.gif]]
>A **random walk** applies random actions starting from $I$, so it reaches states different from the initial one. This way the training data covers more of the state space than just the plans from $I$.
>
>![[Pasted image 20261203201024.png|500]]

### Heuristic value representation
**How to represent the output?**
- **reg** → regression, a single output neuron that directly gives $v$
- **cls-OH** → classification, **one-hot** encoding: one output per possible value, the correct output $v$ is $1$ and all others are $0$ (up to the maximum $v$ in the training data)
- **cls-U** → classification, **unary** encoding: all outputs $\leq v$ are $1$, all others are $0$ (up to the maximum $v$ in the training data)

>[!info] Capiamo
>![[bangdesk.gif]]
>
>|Codifica|Target ($v=3$)|Risposta 4|Errore|Risposta 5|Errore|
>|---|---|---|---|---|---|
>|reg|$3$|$4$|$1=(3-4)^{2}$|$5$|$4=(3-5)^{2}$|
>|cls-OH|$(0,0,1,0,0)$|$(0,0,0,1,0)$|$2$|$(0,0,0,0,1)$|$2$|
>|cls-U|$(1,1,1,0,0)$|$(1,1,1,1,0)$|$1$|$(1,1,1,1,1)$|$2$|
>
>- **reg**: l'errore cresce con la distanza, quindi la rete "sa" che 4 è più vicino a 3 di quanto lo sia 5
>- **cls-OH**: l'errore è **lo stesso** per 4 e per 5. Le classi non hanno un ordine, quindi per la rete sbagliare di poco o di tanto è uguale
>- **cls-U**: come reg, l'errore cresce con la distanza, perché la codifica conserva l'ordine
>  
>Perché l'unary funziona meglio? Con il one-hot i valori sono classi senza ordine: sbagliare $3$ dicendo $4$ è un errore grave quanto dire $50$, perché in entrambi i casi la classe è sbagliata. Con l'unary, invece, $3 = (1,1,1,0,0)$ e $4 = (1,1,1,1,0)$ differiscono in un solo output, mentre $3$ e $5$ in due: la codifica contiene l'**ordine** dei valori, quindi la loss punisce di più gli errori più grandi. In più resta un problema di classificazione, che nell'esperimento si allena meglio della regressione.

**Performance** (coverage, %):
![[Pasted image 20261203201859.png|400]]

Hence **cls-U** is the default from now on.

### NN hyperparameters
**Varying the number of hidden layers and the activation function** (coverage, %):
![[Pasted image 20261203202123.png|518]]

- **no hidden layers** → very bad (a single-layer network can only represent linearly separable functions)
- **too many hidden layers** → too slow as a heuristic function: $h$ is evaluated on every expanded state, so a slow $h$ means fewer states expanded in the time limit
- **1 and 3 hidden layers** → good trade-offs (3 is used as default)
- **ReLU** slightly worse than sigmoid (hence sigmoid default)

### Training data selection
**What's the issue?** States on the same plan are **highly correlated**: they are consecutive states, very similar to each other, with values $v, v-1, v-2, \dots$. Using the entire plan gives a lot of training data, but much of it is redundant.

- **entire-plan** → all states along each plan (the entire path from randomly selected $s$ to $G$, the setup described above)
- **random-state** → select one random state from each plan trace → no correlation, but less training data
- **init-state** → select only the sampled state itself ($s_{i}$, the start of each plan) → might serve to have more high heuristic values in the training data

**Performance** (coverage, %):
![[Pasted image 20261203203206.png|524]]

Hence **random-state** is the default from now on.

### Comparison to the teacher: GBFS with $h^{NN}$ vs. $h^{FF}$
![[Pasted image 20261203203301.png]]

- **coverage comparable** → $92.2$ vs. $91.6$ on average
- **heuristic function way better informed** → about $7\times$ fewer expansions ($1413$ vs. $10118$): the learned $h^{NN}$ guides the search much better than its own teacher
- **but way slower** → about $8\times$ fewer expansions per second ($357$ vs. $2940$): evaluating a NN on each state costs much more than computing $h^{FF}$
- **highly complementary in runtime** → depending on the domain one or the other wins, so they could be combined

>[!info]
>The NNs are run on **CPUs** here, for "fairness" reasons (the traditional notion: same computational resources for every solver involved). Using GPUs, the picture may change.

---
## Learning action policies
Instead of learning a heuristic $h$ (which is then used inside a search), we can directly learn a **policy** $\pi$ that tells which action to apply in each state. Following the policy from $I$ gives a plan, without any search.

### Action policies

>[!info] **Definition** (Action policy)
>Let $\Theta = (S, A, c, T, I, S^G)$ be a state space. An **action policy**, short **policy**, for $\Theta$ is a function $\pi : S \to A$, where $\pi(s) \in A(s)$ for every $s \in S$.
>
>- we assume that $A(s) \neq \emptyset$ for all $s$. This is without loss of generality: we can always add an action with empty precondition and irrelevant effect, which is applicable everywhere
>- how to ensure that the learned $\pi$ satisfies $\pi(s) \in A(s)$? (see next section)

>[!info] **Definition** (Optimal policy)
>We denote by $c^{\pi}(s) \in \mathbb{R}^{+}_{0} \cup \{\infty\}$ the cost of the plan induced by executing $\pi$ starting from $s$, or $\infty$ if that execution does not yield a plan. We say that $\pi$ is **optimal** if $c^{\pi}(s) = h^{*}(s)$ for all states $s$. We sometimes denote $\pi^{*}$ to indicate that a policy is optimal.
>
>>[!tldr]
>>Policies select applicable actions. Optimal policies yield optimal plans.

>[!info]
>$c^{\pi}(s) = \infty$ happens when following $\pi$ never reaches the goal, e.g. because it goes into a loop or into a dead end.

### Stochastic action policies and ensuring applicability

>[!info] **Definition** (Stochastic action policy)
>Let $\Theta = (S, A, c, T, I, S^G)$ be a state space. Denote by $\mathcal{D}(A)$ the set of probability distributions over $A$. A **stochastic action policy**, short **stochastic policy**, for $\Theta$ is a function $\hat{\pi} : S \to \mathcal{D}(A)$ where, for every $s \in S$, $\sum_{a \in A(s)} \hat{\pi}(s, a) = 1$ (denoting $\hat{\pi}(s)(a)$ as $\hat{\pi}(s, a)$).

Stochastic policies return **probability distributions over $A(s)$**: all the probability is on applicable actions.

>[!info] Structure of policies $\pi$, $\hat{\pi}$
>$$\hat{\pi} := \text{softmax}[A(s)] \circ \hat{\pi}_0 \qquad \pi(s) := \arg\max_{a} \hat{\pi}(s, a)$$
>- **stochastic policy $\hat{\pi}$** → $\hat{\pi}_0$ estimates action values (one score per action), then $\text{softmax}[A(s)]$ applies a **masked softmax** (softmax over only $a \in A(s)$) to these
>- **policy $\pi$** → $\text{softmax}[A(s)]$ ensures $\sum_{a \in A(s)} \hat{\pi}(s, a) = 1$, hence $\pi(s) \in A(s)$
>
>$(g \circ f)(x) = g(f(x))$.

>[!example] Masked softmax
>Actions $A = \{a_1, a_2, a_3, a_4\}$, applicable in $s$: $A(s) = \{a_1, a_3\}$.
>- $\hat{\pi}_0$ gives the scores $(2,\ 5,\ 1,\ 0)$
>- the masked softmax ignores $a_2$ and $a_4$ (not applicable) and normalizes only over $a_1, a_3$: $e^{2} \approx 7.39$, $e^{1} \approx 2.72$, sum $\approx 10.11$
>- result: $\hat{\pi}(s) = (0.73,\ 0,\ 0.27,\ 0)$
>- $\pi(s) = \arg\max_a \hat{\pi}(s, a) = a_1$
>
>Even if $a_2$ has the highest score, it gets probability $0$ because it is not applicable. So the policy can never choose an inapplicable action.

**Training**: train $\hat{\pi}$! It is a **classification** problem, where the classes are the actions. With $y_a \in \{0, 1\}$ indicating whether $a$ is the correct output for $s$:
- **squared error** → $\sum_{a \in A(s)} (y_a - \hat{\pi}(s, a))^2$
- **cross-entropy error** → $-\sum_{a \in A(s)} \Big( y_a \log \hat{\pi}(s, a) + (1 - y_a) \log(1 - \hat{\pi}(s, a)) \Big)$

These are the same classification losses of chapter 12, where the probabilities $p_c$ are now $\hat{\pi}(s, a)$ and the one-hot vector $y$ marks the correct action. We train the stochastic policy $\hat{\pi}$ (continuous, so it has gradients) and then use the deterministic $\pi$ obtained with $\arg\max$.

### Wrap-up

>[!info] **Definition** (Supervised learning of action policies)
>$$a = \pi(s, W)$$
>where:
>- $a$ is the (output) *action* to be taken
>- $s$ is the (input) *state* of the environment
>- $W$ are the *weights*, i.e. the parameters of the ML model
>
>Learning means adjusting the weights $W$ based on the training data $\mathcal{T} = \{(s_1, a_1), \dots, (s_N, a_N)\}$, so as to predict the likelihood $\hat{\pi}(s, a, W)$ of actions being optimal; choose $\pi(s, W)$ by $\arg\max_{A(s)} \hat{\pi}(s, a)$.
>
>>[!tldr]
>>- **training data** → example state/action-set pairs $(s_i, a_i)$ where $a_i$ is an optimal action in $s_i$
>>- **goal** → given new states $s \notin \{s_1, \dots, s_N\}$, predict an optimal action $a = \pi^{*}(s)$, i.e. we want $\pi(s, W) = \pi^{*}(s)$

Training data can be generated by off-the-shelf **optimal planners**: run an optimal planner from $s_i$, and the first action of the optimal plan it returns is an optimal action $a_i$ for $s_i$.

>[!warning] $h$ vs. $\pi$
>- learning $h$ → **regression** (predict a number, $h^{*}(s)$), then $h$ is used inside a search
>- learning $\pi$ → **classification** (predict which action, $\pi^{*}(s)$), then $\pi$ can be executed directly

---
## ASNets
**Approach**: Toyer et al. (2018, 2020), state-of-the-art learned policies. The goal is **per-domain** generalization: one policy that works on every instance of the domain, whatever the number of objects.

The problem (see [[#Generalization]]): with a normal feed-forward NN the input and output size depend on the number of facts and actions, so a network trained on one instance cannot even be applied to an instance with more objects. ASNets solve this by building the network **from the structure of the domain**.

### Key observation

>[!info] PDDL domain: relatedness in terms of predicates
>```
>(:predicates (at ?x ?y) (in ?x ?y))
>(:action load
>  :parameters (?x ?y ?z)
>  :precondition (and (at ?x ?z) (at ?y ?z))
>  :effect (and (in ?y ?x) (not (at ?y ?z))))
>(:action drive
>  :parameters (?x ?y ?z)
>  :precondition (at ?x ?y)
>  :effect (and (at ?x ?z) (not (at ?x ?y))))
>```
>A logistics-like domain: trucks ($?x$ in `drive`) move between locations, packages are loaded into trucks.

**Notation**:
- action $a$ **relates** to fact $p$, $Rel(a, p)$, if $p \in pre_a \cup add_a \cup del_a$ (the fact appears somewhere in the action)
- $AS(a)$ is the **action schema** of $a$, $Pr(p)$ is the **predicate** of $p$
- action schema $A$ relates to predicate $P$, $Rel(A, P)$, if $Rel(a, p)$ for at least one pair $(a, p)$ with $AS(a) = A$ and $Pr(p) = P$

>[!example] Relatedness in the grounded task
>```
>(in P1 T1)                              (in P2 T1)
>load(P1 T1 A)                           load(P2 T1 A)
>  precondition (at P1 A) (at T1 A)        precondition (at P2 A) (at T1 A)
>  effect (in P1 T1) (not (at P1 A))       effect (in P2 T1) (not (at P2 A))
>drive(T1, A, B)                         drive(T2, C, D)
>  precondition (at T1 A)                  precondition (at T2 C)
>  effect (at T1 B) (not (at T1 A))        effect (at T2 D) (not (at T2 C))
>```

The two key properties:
- **if $Pr(p) = Pr(p')$** → $p$ and $p'$ have the **same number of action schemas** some of whose (ground) actions relate to $p$ / $p'$
	- e.g. for $(\text{in P1 T1})$ and $(\text{in P2 T1})$, only `load` actions are related
- **if $AS(a) = AS(a')$** → $a$ and $a'$ have the **same number of related (ground) facts**: the corresponding groundings of the predicates appearing in $AS(a)$
	- e.g. each of $\text{drive(T1, A, B)}$ and $\text{drive(T2, C, D)}$ has exactly 2 related ground facts, namely $(\text{at T1 A})$ and $(\text{at T1 B})$, respectively $(\text{at T2 C})$ and $(\text{at T2 D})$

So all the ground actions of the same schema "look the same" (same number and kind of related facts), and all the ground facts of the same predicate "look the same" (related to the same action schemas). This holds in **every** instance of the domain, whatever the objects.

### ASNet structure
![[Pasted image 20261203205854.png]]

- fixed number $L$ of layers: **action layers** $\mathbf{A}^l$ and **proposition layers** $\mathbf{P}^l$, alternating (action layer 1, proposition layer 1, action layer 2, …, proposition layer $L$, action layer $L+1$)
- for each given (training/test) instance of the domain, instantiate the network with **all ground facts/actions**: one module per ground action in every action layer, one module per ground fact in every proposition layer
- **action module** $a^l \in \mathbf{A}^l$ → its input $\vec{in}^l_a$ (is a vector) receives the outputs of the $p^{l-1} \in \mathbf{P}^{l-1}$ such that $Rel(a, p)$. Weights $\vec{w}^l_{AS(a)}$ are **learned per action schema**
- **fact module** $p^l \in \mathbf{P}^l$ → its input $\vec{in}^l_p$ receives the outputs of the $a^{l-1} \in \mathbf{A}^{l-1}$ such that $Rel(a, p)$, separated into bins by action schemas $A$, pooling over $a$ within each $A$. Weights $\vec{w}^l_{Pr(p)}$ are **learned per predicate**
- the last action layer outputs $\hat{\pi}(s, a, W)$, one value per ground action (with the masked softmax of [[#Stochastic action policies and ensuring applicability]])

>[!info]
>The connections follow $Rel$: an action module is connected only to the facts it uses, a fact module only to the actions that use it. So the network is not fully connected, but shaped like the planning task itself.

### Action modules
>[!info] Action module $a^l \in \mathbf{A}^l$
>![[Pasted image 20261203210122.png]]
>
>$$out^l_a = g\left( \vec{w}^l_{AS(a)} \cdot \vec{in}^l_a + b^l_{AS(a)} \right)$$
>- **input** → $\vec{in}^l_a = (out^{l-1}_{p_1}, \dots, out^{l-1}_{p_m})$, where $p_1, \dots, p_m$ are the facts with $Rel(a, p_i)$, and $out^{l-1}_{p_i}$ is the respective output
>- **learned** → weight vector $\vec{w}^l_{AS(a)}$ and bias $b^l_{AS(a)}$, **shared** across all domain instances, for all modules $a^l_0 \in \mathbf{A}^l$ such that $AS(a_0) = AS(a)$. This works because they all have the same number of related facts (see the key observation)
>- **activation function** $g$ → can be chosen freely
>- **output** → $out^l_a$

>[!info] Capiamo
>![[bangdesk.gif]]
>Ogni modulo funziona come un neurone normale: **più input, un output**.
>- **input** → uno per ogni modulo collegato nel layer precedente (vettore)
>- **output** → un solo valore $out^l_a$, **copiato** verso tutti i moduli collegati nel layer successivo
>- ai bordi: l'action layer $1$ riceve le *input features* (stato e goal), e l'action layer $L+1$ produce il valore finale di ogni azione, che con la masked softmax diventa $\hat{\pi}(s, a, W)$
>
>**Il bias.** È un numero imparato che si aggiunge alla somma pesata prima di $g$:
>$$out = g\big(\underbrace{w_1 x_1 + w_2 x_2 + \dots}_{\text{somma pesata}} + \underbrace{b}_{\text{bias}}\big)$$
>Non moltiplica nessun input: serve a **spostare la soglia** in cui il neurone si "accende". È la stessa cosa della soglia $t$ della step function nel capitolo 12: il neurone AND, $a_1 + a_2 \geq 1.5$, equivale a $a_1 + a_2 - 1.5 \geq 0$, cioè bias $b = -1.5$ e soglia $0$.
>
>Senza bias, con tutti gli input a $0$, l'output sarebbe sempre $g(0)$ qualunque siano i pesi (come una retta $y = wx$ che passa per forza dall'origine). Con il bias la rete può alzare o abbassare questo punto, come in $y = wx + b$.
>
>Nelle ASNets anche il bias è **condiviso**: un $b^l_{AS(a)}$ per ogni action schema e per ogni layer, e un $b^l_{Pr(p)}$ per ogni predicato e per ogni layer.

### Fact modules

>[!info] Fact module $p^l \in \mathbf{P}^l$
>![[Pasted image 20261203210851.png]]
>
>$$out^l_p = g\left( \vec{w}^l_{Pr(p)} \cdot \vec{in}^l_p + b^l_{Pr(p)} \right)$$
>- **input** →
>$$\vec{in}^l_p = \begin{pmatrix} pool\{out^{l-1}_a \mid AS(a) = A_1\} \\ \vdots \\ pool\{out^{l-1}_a \mid AS(a) = A_m\} \end{pmatrix}$$
>where $A_1, \dots, A_m$ are the action schemas with $Rel(A_i, Pr(p))$, and $a$ are all the concrete actions (e.g. $drive(T_{1},A,B)$ and $drive(T_{2},B,C)$ are the same action schema). Pooling: element-wise $\max$
>- **learned** → $\vec{w}^l_{Pr(p)}$ and $b^l_{Pr(p)}$, **shared** across all domain instances, for all modules $p^l_0 \in \mathbf{P}^l$ such that $Pr(p_0) = Pr(p)$. This works because they all have the same number of related action schemas (see the key observation)
>- **activation function** $g$ → can be chosen freely
>- **output** → vector $out^l_p$

>[!info] Capiamo
>![[bangdesk.gif]]
>Perché nei fact module serve il pooling e negli action module no?
>- un'azione ha **sempre** lo stesso numero di fatti collegati (es. ogni `drive` ne ha 2), quindi il suo input ha sempre la stessa lunghezza e un unico vettore di pesi per schema va bene (ogni action module è una azione concreta quindi si sa precisamente quali sono i fatti collegati)
>- un fatto, invece, può essere collegato a un numero **variabile** di azioni dello stesso schema: ad esempio $(\text{at T1 A})$ è collegato a un `drive` per ogni possibile destinazione, e le destinazioni dipendono da quante location ci sono nell'istanza. Quello che resta fisso è il numero di **schemi** collegati
>
>![[Pasted image 20261203212059.png]]
>
>Il pooling risolve il problema: per ogni schema prende il $\max$ su tutte le azioni di quello schema, qualunque sia il loro numero, e restituisce un solo valore. Così l'input di un fact module ha una componente per schema, cioè sempre la stessa lunghezza.
>
>Il risultato è che il **numero di pesi** dipende solo dal dominio (un vettore per schema e uno per predicato, per ogni layer), mentre il **numero di moduli** cresce con l'istanza. È lo stesso principio del parameter sharing nelle CNN: lì lo stesso filtro si applica in ogni posizione dell'immagine, qui gli stessi pesi si applicano a ogni azione dello stesso schema e a ogni fatto dello stesso predicato. Per questo la stessa rete funziona su istanze di qualsiasi dimensione.

### ASNet hyperparameters
![[Pasted image 20261203205854.png]]

- **number $L$ of layers** → trades off size/complexity vs. ability to see long-range dependencies (information moves by one step of $Rel$ per layer, so with $L$ layers a module "sees" only facts and actions up to $L$ steps away)
- **training data generation** → arbitrary-instance, as in [[#Training data generation a closer look]] (small instances, sampling instance size, states and goals)
- **loss function** → cross-entropy loss, as in [[#Stochastic action policies and ensuring applicability]]

### Results snapshot
![[Pasted image 20261203212602.png]]

Coverage over runtime (hours), compared with symbolic planners (A* with admissible and inadmissible heuristics, GBFS, LAMA-first). The brown dashed line is the number of instances.

→ ASNets **beat purely symbolic planners in some domains**.

---
## Summary
|                    | $h^{NN}$ (Ferber et al.)                                            | ASNets (Toyer et al.)                                                                      |
| ------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| *cosa impara*      | un'euristica $h$ (un numero: quanto manca al goal)                  | una policy $\pi$ (quale azione fare)                                                       |
| *tipo di problema* | stima di un valore (con codifica cls-U)                             | classificazione sulle azioni                                                               |
| *generalizzazione* | istanza fissa (per-task)                                            | intero dominio (per-domain)                                                                |
| *architettura*     | feed-forward **fully connected**, generica                          | rete **costruita dalla struttura del dominio**: un modulo per ogni azione e fatto concreti |
| *input*            | vettore di Booleani, uno per fatto: lunghezza fissa                 | input features di stato e goal, che entrano nei moduli del primo action layer              |
| *output*           | vettore cls-U → un valore $h$                                       | $\hat{\pi}(s, a, W)$ per ogni azione, con masked softmax                                   |
| *pesi*             | uno per ogni collegamento: il numero dipende dall'istanza           | condivisi per action schema e per predicato: il numero dipende solo dal dominio            |
| *training data*    | random walk + GBFS con $h^{FF}$, uno stato per piano (random-state) | istanze piccole, campionando dimensione, stati e goal (slide 14, schema 3)                 |
| *loss*             | MSE in mini-batch                                                   | cross-entropy                                                                              |
| *uso*              | dentro una ricerca (GBFS) al posto di $h^{FF}$                      | si segue la policy                                                                         |

---

- In symbolic planning, **off-the-shelf planners** can be leveraged as **teachers** for supervised learning of heuristic functions and action policies
- A key issue here is the **degree of generalization**, over 1. states, 2. states and goals, or 3. entire domains
- One can use simple **feed-forward networks** to learn competitive heuristic functions generalizing over states
- **Action policies** map states to applicable actions, **stochastic action policies** map states to probability distributions over applicable actions
- Simple design and training methods for policies satisfy the **applicability constraints**, and account for the possibility of **several optimal actions**
- **ASNets** leverage fixed relations between predicates and action schemas at PDDL domain level for **parameter sharing** in a planning-specific neural architecture. This way one can learn competitive action policies generalizing over **entire domains**

>[!question]- Quiz: what's so hard about hierarchy levels 2 and 3?
>Recall: 1. fixed instance (fix the task), 2. fixed instance, arbitrary goal (fix the task except for the goal), 3. arbitrary instance (fix only the domain).
>- **level 2** → we now need to learn for all possible combinations of state **and** goal ⇒ learning space size $2^{2|P|}$ instead of $2^{|P|}$ (both the state and the goal are subsets of $P$)
>- **level 3** → **infinite** learning space: we must learn something on the training instances that generalizes to (arbitrarily much) **larger** instances
>
>Note the difference even to extremely challenging games like Chess and Go: there the size (number of objects) and the goal are fixed.

>[!question]- Quiz: how can it happen that an action policy execution from a state does not yield a plan?
>(A) the policy does not reach the goal · (B) the policy stops in a non-goal state · (C) the policy runs into a dead-end · (D) the policy trace forms a non-goal **Lasso**
>
>- **(B) is wrong** → we assume that every state has at least one applicable action ($A(s) \neq \emptyset$), and the policy always keeps selecting actions, so it never stops
>- **(A), (C)** → these are ways of describing non-plan policy paths, but they are special cases of the true answer
>- **(D) is exactly right** → the only way an infinite execution trace can fail to reach the goal is by running into a **circle** at some point, forming a "Lasso" shape (a path followed by a loop) that contains no goal state
>
>This is why $c^{\pi}(s) = \infty$ in the definition of the [[#Action policies|optimal policy]]: a deterministic policy that enters a loop repeats it forever. The state space is finite, so an infinite trace must eventually revisit a state.