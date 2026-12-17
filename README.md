[![Vepharix · Applied mathematics, medical AI and information retrieval. Gold edges trace the nine dependencies involving machine learning.](assets/fields.svg)](https://github.com/vepharix/KnowledgeGalaxy)

I’m Zhe Gao. I study AI in Medicine at Nanyang Technological University in Singapore. I build tools for exploring how ideas depend on one another, and I study what gets lost when we judge a model by a single score.

### Two maps of knowledge

**[Human Knowledge Galaxy](https://github.com/vepharix/KnowledgeGalaxy)** · What would you study before machine learning?  
The original map above places machine learning under AI and traces its prerequisites across disciplines. The newer version lets you search by course number or topic, then follow the connections in either direction. [Explore the original 150 fields](https://github.com/vepharix/KnowledgeGalaxy/blob/main/data/fields.json)

**[Math Galaxy](https://github.com/vepharix/KnowledgeGalaxy/tree/codex/lean-math-galaxy)** · What goes into a proof that √2 is irrational?  
I trace dependencies in Lean’s mathlib and map them to mathematical concepts. Comparing several proofs helps separate the machinery they share from the ideas specific to each proof. [Inspect the proof routes](https://github.com/vepharix/KnowledgeGalaxy/blob/codex/lean-math-galaxy/data/mathematics/proof-routes/basic-proofs.json)

### Selected experiments

**[Forecasting hospital stays](https://github.com/vepharix/MachineLearingOfMedicine)**  
On 1,775 held-out admissions, the model with the lowest per-patient error underestimated total remaining bed-days by **25.6%**. Switching to a corrected ridge model reduced the shortfall to **0.71%** and raised mean absolute error from 6.68 to 7.22 days. [Compare the models](https://github.com/vepharix/MachineLearingOfMedicine/tree/main/Experiments/06_remaining_length_of_stay)

**[Conversational search over 50,000 products](https://github.com/vepharix/techjam-conversational-search)**  
“Black running shoes.” Then, “Actually, white and casual.” Our offline agent keeps the product category, replaces the outdated preferences and reranks the candidates. The target appeared in the top ten within ten turns in **1,985 of 2,000** development sessions. [See the search policy](https://github.com/vepharix/techjam-conversational-search/blob/main/starter/agent.py)

[Blend Mode Function Atlas](https://github.com/vepharix/blend-mode-function-atlas) · Swap the two layers and Overlay becomes Hard Light. Explore the symmetry across 17 blend modes.
