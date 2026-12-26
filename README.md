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
4. [5个Lab实践说明全版](https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/%E4%BA%94%E4%B8%AALab%E5%B7%A5%E4%BD%9C%E8%AF%B4%E6%98%8E.md)    [5个Lab实践说明简版] [5个Lab给CodeBuddy的提示词汇总](https://github.com/bettermorn/domain-agent-starter/blob/main/README.md#%E4%BB%A3%E7%A0%81%E8%AF%B4%E6%98%8E) (https://github.com/bettermorn/FDExOAAIAgent/blob/main/courseware/%E4%BA%94%E4%B8%AALab%E5%B7%A5%E4%BD%9C%E8%AF%B4%E6%98%8E%E7%AE%80%E7%89%88.md)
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
