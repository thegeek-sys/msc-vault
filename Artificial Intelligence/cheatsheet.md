---
Class: "[[Artificial Intelligence]]"
Sem: WiSe 26/27
---
- espansione → sse nodo corrente è goal
- generazione → vicini del nodo espanso sono goal

| alg              | metodo                  | goal test   | cost update | duplicati     | complete                   | optimal                       |
| ---------------- | ----------------------- | ----------- | ----------- | ------------- | -------------------------- | ----------------------------- |
| DFS              | lifo (ricorsivo)        | espensione  | -           | -             | no (si se aciclico)        | no                            |
| BFS              | fifo                    | generazione | -           | open u closed | si (b finito)              | si (unit cost)                |
| UCS              | minimo g (=Dijkstra)    | espansione  | si          | open u closed | si (c > 0)                 | si                            |
| IDS              | DFS incrementando limit | espansione  | -           | -             | si                         | si (unit cost)                |
| GBFS             | minimo h                | espansione  | no          | open u closed | si (state space finito)    | no                            |
| A*               | minimo g+h              | espansione  | si          | open u closed | si                         | si (h consistent, goal-aware) |
| A* reopen        | minimo g+h              | espansione  | si          | open u closed | si                         | si (h admissible)             |
| MCTS             | sparse search           | -           | -           | -             | si (dipende da time limit) | si (dipende da time limit)    |
| rplan extraction | best supporter          | -           | -           |               | si                         | no                            |

>[!warning] A\* vs. A\* reopen
>![[Pasted image 20261201232943.png]]
>![[Pasted image 20261201232743.png]]
>
>A* reopen can reopen a node if g value is lower then the one used when we expanded the node

>[!warning] IDS goal test
>il goal test avviene al momento dell’espansione però e.g. se attualmente `limit=3` ma il goal si trova al livello 4, questo viene trovato a `limit=3` dato che per lo pseudocodice viene prima testato il goal e poi si verifica se se `limit=0` (per cutoff)
>
>sembra generazione

## summary
**Cap. 3 – Blind search**
- [ ] Generic Tree Search e Generic Graph Search (lo schema da cui derivano gli altri)
- [x] Breadth-First Search (goal test alla generazione)
- [x] Depth-First Search (ricorsiva, tree search)
- [x] Depth-Limited Search e Iterative Deepening Search
- [x] Uniform-Cost Search (equivalente a Dijkstra)
- [ ] Bidirectional search: compare solo nella tabella riassuntiva, non è trattata

**Cap. 4 – Heuristic search**
- [x] Greedy Best-First Search
- [x] A*, nella variante con duplicate elimination senza re-opening e in quella con re-opening

**Cap. 5 – Sparse search**
- [x] Hill climbing (gradient descent), anche con random walk
- [x] Monte-Carlo Tree Search, composta da TreePolicy, ExpandOne, RollOut e UpdatePath
- [x] UCT, cioè MCTS con la formula UCB nella Select, e le varianti guidate da policy ed euristiche

**Cap. 6 – Formalismi**
- [ ] Conversioni FDR→STRIPS e STRIPS→FDR (naïve e "clever")
- [ ] Algoritmi greedy per l'only-adds relaxation, che non danno un'euristica ammissibile
- [ ] Algoritmo NPSPACE per PlanEx: indovina le azioni e conta fino a 2^|P|

**Cap. 7 – Forward/backward**
- [x] Forward search
- [x] Backward search con la regressione, in versione STRIPS e FDR

**Cap. 8 – Critical-path heuristics**
- [ ] Programmazione dinamica iterativa per $h^m$
- [ ] Template di fixed point
- [ ] Planning graph per m = 1 e per m generico: solo "for reference"

**Cap. 9 – Delete relaxation**
- [ ] Greedy relaxed planning
- [ ] Programmazione dinamica per h^max (= h¹) e per h^add
- [ ] Calcolo della best-supporter function da h^max o h^add
- [ ] Relaxed plan extraction, che dà h^FF
- [ ] Helpful actions pruning
- [ ] Sistemi citati: HSP (GBFS + h^add), FF (enforced hill-climbing + h^FF + helpful actions), LAMA (GBFS a più code)

**Cap. 10–11 – Abstraction e PDB**
- [ ] Costruzione della PDB (computePDB): proiezione sintattica, ricerca completa in avanti, poi Dijkstra all'indietro dai goal
- [ ] Lookup della PDB con perfect hash
- [ ] Canonical (cliques) heuristic: compatibility graph, poi cricche massimali, poi il massimo delle somme