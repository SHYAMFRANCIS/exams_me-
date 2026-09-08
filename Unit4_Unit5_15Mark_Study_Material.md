---
title: "Deep Learning — Unit 4 & Unit 5 Study Material"
subject: "Deep Learning"
type: "Study Material"
exam: "15 Mark Preparation"
source_policy: "Chat + Provided Documents Only"
tags:
  - deep-learning
  - unit-4
  - unit-5
  - exam-prep
---

# Deep Learning — Unit 4 & Unit 5 Study Material

> Exam-oriented study notes created exclusively from the provided chat and documents.
> No web search, external textbooks, or outside knowledge has been used.
> Where the sources do not give a detail, this is marked explicitly.

## Table of Contents

- [UNIT 4 — Optimization and Regularization](#unit-4--optimization-and-regularization)
  - [1. Adam Optimizer](#1-adam-optimizer)
  - [2. RMSProp Optimizer](#2-rmsprop-optimizer)
  - [3. Momentum](#3-momentum)
  - [4. Momentum vs RMSProp vs Adam](#4-momentum-vs-rmsprop-vs-adam)
  - [5. Regularization](#5-regularization)
  - [6. Hyperparameter Tuning](#6-hyperparameter-tuning)
- [UNIT 5 — Advanced Deep Learning Applications](#unit-5--advanced-deep-learning-applications)
  - [1. Transformer Architecture](#1-transformer-architecture)
  - [2. RNN](#2-rnn-recurrent-neural-network)
  - [3. LSTM](#3-lstm-long-short-term-memory)
  - [4. GRU](#4-gru-gated-recurrent-unit)
  - [5. RNN vs LSTM vs GRU (vs Transformer)](#5-rnn-vs-lstm-vs-gru-vs-transformer)
  - [6. Time Series Forecasting](#6-time-series-forecasting)
  - [7. Reinforcement Learning](#7-reinforcement-learning-fundamentals)
  - [8. Deep Q-Network (DQN)](#8-deep-q-network-dqn)
  - [9. Reinforcement Learning + DQN (Integrated Answer)](#9-reinforcement-learning--dqn-integrated-15-mark-answer)
- [HIGH-PRIORITY 15-MARK QUESTIONS](#high-priority-15-mark-questions)

---

# UNIT 4 — Optimization and Regularization

> Unit 4 scope in the sources: Optimization Algorithms (Adam, RMSProp, Momentum), Regularization Methods (L1/L2, Dropout, Batch Normalization, Weight Decay, Weight Clipping), Hyperparameter Tuning (Manual, Grid, Random, Bayesian Optimization). The sources also list GAN-specific techniques (TTUR, Gradient Penalty/WGAN-GP, Spectral Normalization, Instance Noise, Feature Matching, Unrolled GAN) — noted only where they appear; they are not in the exam priority list.

## 1. Adam Optimizer

### Introduction

- **Adam = Adaptive Moment Estimation.**
- Described in the sources as a widely used, advanced optimization algorithm in deep learning.
- It **combines the benefits of Momentum and RMSProp**, making it effective for training complex neural networks.
- The sources state it works better than standard SGD by adapting learning rates.
- Exam memory line from the sources: **Adam = Momentum + RMSProp**.

### Need / Purpose

- Standard SGD uses a single, constant learning rate, which can be inefficient.
- Complex neural networks and large datasets need faster, more stable training with less oscillation.
- Adam provides fast learning, stable training, adaptive learning rates, and reduced oscillations.
- The sources list Adam as commonly used as a **default optimizer** in deep learning.

### Core Concept

- Adam remembers the **direction** like Momentum and adjusts the **step size** like RMSProp.
- It uses two estimates:
  - **First-moment estimate (mean):** moving average of past gradients (the Momentum part).
  - **Second-moment estimate (variance):** exponentially weighted average of squared gradients (the RMSProp part).
- It adjusts the learning rate **dynamically for each parameter**.
- Source analogy — **Smart Driver**: a driver who remembers the previous direction, checks the road condition, adjusts the speed, and moves toward the destination. Adam does: Previous Direction + Current Gradient + Adaptive Step Size → Better Weight Update.

### Working / Algorithm / Steps

Source-supported sequence (5 steps):

1. **Gradient Computation** — Calculate the gradient of the loss function.
2. **First Moment Estimate (Momentum)** — Track the moving average of past gradients.
3. **Second Moment Estimate (Variance)** — Maintain an exponentially weighted average of squared gradients.
4. **Bias Correction** — Adjust the estimates to prevent bias in early training steps.
5. **Parameter Update** — Update each parameter using its adaptive learning rate.

### Workflow Diagram

```mermaid
flowchart TD
    A[Compute gradient g_t] --> B[Update first moment - mean of gradients - Momentum part]
    B --> C[Update second moment - average of squared gradients - RMSProp part]
    C --> D[Apply bias correction - fix early-step bias]
    D --> E[Update each parameter with its adaptive learning rate]
```

> **Source limitation:** The exact Adam update equations in the main Unit IV document are figures/placeholders that did not extract as text. Only the step names, the variable meanings below, and the default values are source-supported. No equation beyond what is stated here is included.

### Parameters

Source-supported defaults (from the PBM examples table):

| Parameter | Meaning | Default value |
|---|---|---|
| Learning rate `α` | Step size for weight updates | **0.001** |
| First-moment coefficient `β1` | Decay for the gradient average | **0.9** |
| Second-moment coefficient `β2` | Decay for the squared-gradient average | **0.999** |
| `ε` (epsilon) | Small constant for numerical stability | **1e-8** |

### Advantages

- Adaptive learning rates — adjusts learning rates dynamically per parameter.
- Handles sparse data — works well with noisy gradients.
- Efficient for large models — reduces computational overhead.
- Fast learning and stable training with reduced oscillations.
- Works well for complex neural networks and large datasets.

### Limitations

- The sources do not list explicit Adam disadvantages in a dedicated list.
- General optimizer caution stated in the sources: hyperparameters must be selected carefully (applies to adaptive methods; RMSProp section explicitly notes sensitivity to decay rate and epsilon).
- Related GAN-training note in the sources: GANs are difficult to train (mode collapse, vanishing gradients, instability); Adam alone does not remove these issues — techniques such as TTUR, gradient penalty, and spectral normalization are listed for that context.

> **Source limitation:** No dedicated "Disadvantages of Adam" list is present in the provided sources. Do not invent one.

### Applications

- Deep Learning — used in **CNNs, RNNs, and Transformers**.
- Natural Language Processing — improves text generation and translation.
- Computer Vision — enhances image classification and object detection.
- Listed as an optimization technique for GAN training (works better than standard SGD by adapting learning rates).
- PyTorch usage from the sources (weight-decay example uses Adam):

```python
optimizer = torch.optim.Adam(model.parameters(), lr=0.001, weight_decay=1e-5)
```

### Important Exam Points

- Full form: **Adaptive Moment Estimation**.
- **Adam = Momentum (first moment) + RMSProp (second moment) + bias correction.**
- First moment = mean of gradients; second moment = variance/squared gradients.
- Bias correction exists to prevent early-step bias.
- Defaults: α=0.001, β1=0.9, β2=0.999, ε=1e-8.
- Default-optimizer status; used across CNN/RNN/Transformer, NLP, vision, and GAN training.

### 15-Mark Question

> **Explain the Adam optimizer in detail. Describe its need, working principle with algorithm steps, parameters, advantages, and applications. Why is it preferred over standard SGD?**
> Answer must cover: definition, SGD limitation, Momentum+RMSProp combination, 5 steps, parameters table, advantages, applications.

---

## 2. RMSProp Optimizer

### Introduction

- **RMSProp = Root Mean Square Propagation.**
- An adaptive learning rate optimization algorithm for training deep learning models.
- Introduced by **Geoff Hinton** in his Coursera lecture on Neural Networks for Machine Learning (as stated in the sources).
- It is a variant of gradient descent that adapts the learning rate for each parameter individually by considering the magnitude of recent gradients.

### Need / Purpose

- **SGD problem:** uses a constant learning rate, which can be inefficient.
- **AdaGrad problem:** reduces the learning rate too aggressively, so it can become too small and training stalls.
- RMSProp balances the two: it adapts learning rates using a **moving average of squared gradients**, maintaining efficient convergence and stability.
- It handles **non-stationary objectives** and sparse gradients commonly seen in deep learning.

### Core Concept

- Keep a moving average of the squared gradients to normalize gradient updates.
- Prevent the learning rate from becoming too small (the AdaGrad drawback).
- Scale updates appropriately **for each parameter**.
- Source analogy — **Different Roads**: on a smooth road you can drive faster; on a rough road you drive slower. Similarly: large gradient → smaller update; small gradient → larger update. Different step sizes for different weights.

### Working

Source-supported steps:

1. **Gradient Computation** — Calculate the gradient `g_t` of the loss function with respect to model parameters at time step `t`.
2. **Moving Average of Squared Gradients** — Maintain an exponentially decaying average of past squared gradients.
3. **Adaptive Learning Rate** — Adjust the learning rate for each parameter individually, preventing drastic changes.
4. **Parameter Update** — Update model weights using the adjusted learning rate.

### Workflow Diagram

```mermaid
flowchart TD
    A[Compute gradient g_t] --> B[Update moving average of squared gradients with decay gamma]
    B --> C[Divide learning rate by root of average plus epsilon]
    C --> D[Update parameter theta]
```

### Mathematical Formulation

From the sources (symbols as defined in the sources):

1. Compute the gradient at time step `t`:

$$g_t = \nabla_\theta J$$

where the gradient is taken with respect to parameters `θ`.

2. Update the moving average of squared gradients:

$$E[g^2]_t = \gamma \, E[g^2]_{t-1} + (1 - \gamma) \, g_t^2$$

where `γ` is the decay rate.

3. Update the parameter using the adjusted learning rate:

$$\theta_{t+1} = \theta_t - \frac{\eta}{\sqrt{E[g^2]_t + \epsilon}} \, g_t$$

where `η` is the learning rate and `ε` is a small constant for numerical stability.

> Note: The main Unit IV document renders these equations as garbled text/placeholders; the form above is the source-supported meaning reconstructed strictly from the surrounding source definitions (moving average with decay rate γ; division by the rooted average plus epsilon). No additional terms have been added.

### Parameters

| Parameter | Meaning | Typical value |
|---|---|---|
| Learning rate `η` | Step size during parameter updates | **0.001** (adjust per problem) |
| Decay rate `γ` (also called `rho` in Keras) | How quickly the squared-gradient average decays; balances recent vs past gradients | **0.9** |
| Epsilon `ε` | Small constant to prevent division by zero; ensures numerical stability | **1e-8** |

Keras initialization from the sources:

```python
tf.keras.optimizers.RMSprop(learning_rate=0.001, rho=0.9)
```

- `learning_rate=0.001`: step size; smaller values fine-tune weights and prevent overshooting the minimum loss.
- `rho=0.9`: discounting factor for gradient history; controls influence of past gradients.

### Worked Source Example (MNIST, TensorFlow/Keras)

The sources give a complete RMSProp pipeline:

1. **Import libraries** — `tensorflow.keras`, `matplotlib.pyplot`.
2. **Load and preprocess MNIST** — `mnist.load_data()`; normalize pixels to [0,1] (`astype('float32')/255.0`); one-hot encode labels with `to_categorical(y, 10)`.
3. **Build model** — `Sequential([Flatten(input_shape=(28,28)), Dense(128, relu), Dense(64, relu), Dense(10, softmax)])`.
4. **Compile** — optimizer RMSprop(lr=0.001, rho=0.9), loss `categorical_crossentropy`, metric `accuracy`.
5. **Train** — `model.fit(x_train, y_train, epochs=10, batch_size=32, validation_split=0.2)`.
6. **Evaluate and visualize** — `model.evaluate(x_test, y_test)`; plot `history.history['loss']` vs `val_loss` with xlabel Epochs, ylabel Loss, title "Cost Function Graph".

```python
model.compile(optimizer=tf.keras.optimizers.RMSprop(learning_rate=0.001, rho=0.9),
              loss='categorical_crossentropy',
              metrics=['accuracy'])
history = model.fit(x_train, y_train, epochs=10, batch_size=32, validation_split=0.2)
```

### Advantages

- Adaptive learning rates per parameter; more effective updates.
- Handles non-stationary objectives; adapts to changing optimal values.
- Prevents the learning-rate-decay problem of AdaGrad.
- Improved convergence speed from balanced, dynamic rates.
- Efficient for deep learning; commonly used in **RNNs and CNNs**.
- Helps stabilize training in deep architectures.

### Limitations (Disadvantages)

- **Sensitivity to hyperparameters** — performance is sensitive to decay rate and epsilon; requires careful tuning.
- **Poor performance with sparse data** — may struggle with sparse data, leading to slower or inconsistent convergence.

### Applications

- Training deep neural networks — NLP, image recognition, reinforcement learning.
- Optimizing complex models; stabilizing deep-architecture training.
- Commonly used in RNNs and models with non-stationary objectives.

### Important Exam Points

- Full form: **Root Mean Square Propagation**; by Geoff Hinton.
- Fixes SGD (fixed LR) and AdaGrad (over-aggressive decay).
- Key mechanism: exponentially decaying average of **squared** gradients.
- Defaults: lr 0.001, γ/rho 0.9, ε 1e-8.
- Be ready to write the 3 equations and the Keras line.

### 15-Mark Question

> **Explain the RMSProp optimizer. Discuss the need for it over SGD and AdaGrad, its working and mathematical formulation, parameters, advantages, disadvantages, and applications. Illustrate with the Keras MNIST example.**
> Answer must cover: full form, SGD/AdaGrad limitations, 4 working steps, 3 equations with variable definitions, parameter table, Keras code, advantages/disadvantages.

---

## 3. Momentum

### Introduction

- Momentum is an optimization technique used to **speed up training**, help the model converge faster, and avoid local minima.
- In traditional gradient descent, updates depend solely on the current gradient. With momentum, updates also consider **past gradients**, giving smoother updates.
- This matters where the loss surface has steep slopes in some directions and flat regions in others.
- Core image from the sources: a **ball rolling down a hill** — movement gains speed and direction over time.
- Exam memory line: **"Remember the direction."**

### Need / Purpose

- Normal gradient descent may move slowly or oscillate while searching for the minimum cost.
- The ball-in-valley picture: the ball moves left and right repeatedly before reaching the bottom.
- Momentum helps the ball gain speed in the correct direction and reduces side-to-side movement.
- It helps cross flat regions and reach the minimum faster than normal gradient descent.

### Core Concept

- Momentum **remembers previous updates** and continues moving in the useful direction.
- Real-life example from the sources — **Rolling Ball**: first a small push gives slow movement; with continuous movement, previous speed + new push gives faster movement. The optimizer similarly remembers previous gradients.
- Uses information from previous weight updates to speed up learning and reduce oscillations.

### Working Steps

> **Source limitation:** The PBM document leaves the "Working Steps" and "Numerical Example" blocks for Momentum as placeholders without extractable values. Only the concept, ball analogy, PyTorch example, advantages, and limitations below are source-supported. The steps are therefore summarized at the conceptual level only.

1. Compute the current gradient.
2. Combine it with the previous update direction (momentum term).
3. Update weights with the combined direction, damping oscillations.

PyTorch example from the sources:

```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
```

### Workflow Diagram

```mermaid
flowchart TD
    A[Compute current gradient] --> B[Combine with previous update direction]
    B --> C[Update weights - gain speed in correct direction]
    C --> D{Damped oscillation?}
    D -->|Yes| E[Converge faster to minimum]
    D -->|No - momentum too high| F[Risk overshoot of minimum]
```

### Advantages

- Speeds up learning.
- Reduces oscillations.
- Helps cross flat regions.
- Reaches the minimum faster than normal gradient descent.

### Limitations

- The momentum value must be selected carefully.
- Very high momentum may **overshoot the minimum**.

### Important Exam Points

- Momentum = use past gradients, not just the current one.
- Ball-rolling analogy; valley-oscillation picture.
- Typical momentum value in the source example: **0.9** with lr 0.01 in PyTorch SGD.
- Overshoot risk if momentum is too high.

### 15-Mark Question

> **Explain Momentum optimization. Why is it needed over standard gradient descent? Describe its working with an example and state its advantages and limitations.**
> Answer must cover: definition, oscillation/flat-region problem, ball analogy, PyTorch line, advantages, overshoot limitation.

---

## 4. Momentum vs RMSProp vs Adam

Source-supported comparison. The PBM document provides this table directly; the surrounding text adds the training-speed and use notes.

| Feature | Momentum | RMSProp | Adam |
|---|---|---|---|
| Main idea | Uses previous direction | Adjusts learning rate | Combines both |
| Uses gradient average (first moment) | Yes | No | Yes |
| Uses squared gradient (second moment) | No | Yes | Yes |
| Adaptive learning rate | No | Yes | Yes |
| Reduces oscillation | Yes | Yes | Yes |
| Training speed | Fast | Fast | Usually very fast |
| Complexity | Simple | Medium | More complex |
| Common use | Deep learning | RNNs and deep networks | General deep learning |

Additional source-supported points:

- **Basic idea:** Momentum remembers the direction; RMSProp adjusts the speed; Adam remembers the direction + adjusts the speed.
- **Gradient handling:** Momentum uses past gradients; RMSProp uses a moving average of squared gradients; Adam uses both (mean + variance) with bias correction.
- **Learning-rate behavior:** SGD/Momentum use one fixed rate (Momentum example lr=0.01); RMSProp adapts per parameter (default 0.001, rho 0.9); Adam adapts per parameter with defaults α=0.001, β1=0.9, β2=0.999, ε=1e-8.
- **Convergence:** Momentum crosses flat regions faster than plain GD; RMSProp prevents AdaGrad-style stall and converges faster via balanced rates; Adam is described as usually very fast, stable, and a good default.
- **Final summary line from the sources:** Momentum remembers previous gradients and accelerates in the correct direction. RMSProp adjusts the learning rate from recent squared gradients. Adam combines both for fast, stable optimization. **Adam = Momentum + RMSProp.**

### Workflow Diagram

```mermaid
flowchart TD
    A[Momentum - remember previous direction] --> C[Adam - direction plus adaptive speed]
    B[RMSProp - adapt step size per parameter] --> C
```

### 15-Mark Question

> **Compare Momentum, RMSProp, and Adam optimizers. Explain the main idea of each, how each handles gradients and learning rates, and when each is preferred.**
> Answer must cover: comparison table, road/ball/driver analogies (optional), equations for RMSProp, steps for Adam, defaults, and the Adam = Momentum + RMSProp line.

---

## 5. Regularization

### Introduction

- Regularization techniques **reduce overfitting**.
- **Overfitting:** the model performs well on training data but poorly on unseen data.
- Regularization penalizes complexity and promotes simpler models that generalize better.

### Purpose

- Prevent neurons from co-adapting too much to training features.
- Keep weight values small and solutions simple.
- Stabilize training so higher learning rates and deeper models are practical.
- Improve performance on unseen data (generalization).

### Overfitting and L1 / L2 Regularization

From the sources:

- **L1 regularization (Lasso):** adds the **sum of absolute values** of weights to the loss function; encourages **sparsity**.
- **L2 regularization (Ridge):** adds the **sum of squared values** of weights; discourages large weights without necessarily forcing them to zero.
- Both penalize complexity and promote simpler models.

```python
from tensorflow.keras import regularizers
model.add(Dense(64, kernel_regularizer=regularizers.l2(0.01)))
```

### Dropout

- **Definition:** randomly "drops" (disables) a fraction of neurons during training.
- **Why:** prevents neurons from co-adapting to specific training features; forces redundant representations so the model is more robust.
- **Testing behavior:** during testing all neurons are used, but outputs are **scaled** to account for the training dropout.
- Keras example (dropout rate 0.5):

```python
from tensorflow.keras.layers import Dropout
model.add(Dropout(0.5))
```

### Batch Normalization

- **Definition:** normalizes the outputs of a layer **for each mini-batch** so values have a more stable distribution during training.
- Stated effect: inputs of each layer get **zero mean and unit variance**.
- **Why:** layer-input distributions shift during training (**internal covariate shift**); normalization counters this, improving stability and speed.
- Allows **higher learning rates**; reduces sensitivity to weight initialization; can have a slight regularizing effect, sometimes reducing the need for dropout.
- PyTorch example:

```python
import torch.nn as nn
model = nn.Sequential(
    nn.Linear(128, 64),
    nn.BatchNorm1d(64),
    nn.ReLU()
)
```

- PBM exam answer line: "Batch Normalization normalizes the activations of a mini-batch during training. It improves training speed and stability by maintaining a more consistent distribution of values."
- Advantages listed: speeds up training; more stable training; reduces large activation changes; allows higher learning rates; reduces initialization sensitivity; small regularization effect.

> **Source limitation:** The step-by-step BatchNorm procedure and numerical example blocks in the PBM document are placeholders without extractable values. Only the definition, meaning, example code, and advantages above are source-supported.

### Weight Decay

- **Definition:** gradually reduces weight values during optimization to prevent them from growing too large; discourages complex, high-magnitude solutions.
- The sources state it is **mathematically equivalent to L2 regularization** but often implemented **directly in the optimizer**.
- Illustrative source example: `w=5` → `w=4.8` → smaller over training steps (illustrative, not a computed trajectory).
- PyTorch example:

```python
optimizer = torch.optim.Adam(model.parameters(), lr=0.001, weight_decay=1e-5)
```

- PBM exam answer line: "Weight decay adds a penalty for large weights and gradually reduces their values during training. It helps prevent overfitting and improves performance on unseen data."
- Advantages listed: reduces overfitting; prevents very large weights; controls complexity; improves generalization; stabilizes the model.

> **Source limitation:** The exact weight-decay formula and update-equation blocks in the PBM document are image placeholders. Only the L2-equivalence statement and the gradual-reduction description are source-supported.

### Workflow Diagram

```mermaid
flowchart TD
    A[Training risks overfitting] --> B[Choose regularization]
    B --> C[Dropout - randomly disable neuron fraction]
    B --> D[BatchNorm - normalize mini-batch to zero mean unit variance]
    B --> E[Weight Decay - penalize large weights in optimizer]
    C --> F[Robust representations that generalize]
    D --> F
    E --> F
```

### Comparison of Regularization Techniques

Source-supported table (PBM document):

| Feature | Batch Normalization | Weight Decay | Hyperparameter Tuning |
|---|---|---|---|
| Main purpose | Stabilizes training | Reduces overfitting | Finds the best settings |
| Works on | Activations | Weights | Model configuration |
| Used during | Training | Training | Model selection |
| Example | Normalize mini-batch values | Reduce large weights | Select learning rate |
| Main benefit | Faster, stable training | Better generalization | Better performance |

Memory lines from the sources:

- Batch Normalization → Normalizes activations.
- Weight Decay → Reduces large weights.
- Hyperparameter Tuning → Selects the best model settings.
- Dropout → Randomly disables neurons to stop co-adaptation (complements the above).

Note: the main Unit IV document additionally lists GAN-context techniques — **Weight Clipping** (limits weight values to prevent extreme updates), **Spectral Normalization**, **Gradient Penalty**, **Instance Noise**, **Feature Matching**, **Unrolled GAN** — as optimization/regularization aids for GAN instability. They are named only; no further detail is in the exam-priority scope.

### Important Exam Points

- Overfitting definition; L1 = absolute values + sparsity; L2 = squared values.
- Dropout 0.5 example; scale outputs at test time.
- BatchNorm: zero mean/unit variance, counters internal covariate shift, permits higher LR.
- Weight decay = L2-equivalent, optimizer-level (Adam `weight_decay=1e-5` example).
- Be ready to reproduce the 3-column comparison table.

### 15-Mark Question

> **Explain regularization in deep learning. Describe L1/L2 regularization, Dropout, Batch Normalization, and Weight Decay with examples. Compare Batch Normalization, Weight Decay, and Hyperparameter Tuning.**
> Answer must cover: overfitting, L1 vs L2, dropout mechanism + code, BatchNorm mechanism + code, weight decay + code, comparison table.

---

## 6. Hyperparameter Tuning

### Introduction

- **Definition:** the process of selecting the best values for model settings to achieve better performance.
- **Hyperparameters** are set before or during training and are **not learned** automatically like weights and biases.
- Tuning tests different values and chooses the one with the best **validation performance**.

### Hyperparameters

Source-supported table (PBM document):

| Hyperparameter | Purpose |
|---|---|
| Learning rate | Controls the size of weight updates |
| Batch size | Number of samples processed at one time |
| Number of epochs | Number of complete training cycles |
| Number of hidden layers | Controls network depth |
| Number of neurons | Controls model capacity |
| Dropout rate | Controls the percentage of neurons dropped |
| Weight decay | Controls regularization strength |
| Optimizer | Determines how weights are updated |

Worked learning-rate illustration from the sources:

| Learning Rate | Validation Accuracy |
|---|---|
| 0.1 | 78% |
| 0.01 | **92%** |
| 0.001 | 86% |

Best choice: **0.01** (highest validation accuracy).

### Tuning Process

- Choose candidate hyperparameter values.
- Train/evaluate each configuration.
- Select the configuration with the best validation result.
- Keras Tuner random-search example from the sources:

```python
import keras_tuner as kt
tuner = kt.RandomSearch(build_model, objective='val_accuracy', max_trials=5)
tuner.search(x_train, y_train, epochs=10, validation_data=(x_val, y_val))
```

### Manual Search

- The user **manually tries different values**.
- Source example: learning rate 0.1 → 80%; 0.01 → 92%; 0.001 → 87%. Best: **0.01**.

### Grid Search

- Tests **all possible combinations** of the selected values.
- Source example: learning rate [0.1, 0.01] × batch size [32, 64] gives 4 combinations:

| Learning Rate | Batch Size |
|---|---|
| 0.1 | 32 |
| 0.1 | 64 |
| 0.01 | 32 |
| 0.01 | 64 |

- The combination with the best validation result is selected.
- Drawback implied by contrast with random search: exhaustive, so it is slower when many hyperparameters exist.

### Random Search

- Tests **randomly selected combinations**.
- Source example: Trial 1 (lr=0.01, batch=32); Trial 2 (lr=0.001, batch=64).
- Stated benefit: **often faster than grid search when there are many hyperparameters**.

### Bayesian Optimization

- Uses the **results of previous experiments to select promising values** for the next experiment.
- **Reduces the number of trials needed.**

> **Source limitation:** Beyond these two lines, the sources give no Bayesian Optimization algorithm, formula, or worked example. State only what is above in the exam.

### Workflow Diagram

```mermaid
flowchart TD
    A[Define hyperparameter candidates] --> B{Search method}
    B -->|Manual| C[Try values by hand]
    B -->|Grid| D[Test ALL combinations]
    B -->|Random| E[Test random combinations]
    B -->|Bayesian| F[Prior results guide next choice]
    C --> G[Evaluate validation performance]
    D --> G
    E --> G
    F --> G
    G --> H[Select best configuration]
```

### Comparison

| Method | How it works | Source example | Note |
|---|---|---|---|
| Manual Search | User tries values by hand | lr 0.1/0.01/0.001 → best 0.01 | Simple, human-driven |
| Grid Search | All combinations | 2 LRs × 2 batch sizes = 4 runs | Exhaustive |
| Random Search | Random combinations | 2 random trials | Often faster than grid with many hyperparameters |
| Bayesian Optimization | Prior results guide next choice | — (not exemplified) | Fewer trials needed |

### Important Exam Points

- Hyperparameters vs parameters (weights/biases learned; hyperparameters set).
- 8-item hyperparameter table; learning-rate selection example (0.01 → 92%).
- Grid = all combos; Random = random combos, faster in high dimensions; Bayesian = guided by history, fewer trials.
- Keras Tuner `RandomSearch` code snippet.

### 15-Mark Question

> **What is hyperparameter tuning? List important hyperparameters and explain Manual Search, Grid Search, Random Search, and Bayesian Optimization with examples.**
> Answer must cover: definition, hyperparameters table, learning-rate selection table, grid combinations table, random-search trials, Bayesian one-liner, method comparison.

---

# UNIT 5 — Advanced Deep Learning Applications

> Unit 5 scope in the sources: Transfer Learning / Fine-tuning / Domain Adaptation, Word Embeddings (Word2Vec, GloVe, FastText), NLP Architectures (BERT, GPT, Transformers), Sentiment Analysis, Time Series Forecasting (RNN/LSTM/GRU), Reinforcement Learning Basics, Deep Q-Networks. The exam priority in the chat selects: Transformer, RNN+LSTM+GRU, Time Series Forecasting, RL Fundamentals, DQN, RL+DQN combined. Transfer-learning/BERT/GPT details below are included only where they support the Transformer answer; sentiment-analysis and ethics material is out of the priority scope and therefore summarized minimally.

## 1. Transformer Architecture

### Introduction

- The Transformer is a neural network architecture introduced in **"Attention Is All You Need" (Vaswani et al., 2017)**.
- It replaces RNN/LSTM recurrence with **self-attention**, allowing **parallel processing**.
- It underlies modern models: **BERT (encoder side)** and **GPT (decoder side)**, plus Vision Transformers.

### Need for Transformers

- Older models work **step by step**; Transformers transform a whole sentence at once.
- **RNN problem:** sequential processing + **vanishing gradient** → long-term memory loss. Example from the sources: in "XYZ went to France in 2019 … he met the president of **that country**", an RNN struggles to link "that country" back to "France" over the long gap.
- **LSTM mitigation and its limit:** extra memory cells helped the vanishing-gradient issue, but LSTMs still process **word by word**, so they cannot analyze a whole sentence at once. Example: "point" means Tip in "The needle has a sharp point" vs Gesture in "It is not polite to point at people" — context dependence traditional models struggle with.
- The Transformer processes the **entire sequence in parallel** through self-attention, fixing these issues and understanding context far more effectively.

### Architecture

Original structure: **Encoder–Decoder**, each with typically **6 layers**.

- **Encoder layer (×6):** Self-Attention Mechanism (word relationships) + Feed-Forward Neural Network (further transformation).
- **Decoder layer (×6):** Self-Attention + **Encoder–Decoder attention** (focus on relevant input parts while generating output) + Feed-Forward Network.
- Supporting elements throughout: **Positional Encoding, Multi-Head Attention, Residual Connections, Layer Normalization, Feed-Forward Networks.**
- Modern variants use only one side: BERT uses the **encoder stack only**; GPT uses the **decoder stack only**.
- Translation example from the sources: encoder reads French "Je suis étudiant" into a vector; decoder converts it to English "I am a student".

### Self-Attention

- Determines **which words in a sentence are most relevant to each other** using **scaled dot-product attention**.
- Example: "The cat didn't chase the mouse, because **it** was not hungry" — self-attention associates "it" with "cat", giving correct sentence structure.
- GPT-context statement from the sources: self-attention evaluates each word's significance within the complete input sequence, capturing linkages and dependencies for coherent output.

### Query, Key and Value

Each word is mapped to three vectors:

- **Query (Q)**, **Key (K)**, **Value (V)**.

Attention scores (source formula):

$$\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right) V$$

These scores determine how much attention each word pays to others.

### Multi-Head Attention

- Instead of one attention mechanism, **multiple attention layers run in parallel**.
- This lets the model **capture different types of relationships** within the input.
- In GPT-block terms from the sources: input passes through **multiple attention heads**; output is added back (residual) and normalized.

### Positional Encoding

- Unlike RNNs, Transformers have **no inherent sense of word order** because they process data in parallel.
- **Positional Encodings are added to token embeddings**, providing each token's position in the sequence.
- GPT pipeline order from the sources: Tokenize → Embed → **Add positional encodings** → Dropout → Transformer blocks.

### Feed-Forward Network

- Position-wise network: **two linear transformations with a ReLU activation**, applied independently at each position; refines the encoded representation.
- Source formula:

$$\mathrm{FFN}(x) = \max(0, xW_1 + b_1)W_2 + b_2$$

- GPT variant note in the sources: the feed-forward uses two linear transformations with a **GeLU** activation between them, positioned between self-attention layers, with dropout on its output.

### Residual Connections

- The attention output is **added back to the input** (Add) and normalized (Norm).
- Stated purpose: reduce problems such as **vanishing and exploding gradients**, stabilize training, and improve convergence.

### Layer Normalization

- Applied at the start of each transformer block, again after the attention Add, and once more as a final layer before the output head.
- Works together with residual connections to stabilize deep stacks.

### Workflow Diagram

```mermaid
flowchart TD
    A[Tokenize and embed input] --> B[Add positional encoding]
    B --> C[Encoder x6 - self-attention plus feed-forward]
    C --> D[Context vector]
    D --> E[Decoder x6 - self-attention plus encoder-decoder attention plus feed-forward]
    E --> F[Linear plus Softmax - output probabilities]
```

### Working (End-to-End)

GPT-detail pipeline as given in the sources (decoder-side Transformer):

1. **Input Embedding:** tokenize raw text; convert tokens to dense vectors; add positional encodings; apply dropout.
2. **Transformer Blocks (stacked):** LayerNorm → Multi-Head Self-Attention → Add & Norm (residual) → Feed-Forward Network → Dropout. Stack blocks to capture complex dependencies.
3. **Final Layers:** LayerNorm → Linear (map to vocabulary size) → Softmax (token probabilities).

### Advantages

- **Parallelizable training** (no recurrence); faster on GPUs.
- **Better long-range dependency handling** than RNN/LSTM.
- Highly **scalable** to larger datasets and complex tasks.
- State-of-the-art results via BERT, GPT, T5 across text generation, understanding, and translation; also applied to speech, vision, recommendations, and music.

### Comparison with RNN/LSTM

Covered in the dedicated comparison table in Section 5. Exam line: Transformers process the whole sequence simultaneously with self-attention; RNN/LSTM/GRU process step by step and therefore parallelize poorly.

### BERT / GPT Positioning (for context)

| Aspect | BERT | GPT |
|---|---|---|
| Transformer part | Encoder only | Decoder only |
| Direction | Bidirectional | Unidirectional (left-to-right, autoregressive) |
| Best for | Understanding: classification, Q&A, NER, sentiment | Generation: completion, dialogue, stories |
| Pre-training | Masked LM (masks ~15%) + Next Sentence Prediction | Next-token prediction |
| Scale notes in sources | BASE: 12 layers, 768 hidden, 12 heads, 110M; LARGE: 24 layers, 1024 hidden, 16 heads, 340M | GPT 117M (12 layers); GPT-2 up to 1.5B; GPT-3 175B; GPT-4 undisclosed, larger |

### Important Exam Points

- Paper: Attention Is All You Need, 2017.
- Two formulas: Attention and FFN (write both exactly).
- Q/K/V roles; multi-head = parallel heads, different relationships.
- Positional encoding compensates for no recurrence.
- 6+6 encoder–decoder layers; residual + LayerNorm stabilize training.
- France/"that country" and cat/"it" examples; point Tip/Gesture example.
- BERT = encoder, GPT = decoder.

### 15-Mark Question

> **Explain the Transformer architecture in detail. Why was it needed over RNNs and LSTMs? Describe self-attention, Query/Key/Value, multi-head attention, positional encoding, feed-forward networks, residual connections, and layer normalization with the encoder–decoder working.**
> Answer must cover: 2017 paper, RNN/LSTM limits with examples, 6-layer encoder–decoder, both formulas, component roles, translation example, advantages.

---

## 2. RNN (Recurrent Neural Network)

### Introduction

- Neural networks designed specifically for **sequential data** (text, speech, time series).
- Unlike feedforward networks, RNNs have **loops**, retaining information over time — outputs depend on previous inputs (language modeling, predictive text).

### Architecture

- **Input Layer:** accepts the input sequence.
- **Hidden Layer:** processes the input and retains information from previous time steps through **recurrent connections**; maintains a **hidden state** carrying information across steps.
- **Output Layer:** produces predictions from the current hidden state.
- Each output depends on **current input + previous hidden state**.

### Working / Sequence Processing

- Designed for sequential data; the hidden state is the memory carried forward each step.
- Used in the sources for time-series forecasting and simple sequence modeling such as stock prices.

### Advantages

- Simple structure with loops; fewest parameters; low memory requirements.
- Quick to train (for short sequences).
- Suitable for simple sequence modeling.

### Limitations

- **Vanishing/exploding gradients** over long sequences → struggles with **long-term dependencies**; poor performance on long sequences (e.g., machine translation, speech recognition).
- **Limited parallelism** from sequential computation.
- Prone to vanishing gradients, harder to train on long sequences.

### Workflow Diagram

```mermaid
flowchart LR
    A[Input x_t plus previous hidden state] --> B[Hidden layer with recurrent connections]
    B --> C[Update hidden state h_t]
    C --> D[Output prediction]
    C --> E[Carry h_t to next time step]
```

> **Source limitation:** No RNN update equations are given in the provided sources. Describe only the hidden-state mechanism above.

---

## 3. LSTM (Long Short-Term Memory)

### Introduction

- An advanced RNN designed to address the **vanishing gradient problem**.
- Uses **memory cells** that let information persist over time, with selective store/discard via gating.
- Better at capturing **long-range dependencies** than vanilla RNN.

### Architecture / Cell State / Gates

- **Cell state** plus three gates:
  - **Forget Gate:** decides what to discard from the cell state.
  - **Input Gate:** decides what new information to add.
  - **Output Gate:** decides what to output based on the cell state.
- LSTMs learn to store and discard selectively, enabling long-term context learning.

### Working

- Effective for sentiment analysis, speech recognition, language translation, and time-series forecasting where long-term context is essential.

### Advantages

- Excels at long-term dependencies from memory cells.
- Easier to train for long sequences from effective gradient management.
- Ideal for time-series forecasting, text generation, long-context tasks.

### Limitations

- **Computationally expensive**; complex gating makes training slower with **more memory**.
- Still struggles with **very** long-range dependencies and **sequential processing limits parallelization**.

### Workflow Diagram

```mermaid
flowchart TD
    A[Cell state plus input] --> B[Forget gate - what to discard]
    B --> C[Input gate - what new info to add]
    C --> D[Update cell state]
    D --> E[Output gate - what to output]
    E --> F[Next layer and next time step]
```

> **Source limitation:** No LSTM gate equations are given in the provided sources. Name and role of each gate only.

---

## 4. GRU (Gated Recurrent Unit)

### Introduction

- A **simplified LSTM** with fewer parameters — good balance of performance and efficiency.
- Often outperforms LSTMs on some tasks while being faster and lighter; ideal where **computational efficiency** matters without much accuracy loss.

### Architecture / Gates

- Merges the input and forget gates into a single **update gate**; two gates total:
  - **Update Gate:** combines forget + input functionality; decides how much past information to keep for future steps.
  - **Reset Gate:** controls how much past information to forget; discards what is no longer useful.

### Working

- Same application areas as LSTM (forecasting, sequence tasks); preferred when efficiency is crucial and on smaller datasets with comparable performance.

### Workflow Diagram

```mermaid
flowchart TD
    A[Previous state plus input] --> B[Reset gate - what past info to forget]
    A --> C[Update gate - how much past info to keep]
    B --> D[Form candidate state]
    C --> D
    D --> E[New state to next step]
```

### Advantages

- Fewer parameters than LSTM; lower memory than LSTM (more than RNN).
- Faster to train than LSTM; simpler and easier to train than RNN while maintaining performance.
- Moderate-to-good long-sequence performance.

### Limitations

- Slightly less effective than LSTM for (very) long-term dependencies (sources say "better than RNNs but slightly less effective than LSTMs" / "moderate to good").
- Same sequential-processing parallelism limits as RNNs.

---

## 5. RNN vs LSTM vs GRU vs Transformer

Source-supported table (combined from the detailed UNIT V table and the high-level summary table; wording kept as in the sources):

| Parameter | RNN | LSTM | GRU | Transformer |
|---|---|---|---|---|
| Architecture | Simple structure with loops | Memory cells + input, forget, output gates | Merged input/forget into single update gate + reset gate; fewer parameters | Attention-based, no recurrence |
| Handling long sequences | Struggles; vanishing gradients | Excels via memory cells | Better than RNN, slightly less effective than LSTM | Effectively manages long sequences via self-attention; excellent |
| Training time | Quick but less accurate for complex relationships | Slower (more gates/memory ops) | Faster than LSTM, slower than RNN | Needs substantial compute but highly efficient (parallel) |
| Memory usage | Low | Higher (complex architecture) | Lower than LSTM, more than RNN | High (multi-head attention, feed-forward layers) |
| Parameter count | Fewest | Most (gates + cells) | Fewer than LSTM | Large, esp. multi-head attention |
| Ease of training | Harder on long sequences (vanishing gradients) | Easier for long sequences (gradient management) | Simpler than LSTM; easier than RNN with good performance | Needs GPUs / significant power |
| Parallelism | Limited (sequential) | Limited (sequential) | Limited (sequential) | High (non-sequential, attention) |
| Long-sequence performance | Poor | Good | Moderate to good | Excellent |
| Gates | None | 3 (forget, input, output) | 2 (update, reset) | — (attention heads instead) |
| Long-term memory | Poor | Good | Good | Excellent |
| Use cases | Simple sequence modeling like stock prices | Time-series forecasting, text generation, long-dependency tasks | Same as LSTM; preferred when efficiency crucial | Translation, summarization, vision, speech |

Why Transformers rose (source text): despite LSTM/GRU gains, all three process **step by step**, so training is slow, expensive, and parallelizes poorly on long/complex dependencies. Transformers use **self-attention on the whole sequence simultaneously**, capturing long-range dependencies efficiently at scale (GPT, BERT, T5).

### Workflow Diagram

```mermaid
flowchart TD
    A[RNN-LSTM-GRU process step by step] --> B[Slow training - poor parallelism]
    C[Transformer self-attention on whole sequence] --> D[Parallel training - long-range dependencies]
```

### 15-Mark Question

> **Compare RNN, LSTM, GRU, and Transformers for sequential data. Explain the architecture and gates of each, their handling of long sequences, and their trade-offs.**
> Answer must cover: hidden state vs cell state vs update/reset gates vs attention, vanishing-gradient story, full comparison table, why Transformers superseded recurrence.

---

## 6. Time Series Forecasting

### Introduction

- **Time series:** sequence of data points collected/recorded at successive, evenly spaced time intervals (stock prices, temperature, sales).
- Plotted with **time on the horizontal axis**, variable on the vertical axis — classically a **line plot**.
- **Forecasting:** statistical technique predicting **future values from past observations** — analyzing historical patterns/trends to inform decisions and planning.

### Importance (source list)

- Predict future trends (demand, stock prices).
- Detect patterns and anomalies (recurring behaviors, outliers).
- Mitigate risk via early warning strategies.
- Strategic planning across finance, healthcare, and other sectors.
- Competitive edge via optimized resource allocation (inventory, workforce, assets).

### Characteristics / Components of Time Series Data

Four main components:

1. **Trend** — long-term direction (increase/decrease/stable); linear or nonlinear.
2. **Seasonality** — periodic fluctuations at regular intervals (annual/quarterly/monthly/weekly); driven by seasons, holidays, business cycles.
3. **Cyclic variations** — longer-term fluctuations **without fixed period** (e.g., multi-year economic expansions/contractions).
4. **Irregularity (Noise)** — unpredictable/random fluctuations (random events, measurement errors); makes pattern modeling hard.

### Data Preparation / Preprocessing

- Goal: clean, transform, and prepare data — improve quality, remove noise, handle missing values, make data model-ready.
- Tasks: remove outliers; **impute missing values** for continuity; **scale/normalize**; **detrending, deseasonalizing**, variance-stabilizing transforms; enforce **stationarity** (constant mean/variance) via differencing/detrending/deseasonalizing.
- High-level pipeline adds: **normalization/scaling, windowing (sliding-window sequences)**, handling seasonality/trend, and a **train–test split preserving temporal order**.
- Supporting analysis: autocorrelation, PACF, trend/seasonality analysis, decomposition (trend/seasonal/residual; STL with Loess), spectral analysis, rolling/cross-correlation, Box–Jenkins/ARIMA identification with residual diagnosis, Granger causality. Visualization: line, seasonal, histogram/density, ACF/PACF, spectral/periodogram, decomposition plots.

### Sequence Generation

- **Windowing (sliding window sequences)** converts the series into input–output sequence pairs for RNN/LSTM/GRU training (named in the high-level notes as the key step).

> **Source limitation:** Window-size values and stride details are not given in the sources. Name the technique only.

### RNN-Based Forecasting

- RNNs suit short-term sequential patterns (e.g., simple stock-price modeling) but degrade on long histories from vanishing gradients.

### LSTM-Based Forecasting

- LSTM memory cells + three gates capture **long-range dependencies**; ideal for forecasting, text generation, and long-context tasks.
- Listed among deep forecasting tools for large-scale, high-dimensional series.

### GRU-Based Forecasting

- GRU gives comparable performance with fewer parameters and faster training; preferred when efficiency matters or datasets are smaller.

### Workflow Diagram

```mermaid
flowchart TD
    A[Collect ordered history] --> B[Visualize trend seasonality cycles]
    B --> C[Preprocess - missing values outliers scaling stationarity]
    C --> D[Window into sequences - temporal train-test split]
    D --> E[Train RNN-LSTM-GRU]
    E --> F[Evaluate MAE MAPE MSE RMSE]
```

### Forecasting Workflow

1. Collect ordered historical observations.
2. Visualize (line/seasonal/decomposition/ACF) to spot trend, seasonality, cycles.
3. Preprocess: handle missing values/outliers, scale, detrend/deseasonalize, difference to stationarity.
4. Window into sequences; split train/test in temporal order.
5. Train RNN/LSTM/GRU (or classical AR/ARIMA/SARIMA/Exponential Smoothing and ML ensembles per the source catalog).
6. Evaluate with the metrics below; validate with time-aware splits.

### Evaluation Metrics

- **MAE** — average magnitude of errors.
- **MAPE** — average percentage difference.
- **MSE** — average squared differences.
- **RMSE** — square root of MSE; typical error magnitude.
- **Forecast Bias** — systematic over/under-estimation.
- **Forecast Interval Coverage** — share of actuals inside forecast intervals.
- **Theil's U** — performance vs a naïve benchmark.
- Validation: train–test split, rolling-window validation, time-series cross-validation (temporal folds), walk-forward validation (grow training set with each new observation).

### Classical / ML Algorithm Catalog (as listed in the sources)

AR, ARIMA (p,d,q), ARIMAX, SARIMA/SARIMAX (seasonal P,D,Q + exogenous), VAR (multivariate), Theta, Exponential Smoothing (SES, Holt-Winters), Gaussian Processes, GAM, Random Forests, GBM, State Space Models, DLMs, HMM. Python libraries named: Statsmodels, Pmdarima, Prophet, tslearn, ARCH, GluonTS, PyFlux, Sktime, PyCaret, Darts, Kats, AutoTS, Scikit-learn, TensorFlow, Keras, PyTorch.

### Advantages / Limitations

- RNN: fast/simple but poor on long histories.
- LSTM: strong long-memory but slow, memory-hungry, still sequential.
- GRU: balanced; slightly weaker than LSTM on the longest dependencies.

### Applications (source list)

Stock price prediction, weather forecasting, demand/sales forecasting, anomaly detection, sensor data prediction.

### Important Exam Points

- Time-series definition + line-plot axes.
- Four components with one-line distinctions (seasonal = fixed period; cyclic = no fixed period).
- Preprocessing chain + stationarity + temporal split + windowing.
- Metric expansions (MAE/MAPE/MSE/RMSE/Bias/Coverage/Theil's U).
- RNN→LSTM→GRU progression for forecasting.

### 15-Mark Question

> **Explain time series forecasting using RNN, LSTM, and GRU. Describe the components of time series, preprocessing and windowing, the forecasting workflow, and evaluation metrics.**
> Answer must cover: definition, trend/seasonality/cyclic/noise, preprocessing steps, sliding windows, RNN vs LSTM vs GRU roles, metrics, applications (stocks, weather, demand, anomaly, sensors).

---

## 7. Reinforcement Learning Fundamentals

### Core Idea

- An **agent learns to take actions in an environment to maximize cumulative reward, through trial and error**.
- Machines learn by interacting with the environment and receiving **rewards or penalties** as feedback.

### Agent

- The **learner / decision-maker** that performs actions.

### Environment

- The **world or system** in which the agent operates.

### State

- **State (s):** the current situation/condition of the agent.

### Action

- **Action (a):** the possible moves/decisions available to the agent.

### Reward

- **Reward (r):** the feedback/result from the environment based on the agent's action.
- Positive reward for progress; penalty (negative reward) for mistakes.

### Policy

- **Policy (π):** the strategy mapping **states to actions**; what the agent uses to pick the next action from the current state.

### Value Function

- **Value Function V(s):** the **expected long-term (cumulative) reward from a state**.

### Q-Function

- **Q-Function Q(s,a):** the **expected long-term reward from taking action a in state s** (and following the optimal policy thereafter).

### Supporting Concepts (source-supported)

- **Reward Function:** provides feedback on actions, guiding the agent toward its goal.
- **Model of the Environment:** predicts future states/rewards; aids planning.
- **Markov Decision Process (MDP):** mathematical framework for RL — defined by **States, Actions, Transition probabilities, Rewards, Discount factor γ**.
- **Types of reinforcement:** **Positive** (adds a desirable event; maximizes performance, sustains change; overuse reduces effectiveness) and **Negative** (removes/avoids an undesirable condition; raises behavior frequency to a minimum standard; may encourage only just-enough action).

### Exploration vs Exploitation

- **Trade-off:** trying new actions (**exploration**) vs choosing known good actions (**exploitation**).
- Often handled via **epsilon-greedy strategy**.
- DQN training rule from the sources: with probability **ε** select a random action (explore); otherwise choose the highest-Q action (exploit). **Decay ε over time** to shift from exploration to exploitation.

### Q-Learning

- A **model-free** method that learns an optimal policy by estimating the **Q-value function**.
- Works well for **small state–action spaces** (e.g., a Q-table); struggles with high-dimensional/continuous states — the motivation for DQN.
- Update rule (Bellman-equation basis), as given in the high-level notes:

$$Q(s,a) \leftarrow Q(s,a) + \alpha\,[\,r + \gamma \max_{a'} Q(s',a') - Q(s,a)\,]$$

### Workflow Diagram

```mermaid
flowchart LR
    A[Agent observes state s] --> B[Policy selects action a - epsilon-greedy]
    B --> C[Environment returns reward r and new state]
    C --> D[Update value estimates]
    D --> A
```

### Working (Maze Example from the Sources)

Robot navigating a maze to reach a **diamond** while avoiding **fire hazards**:

1. **Exploration:** try moves (left/right/up/down) across paths.
2. **Feedback:** positive reward for moving closer to the diamond; penalty for entering a fire hazard.
3. **Adjusting behavior:** favor paths with the highest cumulative reward.
4. **Optimal path:** least hazards + highest reward, learned from experience.

General loop: agent acts → environment returns reward/penalty → agent adjusts behavior → cumulative reward improves over time.

### Applications

- **Robotics:** manufacturing movement optimization.
- **Game playing:** chess, Go, video games (outperforming humans in instances).
- **Industrial control:** real-time optimization (e.g., oil and gas processes).
- **Personalized training systems:** content customized to learning patterns.

### Advantages

- Solves highly complex problems beyond conventional techniques.
- Continuous error correction from environmental feedback.
- Direct real-time interaction and adaptive learning.
- Handles **non-deterministic**, changing environments.

### Limitations / Disadvantages

- Overkill for simple problems where simpler algorithms win.
- **High computational/data requirements**; resource-intensive.
- **Heavily dependent on reward design** — poor rewards give suboptimal/undesired behavior.
- Difficult to debug/interpret why the agent chose an action.

### Important Exam Points

- Agent/Environment/State/Action/Reward one-liners; π, V(s), Q(s,a) definitions.
- MDP tuple; exploration vs exploitation + epsilon-greedy + decay.
- Q-learning update equation; maze example; positive vs negative reinforcement.
- Applications and 4 advantages / 4 disadvantages.

### 15-Mark Question

> **Explain the fundamentals of Reinforcement Learning. Define agent, environment, state, action, reward, policy, value function, and Q-function. Describe exploration vs exploitation and Q-learning with an example.**
> Answer must cover: trial-and-error maximizing cumulative reward, all definitions, MDP, epsilon-greedy, Q-learning equation, maze walkthrough, applications, advantages/disadvantages.

---

## 8. Deep Q-Network (DQN)

### Introduction

- DQN **combines Q-Learning with deep neural networks** to approximate the Q-function for **large/continuous state spaces**.
- Instead of a Q-table, a network parameterized by weights **θ** takes a **state as input and outputs Q-values for all possible actions**: `Q(s,a;θ)`.
- Example: in Atari games, input is **raw pixels**; output is the Q-value vector over actions.
- Famous result from the sources: DeepMind's DQN playing **Atari games from raw pixels (2013/2015)**, reaching superhuman performance.

### Need for DQN

Three challenges addressed (source wording):

1. **High-dimensional state spaces:** Q-tables become infeasible; networks generalize across states.
2. **Continuous input data:** pixel frames and other continuous inputs suit neural networks.
3. **Scalability:** deep representational power solves tasks tabular methods cannot.

### Architecture

1. **Neural Network** — approximates `Q(s,a;θ)`; θ are trainable parameters.
2. **Experience Replay** — stores past transitions **(s, a, r, s′)** in a **replay buffer**; training samples **random mini-batches**, breaking correlation between consecutive experiences and improving generalization.
3. **Target Network** — a separate copy with parameters **θ−** used to compute **stable target Q-values**; **periodically updated** with main-network weights to prevent moving-target instability.

### Q-Value Approximation

- The network replaces the table: state in, action-values out; trained so predictions approach Bellman targets.

### Bellman Equation

- Q-learning update basis (see Section 7 equation). DQN minimizes the gap between predicted and target Q-values built from `r + γ·max Q(s′,a′)`.

### Experience Replay

- As above: buffer of (s,a,r,s′); random mini-batch sampling; breaks sequential correlation; stabilizes and generalizes training.

### Target Network

- As above: frozen-for-intervals copy θ− supplies targets; periodic copy from the main network keeps targets stable.

### Epsilon-Greedy / Exploration

- With probability **ε** take a random action; otherwise take the max-Q action. **Decay ε** over training from exploration toward exploitation.

### Loss Function

Source equation:

$$L(\theta) = E\left[\left(r + \gamma \max_{a'} Q(s', a'; \theta^-) - Q(s, a; \theta)\right)^2\right]$$

Difference between predicted Q-values and target Q-values, minimized by gradient descent.

### Workflow Diagram

```mermaid
flowchart TD
    A[Init replay buffer - main net - target net] --> B[Act epsilon-greedy - random or max-Q]
    B --> C[Store transition in buffer]
    C --> D[Sample random mini-batch]
    D --> E[Compute targets with target network]
    E --> F[Gradient step on Bellman loss]
    F --> G[Periodically copy weights - decay epsilon]
    G --> B
```

### Training Process

1. **Initialization:** replay buffer, main network (θ), target network (θ−); set learning rate (α), discount factor (γ), exploration rate (ε).
2. **Exploration vs exploitation:** epsilon-greedy action selection.
3. **Experience collection:** interact with the environment; store (s,a,r,s′) in the buffer.
4. **Training updates:** sample a mini-batch; compute targets with the target network; update the main network by minimizing the loss with gradient descent.
5. **Target network update:** periodically copy main weights to the target network.
6. **Decay exploration:** gradually decrease ε.

### Applications

- **Atari games** (raw pixels, superhuman play).
- **Robotics:** grasping, navigation, manipulation.
- **Autonomous driving:** lane-changing, obstacle avoidance decisions.
- **Finance:** portfolio optimization, algorithmic trading, risk management.
- **Healthcare:** treatment planning, drug discovery, personalized medicine.

### Advantages

Source-supported DQN strengths (via the "challenges addressed" list): handles high-dimensional/continuous spaces, generalizes across states, scales beyond tabular methods. (RL-level advantages — complex-problem solving, error correction, real-time adaptation — also apply when DQN is the RL implementation.)

### Limitations

- The sources list no dedicated DQN-only limitation list; RL-level limitations apply: resource intensity, reward-design dependence, debugging difficulty.
- Named extensions imply known issues: **Double DQN** reduces overestimation bias; **Dueling DQN** separates value/advantage streams; **Prioritized Experience Replay** improves sampling. Only the names/purposes as stated here are source-supported.

> **Source limitation:** Beyond the extension names and one-line purposes above, the sources give no further Double/Dueling/Prioritized details. Do not expand them.

### Important Exam Points

- Table → network shift: `Q(s,a;θ)`, state in / action-values out, Atari pixels example.
- Two stabilizers: **replay buffer + target network** — be able to explain each in 2–3 lines.
- Loss equation + Q-learning update equation + epsilon-greedy with decay.
- 6-step training loop; 5 application domains.

### 15-Mark Question

> **Explain the Deep Q-Network (DQN). Why is it needed over tabular Q-learning? Describe its architecture (neural network, experience replay, target network), loss function, and training process with applications.**
> Answer must cover: Q-table limits, Q(s,a;θ), replay (s,a,r,s′) + random batches, θ− periodic copy, loss equation, 6 training steps, Atari + 4 more domains.

---

## 9. Reinforcement Learning + DQN (Integrated 15-Mark Answer)

Use this structure when the question asks for RL and DQN together (e.g., "Explain Reinforcement Learning and how DQN implements it").

1. **RL framing (2–3 marks):** agent–environment loop maximizing cumulative reward through trial and error; define s, a, r, π, V(s), Q(s,a); MDP tuple.
2. **Tabular Q-learning and its ceiling (2–3 marks):** model-free Q-value estimation; update equation; fine for small spaces, infeasible for pixels/continuous states.
3. **DQN mapping onto RL (4–5 marks):** network as the Q-function approximator `Q(s,a;θ)`; states in, action-values out; Bellman targets; epsilon-greedy with decay for exploration vs exploitation.
4. **Stabilizers (3 marks):** experience replay — buffer of (s,a,r,s′), random mini-batches break correlation; target network θ− — periodic copy gives stable targets.
5. **Training loop + loss (2–3 marks):** initialize buffer/networks/hyperparameters (α, γ, ε); collect experiences; mini-batch gradient step on the squared Bellman error; periodic target sync; ε decay.
6. **Proof point + scope (1–2 marks):** Atari from raw pixels (2013/2015); robotics, driving, finance, healthcare; extensions named (Double, Dueling, Prioritized).

### Workflow Diagram

```mermaid
flowchart TD
    A[RL loop - agent environment state action reward] --> B[Tabular Q-learning ceiling]
    B --> C[DQN - network approximates Q-values]
    C --> D[Stabilize - replay buffer plus target network]
    D --> E[Train on Bellman loss - epsilon decay]
    E --> F[Optimal policy - Atari robotics driving finance healthcare]
```

> **15-mark model question:** *Explain Reinforcement Learning fundamentals and describe how the Deep Q-Network implements Q-learning for complex environments. Cover the RL components, Q-learning update, DQN architecture with experience replay and target network, loss function, training process, and applications.*

---

# HIGH-PRIORITY 15-MARK QUESTIONS

## Unit 4

### 1. Adam Optimizer — VERY HIGH

> **Explain the Adam optimizer in detail, including its working principle, mathematical formulation, parameters, advantages, and applications.**
> Must cover: Adaptive Moment Estimation; Momentum + RMSProp; 5 steps (gradient, first moment, second moment, bias correction, update); α=0.001, β1=0.9, β2=0.999, ε=1e-8; adaptive-rate/noisy-gradient/large-model advantages; CNN/RNN/Transformer, NLP, vision.

### 2. RMSProp Optimizer — VERY HIGH

> **Explain the RMSProp optimizer, its need over SGD/AdaGrad, working, mathematical formulation, parameters, advantages, disadvantages, and applications.**
> Must cover: Root Mean Square Propagation (Hinton); SGD fixed-rate and AdaGrad aggressive-decay problems; 4 working steps; 3 equations (gradient, E[g²] average with γ, θ update with η and ε); lr 0.001, rho/γ 0.9, ε 1e-8; Keras MNIST pipeline; adaptive-rate/non-stationary/convergence advantages; hyperparameter-sensitivity and sparse-data disadvantages.

### 3. Momentum vs RMSProp vs Adam — VERY HIGH

> **Compare Momentum, RMSProp, and Adam. Explain the principle of each and discuss when each is preferred.**
> Must cover: 8-row comparison table (idea, gradient average, squared gradient, adaptivity, oscillation, speed, complexity, use); RMSProp equations; Adam steps + defaults; Momentum PyTorch line; Adam = Momentum + RMSProp; direction/speed/driver analogies.

### 4. Regularization — HIGH

> **What is overfitting? Explain L1/L2 regularization, Dropout, Batch Normalization, and Weight Decay with examples and a comparison.**
> Must cover: overfitting definition; L1 (absolute + sparsity) vs L2 (squared); Dropout mechanism + `Dropout(0.5)` + test-time scaling; BatchNorm zero-mean/unit-variance + internal covariate shift + `BatchNorm1d` code; Weight decay as L2-equivalent + `weight_decay=1e-5` code; 3-column comparison table.

### 5. Hyperparameter Tuning — HIGH

> **What is hyperparameter tuning? Explain Manual Search, Grid Search, Random Search, and Bayesian Optimization with suitable examples.**
> Must cover: hyperparameters vs parameters; 8-item table; learning-rate selection (0.01 → 92%); grid 2×2 combinations; random trials; Bayesian history-guided fewer-trials line; method comparison; Keras Tuner snippet.

## Unit 5

### 1. Transformer Architecture — VERY HIGH

> **Explain the Transformer architecture in detail, including self-attention, Query/Key/Value, multi-head attention, positional encoding, feed-forward networks, residual connections, and layer normalization.**
> Must cover: Attention Is All You Need (2017); RNN vanishing-gradient and LSTM sequential limits with France/"that country", cat/"it", point Tip/Gesture examples; 6-layer encoder–decoder; Attention and FFN equations; component roles; "Je suis étudiant" example; parallelization and long-range advantages; BERT-encoder / GPT-decoder positioning.

### 2. RNN, LSTM and GRU — VERY HIGH

> **Explain RNN, LSTM, and GRU architectures with their workings, gates, advantages, and limitations. Compare them (with Transformers).**
> Must cover: RNN loops + hidden state + vanishing gradients; LSTM cell state + forget/input/output gates; GRU update/reset gates + fewer parameters; full comparison table (architecture, memory, parameters, speed, parallelism, long-sequence performance, use cases); why Transformers superseded recurrence.

### 3. Time Series Forecasting using RNN/LSTM/GRU — VERY HIGH

> **Explain time series forecasting using RNN, LSTM, and GRU. Describe data characteristics, preprocessing, sequence generation, the forecasting workflow, and evaluation metrics.**
> Must cover: time-series definition + axes; trend/seasonality/cyclic/noise; preprocessing (missing values, outliers, scaling, detrending/deseasonalizing, stationarity) + temporal split + sliding windows; RNN vs LSTM vs GRU forecasting roles; MAE/MAPE/MSE/RMSE/bias/coverage/Theil's U; rolling/walk-forward validation; stocks, weather, demand, anomaly, sensor applications.

### 4. Reinforcement Learning Fundamentals — VERY HIGH

> **Explain the fundamentals of Reinforcement Learning, including agent, environment, state, action, reward, policy, value function, Q-function, exploration vs exploitation, and Q-learning.**
> Must cover: trial-and-error cumulative-reward idea; all 8 definitions; MDP tuple; epsilon-greedy + decay; Q-learning equation; maze (diamond/fire) walkthrough; positive vs negative reinforcement; robotics/games/industrial/personalized-training applications; 4 advantages and 4 disadvantages.

### 5. DQN — VERY HIGH

> **Explain the Deep Q-Network (DQN), its architecture, experience replay, target network, loss function, and training process.**
> Must cover: Q-table limits; `Q(s,a;θ)` state-in/action-values-out with Atari-pixels example; replay buffer (s,a,r,s′) + random mini-batches; θ− periodic copy; loss equation; epsilon-greedy + decay; 6 training steps; Atari (2013/2015) + robotics/driving/finance/healthcare; Double/Dueling/Prioritized one-liners.

### 6. Reinforcement Learning + DQN — VERY HIGH

> **Explain Reinforcement Learning and describe how DQN extends Q-learning to solve complex, high-dimensional problems.**
> Must cover: integrated 6-part structure from Section 9 — RL framing, tabular ceiling, DQN mapping, stabilizers, training loop + loss, Atari proof point and domains.

---

> **Scope note:** Transfer Learning, Fine-tuning, Domain Adaptation, Word Embeddings (Word2Vec/GloVe/FastText), BERT/GPT internals, Sentiment Analysis, and Ethics/Future Trends appear in the provided documents but are outside the chat's Unit 4/5 priority list. They are used above only where they directly support a prioritized answer (notably BERT/GPT positioning for Transformers). Per the task rules, no priority topic was padded with outside knowledge, and unsupported details are marked with source-limitation notes rather than invented.
