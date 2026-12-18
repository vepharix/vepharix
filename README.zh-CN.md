[![Vepharix · 金色连线标出机器学习与其他九个领域的直接依赖关系](assets/fields.svg)](https://github.com/vepharix/vepharix/blob/main/GALAXIES.md)

[English](https://github.com/vepharix) · **中文** · [星图导读（英文）](https://github.com/vepharix/vepharix/blob/main/GALAXIES.md)

我是高喆，在新加坡南洋理工大学读医学人工智能硕士。我的本科专业是应用数学。下面两张星图从不同角度展示了一个概念依赖哪些先前的知识。

### 两张知识星图

**[Human Knowledge Galaxy · 人类知识星图](https://github.com/vepharix/HumanKnowledgeGalaxy)**

机器学习属于人工智能，学它却要先接触线性代数、概率论、统计学和优化。为了在同一张图里表达这两层意思，我把学科归属和知识依赖分开建模。新版支持中英文检索和课程号查询。横幅取自最初的 150 个领域，金线标出了机器学习的四个基础领域和五个应用方向。[查看九条连线](https://github.com/vepharix/vepharix/blob/main/assets/dependencies.svg)

**[Math Galaxy · 数学星图](https://github.com/vepharix/MathGalaxy)**

证明 √2 是无理数，要用到哪些整数的性质？我从 Lean 的 mathlib 中追踪证明引用的声明，再把它们映射到数学概念。比较 29 条证明路径，可以降低大量证明共用的基础工具在图中的权重。[从根号 2 和素数无穷的证明看起](https://github.com/vepharix/MathGalaxy/blob/main/data/mathematics/proof-routes/basic-proofs.json#L8-L25)

### 两个实验

**[药物重定位与图文检索](https://github.com/vepharix/drug-repurposing)**  
在 Hetionet 上，按疾病共享的基因来推荐已有治疗药物，检索效果超过了图文融合模型。保持每个节点的连接数不变，随机重连疾病和基因后，基因迁移方法的平均精度均值（mAP）从 **0.2383 降至 0.1293**。实验衡量的是已记录治疗关系的检索能力。[查看对照实验](https://github.com/vepharix/drug-repurposing/blob/main/results/README.md)

**[五万件商品的多轮对话检索](https://github.com/vepharix/techjam-conversational-search)**  
用户先说“黑色跑鞋”，接着改口“还是白色的，休闲一点”。我们的离线检索系统保留“鞋”这个品类，更新颜色和用途，再给候选商品重新排序。在开发集的 2,000 次会话中，有 **1,985 次**在十轮对话内将目标商品排进前十。[查看检索流程](https://github.com/vepharix/techjam-conversational-search/blob/main/shopping_copilot/core/pipeline.py)
