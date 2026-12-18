![Vepharix](assets/fields.svg)

[English](https://github.com/vepharix) · **中文**

我是高喆，在新加坡南洋理工大学读医学人工智能硕士。我的本科专业是应用数学。做过生物医学检索和多轮对话检索的项目。

### 两个实验

**[药物重定位与图文检索](https://github.com/vepharix/drug-repurposing)**  
在 Hetionet 上，按疾病共享的基因来推荐已有治疗药物，检索效果超过了图文融合模型。保持每个节点的连接数不变，随机重连疾病和基因后，基因迁移方法的平均精度均值（mAP）从 **0.2383 降至 0.1293**。实验衡量的是已记录治疗关系的检索能力。[查看对照实验](https://github.com/vepharix/drug-repurposing/blob/main/results/README.md)

**[五万件商品的多轮对话检索](https://github.com/vepharix/techjam-conversational-search)**  
用户先说“黑色跑鞋”，接着改口“还是白色的，休闲一点”。我们的离线检索系统保留“鞋”这个品类，更新颜色和用途，再给候选商品重新排序。在开发集的 2,000 次会话中，有 **1,985 次**在十轮对话内将目标商品排进前十。[查看检索流程](https://github.com/vepharix/techjam-conversational-search/blob/main/shopping_copilot/core/pipeline.py)
