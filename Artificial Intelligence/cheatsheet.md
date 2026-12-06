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

- **espansione** → il goal test si fa sul nodo estratto dalla open list (prima di espanderlo)
- **generazione** → il goal test si fa sui figli appena generati
- **chiamata** (DFS/DLS/IDS ricorsivi) → il goal test si fa sul nodo all'ingresso della chiamata ricorsiva
- profondità = numero di azioni dalla radice (radice a profondità 0), come in Cap. 3 slide 37

## Algoritmi di ricerca

| alg                    | metodo                                                    | goal test                                             | cost update                                      | duplicati                   | complete                                                           | optimal                                    | tempo           | spazio          |
| ---------------------- | --------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------ | --------------------------- | ------------------------------------------------------------------ | ------------------------------------------ | --------------- | --------------- |
| DFS                    | LIFO (ricorsivo)                                          | chiamata                                              | -                                                | nessuno (tree search)       | no (sì se aciclico o con cycle check)                              | no                                         | O(b^m)          | O(b·m)          |
| DLS                    | DFS con limite l                                          | chiamata (nodi a prof. l testati ma non espansi)      | -                                                | nessuno                     | no                                                                 | no                                         | O(b^l)          | O(b·l)          |
| IDS                    | DLS con l = 0, 1, 2, …                                    | chiamata                                              | -                                                | nessuno                     | sì (b finito)                                                      | sì (unit cost)                             | O(b^d)          | O(b·d)          |
| BFS                    | FIFO                                                      | generazione (I testato prima del loop)                | -                                                | open ∪ closed               | sì (b finito)                                                      | sì (unit cost)                             | O(b^d)          | O(b^d)          |
| UCS                    | minimo g (= Dijkstra)                                     | espansione                                            | sì (replace in open)                             | open ∪ closed               | sì (b finito, c ≥ ε > 0)                                           | sì                                         | O(b^(1+⌊g*/ε⌋)) | O(b^(1+⌊g*/ε⌋)) |
| Bidirezionale (citata) | BFS avanti + BFS indietro                                 | quando le due ricerche si incontrano                  | -                                                | -                           | sì (BFS in entrambe)                                               | sì (unit cost)                             | O(b^(d/2))      | O(b^(d/2))      |
| GBFS                   | minimo h                                                  | espansione                                            | no                                               | open ∪ closed               | sì (state space finito)                                            | no (nemmeno con h = h*)                    | -               | -               |
| A*                     | minimo g+h                                                | espansione                                            | sì (solo nodi in open)                           | open ∪ closed, no reopening | sì (state space finito)                                            | sì (h consistent e goal-aware)             | -               | -               |
| A* reopen              | minimo g+h                                                | espansione                                            | sì (anche stati in closed, che vengono riaperti) | open ∪ closed + reopening   | sì                                                                 | sì (h admissible)                          | -               | -               |
| A* senza dup. elim.    | minimo g+h                                                | espansione                                            | -                                                | nessuno (tree search)       | sì (c ≥ ε > 0)                                                     | sì (h admissible)                          | -               | -               |
| Hill-Climbing          | figlio con h minima (tie-break casuale), commit greedy    | sul figlio scelto, prima di spostarsi (≈ generazione) | -                                                | nessuno                     | no                                                                 | no                                         | -               | -               |
| MCTS                   | select → expand → rollout → update (tree policy, es. UCT) | stato terminale nel rollout                           | media dei reward (Q, N)                          | - (albero)                  | sì nel limite, se Select garantisce la convergenza dei Q (es. UCT) | sì nel limite (stessa condizione); anytime | -               | -               |

b = branching factor · d = profondità del goal più vicino · m = profondità massima · l = limite · g* = costo ottimo · ε = costo minimo di un'azione

## Algoritmi per calcolare euristiche (non sono ricerche)

| alg                                | cosa calcola               | costo                                                     | note                                                                         |
| ---------------------------------- | -------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Greedy relaxed planning (Cap. 9)   | esiste un piano rilassato? | polinomiale                                               | sound, complete; ogni azione al più una volta                                |
| Punto fisso h^max / h^add (Cap. 9) | h^max, h^add               | polinomiale                                               | h^max admissible, h^add no                                                   |
| Relaxed plan extraction (Cap. 9)   | h^FF                       | polinomiale                                               | richiede best-supporter closed e well-founded; sound, non ottimo (h^FF ≥ h⁺) |
| Dynamic programming h^m (Cap. 8)   | h^m                        | polinomiale per m fissato (\|P\|^m)                       | admissible; h¹ = h^max                                                       |
| Costruzione PDB (Cap. 11)          | h^P                        | BFS in avanti sullo spazio proiettato + distanze dal goal | precalcolo; lookup O(k) con hash perfetto                                    |

>[!warning] A\* vs. A\* reopen
>![[Pasted image 20261201232943.png]]
>![[Pasted image 20261201232743.png]]
>
>A* reopen can reopen a node if its g value is lower than the one used when we expanded the node.
>Con h consistent il reopening non scatta mai: il primo percorso con cui uno stato viene espanso è già ottimo.

>[!warning] IDS goal test
>Il goal test avviene all'ingresso della chiamata ricorsiva, prima del controllo `limit = 0`.
>Con `limit = l` vengono testati tutti i nodi a profondità ≤ l (radice a profondità 0); quelli a profondità esattamente l sono testati ma **non espansi**, quindi i loro figli non vengono mai generati.
>Un goal raggiungibile con d azioni viene trovato all'iterazione `limit = d`.
>(Se si contano i livelli dell'albero partendo da 1, il goal "al livello d+1" viene trovato con `limit = d`: è solo una differenza di convenzione, non un goal test alla generazione.)