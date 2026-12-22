# 本体入门学习

[本体入门1：怎样写好能力问题（CQ）以海上风电场运维智能体为例](https://blog.csdn.net/weixin_38575258/article/details/172120843)

[本体入门2:用形式化表达与约束方法让机器理解和执行本体](https://blog.csdn.net/weixin_38575258/article/details/172178131)

[本体入门3: 本体设计模式 以海上风电场运维智能体为例](https://blog.csdn.net/weixin_38575258/article/details/172257306)

[本体入门4: 本体存储查询与映射-CSDN博客](https://blog.csdn.net/weixin_38575258/article/details/172491435)

[本体入门5: 带本体的智能体和不带本体的智能体-CSDN博客](https://blog.csdn.net/weixin_38575258/article/details/172565409)

[本体入门6:语义推理与计算 算出没写下来的话](https://blog.csdn.net/weixin_38575258/article/details/172565234)

[本体入门7: 本体对齐与融合](https://blog.csdn.net/weixin_38575258/article/details/172840971)

[本体入门8:数据治理与语义集成 把本体锚进既有体系](https://blog.csdn.net/weixin_38575258/article/details/172892912)

[本体入门9:知识图谱工程 把模式填成实例](https://blog.csdn.net/weixin_38575258/article/details/172893336)

[本体入门10:语义应用与智能体 本体约束下的确定性编排](https://blog.csdn.net/weixin_38575258/article/details/172893846)

[D7_本体对齐与融合.md](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/D7_%E6%9C%AC%E4%BD%93%E5%AF%B9%E9%BD%90%E4%B8%8E%E8%9E%8D%E5%90%88.md)
[D8_数据治理与语义集成.md](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/D8_%E6%95%B0%E6%8D%AE%E6%B2%BB%E7%90%86%E4%B8%8E%E8%AF%AD%E4%B9%89%E9%9B%86%E6%88%90.md)
[D9_知识图谱工程.md](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/D9_%E7%9F%A5%E8%AF%86%E5%9B%BE%E8%B0%B1%E5%B7%A5%E7%A8%8B.md)
[D10_语义应用与智能体.md](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/D10_%E8%AF%AD%E4%B9%89%E5%BA%94%E7%94%A8%E4%B8%8E%E6%99%BA%E8%83%BD%E4%BD%93.md)


[本体入门：让机器真正"读懂"业务的那张底图](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/ontologybasic.md)

[TBox 和 ABox 图案例](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/%E4%B8%A4%E4%B8%AA%E9%A1%B9%E7%9B%AETBox%E4%B8%8EABox%E5%9B%BE.md)

[获得胜任力问题的访谈模板](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/%E8%AE%BF%E8%B0%88%E6%A8%A1%E6%9D%BF_%E4%B8%BA%E4%BA%86%E5%86%99%E5%87%BA%E5%A5%BDCQ.md)

[获得胜任力问题的访谈模板-简版](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/ontology/%E8%AE%BF%E8%B0%88%E6%A8%A1%E6%9D%BF_%E7%AE%80%E7%89%88.md)

# 带本体的领域智能体提示词

请帮我实现一个带本体的领域智能体，核心原则是：本体管事实、语料管依据、LLM 只管表达。

1. 本体（唯一权威底座）
   - 定义实体类型、关系（含定义域/值域）、术语同义词表、阈值与安全限值、高风险关键词。
   - 写入须过校验（类型/范围/引用），默认只进候选区，人工审核后才入图。
   - 负责：口语→标准概念归一化、意图与工具路由、图谱多跳取证（因果链/结构/事件时间/资质/环境约束）、红线约束、工具参数受限枚举。

2. 语料知识库（非结构化依据）
   - 文档版本化，只取 active 版本；按章节切分并保留 doc_no/version/section/page。
   - 检索：向量 + BM25 → RRF 融合 → 轻量重排，返回带出处的证据。
   - 负责：规程条款、限值、步骤的原文出处，供答案 [n] 引用。

3. LLM（只在两端出场）
   - 开头：意图规则未决、词表匹配不到时兜底，只能从候选里选，不许造词。
   - 结尾：把本体与语料取到的证据组织成分点中文答案，强制 [n] 引用，数值只能来自证据。
   - 不生成事实；无证据时直接返回“无法确定”，不调用 LLM。

4. 流程与边界
   - 请求处理顺序：输入护栏 → 实体/意图/故障识别 → 本体路由 → 按意图取证 → 生成 → 输出护栏。
   - 图谱证据优先于文档；答案只在图里的问题（结构/事件/资质/环境）先查图。
   - 给出代码分层（ontology / terms / kg / documents / retrieval / orchestrator / guardrails）和最小可运行示例，含 1 个问答用例与 1 个诊断用例的走查。
