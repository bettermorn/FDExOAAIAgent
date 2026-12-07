# 两个项目 TBox 与 ABox 图

> **结论**：两个项目都做了「概念层（TBox）+ 实例层（ABox）」两层分离，但落地方式不同 ——
> 风电是**单一 Python 声明 + PostgreSQL 两张表**，一套本体贯穿读写；
> 中医是**两套本体并存**：`ontology/ontology.ttl` 走 RDF/OWL/SHACL 路线负责 CQ 回归，`agent/tcmagent/knowledge/ingest.py` 走属性图路线负责 Agent 运行时查询。
> 两套的类名只共享 4 个（Formula / Herb / Feature / Clause），关系名几乎全不同。

本文所有数量与命名均取自源码实测，不是文档转述（文档与代码存在漂移，见第 6 节）。

---

## 0. 材料依据

| 文件 | 行数 | 提供什么 |
|---|---|---|
| `OffshoreWindOnMAgent/code/windom/ontology.py` | 382 | 风电 TBox 权威定义：`ENTITY_TYPES`、`RELATION_SPEC`、`FAULTS`、`SENSORS`、`SPARE_PARTS`、`WARNING_LEVELS` |
| `OffshoreWindOnMAgent/code/windom/seed.py` | 416 | 风电 ABox 生成逻辑：资产树、知识图谱写入、历史工单、F-2023-018 经典案例 |
| `OffshoreWindOnMAgent/docs/本体应用.md` | 194 | 三层分工、五环节用法、四个缺口 |
| `OffshoreWindOnMAgent/docs/oa/{OA-Glossary-Draft,OA-Conflict-Matrix,OA-CQ-v0.1}.md` | — | 术语归一、冲突处置、CQ 验收标准 |
| `TCMRxAgent/ontology/ontology.ttl` | 156 | 中医 TBox **规范层**：5 类、11 对象属性、4 数据属性 |
| `TCMRxAgent/ontology/data.ttl` | 206 | 中医 ABox：7 方、10 药、13 证候要点、13 条文、13 条组成 |
| `TCMRxAgent/ontology/shapes.ttl` | 101 | 中医 SHACL 约束（含「禁现代克数」机器闸门） |
| `TCMRxAgent/ontology/queries.rq` | 124 | 8 条 CQ 的 SPARQL 回归查询 |
| `TCMRxAgent/agent/tcmagent/knowledge/ingest.py` | 338 | 中医 TBox **运行层**：9 节点类型、13 关系类型 |
| `TCMRxAgent/agent/tcmagent/core/kg.py` | 131 | 图查询读路径（含关系白名单） |
| `TCMRxAgent/docs/oa/*` | — | 术语 14 条、冲突 7 处、CQ 8 条 |

---

## 1. 落地方式对照

| 维度 | 赛道 A · 海上风电 | 赛道 B · 中医方证 |
|---|---|---|
| 概念层载体 | `ontology.py` 里的 Python 常量 | `ontology.ttl`（OWL）+ `ingest.py`（属性图） |
| 实例层载体 | PostgreSQL `kg_entities` / `kg_relations` | `data.ttl`（RDF）+ PostgreSQL `kg_nodes` / `kg_edges` |
| 类（节点类型）数 | **23** | **5**（TTL）／**9**（代码） |
| 关系类型数 | **22** | **11**（TTL）／**13**（代码） |
| 定义域/值域校验 | 有，`RELATION_SPEC` + `check_relation()` | TTL 有 `rdfs:domain/range`；代码无 |
| 结构约束 | 无（轻量校验即上限） | 有，`shapes.ttl`（SHACL 封闭世界校验） |
| 校验覆盖到什么 | 关系两端类型；**实体类型不校验** | 关系两端类型 + 基数 + 值域 + 字符串模式 |
| 实例规模 | 数千节点（资产树占绝大多数） | 56 个节点、约 138 条断言 |
| 时间维度 | 有（`valid_from` / `valid_to`，支持「部件更换履历」） | 无 |

---

## 2. 赛道 A · 海上风电 TBox

23 类按用途分五域。第五域「Env」只有声明、没有实例，用虚线单独标出。

```mermaid
graph TB
  subgraph A1["① 资产域 · 9 类"]
    WF["WindFarm 风电场"]
    TB["Turbine 风机"]
    SS["Substation 升压站"]
    CB["Cable 海缆"]
    MS["Mast 测风塔"]
    SUB["SubSystem 子系统"]
    CP["Component 部件"]
    SE["Sensor 传感器"]
    CC["ComponentClass 部件类型"]
  end

  subgraph A2["② 故障知识域 · 6 类"]
    FT["Fault 故障"]
    CA["Cause 原因"]
    CK["CheckItem 检查项"]
    AC["Action 措施"]
    SP["SparePart 备件"]
    WL["WarningLevel 预警等级"]
  end

  subgraph A3["③ 文档域 · 1 类"]
    DC["Document 规程"]
  end

  subgraph A4["④ 事件与组织域 · 6 类"]
    WO["WorkOrder 工单"]
    CS["Case 案例"]
    EV["Event 事件"]
    PE["Person 人"]
    RO["Role 角色"]
    QU["Qualification 资质"]
  end

  subgraph A5["⑤ 已声明未接入 · 1 类"]
    EN["Env 环境"]
  end

  WF -->|contains 可传递| TB
  WF -->|contains| SS
  WF -->|contains| CB
  WF -->|contains| MS
  TB -->|contains| SUB
  SUB -->|contains| CP
  CP -->|installed_on| TB
  SE -->|monitors| CP
  CP -->|instance_of| CC
  CC -->|has_fault| FT
  FT -->|possible_cause| CA
  CA -->|check| CK
  CA -->|remedy| AC
  AC -->|needs_part| SP
  FT -->|warning_level| WL
  AC -->|cites| DC
  FT -->|cites| DC
  WO -->|handles| FT
  WO -->|root_cause| CA
  WO -->|adopted| AC
  WO -->|on_component| CP
  WO -->|result| CS
  CS -->|handles| FT
  EV -->|on_asset| CP
  EV -->|about_fault| FT
  PE -->|holds_role| RO
  PE -->|holds_qual| QU
  AC -->|requires_qual| QU
  EN -.->|constrains 从未写入| AC
```

图中只画了每条关系的**一个代表性端点**。完整的定义域/值域如下（`RELATION_SPEC` 实测 22 条）：

| # | 关系 | 中文名 | 定义域（起点） | 值域（终点） | 实际使用 |
|---|---|---|---|---|---|
| 1 | `contains` | 包含 | WindFarm, Turbine, Substation, Cable, Mast, SubSystem | Turbine, Substation, Cable, Mast, SubSystem, Component | ✅ 资产树，**唯一可传递关系** |
| 2 | `installed_on` | 安装于 | Component | Turbine, Substation, Cable, Mast | ✅ 带 `valid_from/valid_to` |
| 3 | `monitors` | 监测 | Sensor | Component, Turbine, Substation, Cable, Mast | ✅ |
| 4 | `has_fault` | 可能发生 | ComponentClass, Component, Cable, Substation | Fault | ⚠️ 只用 `ComponentClass` 起点；另 3 个起点声明未用 |
| 5 | `possible_cause` | 可能原因 | Fault | Cause | ✅ 带 `prior` + `freq` |
| 6 | `check` | 建议检查 | Cause | CheckItem | ✅ |
| 7 | `remedy` | 对应措施 | Cause | Action | ✅ |
| 8 | `needs_part` | 所需备件 | Action | SparePart | ✅ |
| 9 | `cites` | 引用依据 | Action, Fault, Cause | Document | ✅ 带 `section` |
| 10 | `handles` | 处理 | WorkOrder, Case | Fault | ✅ 工单 |
| 11 | `adopted` | 采用措施 | WorkOrder, Case | Action | ✅ 工单 |
| 12 | `root_cause` | 根因 | WorkOrder, Case | Cause | ✅ 工单 |
| 13 | `result` | 处理结果 | WorkOrder, Case | Case, WorkOrder | ❌ 仅声明 |
| 14 | `on_component` | 发生于部件 | WorkOrder, Case | Component | ✅ 工单 |
| 15 | `instance_of` | 属于类型 | Component | ComponentClass | ✅ |
| 16 | `warning_level` | 预警等级 | Fault | WarningLevel | ✅ 带 `threshold` + `direction` |
| 17 | `constrains` | 约束 | Env | Action | ❌ 仅声明 |
| 18 | `on_asset` | 发生于资产 | Event | Turbine, Substation, Cable, Mast, Component | ✅ 告警/工单事件 |
| 19 | `about_fault` | 涉及故障 | Event | Fault | ✅ |
| 20 | `holds_role` | 担任角色 | Person | Role | ✅ |
| 21 | `holds_qual` | 持有资质 | Person | Qualification | ✅ `valid_to` 即证书到期 |
| 22 | `requires_qual` | 需要资质 | Action | Qualification | ✅ 由 `FAULTS[].causes[].actions[].needs` 推出 |

**⚠️ 与文档的差异**：`docs/本体应用.md` 写「20 类实体、17 种关系」，实测是 **23 类、22 关系**；文档写 `has_fault` 的起点只有 `ComponentClass`，实测是 4 类（`ComponentClass, Component, Cable, Substation`）。

---

## 3. 赛道 A · 海上风电 ABox（两个切片）

### 3.1 资产树与部件更换履历

这是风电 ABox 里唯一带**时间有效性**的部分：WT-023 的齿轮箱 2025-08 换过一次，旧部件保留为独立节点、关系置 `valid_to`，因此「2024 年这台风机的齿轮箱是什么」可答，而中医 ABox 没有这个能力。

```mermaid
graph TB
  EH01["EH-01 东海一号风电场<br/>WindFarm · 100 台 · 600 MW"]
  WT023["WT-023<br/>Turbine · SG-6.0-170 · 2022 投运"]
  WT017["WT-017 / WT-068<br/>Turbine · eff 0.935 偏低（刻意埋的性能退化样本）"]

  SUB1["WT-023:传动系统<br/>SubSystem"]
  SUB2["WT-023:电气系统<br/>SubSystem"]
  SUB3["WT-023:风轮系统 / 液压系统 / 支撑结构<br/>SubSystem"]

  GB["WT-023-GB<br/>Component · gearbox · 现行"]
  GBO["WT-023-GB-OLD<br/>Component · gearbox<br/>2023-05-01 → 2025-08-15（已失效）"]
  GN["WT-023-GN<br/>Component · generator"]
  CV["WT-023-CV<br/>Component · converter"]

  S1["WT-023:gearbox_oil_temp<br/>Sensor · 额定 62 ℃"]
  S2["WT-023:gearbox_vibration<br/>Sensor · 额定 2.4 mm/s"]
  S3["WT-023:cooling_airflow<br/>Sensor · 额定 100 %"]

  CCG["gearbox<br/>ComponentClass"]
  CCGN["generator<br/>ComponentClass"]

  EH01 -->|contains| WT023
  EH01 -->|contains| WT017
  WT023 -->|contains| SUB1
  WT023 -->|contains| SUB2
  WT023 -->|contains| SUB3
  SUB1 -->|contains| GB
  SUB2 -->|contains| GN
  SUB2 -->|contains| CV
  GB -->|installed_on 现行| WT023
  GBO -.->|installed_on 已失效| WT023
  GBO -.->|"更换原因：轴承磨损"| GB
  GB -->|instance_of| CCG
  GN -->|instance_of| CCGN
  S1 -->|monitors| GB
  S2 -->|monitors| GB
  S3 -->|monitors| GB
```

规模（按 `seed.py` 逻辑推算，非数据库实测）：

| 类型 | 数量 | 说明 |
|---|---|---|
| WindFarm | 2 | EH-01（100 台 / 600 MW）、EH-02（20 台 / 120 MW） |
| Turbine | 120 | `WT-001…WT-100`、`WT2-001…WT2-020` |
| SubSystem | 600 | 每台 5 个：风轮系统、传动系统、电气系统、液压系统、支撑结构 |
| Component | 846 | 每台 7 个 + 每场 3 个（主变、海缆本体、测风仪） |
| Sensor | 1686 | 每台 14 个机舱传感器 + 每场 3 个场站级 |
| ComponentClass | 10 | 7 个风机部件类型 + transformer / cable_body / anemometer |

### 3.2 故障因果链与工单证据

这是整个项目最核心的 ABox 形态：**知识（本体设计来源）× 证据（历史工单）× 人员资质**挂在同一条链上。

```mermaid
graph TB
  subgraph KNW["知识实例（来源：本体设计 + 规程）"]
    FT["GearboxOilTempHigh<br/>齿轮箱油温过高"]

    C1["CoolerClogged<br/>冷却器堵塞/积尘 · 先验 0.45"]
    C2["OilShortage<br/>润滑油不足/泄漏 · 0.25"]
    C3["BearingWear<br/>齿轮/轴承磨损 · 0.20"]
    C4["OilDegraded<br/>润滑油老化变质 · 0.10"]

    K1["CHK-1a2b3c4d<br/>冷却器滤网与进风口积尘"]
    K2["CHK-5e6f7a8b<br/>冷却风扇运转状态"]

    A1["CleanFilter<br/>清理冷却器滤网 · 3 h"]
    A2["RefillOil<br/>补充润滑油并排查泄漏 · 4 h"]
    A3["InspectGearbox<br/>孔探检查并评估换轴承 · 12 h"]
    A4["ChangeOil<br/>更换齿轮油并换滤芯 · 6 h"]
  end

  subgraph MAT["备件实例（EAM 台账）"]
    P8["SP-008 齿轮箱冷却器滤网<br/>库存 2 · 升压站备件库 · 3 d"]
    P11["SP-011 齿轮油 20L<br/>库存 14 · 陆上码头 · 2 d"]
    P12["SP-012 油位/油压传感器<br/>库存 3 · 陆上码头 · 5 d"]
    P21["SP-021 齿轮箱轴承套件<br/>库存 0 · 总部中心 · 30 d"]
  end

  subgraph DOC["规程实例（带版本）"]
    D1["WI-GB-001 齿轮箱维护规程<br/>V3.2 · 2025-01-01 生效"]
    D0["WI-GB-001<br/>V3.1 · 旧版本，并存"]
  end

  subgraph WLV["预警等级"]
    L1["L1 一级预警 · 关注<br/>纳入出海计划合并处理"]
    L2["L2 二级预警 · 告警<br/>自动触发紧急工单，30 min 响应"]
    L3["L3 三级预警 · 严重<br/>立即上报并通知值班长"]
  end

  subgraph EVI["证据实例（历史工单）"]
    WO["F-2023-018<br/>WorkOrder · 紧急 · 已关闭<br/>响应 22 min · 修复 210 min"]
    FEA["features.dirs<br/>cooling_airflow=-1<br/>vibration=0 · oil_pressure=0"]
    EVT["EVT-F-2023-018<br/>Event · kind=workorder"]
  end

  subgraph PPL["人员资质"]
    PE1["EH-01-P01 陈刚<br/>Person · 技术员"]
    Q1["offshore 出海资质"]
    Q2["climb 登塔资质"]
  end

  FT -->|possible_cause| C1
  FT -->|possible_cause| C2
  FT -->|possible_cause| C3
  FT -->|possible_cause| C4
  C1 -->|check| K1
  C1 -->|check| K2
  C1 -->|remedy| A1
  C2 -->|remedy| A2
  C3 -->|remedy| A3
  C4 -->|remedy| A4
  A1 -->|needs_part| P8
  A2 -->|needs_part| P11
  A2 -->|needs_part| P12
  A3 -->|needs_part| P21
  A1 -->|cites § 4.2| D1
  A2 -->|cites § 4.4| D1
  A3 -->|cites § 5.1| D1
  A4 -->|cites § 4.5| D1
  FT -->|cites § 4.2| D1
  FT -->|warning_level| L1
  FT -->|warning_level| L2
  FT -->|warning_level| L3
  WO -->|handles| FT
  WO -->|root_cause| C1
  WO -->|adopted| A1
  WO -->|on_component| CPGB["WT-023-GB"]
  WO -.->|依据特征快照| FEA
  EVT -->|about_fault| FT
  EVT -->|on_asset| CPGB
  A1 -->|requires_qual| Q1
  A1 -->|requires_qual| Q2
  PE1 -->|holds_qual| Q1
  PE1 -->|holds_qual| Q2
  D0 -.->|已被 V3.2 取代，历史引用仍指向 V3.1| D1
```

这个切片的要点：**「知识」与「证据」用同一条 `possible_cause` 边连接**，`props.freq` 随历史工单累加（`seed.py` 里有专门的 `UPDATE ... props = props || {"freq": n}`），于是先验 0.45 会被实际频次修正 —— 这是 TBox 与 ABox 真正打通的地方，不是两张皮。

知识域规模（`ontology.py` 实测）：

| 类型 | 数量 | 备注 |
|---|---|---|
| Fault | 10 | 覆盖 10 类部件中的 8 类：gearbox ×2、generator ×2、converter、hydraulic、main_shaft、tower、cable_body、transformer。**缺 blade 与 anemometer** |
| Cause | 27 | 每故障 2–4 个原因，先验之和为 1 |
| CheckItem | ≤ 44 | 按文本 md5 去重后可能更少，key 形式 `CHK-{md5[:8]}` |
| Action | 27 | 与 Cause 一一对应（每原因 1 个首选措施） |
| SparePart | 19 | `SP-008` 起，含库存、库位、交期 |
| Document | 11 | 10 份现行规程 + `WI-GB-001` 旧版 V3.1 |
| WarningLevel | 3 | L1 关注 / L2 告警 / L3 严重 |
| 历史 WorkOrder | 161 | 160 条随机 + `F-2023-018` 经典案例 |
| Person / Role / Qualification | 13 / 3 / 3 | 由 `sync_people()` 写入，`valid_to` 即证书到期 |

### 3.3 CQ 与图元素的对应

`docs/oa/OA-CQ-v0.1.md` 的 6 条 CQ 是这张图的验收标准 —— 每条都必须能在 ABox 上查出结果，查不出就说明 TBox 少建了东西。

| CQ | 问题 | 答案形态 | 图中的路径 | 验收数 |
|---|---|---|---|---|
| CQ-01 | 齿轮箱油温过高有哪些可能原因？ | 原因列表 | `GearboxOilTempHigh` —possible_cause→ 4 个 `Cause` | 4 个原因 |
| CQ-02 | 每个原因应检查什么？ | 原因 + 检查项 | `Cause` —check→ `CheckItem` | 每原因 ≥ 1 |
| CQ-03 | 处理「冷却器堵塞」需要哪些备件？ | 措施 + 备件号 | `CoolerClogged` —remedy→ `CleanFilter` —needs_part→ `SP-008` | SP-008 |
| CQ-04 | 清理冷却器滤网依据哪份文档哪一节？ | 文档号 + 章节 | `CleanFilter` —cites→ `WI-GB-001`，`props.section = 4.2` | §4.2 |
| CQ-05 | 哪些措施用到了库存为 0 的备件？ | 措施 + 备件 + 库存 | `Action` —needs_part→ `SparePart`，筛 `props/字段 stock = 0` | `InspectGearbox` + SP-021（库存 0，交期 30 d） |
| CQ-06 | 浪高 1.8 m 时，登塔作业能做吗？ | 允许/拒绝 + 规则号 + 原因 | **不走图**：`SAFETY_LIMITS` 规则求值 | 拒绝，`SAFE-climb-WAVE`，限值 1.5 m |

**CQ-06 是有意不进本体的**。它问的是「此刻能不能出海作业」，答案是规则求值的结果，不是图谱里的一条边 —— 硬塞进 TBox 会把一个环境约束建成静态三元组，反而失去时效性。这也是 `Env` 类和 `constrains` 关系至今 0 实例的原因（见缺口 4）：**它们是给 CQ-06 预留的位置，但 CQ-06 最终选了规则而不是图**。这个决策本身是对的，代价是本体里留着两个没人用的元素。

CQ-05 值得单独看一眼：它要求「库存为 0」这个筛选条件，而**库存根本不在图谱里**。`seed.py:184` 写 `SparePart` 实体时只带了两个属性：

```python
E("SparePart", code, name, {"comp_type": comp, "lead_days": lead})
```

`SPARE_PARTS` 元组本来是 `(code, name, comp_type, stock, location, lead_days)` 六项，`stock` 与 `location` 在这一步被丢掉了，只留在 `spare_parts` 台账表。所以 CQ-05 必须**图谱 + 台账两张表联查**，`RELATION_SPEC` 里也没有任何关系能表达「库存量」这种数值。

这是「本体只承载语义、不承载台账数值」这条分工线的直接后果 —— 分工本身没错，但它意味着「哪些措施用了缺货备件」这类问题**永远不能只靠 SPARQL 答**。这一条在 `docs/本体应用.md` 的三层分工里没有被点明。

---

## 4. 赛道 B · 中医 TBox（两套并存）

### 4.1 规范层：`ontology/ontology.ttl`（OWL）

5 个类，`AllDisjointCore` 声明五者互斥。刻意**不建 `Pattern`（证候）** —— 因为 8 条 CQ 无一涉及证候查询，按「不服务 CQ 的类不建」原则留档。

```mermaid
graph TB
  subgraph CLS["类 · 5 个（AllDisjointCore 互斥）"]
    FM["Formula 方剂"]
    IN["Ingredient 组成<br/>中间类"]
    HB["Herb 药物"]
    FTR["Feature 症状证候要点"]
    CL["Clause 条文 1–398"]
    FM2["Formula<br/>另一方（鉴别对手）"]
  end

  IN -->|ingredientOf| FM
  IN -->|ingredientHerb| HB
  IN -->|sourceClause| CL
  FM -->|modifies| FM
  FM -->|addsHerb| HB
  FM -->|removesHerb| HB
  FM -->|treats| FTR
  CL -->|mentionsFeature| FTR
  FM -->|citedIn| CL
  FM <-->|contrastsWith 对称| FM2
  FM -->|contraIndicatedFor| FTR

  D1(["originalDose<br/>xsd:string · 只准原文单位"]) -.-> IN
  D2(["clauseNumber<br/>xsd:integer · 1–398"]) -.-> CL
  D3(["originalText<br/>条文原文"]) -.-> CL
  D4(["annotationText<br/>林亿按语"]) -.-> CL
```

对象属性 11 条、数据属性 4 条，定义域/值域全部落在上述 5 类内：

| 属性 | 类型 | 定义域 → 值域 | 服务的 CQ |
|---|---|---|---|
| `ingredientOf` | 对象 | Ingredient → Formula | CQ-01 |
| `ingredientHerb` | 对象 | Ingredient → Herb | CQ-01 |
| `sourceClause` | 对象 | Ingredient → Clause | CQ-01 |
| `modifies` | 对象 | Formula → Formula | CQ-02/03 |
| `addsHerb` | 对象 | Formula → Herb | CQ-02 |
| `removesHerb` | 对象 | Formula → Herb | CQ-03 |
| `treats` | 对象 | Formula → Feature | CQ-04/05/06/07 |
| `mentionsFeature` | 对象 | Clause → Feature | CQ-06 |
| `citedIn` | 对象 | Formula → Clause | CQ-08 |
| `contrastsWith` | 对象（对称） | Formula ↔ Formula | CQ-04/05 |
| `contraIndicatedFor` | 对象 | Formula → Feature | CQ-07 |
| `originalDose` | 数据 | Ingredient → xsd:string | CQ-01 |
| `clauseNumber` | 数据 | Clause → xsd:integer | 全部 |
| `originalText` | 数据 | Clause → xsd:string | 全部 |
| `annotationText` | 数据 | Clause → xsd:string | CQ-04 |

**关键设计决策**：剂量挂在 `Ingredient` 这个中间类上，不挂在 `Herb` 或 `Formula` 上。理由是「白芍在桂枝汤里三两、在桂枝加葛根汤里二两」，挂错一方就无法表达。`shapes.ttl` 里用两条 SHACL 把这个决策变成机器闸门：

- `tcm:Herb` 上 `originalDose` 必须 `maxCount 0`；
- `tcm:Feature` 上 `originalDose` 必须 `maxCount 0`；
- `originalDose` 必须匹配 `.*[两枚升斗个盏合铢斤].*`（必须含原文单位）；
- `originalDose` 必须 `sh:not [ sh:pattern "克|[gG]" ]`（**禁现代克数**，这是设计卡的风险边界，变成了可判定的题）。

### 4.2 运行层：`agent/tcmagent/knowledge/ingest.py`（属性图）

给 Agent 实际查询的是 PostgreSQL `kg_nodes` / `kg_edges`，与上一节**不是同一套本体**。

```mermaid
graph LR
  subgraph ND["节点类型 · 9 个（kg_nodes.type 为自由字符串，无枚举校验）"]
    FM["Formula 方剂"]
    HB["Herb 药物"]
    FTR["Feature 症状证候"]
    CL["Clause 条文"]
    CH["Channel 六经病位"]
    PA["Pathogenesis 病机"]
    TR["Treatment 治法"]
    FA["Family 方族"]
    MO["Modification 方后注加减"]
  end

  FM -->|IN_CHANNEL| CH
  FM -->|"COMPOSED_OF · 剂量在边属性 dose/prep"| HB
  FM -->|CITED_IN| CL
  FM -->|"TREATS · 带 weight"| FTR
  FM -->|"REQUIRES_ABSENT · 反指证"| FTR
  FM -->|"CONTRAINDICATED_FOR · 带 weight"| FTR
  FM -->|CAUSED_BY| PA
  FM -->|TREATMENT_RULE| TR
  FM -->|IN_FAMILY| FA
  FM -->|BASE_OF_FAMILY| FA
  FM -->|"DERIVED_FROM · change/reason/symptoms"| FM2["Formula 衍生方"]
  FM -->|"HAS_MODIFICATION · condition/action/reason"| MO
  FM <-->|"CONTRASTS_WITH · key/detail/title"| FM2
```

### 4.3 两层的实际错位

这是本次对比里最值得记的一条：**同一份代码库里，规范层与运行层只对齐了一半。**

| 概念 | 规范层（TTL） | 运行层（ingest.py） | 后果 |
|---|---|---|---|
| 方—药组成 | `Ingredient` 中间类 + 3 条关系 | `COMPOSED_OF` 一条二元边，剂量挂边属性 `dose` | 运行层答不出「这味药的剂量抄自哪条条文」 |
| 组成来源条文 | `sourceClause` (Ingredient→Clause) | **无** | CQ-01 的 SPARQL 能溯源，图 API 不能 |
| 加减来源 | `modifies` (Formula→Formula) | `DERIVED_FROM`（另带 change/reason/symptoms） | 名称不同，但语义等价 |
| 加了/去了什么药 | `addsHerb` / `removesHerb` 独立关系 | **无**，只存在 `DERIVED_FROM.change` 的文本里 | 无法用图查询「谁去了芍药」 |
| 条文主症 | `mentionsFeature` (Clause→Feature) | **无** | CQ-06 的「主症 ∩ 主治」交集在图 API 上做不了 |
| 主治 | `treats` | `TREATS`（带权重） | 基本一致 |
| 出处条文 | `citedIn` | `CITED_IN` | 一致 |
| 禁忌 | `contraIndicatedFor` | `CONTRAINDICATED_FOR`（带权重） | 基本一致 |
| 鉴别 | `contrastsWith`（对称，鉴别点是两方 Feature 的差） | `CONTRASTS_WITH`（双向各写一条 + key/detail） | 基本一致 |
| 六经病位 | **无** | `Channel` + `IN_CHANNEL` | 运行层独有 |
| 病机 / 治法 | **无** | `Pathogenesis` + `CAUSED_BY`；`Treatment` + `TREATMENT_RULE` | 运行层独有 |
| 方族 | **无** | `Family` + `IN_FAMILY` / `BASE_OF_FAMILY` | 运行层独有 |
| 方后注加减 | **无** | `Modification` + `HAS_MODIFICATION` | 运行层独有 |
| 条文号 | `clauseNumber` 数据属性 | 节点 `name` 直接存 `str(no)` | 一致但载体不同 |

**结论**：规范层（5 类 / 11 属性）是给 CQ 验收用的**最小可信层**；运行层（9 节点 / 13 边）是给 Agent 做多跳检索用的**功能层**。前者能过 SHACL，后者能跑查询，但两者之间没有映射脚本 —— 这是中医项目当前最实在的技术债。

---

## 5. 赛道 B · 中医 ABox（桂枝汤类方）

ABox 分成两块看更清楚：**方—组成—加减**回答 CQ-01/02/03，**方—条文—证候**回答 CQ-04…08。两块共用同一批方剂节点。

### 5.1 组成、加减与鉴别

```mermaid
graph TB
  subgraph FRM["方剂 · 7 个"]
    GZT["桂枝汤"]
    GJGGT["桂枝加葛根汤"]
    GJFZT["桂枝加附子汤"]
    GQSYT["桂枝去芍药汤"]
    GGT["葛根汤"]
    MHT["麻黄汤"]
    MHXRGST["麻黄杏仁甘草石膏汤"]
  end

  subgraph ING["组成 · 13 条（图中示 8 条）"]
    I1["桂枝 三两"]
    I2["芍药 三两"]
    I3["甘草 二两"]
    I4["生姜 三两"]
    I5["大枣 十二枚"]
    I6["葛根 四两"]
    I7["麻黄 三两（原文版）"]
    I8["附子 一枚"]
  end

  subgraph HBR["药物 · 10 味（图中示 8 味）"]
    H1["桂枝"]
    H2["芍药"]
    H3["甘草"]
    H4["生姜"]
    H5["大枣"]
    H6["葛根"]
    H7["麻黄"]
    H8["附子"]
  end

  I1 -->|ingredientOf| GZT
  I2 -->|ingredientOf| GZT
  I3 -->|ingredientOf| GZT
  I4 -->|ingredientOf| GZT
  I5 -->|ingredientOf| GZT
  I6 -->|ingredientOf| GJGGT
  I7 -->|ingredientOf| GJGGT
  I8 -->|ingredientOf| GJFZT

  I1 -->|ingredientHerb| H1
  I2 -->|ingredientHerb| H2
  I3 -->|ingredientHerb| H3
  I4 -->|ingredientHerb| H4
  I5 -->|ingredientHerb| H5
  I6 -->|ingredientHerb| H6
  I7 -->|ingredientHerb| H7
  I8 -->|ingredientHerb| H8

  GJGGT -->|modifies| GZT
  GJGGT -->|addsHerb| H6
  GJFZT -->|modifies| GZT
  GJFZT -->|addsHerb| H8
  GQSYT -->|modifies| GZT
  GQSYT -->|removesHerb| H2

  GZT <-->|contrastsWith| MHT
  GJGGT <-->|contrastsWith| GGT
```

每条 `Ingredient` 还各有一条 `sourceClause` 指向来源条文（图中略，避免与 5.2 交叉）：五条桂枝汤的组成 → 条文 12；七条桂枝加葛根汤的组成 → 条文 14；附子一枚 → 条文 20。

**这张图解释了一件事**：把剂量挂在 `Ingredient` 而不是 `Herb` 上，才使得「桂枝在桂枝汤里三两、在桂枝加葛根汤里二两」能同时成立 —— `H1` 只有一个节点，`I1` / `I7` 各带自己的剂量与前缀方剂。这也是 `shapes.ttl` 里 `HerbShape` 强制 `originalDose maxCount 0` 的原因。

### 5.2 主治、条文与禁忌

```mermaid
graph LR
  subgraph FRM2["方剂"]
    GZT["桂枝汤"]
    GJGGT["桂枝加葛根汤"]
    GJFZT["桂枝加附子汤"]
    GQSYT["桂枝去芍药汤"]
    GGT["葛根汤"]
    MHT["麻黄汤"]
    MHXRGST["麻黄杏仁甘草石膏汤"]
  end

  subgraph CLS2["条文 · 13 条（图中示 9 条）"]
    T12["12"]
    T14["14"]
    T20["20"]
    T21["21"]
    T31["31"]
    T35["35"]
    T63["63"]
    T162["162"]
    T5["42 / 234 / 276 / 372 / 387"]
  end

  subgraph FTR2["症状证候要点 · 13 个（图中示 8 个）"]
    F1["发热"]
    F2["汗出"]
    F3["恶风寒"]
    F4["鼻鸣"]
    F5["干呕"]
    F6["无汗"]
    F7["项背强几几"]
    F8["汗出而喘，无大热"]
  end

  GZT -->|citedIn| T12
  GZT -->|citedIn 另 5 条| T5
  GJGGT -->|citedIn| T14
  GJFZT -->|citedIn| T20
  GQSYT -->|citedIn| T21
  GGT -->|citedIn| T31
  MHT -->|citedIn| T35
  MHXRGST -->|citedIn| T63
  MHXRGST -->|citedIn| T162

  T12 -->|mentionsFeature| F1
  T12 -->|mentionsFeature| F2
  T12 -->|mentionsFeature| F3
  T12 -->|mentionsFeature| F4
  T12 -->|mentionsFeature| F5
  T31 -->|mentionsFeature| F6
  T35 -->|mentionsFeature| F6
  T63 -->|mentionsFeature| F8

  GZT -->|treats| F1
  GZT -->|treats| F2
  GZT -->|treats| F3
  GZT -->|treats| F4
  GZT -->|treats| F5
  GJGGT -->|treats| F7
  GJGGT -->|treats| F2
  GGT -->|treats| F7
  GGT -->|treats| F6
  MHT -->|treats| F6
  MHXRGST -->|treats| F8

  GZT -.->|contraIndicatedFor| F8
```

这张图对应三条 CQ 的交集逻辑：

- **CQ-06** = 条文 12 的 `mentionsFeature` ∩ 桂枝汤的 `treats` = {发热, 汗出, 恶风寒, 鼻鸣, 干呕}，5 条全中。
- **CQ-04/05 的鉴别点** = 桂枝加葛根汤 `treats` 含 `汗出`，葛根汤 `treats` 含 `无汗` —— 同一组「项背强几几」，靠 `F2` vs `F6` 分开，**不靠方名相似度**（`OA-Conflict-Matrix.md` #4 的落地）。
- **CQ-07** = 桂枝汤 `contraIndicatedFor` → `F8`，同一情形由麻黄杏仁甘草石膏汤 `treats` → `F8` 接手，正好对应条文 63「不可更行桂枝汤……可与麻黄杏仁甘草石膏汤」。

规模（`data.ttl` 实测）：**56 个实例节点**（7 方 + 10 药 + 13 证候 + 13 条文 + 13 组成），**103 条对象属性断言 + 35 条数据属性断言**（不含 `rdf:type` 与 `rdfs:label`）。其中 `citedIn` 13 条、`treats` 20 条、`mentionsFeature` 22 条、`ingredientOf` / `ingredientHerb` / `sourceClause` 各 13 条。

五处值得对照 `docs/oa/OA-Conflict-Matrix.md` 看的建模手法：

| 冲突 | 本体怎么解 | 图上的体现 |
|---|---|---|
| #1 桂枝有三个意思（药/方/证） | 拆成 `Herb:桂枝`、`Formula:桂枝汤`，证候类 `Pattern` **不建** | 同一节点名只出现一次，靠类型区分 |
| #2 同方异名（杏仁 / 杏子） | 标准名取条文 63 写法 `杏仁`，异名不入图 | `data.ttl` 里只有 `xing-ren`，162 条原文保留「杏子」 |
| #3 原文与按语不一致（条文 14 含麻黄） | 原文版照收（`i-gjggt-2` 麻黄三两），按语单独存 `annotationText`，**两版并列不裁决** | 同一个 Clause 节点上两个字段，来源可分 |
| #5 一方多条主治（桂枝汤 6 条） | 一个 Formula 节点 + 6 条 `citedIn`，不复制方节点 | `guizhitang` 出度 6 |
| #6 加减写法 | 统一用 `modifies` + `addsHerb`/`removesHerb`，不用自由文本 | 3 条 `modifies` 边 |

---

## 6. 两个项目共有的五个缺口

按「能直接改成代码」的粒度列，都已在源码里核实。

### 缺口 1：实体类型无写入校验（风电）

`services/kg.py` 的 `upsert_entity()` 直接 `INSERT INTO kg_entities(type, ...)`，**不检查 `etype` 是否在 `ENTITY_TYPES` 里**。写错成 `"Turbin"` 会静默建出一个新类型。

对比：`add_relation()` 开头就 `_validate(...)`，按 `check_relation()` 校验两端类型。**关系层有闸门，实体层没有。**

修法：`upsert_entity` 加一行 `assert etype in ENTITY_TYPES`，或在 `schema.sql` 的 `kg_entities.type` 上加 CHECK 约束。

### 缺口 2：读路径白名单漏项（中医）

`core/kg.py:111` 的多跳查询硬编码了 9 条关系：

```
IN ('COMPOSED_OF','TREATS','IN_CHANNEL','DERIVED_FROM','CONTRASTS_WITH',
    'IN_FAMILY','CAUSED_BY','TREATMENT_RULE','CONTRAINDICATED_FOR')
```

**漏了 4 条**：`CITED_IN`、`REQUIRES_ABSENT`、`BASE_OF_FAMILY`、`HAS_MODIFICATION`。

后果：前端「方剂图谱」视图里，桂枝汤的 6 条主治条文**一条都不会显示** —— 而条文溯源恰恰是这个项目设计卡里承诺的能力。另外 `CONTRAINDICATED_FOR` 虽然进了白名单，却在 `kg.py:124` 被 `continue` 掉，检索了又丢弃。

修法：把 13 条关系抽成常量 `REL_WHITELIST`，读路径只允许显式排除，不允许默认漏。

### 缺口 3：文档与代码漂移

| 位置 | 文档写的 | 源码实测 |
|---|---|---|
| `本体应用.md` | 20 类实体、17 种关系 | **23 类、22 关系** |
| `本体应用.md` | `has_fault` 起点是 `ComponentClass` | **4 类**：ComponentClass, Component, Cable, Substation |
| `本体应用.md` | Person / Env 有定义没实例 | Person 已由 `sync_people()` 写入 13 个实例；**Env 确实为 0** |
| `docs/oa/README.md` | 关系取自 `core/kg.py`，列出 `MODIFIES` | `MODIFIES` 全仓库 **出现 0 次**；实际是 `DERIVED_FROM` + `HAS_MODIFICATION` |
| `docs/oa/README.md` | 路径 `core/kg.py` | 实际路径 `agent/tcmagent/core/kg.py` |
| `ontology.py:314` 的 `safety_violations()` 注释 | 「规则化的作业限值判定(CQ-03)」 | CQ-03 是备件问题；浪高判定是 **CQ-06**，注释标错了编号 |

### 缺口 4：有定义没实例 / 有实例没定义

| 项目 | 悬空项 | 状态 |
|---|---|---|
| 风电 | `Env` 类 | 0 实例，仅在 `nlu.py` 里当关键词用 |
| 风电 | `constrains` (Env→Action) | 只在 `ontology.py:38` 出现，从未写入、从未读取 |
| 风电 | `result` (WorkOrder→Case) | 同上，仅在 `ontology.py:34` |
| 风电 | `Case` 类 | 声明了，无实例 |
| 中医 | `Clause` 类 | 规范层与运行层都有，但 `docs/oa/README.md` 自认它是「样例假定」 |
| 中医 | `Pattern`（证候） | **有意不建**，注释里写明理由（无 CQ 覆盖）—— 这是好的取舍，不是缺口 |

### 缺口 5：中间类在运行层被吞掉（中医）

规范层的 `Ingredient` 是三方关系的支点（方 / 药 / 来源条文 / 剂量），运行层没有这个节点，压成了 `Formula —COMPOSED_OF→ Herb` 一条边，剂量退化为边属性。

于是「桂枝汤里的桂枝为什么是三两」这个问题：SPARQL 能答（`sourceClause → clauseNumber 12`），图 API 答不出。**这不是 bug，是两层分工的代价 —— 但代价没写在任何文档里，接手的人会踩。**

---

## 7. 如果只记一件事

**两个项目的 TBox 都不是「写出来给人看」的，而是「写出来给校验用的」。**

风电把校验做成 `check_relation()`，落在写入路径上，管住了 22 条关系但漏了 23 个类型；中医把校验做成 `shapes.ttl`，管住了基数、值域和「禁现代克数」这种领域红线，但搬到属性图时整层校验没有跟进。

改进顺序：**先补缺口 1（一行 assert）和缺口 2（一个常量），再把缺口 3 的表格反向写回文档。** 前两条各改不到 10 行代码，收益是把「静默错误」变成「启动即报错」。
