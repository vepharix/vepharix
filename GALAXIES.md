[English profile](https://github.com/vepharix) · [中文主页](README.zh-CN.md)

# Reading the two galaxies

The gold lines in my profile banner all touch one field, **machine learning**. Follow them in one direction to find the mathematics it draws on. Follow them in the other to see where those methods are used.

![Probability, statistics, optimization and linear algebra feed into machine learning. Five fields draw on it.](assets/dependencies.svg)

## Where does machine learning belong?

In [Human Knowledge Galaxy](https://github.com/vepharix/HumanKnowledgeGalaxy), the answer depends on which relationship you follow.

| Question | What the map records |
| --- | --- |
| Which field contains it? | Artificial intelligence is its parent. |
| Which fields does it draw on? | Probability, statistics, optimization and linear algebra. |
| Which fields use it? | Deep learning, computer vision, natural language processing, robotics and computational neuroscience. |

Try moving machine learning to another parent. Its group changes, but its position stays fixed. The layout uses dependencies and relatedness to place points. Membership tells the viewer how to group them.

These choices are open to debate. In the [relationship data](https://github.com/vepharix/HumanKnowledgeGalaxy/blob/main/data/relations.json), search for `machine-learning`. **H** records membership, **D** records a directed dependency and **R** records relatedness. The same pair can appear twice. Linear algebra is a foundation for machine learning, and the two also share methods.

## What does a proof depend on?

[Math Galaxy](https://github.com/vepharix/MathGalaxy) starts with a different kind of evidence. A proof in Lean refers to earlier declarations. Following those references produces a graph that includes both mathematical ideas and routines used throughout the library.

Start with [two entries in the proof catalog](https://github.com/vepharix/MathGalaxy/blob/main/data/mathematics/proof-routes/basic-proofs.json#L8-L25).

| Theorem | Lean declaration | What to look for |
| --- | --- | --- |
| √2 is irrational | `irrational_sqrt_two` | How a statement about real numbers draws on divisibility. |
| There are infinitely many primes | `Nat.exists_infinite_primes` | How much of the argument stays within elementary number theory. |

The experiment compares each target with the other 28 targets and a [baseline set](https://github.com/vepharix/MathGalaxy/blob/main/data/mathematics/proof-routes/basic-proofs.json#L268). References common to many proofs receive less weight. A highlighted route describes one formalization. Another proof of the same theorem could follow a different route.

[Browse all 29 targets](https://github.com/vepharix/MathGalaxy/blob/main/data/mathematics/proof-routes/basic-proofs.json) · [Read the extraction code](https://github.com/vepharix/MathGalaxy/blob/main/formal/lean/KnowledgeGalaxy/ExtractProofCone.lean)
