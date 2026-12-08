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

![[Pasted image 20261208214338.png|575]]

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
- **a discount factor** $\gamma$ → rewards obtained later count less

>[!warning]
>Despite $\gamma \in (0, 1)$, the slides use $\gamma = 1$ for some simple example illustrations.

### Action policies in dMDPs
>[!info] **Definition** (Action policy)
>Let $\Theta = (S, A, T, I, R, \gamma)$ be a dMDP. An **action policy**, short **policy**, for $\Theta$ is a **partial** function $\pi : S \rightharpoonup A$, where $\pi(s) \in A(s)$ for every $s \in dom(\pi)$ ($dom(f)$ being the domain of function $f$).
>
>A **stochastic (action) policy** for $\Theta$ is a partial function $\hat{\pi} : S \rightharpoonup \mathcal{D}(A)$ where, for every $s \in dom(\pi)$, $\sum_{a \in A(s)} \hat{\pi}(s, a) = 1$ (denoting $\hat{\pi}(s)(a)$ as $\hat{\pi}(s, a)$).

- solutions to all classes of MDPs considered here are **non-stochastic** policies $\pi$. Stochastic policies $\hat{\pi}$ are considered only as a form of search guidance (as in MCTS)
- partial functions are permitted here, differently from classical planning (chapter 13), because for MDPs a policy is the solution to a **single task**, rather than a generalizing solution. For that purpose $\pi$ need only be **closed**

>[!info] **Definition** (Closed policy, envelope)
>Let $\Theta$ be a dMDP, and $\pi$ a policy for $\Theta$. The states reachable in $\Theta$ from $s \in S$ under $\pi$ are denoted $S|_\pi(s)$. $\pi$ is **closed in $s$** if $dom(\pi) \supseteq S|_\pi(s)$. For such $\pi$, the **policy envelope** $\Theta|_\pi(s)$ is the sub-dMDP of $\Theta$ restricted to $S|_\pi(s)$ and the actions taken by $\pi$.

- **policy envelope** → the sub-space within which policy executions will move
- **solution for $\Theta$** → a policy closed in $I$ (acyclic plans in classical planning are a special case)

>[!note] Capiamo
>![[bangdesk.gif]]
>Una policy non deve dire cosa fare in **ogni** stato, ma solo in quelli in cui si può davvero finire seguendola. Partendo da $s$ e applicando $\pi$, le transizioni probabilistiche possono portare in vari stati: l'insieme di tutti quelli raggiungibili è $S|_\pi(s)$. Se $\pi$ è definita su tutti questi stati, è **closed**: qualunque cosa succeda, la policy sa sempre cosa fare. Gli stati irraggiungibili si possono ignorare.

### Racetrack as a dMDP
![[PLACEHOLDER slide 12 - racetrack map]]

- $S$ → map position $(x, y)$ × discrete velocity $(dx, dy)$, plus $\top$ finish, $\bot$ crash, $\dashv$ terminated
- $A$ → $\{N, S, E, W, -\}$ (change the velocity in