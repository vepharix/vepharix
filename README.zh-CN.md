[![Vepharix · 金色连线标出机器学习与其他九个领域的直接依赖关系](assets/fields.svg)](https://github.com/vepharix/vepharix/blob/main/GALAXIES.md)

[English](https://github.com/vepharix) · **中文** · [星图导读（英文）](https://github.com/vepharix/vepharix/blob/main/GALAXIES.md)

我是高喆，在新加坡南洋理工大学读医学人工智能硕士。我的本科专业是应用数学。下面两张星图从不同角度展示了一个概念依赖哪些先前的知识。

### 两张知识星图

**[Human Knowledge Galaxy · 人类知识星图](https://github.com/vepharix/KnowledgeGalaxy)**

机器学习属于人工智能，学它却要先接触线性代数、概率论、统计学和优化。为了在同一张图里表达这两层意思，我把学科归属和知识依赖分开建模。公开版收录了 150 个领域，横幅里的金线标出了机器学习的四个基础领域和五个应用方向。[查看九条连线](https://github.com/vepharix/KnowledgeGalaxy/blob/main/assets/dependencies.svg)

**[Math Galaxy · 数学星图](https://github.com/vepharix/KnowledgeGalaxy/tree/codex/lean-math-galaxy)**

证明 √2 是无理数，要用到哪些整数的性质？我从 Lean 的 mathlib 中追踪证明引用的声明，再把它们映射到数学概念。比较 14 个定理的证明，可以降低大量证明共用的基础工具在图中的权重。[从根号 2 和素数无穷的证明看起](https://github.com/vepharix/KnowledgeGalaxy/blob/codex/lean-math-galaxy/data/mathematics/proof-routes/basic-proofs.json#L7-L12)

### 两个实验

**[预测住院时长](https://github.com/vepharix/MachineLearingOfMedicine)**  
给患者估计还要住几天，和给医院估计一共需要多少床日，会选出不同的模型。在包含 1,775 次住院记录的独立测试集上，换用经过校正的岭回归后，总床日的低估幅度从 **25.60% 降至 0.71%**，每次住院的平均绝对误差却从 6.68 天增加到 7.22 天。[查看实验设计与分组结果](https://github.com/vepharix/MachineLearingOfMedicine/tree/main/Experiments/06_remaining_length_of_stay)

**[五万件商品的多轮对话检索](https://github.com/vepharix/techjam-conversational-search)**  
用户先说“黑色跑鞋”，接着改口“还是白色的，休闲一点”。我们的离线检索系统保留“鞋”这个品类，更新颜色和用途，再给候选商品重新排序。在 开发集的 2,000 次会话中，有 **1,985 次**在十轮对话内将目标商品排进前十。[查看检索流程](https://github.com/vepharix/techjam-conversational-search/blob/main/shopping_copilot/core/pipeline.py)

[混合模式函数图谱](https://github.com/vepharix/blend-mode-function-atlas) · 把上下两层交换，叠加就变成了强光。用 17 组函数图观察图层混合的数学规律。
