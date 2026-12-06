# FDExOAAIAgent
FDE，OA本体架构师以及AI Agent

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
