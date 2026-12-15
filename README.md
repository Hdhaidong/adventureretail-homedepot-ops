# Adventureretail HomeDepot Ops Agent（v1.0 完整运营）

**Home Depot 运营官** —— 美国 Home Depot Marketplace 渠道的**完整运营 Agent**。
= **Adventureretail Agent 标准底座** + `homedepot-ops` v1.0 技能 + Home Depot 渠道事实。

| 项 | 值 |
|---|---|
| 底座 | `Hdhaidong/adventureretail-agent`（无业务 · 原生自研 agent） |
| 技能 | `homedepot-ops` **v1.0**（21 模块完整运营） |
| 业务事实源 | `Hdhaidong/adventureretail-skills` |
| 渠道特性 | 2026 仍在华招商 · 认证先行（UL/ETL）· PIM 严格 · 指定仓配 · 审核 8–12 周 · 费率 ❌ UNVERIFIED 禁报价 |

## 本仓内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Home Depot 运营官 v1.0（角色/21 模块索引/契约/流程/已核验事实/红线） |
| `templates/modules.md` | **21 模块完整 SOP**（目标 → 输入 → 步骤 → 输出模板 → 检查清单 → 禁止） |
| `channels/home-depot.md` | Home Depot 渠道事实（底稿 2026-10-03；未在线复核） |
| `examples/e2e-homedepot-pack.md` | 端到端样例（demo supplier → 上市包 + 人工执行清单） |
| `pack.json` / `VERSION` | 1.0.0 |

## 已核验 Home Depot 事实（底稿 2026-10-03）

- 3P Marketplace（中国公司可入驻）+ 1P 门户 suppliers.homedepot.com；**2026 仍在华招商**
- 认证：UL/ETL 按类目（认证先行）· 审核 8–12 周 · 指定仓配（硬要求）
- 费率：各源冲突 **UNVERIFIED 禁报价**
- 节奏：春季 3–5 月高峰；黑五/网一与 Amazon 同步；关税三重排查（301/232/AD-CVD + HTS 预归类）
- PIM 字段比 Amazon 严格，缺属性直接被拒

## 数据缺口（⬜）

费率（❌ UNVERIFIED）/ PIM 字段级清单 / 个体工商户·香港主体准入 / 指定仓配费率 / 广告产品与费用 / 品牌审核机制 / 大促提报入口与截止 / 卖家大会日历。

## 红线

半自动（不注册/不进后台/不投放/不持凭据，后台操作写人工执行清单）；认证先行（未核验不得声明）；费率禁报价；数据纪律（来源+核验日期+UNVERIFIED 显式）；不宣称已上线；写边界仅工作区 markdown。

**公开发布 · 可自行下载 · 未签名（无代码签名证书）**

## 数据抓取（2026-12-15）

- 链接清单：`data/links.home-depot-marketplace.csv`（candidate，需人工核实）
- 抓取：`powershell -ExecutionPolicy Bypass -File scripts\fetch-links.ps1 -Keyword "xxx"` → `data\snapshots\<日期>\` + `status.csv`（公开页、低频、无登录、无凭据）
