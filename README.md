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
