# FDExOAAIAgent

FDE，OA本体架构师以及AI Agent

# 本仓库目录结构

1. courseware 课程课件
2. scripts 带本体智能体项目的脚本文件
   1. check_env.py  检查环境
   2. check_ontology.py 检查本体

# 文件检索

1. [实战前工具准备和知识准备](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/%E5%AE%9E%E6%88%98%E5%89%8D%E5%87%86%E5%A4%87.md) [比较使用本体和不使用本体解决问题的方法](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/FDExOAAIAgent.md#%E6%AF%94%E8%BE%83%E4%BD%BF%E7%94%A8%E6%9C%AC%E4%BD%93%E5%92%8C%E4%B8%8D%E4%BD%BF%E7%94%A8%E6%9C%AC%E4%BD%93%E8%A7%A3%E5%86%B3%E9%97%AE%E9%A2%98%E7%9A%84%E6%96%B9%E6%B3%95)  [比较使用本体和不使用本体的智能体](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/FDExOAAIAgent.md#%E6%AF%94%E8%BE%83%E4%BD%BF%E7%94%A8%E6%9C%AC%E4%BD%93%E5%92%8C%E4%B8%8D%E4%BD%BF%E7%94%A8%E6%9C%AC%E4%BD%93%E7%9A%84%E6%99%BA%E8%83%BD%E4%BD%93)
2. [FDE×本体架构师实战培训大纲.md](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/FDE%C3%97%E6%9C%AC%E4%BD%93%E6%9E%B6%E6%9E%84%E5%B8%88%E5%AE%9E%E6%88%98%E5%9F%B9%E8%AE%AD%E5%A4%A7%E7%BA%B2.md)
3. [实践营课件](https://bettermorn.github.io/FDExOAAIAgent/courseware)
4. [5个Lab实践说明全版](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/%E4%BA%94%E4%B8%AALab%E5%B7%A5%E4%BD%9C%E8%AF%B4%E6%98%8E.md)    [5个Lab实践说明简版](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/%E4%BA%94%E4%B8%AALab%E5%B7%A5%E4%BD%9C%E8%AF%B4%E6%98%8E%E7%AE%80%E7%89%88.md)
[5个Lab给CodeBuddy的提示词汇总](https://github.com/bettermorn/domain-agent-starter/blob/main/README.md#%E4%BB%A3%E7%A0%81%E8%AF%B4%E6%98%8E)
5. 参考代码仓库 根据 [实践营课件](https://bettermorn.github.io/FDExOAAIAgent/courseware) 5个Lab完成的[带本体的领域智能体入门案例](https://github.com/bettermorn/domain-agent-starter)  [海上风电场运维智能体](https://github.com/bettermorn/OffshoreWindOnMAgent)  [中医方证学习助手](https://github.com/bettermorn/TCMRxAgent)  [代码说明LLM、本体和语料知识库在智能体中的作用](https://github.com/bettermorn/OffshoreWindOnMAgent/blob/main/docs/%E6%99%BA%E8%83%BD%E9%97%AE%E7%AD%94%E5%B7%A5%E4%BD%9C%E5%8F%B0-%E9%97%AE%E7%AD%94%E6%B5%81%E7%A8%8B.md)
6. 参考代码演示视频  [【无声演示】海上风电场运维智能体的本体能力演示](https://www.bilibili.com/video/BV1TF1CzwELJ)  [【无声演示】中医处方学习智能体的本体能力](https://www.bilibili.com/video/BV1XxkCzYEuC/)
   [【无声演示】海上风电场运维智能体的本体设计模式](https://www.bilibili.com/video/BV1fQC4zeEFF/)
   [【无声演示】海上风电场运维智能体的本体推理与质量](https://www.bilibili.com/video/BV1g6CdzvEcf/)
   [【无声演示】海上风电场运维智能体之本体存储查询和映射](https://www.bilibili.com/video/BV1HHCxzKE9L/)
7. 本体参考 [海上风电场运维智能体OA](https://github.com/bettermorn/OffshoreWindOnMAgent/tree/main/docs/oa) 和 [中医方证学习智能体OA](https://github.com/bettermorn/TCMRxAgent/tree/main/docs/oa)
8. [高质量提示词模板](https://github.com/bettermorn/AIAgent/blob/main/courseware/AIAgentPromptTemplate.md) 供使用智能体时参考
9. [作品检查及答辩问题](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/%E4%BD%9C%E5%93%81%E6%A3%80%E6%9F%A5%E5%92%8C%E7%AD%94%E8%BE%A9%E9%97%AE%E9%A2%98.md)

# 项目仓库架构

```text
domain-agent-starter/
├── docs/oa/            # OA-* 交付物，也是 CodeBuddy 的上下文
├── corpus/             # 行业文档（RAG 语料）
├── ontology/           # ontology.ttl  shapes.ttl  data.ttl  queries.rq
├── agent/
│   ├── kg.py           # 图谱加载、子图扩展、查询工具
│   ├── rag.py          # 切块、混合检索、RRF、子图序列化
│   ├── memory.py       # 工作记忆、逐轮记录、长期记忆
│   ├── guardrails.py   # 输入输出护栏、风险分级
│   ├── tools.py        # 工具注册表（白名单）
│   └── agent.py        # 规划 → 工具 → 合成 → 校验
├── eval/               # golden.jsonl  run_eval.py
├── scripts/            # check_env.py  check_ontology.py
└── README.md
```

## 建库命令

```text
# 1. 初始化项目仓库结构
mkdir domain-agent-starter && cd domain-agent-starter
git init -b main

# 2. 规范的分支管理策略
git checkout -b develop   # 开发主分支（main 留作生产/发布）

# 3. 规范的项目目录结构
mkdir -p docs/oa \
corpus \
ontology \
agent \
eval \
scripts

# 4. 目录占位（Git 不跟踪空目录）
touch docs/oa/.gitkeep corpus/.gitkeep

# 5. 初始化各模块源文件
touch README.md \
ontology/{ontology.ttl,shapes.ttl,data.ttl,queries.rq} \
agent/{kg.py,rag.py,memory.py,guardrails.py,tools.py,agent.py} \
eval/{golden.jsonl,run_eval.py} \
scripts/{check_env.py,check_ontology.py}

# 6. 首次提交
git add -A
git commit -m "chore: scaffolding"
```
# 常见问题 FAQ
#### 1. FDExOA适合哪些工作角色参加？
答：AI 应用交付工程师 ，解决方案架构师，数据 / 知识工程师 ，希望转型 FDE 或 OA 的技术人员，知识密集型行业业务专家，如律师，税务师等。均可理解从业务问题访谈到智能体实现的具体方法。
- 对技术类学员，可以强化业务访谈技能，发展本体建模方法能力。
- 对业务专家学员，可以打消对技术的神秘感，自己亲手完成一个行业知识智能体，理解本体智能体的作用。
#### 2. FDExOA用零代码就够了吗？
答：本课程提供了开发智能体的所有参考提示词，但掌握本体架构师能力还需要学习本体基本概念和智能体专业知识，**不能**认为零代码就能成为本体架构师。
#### 3. 本体智能体适合哪些场景？
答：复杂业务场景，需要将隐形知识留存到系统中。
适用特征如下
- **术语有歧义、需要跨系统对齐**：把口语说法对应到唯一概念键，模型只能从候选词中选，选不出就返回空。
- **答案可追责**：结论带文档号、版本、章节；没有证据就回复“无法确定”，不调用模型。
- **操作有红线**：限值、作业票、资质由规程而不是提示词规定，越界就报错、拒答或转人工。
- **知识持续积累**：需要版本、血缘、回归测试集和“候选→审核→生效”流程。
#### 4. 本体智能体不适合哪些场景？
一次性分析、开放域问答、尚无稳定概念体系的领域。
##### 一、问题类型不合适
1. 一次性分析、临时探索：等建模、签字流程做完，事情已经过去，投入无法分摊。
2. 开放域问答、长尾知识：本体只认已经建过的概念；问 GUI 范围外的内容会答“超出范围”，表现比纯模型更“笨”。
3. 生成创作类任务：写方案、文案、改写，确定性帮不上忙，还会增加约束。
4. 纯预测与优化：风速预测、负荷预测、排班排产属于统计模型与求解器的问题，本体只负责定义概念和约束。
5. 步骤事先未知的任务：确定性编排只有固定几条流程，无法组合出新任务。
6. 需要价值取舍的智慧层：抢修还是等下周、换件花 30 万还是承担发电损失，答案是取舍而不是结论，因此只能给出两个方案及各自代价，并留出签字确认的位置。
##### 二、知识基础不牢
7. 概念体系未稳定：业务方对“客户”“物料”各说各话，应先做冲突矩阵和访谈，不要先建模。
8. 术语无歧义、单一来源的字段查询：答案错了也没人追问，根本不需要本体。
9. 底层数据不可靠：时钟漂移 12 分钟、缺少设备主数据时，低层错误会在无人察觉的情况下向上传播，应先治理数据。
10. 只需检索条文的提问：查“两票三制”、缺陷判定标准、分时电价政策，普通 RAG 就够，上本体更慢、更浪费。
11. 没人维护、没人治理：没有版本、血缘、回归门禁，手册很快过期；约束虽然全都写了，却没有一条会真正触发报错，等于没有本体。
##### 三、风险与责任不匹配
12. 出错代价低：答错后重问即可，不需要再承担溯源和引用成本。
13. 高风险却要求全自动：审批必须由规则引擎加人工完成；倒闸操作只能由智能体审核、由人签发。
14. 没有签字环节、没有责任人：再确定的答案也没人敢用。
##### 四、成本不划算
15. 建模很贵：一个故障族就要 6 条问句、6 条查询、6 条约束，还要业务方逐条签字。只有**高频、反复发生、出错后果严重**的窄切口才划算；低频长尾不值得。
