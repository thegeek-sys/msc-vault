---
Class: "[[Artificial Intelligence]]"
Sem: WiSe 26/27
---
---
## Index
- [[#Introduction|Introduction]]
- [[#ML concepts|ML concepts]]
	- [[#ML concepts#Supervised learning|Supervised learning]]
	- [[#ML concepts#Reinforcement learning (RL)|Reinforcement learning (RL)]]
		- [[#Reinforcement learning (RL)#Setting|Setting]]
		- [[#Reinforcement learning (RL)#Notes and terminology|Notes and terminology]]
- [[#ML training|ML training]]
	- [[#ML training#Loss functions|Loss functions]]
		- [[#Loss functions#Regression|Regression]]
		- [[#Loss functions#Classification|Classification]]
	- [[#ML training#Gradient descent (adjusting weights)|Gradient descent (adjusting weights)]]
		- [[#Gradient descent (adjusting weights)#Gradient descent in 1 dimension|Gradient descent in 1 dimension]]
		- [[#Gradient descent (adjusting weights)#Gradient descent in multiple dimensions|Gradient descent in multiple dimensions]]
		- [[#Gradient descent (adjusting weights)#Variants of gradient descent|Variants of gradient descent]]
- [[#Feed-forward neural networks|Feed-forward neural networks]]
	- [[#Feed-forward neural networks#Neurons|Neurons]]
	- [[#Feed-forward neural networks#Activation functions ($g$)|Activation functions ($g$)]]
	- [[#Feed-forward neural networks#Architectures and notation|Architectures and notation]]
	- [[#Feed-forward neural networks#Capabilities of neural networks with $g$ = step|Capabilities of neural networks with $g$ = step]]
	- [[#Feed-forward neural networks#Backpropagation|Backpropagation]]
		- [[#Backpropagation#Notation and essentials|Notation and essentials]]
		- [[#Backpropagation#Algorithm|Algorithm]]
		- [[#Backpropagation#Derivation of the update rules|Derivation of the update rules]]
			- [[#Derivation of the update rules#Output layer $L$|Output layer $L$]]
			- [[#Derivation of the update rules#Layer $L-1$ (for reference)|Layer $L-1$ (for reference)]]
- [[#Convolutional neural networks (CNN)|Convolutional neural networks (CNN)]]
	- [[#Convolutional neural networks (CNN)#Image classification|Image classification]]
	- [[#Convolutional neural networks (CNN)#Why not a fully connected network?|Why not a fully connected network?]]
		- [[#Why not a fully connected network?#1. Locally connected|1. Locally connected]]
		- [[#Why not a fully connected network?#2. Parameter sharing|2. Parameter sharing]]
		- [[#Why not a fully connected network?#3. Multiple filters|3. Multiple filters]]
	- [[#Convolutional neural networks (CNN)#Filter design|Filter design]]
	- [[#Convolutional neural networks (CNN)#Activation maps|Activation maps]]
	- [[#Convolutional neural networks (CNN)#CNN architecture|CNN architecture]]
	- [[#Convolutional neural networks (CNN)#Feature extraction: visualizing convolution layers|Feature extraction: visualizing convolution layers]]
- [[#Summary|Summary]]
---
## Introduction

>[!quote] Arthur Samuel, 1959
>”Field of study that gives computers the ability to learn without being exactly programmed”

>[!example]
>- face detection → position of faces is annotated by Apple/Samsung/… in many pictures; ML should learn from these annotations
>- spam filtering → user labels spam emails; ML should learn from those labels
>- language translation → humans translate many sentences from X to Y; ML should learn to automatically translate from these sentences
>- autonomous driving → humans drive cars; ML should learn by observing the drivers

---
## ML concepts
The goal of Machine Learning is to **learn** to perform a **task** from **experience**.

>[!info] **Definition** (Machine Learning, rough)
>$$y = f(x, W)$$
>where:
>- $y$ is the *output variable*
>- $x$ is the *input variable*
>- $W$ are the *weights*, i.e. the parameters of the ML model
>
>Learning means adjusting the weights $W$ based on the training data $\mathcal{T}$ (the **experience**), so as to predict the output of an unknown function $f^{*}(x)$ (the **task**) on unseen data.

In other words, we don't know the real function $f^{*}$, but we have examples of its behaviour ($\mathcal{T}$). We fix the shape of $f$ and look for the weights $W$ that make $f(x,W)$ as close as possible to $f^{*}(x)$, including on inputs never seen during training (**generalization**).

There are two basic types of output variables, and hence two types of learning methods:
- $y$ **continuous** → **regression** (e.g. predicting a price or a temperature)
- $y$ **discrete** (e.g. class membership) → **classification** (e.g. spam / not spam)

>[!warning]
>"Regression" in ML has nothing to do with *regression* in classical planning (backward search from the goal). Same word, two different concepts.

>[!example] Examples
>Recall that $y = f(x, W)$, where $y$ is the *output variable* and $x$ is the *input variable*.
>
>**Spam**
>- $x$ → incoming mail
>- $y$ → either *Spam* or *No Spam*
>- this is a **classification** problem, more specifically binary classification (only two possible classes)
>
>**Autonomous driving**
>- $x$ → a combination of several variables: GPS, images, laser range scanner, map data, …
>- $y$ → a combination of several variables too: steering angle, acceleration, gear, …
>- this is a **combination of regression and classification** problems: the steering angle and the acceleration are continuous (regression), while the gear is discrete (classification)

This leaves two open questions:
1. What exactly is the **ML model**? (i.e. what shape does $f$ have?)
2. What form does the **training data** $\mathcal{T}$ take, and how do we **adjust the weights** $W$ based on it?

>[!info] Focus of the course
>- **Model** → neural networks
>- **Learning approaches** → supervised learning and reinforcement learning
>
>There are many other models and approaches, but they are not covered here.

### Supervised learning

>[!info] **Definition** (Supervised learning, rough)
>$$y = f(x, W)$$
>where:
>- $y$ is the *output variable*
>- $x$ is the *input variable*
>- $W$ are the *weights*, i.e. the parameters of the ML model
>
>Learning means adjusting the weights $W$ based on the training data $\mathcal{T} = \{(x_1, y_1), \dots, (x_N, y_N)\}$, so as to predict the output of an unknown function $f^{*}(x)$ on unseen data.

In other words:
- **training data** → example input/output pairs $(x_i, y_i)$ where $y_i = f^{*}(x_i)$, so for every example we are told the correct answer
- **goal** → given new inputs $x \notin \{x_1, \dots, x_N\}$, predict $y = f^{*}(x)$, i.e. we want $f(x, W) = f^{*}(x)$

### Reinforcement learning (RL)
#### Setting
The agent interacts with an environment in a loop (e.g. an agent playing retro videogames, as in OpenAI Gym Retro):
1. the agent observes the environment state $s_t$ at time $t$
2. the agent sends an action $a_t$ to the environment
3. the environment returns a reward $r_t$ and the next state $s_{t+1}$

```mermaid
flowchart LR
  Agent -->|"action a_t"| Environment
  Environment -->|"reward r_t, next state s_t+1"| Agent
```

The goal is to learn an **action policy** $\pi : \text{States} \to \text{Actions}$ (the same concept seen in sparse search for MCTS.

#### Notes and terminology
- **Setting** → given a state, find an action that maximizes the **long-term reward**
- **Training data** → we only get feedback on *how well* we are doing, never on what the best action would have been (*indirect teaching*). Each state yields a reward, including the rewards given at the end (e.g. goal found, game won)
- **Exploration vs. exploitation** → try new actions vs. leverage actions already known to lead to states with high rewards (the same dilemma of UCT and multi-armed bandits)

>[!info] **Definition** (Reinforcement learning, rough)
>$$a = \pi(s, W)$$
>where:
>- $a$ is the (output) *action* to be taken
>- $s$ is the (input) *state* of the environment
>- $W$ are the *weights*, i.e. the parameters of the ML model
>
>Learning means adjusting the weights $W$ based on the training data $\mathcal{T} = \{(s_1, r_1), \dots, (s_N, r_N)\}$, so as to predict the output of an unknown **optimal policy** $\pi^{*}$ on all possible environment states.

In other words:
- **training data** → example state/reward pairs $(s_i, r_i)$
- **goal** → given any state $s$ possible in the environment, predict $a = \pi^{*}(s)$, i.e. we want $\pi(s, W) = \pi^{*}(s)$

>[!warning] Supervised vs. reinforcement
>In supervised learning the training data contains the correct output $y_i$ for each input.
>
>In RL it only contains a reward $r_i$, which says how good a state is but not which action was the right one.

---
## ML training
### Loss functions
We assume training data $\mathcal{T} = \{(\mathbf{x}_1, \mathbf{y}_1), \dots, (\mathbf{x}_N, \mathbf{y}_N)\}$, where each $\mathbf{x}_t$ / $\mathbf{y}_t$ is an input/output **vector**. A loss function measures how wrong the model is on the training data, so learning becomes the problem of finding the weights $W$ that minimize it.

#### Regression

>[!info] **Definition** (Squared error)
>For a single data point $(\mathbf{x}_t, \mathbf{y}_t) \in \mathcal{T}$:
>$$L_t(W) := \sum_{d} \left( (\mathbf{y}_t)_d - f(\mathbf{x}_t, W)_d \right)^2$$
>where $d$ ranges over the dimensions of the output vector.

>[!info] **Definition** (Mean squared error, MSE)
>Over all the training data $(\mathbf{x}_t, \mathbf{y}_t) \in \mathcal{T}$:
>$$\text{MSE}(W) := \frac{1}{N} \sum_{t} L_t(W)$$

So for each example we compare the predicted vector with the correct one dimension by dimension, square the differences (so positive and negative errors don't cancel out, and big errors weigh more), and then average over the whole dataset.

#### Classification
In regression the output is already a number, so the error is just the distance between the predicted value and the correct one. In classification the output is a class, and this creates two problems:
- **there is no distance between classes** → "cat" is not closer to "dog" than to "bird", so $\text{dog} - \text{cat}$ makes no sense
- **the 0/1 error is useless for learning** → counting $0$ if the class is right and $1$ if it is wrong does not say *how much* the model is wrong

The trick is to compute the error on a **continuous** version of the output:
- the model outputs a probability $p_c \in (0,1)$ for every class $c$, and the classifier then chooses $\arg\max_{c} p_c$
- the correct answer is written as a **one-hot vector**: $y_c = 1$ for the correct class, $y_c = 0$ for the others (e.g. classes cat, dog, bird with correct class dog → $y = (0, 1, 0)$)

Now both the prediction and the correct answer are vectors of numbers, so we can measure how far apart they are, exactly as in regression. The options are:
- **squared error** over the output classes
- **cross-entropy error**

>[!info] **Definition** (Squared error for classification)
>$$L_t(W) := \sum_{c} \left( y_c - p_c \right)^2$$
>It is the same squared error used for regression, where the dimensions $d$ of the output vector are now the classes $c$.

>[!info] **Definition** (Cross-entropy error)
>$$L_t(W) := -\sum_{c} \Big( y_c \log(p_c) + (1 - y_c) \log(1 - p_c) \Big)$$
>where $y_c \in \{0, 1\}$ indicates whether $c$ is the correct class. The $\log$ of any number $x$ s.t. $0\leq x\leq 1$ is negative, so the $-$ (minus) in front of the summation makes the functions positive. 
>
>For the correct class ($y_c = 1$) only $-\log(p_c)$ remains, which is large when $p_c$ is close to $0$.
>
>For the wrong classes ($y_c = 0$) only $-\log(1 - p_c)$ remains, which is large when $p_c$ is close to $1$. So the loss punishes the model for being confident in the wrong answer.

>[!info] Capiamo
>![[bangdesk.gif]]
>
>La cross-entropy tratta gli output come **probabilità**: minimizzarla equivale a massimizzare la probabilità che il modello assegna alle etichette corrette (maximum likelihood).
>
>Lo squared error nasce invece per la **regressione**, dove l'output è un numero continuo e "quanto sei lontano" ha senso in modo lineare.

>[!example]
>Classes cat, dog, bird. The correct class is dog, so $y = (0, 1, 0)$.
>
>| Model | $p$ | Chooses | 0/1 error | Squared error | Cross-entropy |
>|---|---|---|---|---|---|
>| A (right but unsure) | $(0.3, 0.4, 0.3)$ | dog | $0$ | $0.54$ | $1.63$ |
>| B (right and confident) | $(0.1, 0.8, 0.1)$ | dog | $0$ | $0.06$ | $0.43$ |
>| C (wrong and confident) | $(0.9, 0.05, 0.05)$ | cat | $1$ | $1.72$ | $5.35$ |
>
>The 0/1 error sees A and B as identical, while both continuous losses say that B is better than A. This is exactly the information needed to move the weights from A towards B.

>[!tip] Why cross-entropy is usually preferred
>The squared error is bounded: each term is at most $1$, so it can grow only so much. The cross-entropy is not bounded, because $-\log(p) \to \infty$ when $p \to 0$. The more confident the model is in the wrong answer, the more it is punished (see model C). This gives stronger gradients exactly when the model is most wrong, so cross-entropy is the standard choice for classification.

### Gradient descent (adjusting weights)
Once we have a loss function $L(W)$, learning means finding the weights $W$ that minimize it. The idea is to **follow the slope**: from the current weights, take a small step in the direction where the loss decreases, and repeat.

>[!info]
>Gradient descent is basically **hill-climbing** (seen in sparse search) where the guidance information is the **gradient of the error**. Instead of choosing the child with minimal $h$, we move the weights in the direction that decreases $L$ the most. As with hill-climbing, it can get stuck in a **local minimum**.

#### Gradient descent in 1 dimension
Suppose the model has a single weight $w$, so the loss is a function $L(w)$:
1. **initialize** the weight somewhere: $w^{(0)}$
2. **compute the derivative** $\dfrac{\partial L(w)}{\partial w}$, i.e. the slope of the loss in the current point
3. **take a step in the negative direction** of the derivative:
$$w^{(1)} \leftarrow w^{(0)} - \alpha \cdot \frac{\partial L(w^{(0)})}{\partial w}$$
4. **repeat**:
$$w^{(t+1)} \leftarrow w^{(t)} - \alpha \cdot \frac{\partial L(w^{(t)})}{\partial w}$$

where $\alpha \in (0,1)$ is the **learning rate**, which governs how eagerly we learn (i.e. how big each step is).

![[Pasted image 20261202171959.png|233]]

Why the *negative* direction? The derivative points where the loss **increases**:
- derivative $> 0$ → the loss grows moving right → we subtract a positive quantity, so $w$ moves **left**
- derivative $< 0$ → the loss grows moving left → we subtract a negative quantity, so $w$ moves **right**

Se $w$ la slope è a dx $w$ aumenta, se è a sx $w$ diminuisce. In both cases $w$ moves downhill. Near a minimum the slope gets close to $0$, so the steps automatically become smaller.

>[!warning] Choosing $\alpha$
>- $\alpha$ too small → tiny steps, convergence is very slow
>- $\alpha$ too large → the steps overshoot the minimum and the weights can bounce around or even diverge
>
>$\alpha$ is a **hyperparameter**: it is set by the designer, not learned.

>[!example] Worked example: gradient descent on a 1-weight model
>**Setup**
>- task → predict the price of a house $y$ from its size $x$
>- model → $f(x, w) = w \cdot x$, with a single weight $w$ (the "price per square meter" to be learned)
>- training data → $\mathcal{T} = \{(1, 3), (2, 6)\}$
>- loss (squared error) → $L(w) = (3 - w)^2 + (6 - 2w)^2$. The data are fixed, so the loss depends only on $w$
>- derivative → $\dfrac{\partial L}{\partial w} = -2(3 - w) - 4(6 - 2w) = 10w - 30$ ($\frac{d}{dw}(g(w))^2 = 2 \cdot g(w) \cdot g'(w)$)
>- initialization → $w^{(0)} = 0$
>- learning rate → $\alpha = 0.05$
>
>**Iterations** with $w^{(t+1)} \leftarrow w^{(t)} - \alpha \cdot (10w^{(t)} - 30)$
>
>| $t$ | $w^{(t)}$ | $L(w^{(t)})$ | $\frac{\partial L}{\partial w}$ | $w^{(t+1)}$ |
>|---|---|---|---|---|
>| 0 | $0$ | $45$ | $-30$ | $0 + 1.5 = 1.5$ |
>| 1 | $1.5$ | $11.25$ | $-15$ | $1.5 + 0.75 = 2.25$ |
>| 2 | $2.25$ | $2.81$ | $-7.5$ | $2.25 + 0.375 = 2.625$ |
>| 3 | $2.625$ | $0.70$ | $-3.75$ | $2.625 + 0.1875 = 2.8125$ |
>| … | … | $\to 0$ | $\to 0$ | $\to 3$ |
>
>The derivative is negative, so the loss decreases moving right and $w$ increases. As $w$ gets closer to the minimum $w = 3$, the derivative gets closer to $0$ and the steps automatically become smaller. We never needed to look at the whole curve $L(w)$: the slope in the current point was enough at every step.
>
>Once trained, the model predicts $3 \cdot 5 = 15$ for a house of size $5$. To check that it generalizes, it must be tested on examples not used for training.

#### Gradient descent in multiple dimensions
Real models have many weights, so the loss is a function of the $n$-dimensional weight vector:
$$L(W^{(t)}) \quad \text{with} \quad W^{(t)} = \begin{pmatrix} w_1^{(t)} \\ \vdots \\ w_n^{(t)} \end{pmatrix}$$

The idea is the same as in 1 dimension, applied to each weight separately:
- compute the **partial derivative** with respect to each weight: $\dfrac{\partial L(W^{(t)})}{\partial w_i}$, i.e. how the loss changes if we move only $w_i$ and keep the others fixed
- apply the gradient descent rule **in each dimension separately**:
$$\begin{align}
w_1^{(t+1)} &\leftarrow w_1^{(t)} - \alpha \cdot \frac{\partial L(W^{(t)})}{\partial w_1} \\
&\;\;\vdots \\
w_n^{(t+1)} &\leftarrow w_n^{(t)} - \alpha \cdot \frac{\partial L(W^{(t)})}{\partial w_n}
\end{align}$$

>[!info] Gradient
>The vector of all partial derivatives is the **gradient** $\nabla L(W) = \left( \frac{\partial L}{\partial w_1}, \dots, \frac{\partial L}{\partial w_n} \right)$, so the whole update can be written compactly as
>$$W^{(t+1)} \leftarrow W^{(t)} - \alpha \cdot \nabla L(W^{(t)})$$
>The gradient points in the direction of steepest increase of the loss, so moving against it is the steepest descent.

#### Variants of gradient descent
So far the loss $L(W)$ was computed on all the training data. But in practice the dataset can be huge, and computing the gradient on every example at each step is expensive. The variants differ in **how many training samples are used to compute the loss (and hence the gradient) at each update**.

>[!info] Batch training
>- process **all** training samples
>- update the weights based on the MSE over the whole dataset:
>$$L(W) = \frac{1}{N} \sum_{t} L_t(W)$$

>[!info] Mini-batch training
>- process a **subset** of training samples $M \subseteq \{1, \dots, N\}$
>- update the weights based on the loss over that subset:
>$$L_M(W) = \frac{1}{|M|} \sum_{t \in M} L_t(W)$$

>[!info] Stochastic gradient descent (SGD)
>- iteratively, **randomly choose one** training sample $(\mathbf{x}_t, \mathbf{y}_t) \in \mathcal{T}$
>- update the weights based on $L_t(W)$ only

The weights are always the same for all samples: what changes is only which samples are used to decide the direction of the next step.

| Variant    | Samples per update | Cost of one update | Direction of the step              |
| ---------- | ------------------ | ------------------ | ---------------------------------- |
| Batch      | all $N$            | high               | exact gradient of the whole loss   |
| Mini-batch | $\lvert M \rvert$  | medium             | approximation, reasonably accurate |
| SGD        | $1$                | low                | very noisy approximation           |

- **batch** → each step goes exactly downhill, but every step requires going through the entire dataset, so with many samples it is very slow
- **SGD** → each step is very cheap, but a single example gives a noisy estimate of the real gradient, so the path towards the minimum zigzags. The noise can even help escape local minima
- **mini-batch** → the compromise used in practice: steps are cheap enough and the direction is accurate enough. The size $|M|$ is a **hyperparameter**

>[!example]
>In the house example, with $\mathcal{T} = \{(1, 3), (2, 6)\}$:
>- batch → each step uses the gradient of $(3 - w)^2 + (6 - 2w)^2$ (averaged over the 2 samples)
>- SGD → each step picks one random house and uses only its term, e.g. the gradient of $(6 - 2w)^2$

---
## Feed-forward neural networks
### Neurons
A **neuron** is the processing unit of a neural network.

![[Pasted image 20261202174522.png]]

>[!info] **Definition** (Neuron)
>- $a_1, \dots, a_m$ → the inputs, i.e. the outputs (*activation values*) of other neurons
>- $w_1, \dots, w_m$ → the weights associated with the input links (each arrow has a different weight)
>- $\sum$ → the aggregated neuron input: $in := \sum_i w_i a_i$
>- $g$ → a non-linear **activation function**
>- $a$ → the neuron output (*activation value*): $a := g(in)$
>
>Overall:
>$$a = g(in) = g\left(\sum_i w_i a_i\right)$$

So a neuron does two things: it computes a weighted sum of its inputs (the weights $w_i$ say how much each input matters), and then passes that sum through $g$ to produce its output. The weights $w_i$ are exactly the weights $W$ adjusted during training.

### Activation functions ($g$)

![[Pasted image 20261202175019.png|406]]

| Function | Formula | Output range |
|---|---|---|
| **step** | $1$ if $in \geq t$, else $0$ ($t$: threshold) | $\{0, 1\}$ |
| **ReLU** | $\max(0, in)$ | $[0, \infty)$ |
| **sigmoid** | $\dfrac{1}{1 + e^{-in}}$ | $(0, 1)$ |
| **tanh** | $\dfrac{e^{in} - e^{-in}}{e^{in} + e^{-in}}$ | $(-1, 1)$ |

>[!info] Why non-linear?
>If $g$ were linear, the whole network would just compute a linear function of its input, no matter how many neurons and layers it has (a composition of linear functions is still linear).
>
>The non-linearity is what allows the network to represent complex functions.

>[!warning]
>The step function has derivative $0$ everywhere (except at the threshold, where it is not defined), so it gives no slope to follow and cannot be trained with gradient descent. This is the same problem as the 0/1 error in classification. Sigmoid, tanh and ReLU instead have a useful derivative.

### Architectures and notation
![[Pasted image 20261202175624.png|416]]

- **single-layer perceptron** → input layer directly connected to the output layer
- **multi-layer perceptron (MLP)** → one or more **hidden layers** between input and output

Notation:
- neurons $n_i$ (normal font) are single neurons, indexed consecutively, with activation value $a_i$
- layers $\mathbf{n}_1, \dots, \mathbf{n}_L$ (bold) are **sets** of neurons, where $L$ is the total number of layers: input $= \mathbf{n}_1 \to \text{hidden}^{*}\to\mathbf{n}_L =$ output. So $n_i \in \mathbf{n}_l$ means "neuron $n_i$ belongs to layer $\mathbf{n}_l$"
- each $n_i \in \mathbf{n}_l$ is connected to each $n_j \in \mathbf{n}_{l+1}$, with weight $w_{ij}$ (*fully connected*)
- all the weights in the network together form $W$
- the function (output vector) computed by the network on input $\mathbf{x}$ is $f(\mathbf{x}, W)$

>[!example]
>![[Pasted image 20261202175650.png|300]]
>
>$n_1, n_2$ are the input layer, $n_3, n_4$ the hidden layer, $n_5, n_6$ the output layer. The weight $w_{1,3}$ is on the link from $n_1$ to $n_3$, so
>$$a_3 = g(w_{1,3}\, a_1 + w_{2,3}\, a_2)$$
>The network has $8$ weights in total ($2 \times 2$ between input and hidden, $2 \times 2$ between hidden and output), and these $8$ numbers are the $W$ that training must find.

This is why it is called **feed-forward**: information flows in one direction only, from the input layer through the hidden layers to the output, with no cycles.

### Capabilities of neural networks with $g$ = step
**Single neurons** can represent Boolean operations:

![[Pasted image 20261202180348.png]]

| Operation | Weights | Threshold $t$ |
|---|---|---|
| AND | $w_1 = 1,\ w_2 = 1$ | $1.5$ |
| OR | $w_1 = 1,\ w_2 = 1$ | $0.5$ |
| NOT | $w_1 = -1$ | $-0.5$ |

>[!example]
>- AND → $in = a_1 + a_2$ reaches $1.5$ only if both inputs are $1$
>- OR → $in = a_1 + a_2$ reaches $0.5$ as soon as at least one input is $1$
>- NOT → input $0$ gives $in = 0 \geq -0.5$, so output $1$. Input $1$ gives $in = -1 < -0.5$, so output $0$

**Single-layer perceptrons**:
- can only learn **linearly separable** functions, i.e. functions where the inputs with output $1$ can be separated from those with output $0$ by a straight line (a hyperplane in more dimensions)
- only a small fraction of all Boolean functions are linearly separable (e.g. XOR is not: no single line separates $(0,1), (1,0)$ from $(0,0), (1,1)$)

![[Pasted image 20261202190843.png|511]]

**Multi-layer perceptrons**:
- with a **single, sufficiently large hidden layer** → can represent any continuous function with arbitrary accuracy
- with **two hidden layers** → can also represent discontinuous functions

So adding hidden layers is what makes neural networks powerful: they overcome the limits of a single layer.

### Backpropagation
We are in **supervised learning**, with training data $\mathcal{T} = \{(\mathbf{x}_1, \mathbf{y}_1), \dots, (\mathbf{x}_N, \mathbf{y}_N)\}$, and we use **stochastic gradient descent**: the weights are updated based on $L_t(W)$, the loss of a single sample. The loss is the squared error:
$$L_t(W) = \sum_{d} \left( (\mathbf{y}_t)_d - f(\mathbf{x}_t, W)_d \right)^2$$
where $d$ ranges over the output vector dimensions.

The problem is that gradient descent needs the partial derivative of the loss with respect to **every** weight of the network, and a weight in an early layer influences the loss only indirectly, through all the layers after it. Backpropagation is the method to compute all these derivatives efficiently.

Process for a randomly picked $(\mathbf{x}_t, \mathbf{y}_t)$:
1. calculate the loss at each output neuron $n_k$
2. calculate the loss derivative with respect to its input weights $w_{jk}$
3. proceed to the neurons $n_j$ in the previous layer $\mathbf{n}_l$, calculating the loss derivative with respect to their input weights $w_{ij}$
4. in doing so, **re-use** (*backpropagate*) the information computed at layer $\mathbf{n}_{l+1}$
5. go to step 3 until all layers are processed
6. adjust the weights with a gradient descent step

So the error is computed at the output and then propagated **backwards**, layer by layer, towards the input. Each layer re-uses what was computed for the layer after it, instead of recomputing everything from scratch.

#### Notation and essentials
- $(\mathbf{x}, \mathbf{y}) \in \mathcal{T}$ is the training sample, $\alpha$ the learning rate
- $\mathbf{x}_i$ is the input value for neuron $n_i \in \mathbf{n}_1$ (input layer)
- $\mathbf{y}_k$ is the correct output value for neuron $n_k \in \mathbf{n}_L$ (output layer)

>[!warning]
>Slight abuse of notation: $\mathbf{y}$ is a vector, but here $k$ is the index of the output neuron, not the vector indexing.

**Error derivative decomposition**
$$\frac{\partial}{\partial W} L(W) = \frac{\partial}{\partial W} \sum_{n_k \in \mathbf{n}_L} (\mathbf{y}_k - a_k)^2 = \sum_{n_k \in \mathbf{n}_L} \frac{\partial}{\partial W} (\mathbf{y}_k - a_k)^2$$
The derivative of a sum is the sum of the derivatives, so we can **process the loss of each output neuron separately**.

>[!info] Output neuron $n_k$: weights update
>$$w_{j,k} \leftarrow w_{j,k} - \alpha \cdot a_j \cdot \Delta_k$$
>where
>$$\Delta_k = -2(\mathbf{y}_k - a_k) \cdot g'(in_k)$$
>is the error propagated to layer $L-1$.

>[!info] Last hidden layer neuron $n_j$: weights update
>$$w_{i,j} \leftarrow w_{i,j} - \alpha \cdot a_i \cdot \Delta_j$$
>where
>$$\Delta_j = \left( \sum_{n_k \in \mathbf{n}_L} w_{j,k}\, \Delta_k \right) \cdot g'(in_j)$$
>is the error propagated to layer $L-2$.

The update rule has the same shape in every layer: $w_{i,j} \leftarrow w_{i,j} - \alpha \cdot a_i \cdot \Delta_j$, where $a_i$ is the activation entering the link and $\Delta_j$ is the error of the neuron the link goes into. What changes is only how $\Delta$ is computed:
- **output neuron** → $\Delta_k$ comes directly from the difference between correct and predicted output
- **hidden neuron** → $\Delta_j$ is the weighted sum of the $\Delta$s of the neurons it feeds into. A hidden neuron has no correct output to compare with, so its "share of the blame" is computed from how much it contributed to the errors of the next layer (through the weights $w_{j,k}$)

>[!info]- Where the formulas come from (chain rule)
>**Output weight $w_{j,k}$.** The weight affects the loss through the chain $w_{j,k} \to in_k \to a_k \to L$, so:
>$$\frac{\partial L}{\partial w_{j,k}} = \underbrace{\frac{\partial L}{\partial a_k}}_{-2(\mathbf{y}_k - a_k)} \cdot \underbrace{\frac{\partial a_k}{\partial in_k}}_{g'(in_k)} \cdot \underbrace{\frac{\partial in_k}{\partial w_{j,k}}}_{a_j} = a_j \cdot \Delta_k$$
>since $L = \sum_k (\mathbf{y}_k - a_k)^2$, $a_k = g(in_k)$ and $in_k = \sum_j w_{j,k}\, a_j$.
>
>**Hidden weight $w_{i,j}$.** The weight changes $in_j$, hence $a_j$, and $a_j$ enters **every** output neuron $n_k$, so we sum over all of them:
>$$\frac{\partial L}{\partial w_{i,j}} = \sum_{k} \Delta_k \cdot \underbrace{\frac{\partial in_k}{\partial a_j}}_{w_{j,k}} \cdot \underbrace{\frac{\partial a_j}{\partial in_j}}_{g'(in_j)} \cdot \underbrace{\frac{\partial in_j}{\partial w_{i,j}}}_{a_i} = a_i \cdot \Delta_j$$
>The $\Delta_k$ are already computed for the output layer, so they are simply re-used: this is the "backpropagation".
>
>This is also why $g$ must have a useful derivative: $g'$ appears in every $\Delta$, and with the step function it would be $0$.
>
>>[!info] Capiamo
>>![[bangdesk.gif]]
>>
>>sommi sui neuroni del **layer successivo** a cui $n_j$ è collegato. I neuroni del layer di $n_j$ non c'entrano. In una rete fully connected $n_j$ è collegato a _tutti_ i neuroni del layer dopo, per questo la somma è su tutto quel layer.
>>
>>![[Pasted image 20261207122719.png|400]]

>[!example]- Why backpropagation is efficient
>All the derivatives have to be computed anyway (one per weight). What backpropagation changes is **how much each one costs**: without it, every derivative is computed from scratch along the whole path from the weight to the output. With it, the part of the path shared by many weights is computed only once, and each derivative then costs a single multiplication.
>
>**Chain of 4 layers**: one neuron per layer, activations $a_0$ (input) to $a_4$ (output), weight $w_l$ on the link entering the $l$-th neuron. For simplicity $g' = 1$. With the chain rule:
>$$
>\begin{align}
>\frac{\partial L}{\partial w_4} &= a_3 \cdot \underbrace{\Delta_4}_{\text{output error}} \\
>\frac{\partial L}{\partial w_3} &= a_2 \cdot \underbrace{w_4 \cdot \Delta_4}_{\Delta_3} \\
>\frac{\partial L}{\partial w_2} &= a_1 \cdot \underbrace{w_3 \cdot w_4 \cdot \Delta_4}_{\Delta_2} \\
>\frac{\partial L}{\partial w_1} &= a_0 \cdot \underbrace{w_2 \cdot w_3 \cdot w_4 \cdot \Delta_4}_{\Delta_1}
>\end{align}
>$$
>
>Each underbraced part **contains the previous one**: $\Delta_3 = w_4 \cdot \Delta_4$, $\Delta_2 = w_3 \cdot \Delta_3$, $\Delta_1 = w_2 \cdot \Delta_2$.
>- **without re-use** → $4$ multiplications for $w_1$, $3$ for $w_2$, $2$ for $w_3$, $1$ for $w_4$. But the product $w_3 \cdot w_4 \cdot \Delta_4$ is computed both for $w_2$ and for $w_1$: repeated work. With $L$ layers the total grows like $L^2/2$
>- **with backpropagation** → start from the output: each $\Delta$ costs one multiplication, because the next one is already available. Each derivative is then $a \cdot \Delta$, one more multiplication. The total grows like $2L$
>
>With $100$ layers: about $5000$ multiplications without re-use, about $200$ with backpropagation.
>
>**In real networks the saving is much bigger.** Every neuron is connected to all the neurons of the next layer, so from a weight to the output there are many paths, not just one. With $10$ neurons per layer and $5$ layers, there are $10^4$ different paths from a first-layer neuron to the output, and the number grows **exponentially** with depth. Naive chain rule would have to sum the contribution of every path, for every weight.
>
>Backpropagation never enumerates the paths: the $\Delta$ of a neuron already summarizes, in a single number, the contribution of all the paths from that neuron to the output, and computing it only needs the $\Delta$s of the next layer. So the total cost is proportional to the **number of weights**, about the same as a forward pass.
>
>It is the same principle as dynamic programming: don't recompute what has already been computed.

#### Algorithm

>[!important] Pseudocode
>$$
>\begin{array}{l}
>\textbf{function } {\color{yellow}\mathit{Backprop}}(\mathit{NN}, (\mathbf{x}, \mathbf{y}) \in \mathcal{T}) \textbf{ returns } \text{modified } W \\
>\quad {\color{red}\text{// forward pass to compute output}} \\
>\quad \textbf{for each } n_i \in \mathbf{n}_1 \textbf{ do} \\
>\qquad a_i \leftarrow \mathbf{x}_i \\
>\quad \textbf{for } l = 2 \textbf{ to } L \textbf{ do} \\
>\qquad \textbf{for each } n_j \in \mathbf{n}_l \textbf{ do} \\
>\qquad\quad in_j \leftarrow \sum_{n_i \in \mathbf{n}_{l-1}} w_{i,j}\, a_i \\
>\qquad\quad a_j \leftarrow g(in_j) \\
>\quad {\color{red}\text{// backward pass for loss derivative computation}} \\
>\quad \textbf{for each } n_k \in \mathbf{n}_L \textbf{ do} \\
>\qquad \Delta_k \leftarrow -2(\mathbf{y}_k - a_k) \cdot g'(in_k) \\
>\quad \textbf{for } l = L-1 \textbf{ to } 1 \textbf{ do} \\
>\qquad \textbf{for each } n_i \in \mathbf{n}_l \textbf{ do} \\
>\qquad\quad \Delta_i \leftarrow \sum_{n_j \in \mathbf{n}_{l+1}} w_{i,j}\, \Delta_j \cdot g'(in_i) \quad {\color{red}\text{// propagated back: } \Delta_j} \\
>\quad {\color{red}\text{// update weights (gradient descent step)}} \\
>\quad \textbf{for each } w_{i,j} \in W \textbf{ do} \\
>\qquad w_{i,j} \leftarrow w_{i,j} - \alpha \cdot a_i \cdot \Delta_j \\
>\quad \textbf{return } W
>\end{array}
>$$
>
>where:
>- **forward pass** → the input goes through the network layer by layer, and every neuron stores its $in_j$ and $a_j$ (both are needed later)
>- **backward pass** → the errors $\Delta$ are computed starting from the output layer and going back to the first layer, each layer re-using the $\Delta$s of the next one
>- **update** → only at the end, once all the $\Delta$s are known, every weight takes a gradient descent step

>[!warning]
>The weights are updated only **after** the backward pass is complete. If we updated them during the backward pass, the $\Delta$s of the earlier layers would be computed with weights that had already changed, which would no longer be the gradient of the loss in the current point.

#### Derivation of the update rules
We use the decomposition: $L(W) = \sum_{n_k \in \mathbf{n}_L} L_k(W)$ with $L_k(W) = (\mathbf{y}_k - a_k)^2$, the error of the single output neuron $n_k$. We derive each $L_k$ separately and then sum.

##### Output layer $L$
>[!info] $\mathbf{n}_L$ neuron $n_k$
>- propagated → $\Delta_k = -2(\mathbf{y}_k - a_k) \cdot g'(in_k)$
>- update → $w_{j,k} \leftarrow w_{j,k} - \alpha \cdot a_j \cdot \Delta_k$

$$
\begin{align}
\frac{\partial L_k(W)}{\partial w_{j,k}}
&= \frac{\partial L_k(W)}{\partial a_k} \frac{\partial a_k}{\partial in_k} \frac{\partial in_k}{\partial w_{j,k}} && \text{chain rule} \\
&= \frac{\partial (\mathbf{y}_k - a_k)^2}{\partial a_k} \frac{\partial a_k}{\partial in_k} \frac{\partial in_k}{\partial w_{j,k}} && \text{definition of } L_k \\
&= \frac{\partial (\mathbf{y}_k^2 - 2\mathbf{y}_k a_k + a_k^2)}{\partial a_k} \frac{\partial a_k}{\partial in_k} \frac{\partial in_k}{\partial w_{j,k}} && \text{expand the square} \\
&= (-2\mathbf{y}_k + 2a_k) \frac{\partial a_k}{\partial in_k} \frac{\partial in_k}{\partial w_{j,k}} && \text{derivative w.r.t. } a_k \\
&= -2(\mathbf{y}_k - a_k) \frac{\partial a_k}{\partial in_k} \frac{\partial in_k}{\partial w_{j,k}} && \text{collect } -2 \\
&= -2(\mathbf{y}_k - a_k) \frac{\partial g(in_k)}{\partial in_k} \frac{\partial in_k}{\partial w_{j,k}} && a_k = g(in_k) \\
&= -2(\mathbf{y}_k - a_k)\, g'(in_k) \frac{\partial in_k}{\partial w_{j,k}} && \text{definition of } g' \\
&= -2(\mathbf{y}_k - a_k)\, g'(in_k) \frac{\partial \sum_{n_{j'} \in \mathbf{n}_{L-1}} w_{j',k}\, a_{j'}}{\partial w_{j,k}} && in_k = \textstyle\sum_{j'} w_{j',k}\, a_{j'} \\
&= -2(\mathbf{y}_k - a_k)\, g'(in_k)\, a_j && \text{derivative} \\
&= \Delta_k\, a_j && \text{definition of } \Delta_k
\end{align}
$$

where:
- **expand the square / derivative** → $\mathbf{y}_k$ is a constant (it is the correct output from the training data), so $\mathbf{y}_k^2$ has derivative $0$, $-2\mathbf{y}_k a_k$ has derivative $-2\mathbf{y}_k$ and $a_k^2$ has derivative $2a_k$
- **last derivative** → in the sum $\sum_{j'} w_{j',k}\, a_{j'}$ only the term with $j' = j$ contains $w_{j,k}$, and its derivative is $a_j$. All the other terms are constants with respect to $w_{j,k}$, so they disappear

So $\frac{\partial L}{\partial w_{j,k}} = a_j \cdot \Delta_k$, which plugged into gradient descent gives exactly the update rule.

>[!note] Capiamo
>![[bangdesk.gif]]
>Il primo passaggio della chain rule si legge come **"dipende da"** (dalla loss verso il peso, cioè l'ordine in cui sono scritti i fattori): $L_k$ dipende da $a_k$ (output del neuron), che dipende da $in_k$, che dipende da $w_{j,k}$
>
>Regola per non sbagliare il verso: in ogni frazione **il numeratore dipende dal denominatore**. Ad esempio $\frac{\partial a_j}{\partial in_j}$ si legge "come cambia $a_j$ quando cambia $in_j$", e infatti $a_j = g(in_j)$.
>
>Ogni denominatore è il numeratore della frazione successiva ($a_k$, $in_k$, $a_j$, …): è questo che "incatena" i fattori. Se li semplificassi come normali frazioni resterebbe proprio $\frac{\partial L_k}{\partial w_{i,j}}$.

##### Layer $L-1$ (for reference)
>[!info] $\mathbf{n}_{L-1}$ neuron $n_j$
>- propagated → $\Delta_j = \sum_{n_k \in \mathbf{n}_L} w_{j,k}\, \Delta_k \cdot g'(in_j)$
>- update → $w_{i,j} \leftarrow w_{i,j} - \alpha \cdot a_i \cdot \Delta_j$

Now the weight $w_{i,j}$ is one layer further from the output, so the chain is longer: $w_{i,j} \to in_j \to a_j \to in_k \to a_k \to L_k$.

$$
\begin{align}
\frac{\partial L_k(W)}{\partial w_{i,j}}
&= \frac{\partial L_k(W)}{\partial a_k} \frac{\partial a_k}{\partial in_k} \frac{\partial in_k}{\partial a_j} \frac{\partial a_j}{\partial in_j} \frac{\partial in_j}{\partial w_{i,j}} && \text{chain rule} \\
&= -2(\mathbf{y}_k - a_k)\, g'(in_k) \frac{\partial in_k}{\partial a_j} \frac{\partial a_j}{\partial in_j} \frac{\partial in_j}{\partial w_{i,j}} && \text{as for layer } L \\
&= \Delta_k \frac{\partial in_k}{\partial a_j} \frac{\partial a_j}{\partial in_j} \frac{\partial in_j}{\partial w_{i,j}} && \text{definition of } \Delta_k \\
&= \Delta_k \frac{\partial \sum_{n_{j'} \in \mathbf{n}_{L-1}} w_{j',k}\, a_{j'}}{\partial a_j} \frac{\partial a_j}{\partial in_j} \frac{\partial in_j}{\partial w_{i,j}} && \text{definition of } in_k \\
&= \Delta_k\, w_{j,k} \frac{\partial a_j}{\partial in_j} \frac{\partial in_j}{\partial w_{i,j}} && \text{derivative} \\
&= \Delta_k\, w_{j,k} \frac{\partial g(in_j)}{\partial in_j} \frac{\partial in_j}{\partial w_{i,j}} && a_j = g(in_j) \\
&= \Delta_k\, w_{j,k}\, g'(in_j) \frac{\partial in_j}{\partial w_{i,j}} && \text{definition of } g' \\
&= \Delta_k\, w_{j,k}\, g'(in_j) \frac{\partial \sum_{n_{i'} \in \mathbf{n}_{L-2}} w_{i',j}\, a_{i'}}{\partial w_{i,j}} && \text{definition of } in_j \\
&= \Delta_k\, w_{j,k}\, g'(in_j)\, a_i && \text{derivative}
\end{align}
$$

where:
- **the first part is re-used** → the first two factors are exactly the ones already computed for layer $L$, i.e. $\Delta_k$. This is the backpropagation: we don't redo that part of the chain
- **derivative w.r.t. $a_j$** → this time the sum $in_k = \sum_{j'} w_{j',k}\, a_{j'}$ is derived with respect to $a_j$ (not to a weight), so only the term $w_{j,k}\, a_j$ survives, with derivative $w_{j,k}$

This is the derivative of the error of **one** output neuron $n_k$. But $n_j$ is connected to **all** the output neurons (its outgoing edges), so $w_{i,j}$ influences all of them. Summing up over the outgoing edges of $n_j$:
$$\frac{\partial L(W)}{\partial w_{i,j}} = \sum_{n_k \in \mathbf{n}_L} \Delta_k\, w_{j,k}\, g'(in_j)\, a_i = \Delta_j\, a_i$$

>[!tip]
>The two derivations have the same structure: chain rule, then each factor is replaced by its definition ($L_k$, $a = g(in)$, $in = \sum w\, a$) and derived. The only differences for layer $L-1$ are that the first part is replaced by the already known $\Delta_k$, and that we sum over all the output neurons because $n_j$ feeds all of them. Going further back (layer $L-2$, …) works the same way, re-using the $\Delta_j$.

---
## Convolutional neural networks (CNN)
### Image classification
![[Pasted image 20261203174715.png|554]]

The task: given an image, return its class among a given set of discrete labels, e.g. $\{\text{dog}, \text{cat}, \text{truck}, \text{plane}, \dots\}$. So it is a **classification** problem.

The difficulty is that the computer does not see a cat: it sees a big matrix of numbers (the pixel values). The input $\mathbf{x}$ is this matrix, and the network must learn to map it to the label "cat".

### Why not a fully connected network?
![[Pasted image 20261203174739.png|466]]

In a fully connected network every hidden neuron is connected to every pixel, with a different weight for each link.

>[!example]
>- image $1000 \times 1000$ → $10^6$ pixels (input neurons)
>- $10^4$ hidden units
>- each hidden unit has $10^6$ input weights → $10^6 \cdot 10^4 = 10^{10}$ **parameters**
>
>Far too many weights to train, just for the first layer.

CNNs reduce the number of parameters with three ideas, one after the other.

#### 1. Locally connected
![[Pasted image 20261203174807.png|499]]

Each hidden neuron is connected only to a **small patch** of the image (e.g. $10 \times 10$ pixels), not to all of it. This makes sense because nearby pixels are related (they form edges, corners, textures), while a single pixel in a corner has little to do with one in the opposite corner.

>[!example]
>$1000 \times 1000$ image, $10^4$ hidden units, filter size $10 \times 10$ → each hidden unit has $100$ weights → $10^4 \cdot 100 = 10^6$ parameters

#### 2. Parameter sharing
![[Pasted image 20261203174831.png|406]]

The statistics of an image are similar at different locations: an edge or an eye looks the same whether it is in the top-left corner or in the center. So there is no reason to learn different weights for different positions: the neurons looking at different patches **share the same weights**.

This set of shared weights is called a **filter**. With one filter of size $10 \times 10$ there are only $100$ parameters, whatever the size of the image.

>[!warning]
>This is the exception mentioned for fully connected networks: in a CNN many links share the **same** weight (*weight sharing*), instead of each link having its own.

>[!question] Quiz: should we learn different neurons for different image positions?
>No. Anything can appear anywhere, i.e. the input data distribution is similar everywhere in the image (Einstein might be photographed in front of the Eiffel Tower, or on top of a tree, …). Hence parameters are shared across locations.

#### 3. Multiple filters
![[Pasted image 20261203174908.png|415]]

A single filter can recognize only one kind of pattern (e.g. vertical edges). So we **learn multiple filters**, each one specialized in a different pattern.

>[!example]
>$1000 \times 1000$ image, $100$ filters of size $10 \times 10$ → $100 \cdot 100 = 10^4$ parameters

| Approach                                   | Parameters (example) |
| ------------------------------------------ | -------------------- |
| fully connected                            | $10^{10}$            |
| locally connected                          | $10^{6}$             |
| locally connected + sharing, $100$ filters | $10^{4}$             |

### Filter design
![[Pasted image 20261203175028.png|287]]
![[Pasted image 20261203175115.png|282]]

A color image has 3 channels (red, green, blue), so it is a 3D block, e.g. $32 \times 32 \times 3$. The filter has the same depth as the image, e.g. $5 \times 5 \times 3$.

- a filter is a vector $\mathbf{w}$ of $5 \cdot 5 \cdot 3 = 75$ **weights**
- **convolve** the filter with the image: slide the filter position over the image, and compute one outcome number at each position
- the outcome at each position is the **dot product** between the filter parameters $\mathbf{w}$ and the $5 \times 5 \times 3$ chunk $\mathbf{x}$ of the image:
$$y = \mathbf{w}^T \mathbf{x}$$

So at each position the filter does exactly what a neuron does: a weighted sum of its inputs. The difference is that the same weights $\mathbf{w}$ are used at every position.

### Activation maps
![[Pasted image 20261203175139.png|485]]

- convolve (slide) the filter over **all** positions
- the **activation map** contains the dot-product outcome at each position
- here the activation map is $28 \times 28$, one point for each position where the filter can be placed: $32 - 5 + 1 = 28$ positions per dimension (numero delle possibili posizioni del filtro sopra l’immagine originale)

The activation map shows **where** in the image the pattern of the filter was found: high values where the chunk looks like the filter, low values elsewhere.

![[Pasted image 20261203175234.png|506]]

- $K$ filters → $K$ activation maps
- stacked together they form a **new image of depth $K$** (e.g. $6$ filters on a $32 \times 32 \times 3$ image → a $28 \times 28 \times 6$ block)

This operation is a **convolution layer**. Its output is again an "image", so it can be the input of another convolution layer.

>[!note] Capiamo
>![[bangdesk.gif]]
>**Pattern ≠ classification.** La classification è il compito finale ("questa immagine è un gatto"). I pattern (o *feature*) sono i pezzi intermedi che la rete riconosce lungo la strada: non può passare direttamente da un milione di pixel a "gatto", quindi ci arriva per gradi:
>1. bordi e colori → "qui c'è una linea verticale" (un bordo è un punto dove la luminosità cambia bruscamente: verticale se cambia muovendosi in orizzontale lungo una riga)
>2. forme semplici → più bordi combinati formano angoli, curve
>3. parti di oggetti → più forme combinate formano un orecchio, un occhio, dei baffi
>4. classificazione → "orecchie + occhi + baffi" → gatto
>
>I convolution layer trovano i pattern (**feature extraction**), i fully connected layer alla fine usano i pattern trovati per fare la **classification**.
>
>**Un filtro per pattern.** Ogni filtro impara a riconoscere un tipo di pattern, e la sua activation map dice dove quel pattern compare nell'immagine. Esempio 1D: immagine $(0, 0, 1, 1, 0)$, filtro $\mathbf{w} = (-1, 1)$ → activation map $(0, 1, 0, -1)$, cioè $1$ dove si passa da scuro a chiaro e $-1$ dove si passa da chiaro a scuro. È un rilevatore di bordi, e li trova in qualsiasi posizione con soli $2$ pesi (grazie al parameter sharing).
>
>Però:
>- **non si decide a mano quali pattern** → si sceglie solo quanti filtri mettere (hyperparameter). Cosa riconosce ciascun filtro lo decide il training: i pesi partono casuali e la backpropagation li specializza nei pattern utili per classificare
>- **i layer successivi lavorano sui pattern, non sui pixel** → i filtri del secondo layer si applicano alle activation maps del primo, quindi riconoscono combinazioni di pattern ("bordo verticale + bordo orizzontale" = angolo). Così i pattern diventano sempre più complessi layer dopo layer (vedi slide 42)
>- **non sempre il pattern ha un nome** → quelli dei primi layer sono riconoscibili (bordi, colori), quelli dei layer profondi possono essere combinazioni senza un significato preciso per noi, ma utili alla rete per distinguere le classi

### CNN architecture
![[Pasted image 20261203175253.png|614]]

- each **convolution layer** convolves several **filters** across the image
- each filter produces an **activation map** of size $\leq$ image
- the set of activation maps (they are stacked) is a new (processed) image → **feature extraction**
- activation functions are applied after the convolution layers (optional)
- **pooling layers** (e.g. filter using $\max$) reduce the image size and make the network more robust with respect to the exact position of features (optional)
- **fully connected** hidden layers at the end perform the classification (optional)

>[!info] Typical architecture
>$$((\text{Conv} \to \text{ReLU})^{+} \to \text{Pool})^{+} \to \text{FC}^{+} \to \text{SoftMax}$$
>where $^{+}$ means "one or more times".
>- **Conv → ReLU** → extract features and apply the non-linearity (apply ReLU on activation map generated by convolution)
>- **Pool** → shrink the image. E.g. max pooling with $2 \times 2$ windows keeps only the maximum of each window, halving width and height. A feature that moves by one pixel gives the same maximum, hence the robustness
>- **FC** → a normal fully connected network that classifies, using the extracted features as input
>- **SoftMax** → turns the outputs of the FC (numbers assigned to each possible class available) into probabilities $p_c$ (one per class, summing to $1$), as needed for the classification loss

So a CNN is made of two parts: the convolution and pooling layers **extract features** from the image, and the fully connected layers **classify** based on those features. All the weights (filters and FC weights) are trained together with backpropagation.

### Feature extraction: visualizing convolution layers
![[Pasted image 20261203175325.png|300]]
![[Pasted image 20261203175347.png|554]]
![[Pasted image 20261203175403.png|466]]
![[Pasted image 20261203175419.png|465]]
![[Pasted image 20261203175435.png|501]]

For each filter, the slides show the top-9 image chunks (from validation images) with the highest value in its activation map, i.e. what "activates" that filter the most:
- **layer 1** → simple patterns: colors, edges with different orientations
- **layer 2** → combinations of edges: corners, stripes, simple textures
- **layer 3** → more complex textures and shapes (grids, text, circles)
- **layers 4–5** → parts of objects and whole objects (dog faces, wheels, birds, people)

Each layer combines the features of the previous one, so across layers the network learns to compose primitive features into complex ones. Nobody tells the network to look for edges or faces: the filters are learned from the data.

---
## Summary
- **Machine learning** is a highly prominent sub-area of AI, concerned with giving computers the ability to learn without being explicitly programmed
- **ML models** are function representations with trainable weights. **Supervised learning** learns from a set of input/output samples, **reinforcement learning** learns from a set of action/reward samples
- **(Mean) squared error** is a popular **loss function**, and a popular method to adjust weights is **gradient descent**
- **Feed-forward neural networks** consist of a series of fully connected neuron layers. They are trained by **backpropagation**, propagating the loss gradients backwards through the network
- **Convolutional neural networks** convolve several small **filters** over an input image, and across layers learn to compose primitive image features into complex ones

>[!question]- Quiz: how does the concept of "ML model" fit with symbolic vs. subsymbolic AI?
>Recall from chapter 1: *symbolic* (model-driven) AI uses a conceptual, human-readable model of world behavior; *subsymbolic* (data-driven) AI fits function parameters to world behavior data.
>
>An "ML model", differently from a model in symbolic AI, is not a human-readable statement like $v = a \cdot t$: it is some representation of a function (e.g. a neural network) whose weights will be learned. These function representations are still called "models": research terminology is complicated, and not streamlined across different sub-communities.

>[!question]- Quiz: what does $(\mathbf{y}_t)_d$ mean in $L_t(W) := \sum_d ((\mathbf{y}_t)_d - f(\mathbf{x}_t, W)_d)^2$?
>The $d$-th element of the $t$-th training data vector. $\mathbf{y}_t$ is the $t$-th training data vector; rewriting it as $\mathbf{y} := \mathbf{y}_t$, $\mathbf{y}_d$ is the $d$-th element of the vector.

>[!question]- Quiz: can a single neuron with a step function represent XOR?
>No. Only linearly separable functions can be represented (see [[#Capabilities of neural networks with $g$ = step]]).