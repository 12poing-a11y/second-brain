# 技能与规程清单 + 备份索引（截至 2026-12-04）

**schema_version:** wiki-claim-v1  
**Claim:** 共享电脑上有 14 个通用技能（`/home/box/agent-data/workflows/`）和一份工作区技能副本（`/workspace/skills/`，含 `pack/`、`incoming/` 原始包）；团队自己的「技能」主要是落盘的 SOP/规程（编排、背离复盘、盯盘、待核闭环、失败升级、运行规则脚本）和各角色 profile。2026-12-04 已做全量备份：`/workspace/backups/2026-12-04-skills-rules/`，tar.gz 与逐文件 sha256 清单可复核。  
**Source:** `/home/box/agent-data/workflows/*/SKILL.md`；`/workspace/skills/`；`/workspace/desk/project-log/`；备份 `MANIFEST.tsv`。  
**Confirmed:** 2026-12-04  
**Status:** confirmed（磊 2026-12-04 21:38 合并 PR #4）  

> 研究提醒，不下单。不含任何密码/token（TQ_PASSWORD 只在环境变量里，未写入任何文件，备份前已做关键字扫描）。

## 一、备份（2026-12-04 21:24 Asia/Shanghai）

| 项 | 值 |
|---|---|
| 目录 | `/workspace/backups/2026-12-04-skills-rules/`（不用 dist/build/out/.cache 等会被清的名字） |
| 压缩包 | `2026-12-04-skills-rules.tar.gz`，7,653,119 字节 |
| tar sha256 | `f19b50fe42f578b43350a12dc6c2c5435391b3bc62abb5220a70a9aff1ee9c25`（同目录 `.sha256` 文件） |
| 清单 | `MANIFEST.tsv`（路径 / sha256 / 大小，2,150 个文件；包内另有一份副本，故 tar 内共 2,151 个文件） |
| 持仓文件 | 包内 `desk/positions.md` sha256 `9270182fbdc034a826539abe23e33a5409b1c1a74eaa0ba903efca2e24b688e7`（与备份时线上一致） |
| 校验方法 | `cd /workspace/backups/2026-12-04-skills-rules && sha256sum -c 2026-12-04-skills-rules.tar.gz.sha256` |

**包内容（按目录文件数）**：`skills/agent-data-workflows/`（357）、`skills/workspace-skills/`（876）、`roles/`（9 个助理 profile + settings，18）、`desk/`（`positions.md`、`risk-rules.md`、`pending-verify.md`、两份 positions 旧备份、`project-log/` 全部 `.md` + `.sha256` 约 827 个、`runs/_bin` 脚本、`drafts/cursor-backup-20261123`、`drafts/overnight`）、`config/`（cn-futures-paper-stack 的 config/docs/README；cta-path-a-readonly 的 `.cursor` 规则、configs、docs、`execution_rules.json`；33）、`second-brain/`（`PROTOCOL.md`、`README.md`、`wiki/`、模板，取自 origin/main，另含分支 `index-log-rules-2026-10-20` 上的 `rules.md`/`log.md`/`INDEX.md`；15）。

**没备份的（及原因）**：`project-log/runs/` 原始数据大文件（磊说不必）；各助理 `store.db`（含对话，不是技能/规则）；系统自带技能（`managed-skills`、`plugin-skills`，由应用管理，换电脑后自动恢复）；**routine 的提示词与排程**（在应用内，`agents/<id>/automations/` 为空，**无法备份 → 待磊/首席在应用内导出**）。

## 二、通用技能（`/home/box/agent-data/workflows/`，共 14 个）

文件 mtime 全是 2026-11-29 17:3x（共享电脑一次恢复/迁移的时间），**不代表真实最后修改日**，真实修改日 **待核**。归属：这些技能不绑定某个角色，所有助理共用，除非另注。

| # | 技能 | 属于 | 用途（一句话） | 最近修改（mtime） |
|---|---|---|---|---|
| 1 | `futures-ashare-postmarket-slim` | 共享 | 生成精简版 A 股 + 国内期货收盘后日报（北京时间约 19:30） | 2026-11-29 |
| 2 | `futures-one-pager` | 共享 | 期货一页纸 / 合约速览 / 策略简报（行情、持仓、要点） | 2026-11-29 |
| 3 | `ifind-finance-data` | 共享（取数；**默认停用**，缺数兜底可用） | 同花顺 iFinD 金融数据查询（A 股/基金/宏观/债券/港美股/期货期权行情） | 2026-11-29 |
| 4 | `industry-analysis` | 共享 | 深度产业分析（政策、产业链、技术、供需、竞争格局） | 2026-11-29 |
| 5 | `macro-background-analyze` | 共享 | 宏观背景分析（增长/通胀/金融、周期阶段、货币财政政策） | 2026-11-29 |
| 6 | `long-strangle-scanner` | 共享（宽跨扫描；豆粕宽跨提醒参考见规则时间线） | 扫描期货/ETF 期权的买入宽跨（买虚值 Call + Put）机会，偏稳健优先 | 2026-11-29 |
| 7 | `scheduled-task-builder` | 共享 | 按磊明确要求创建或细化定时/周期性的市场或研究任务 | 2026-11-29 |
| 8 | `html-generate` | 共享 | 把文本/Markdown/办公文档转成可审计的 iFinD 风格研究一页 HTML | 2026-11-29 |
| 9 | `xlsx` | 共享 | 表格（.xlsx/.csv）作为输入或交付物时的读写与生成 | 2026-11-29 |
| 10 | `lumi-docx-swarm` | 共享 | 创建/按模板填充 DOCX（docx-js 或保留母版） | 2026-11-29 |
| 11 | `pptx-swarm` | 共享 | 从零或严格按模板制作/编辑 PPTX | 2026-11-29 |
| 12 | `pdf-swarm` | 共享 | 从零生成长 PDF 或仿既有 PDF 版式 | 2026-11-29 |
| 13 | `video-production` | **视频制作**（其 profile 要求每次开工先读） | 用图片/素材制作解说片、宣传片、数据动效、历史类视频 | 2026-11-29 |
| 14 | `character-model-sheet` | 共享（视频制作角色配套，归属待核） | 角色设计模型表（三视图/转面）的创建与重生成 | 2026-11-29 |

`/workspace/skills/` 里有其中 10 个的副本（`futures-one-pager`、`html-generate`、`industry-analysis`、`long-strangle-scanner`、`lumi-docx-swarm`、`macro-background-analyze`、`pdf-swarm`、`pptx-swarm`、`scheduled-task-builder`、`xlsx`），**与 workflows 里的 SKILL.md 不逐字相同**（版本/命名有差异，如 `lumi-` 前缀包），另有 `pack/`（10 个 lumi 原始包）与 `incoming/`（6 个待入包）。两处差异 **待核**：以哪一份为准。

## 三、团队规程（落盘 SOP，相当于「团队自己的技能」）

「文内日期」是文件里写的日期；mtime 同样是 2026-11-29 恢复时间，不可用。

| 规程 | 归属角色 | 用途 | 文内日期 | 路径 |
|---|---|---|---|---|
| 编排 SOP（brief 三件套 + stuck） | 首席幕僚 | 派单必带「问题 / Complete means / Out of scope」；超时无进度换人，满 2 次升级磊 | 2026-10-11 | `desk/project-log/2026-10-11-编排SOP.md` |
| 事件消息面分工核定 | 首席/小秘/小G/期货分析/小N | 堵「周末无人扫、待核无人追、交易栈无新闻」三个断点，每环一个主责 | 2026-10-12 | `…/2026-10-12-事件消息面分工核定.md` |
| 背离复盘升级 SOP | 首席定；小G/小秘/期货分析/小N 分工；复盘官验收 | 盘面严重背离 → 30 分钟查因 → 升级模块 → 历史回放验收 | 2026-10-12 | `…/2026-10-12-背离复盘升级SOP.md` |
| Cursor 优先额度分工总规 | 首席 | 按难度分流 Composer / Grok / Opus / .venv / 小N，交件必标模型与耗时 | 2026-10-18（10/19 补丁） | `…/2026-10-18-Cursor优先额度分工总规.md` |
| 盯盘「先扫完整表」SOP | 小G 起草；期货分析使用 | 先扫完整异动表、清单化过阈行，再写「其余」 | 2026-10-19 | `…/2026-10-19-盯盘先扫完整表-SOP.md` |
| 触发条件先验口径 | 小G/小N | 磊设价/量触发时先两源回算近 5 日，不一致当场报 | 2026-10-19 | `…/2026-10-19-触发条件先验口径-草案.md` |
| 待核闭环表 A2 | 首席编排；小G/小秘维护 | 待核项记首见日期/负责人/来源/3 交易日期限；连续两跑未闭环升级 | 2026-10-19（10/25 刷新） | `desk/pending-verify.md` |
| 暂缓问题锁定清单 | 首席 | 暂缓项不重开，解冻须磊一句话批准 | 2026-10-19 | `…/2026-10-19-暂缓问题锁定清单.md` |
| 运行规则三条（输入指纹跳过 / 夜间守卫 / x_calls 日志） | 小G | 未变跳过；23:00–08:00 外发/合并/改 routine 只写草稿 | 2026-10-21 | `…/2026-10-21-运行规则三条试跑-小G.md`；`…/runs/_bin/{input_fingerprint,overnight_guard,xcalls_log}.sh` |
| 周复盘审计节模板 | 复盘官 | 例行次数/失败/浪费/X 调用/套餐用量的取数与浪费判定 | 2026-10-21 | `…/2026-10-21-周复盘审计节模板-草案-复盘官.md` |
| routine 失败升级卡（D′）+ 晨报落盘校验（F） | 复盘官评测；首席落地 | 失败 2h 内落卡、08:35 无晨报判缺件 | 2026-11-02 评测，11-04 切正式 | `…/2026-11-02-周复盘D′F门禁评测-复盘官.md`；样例 `…/2026-11-0{1,5}-routine失败升级.md` |
| 纸面风险规则表 | 首席 | 日损/回撤/品种限额/事件档位/提醒前 12 项检查清单 | 2026-10-09 | `desk/risk-rules.md`（部分数字已被取代，见规则时间线） |
| 持仓唯一口径 | 首席 | 磊口报实盘的唯一记录 | 持续更新，当前 2026-12-03 22:37 | `desk/positions.md` |
| 第二大脑协议 | 首席/小秘/小G/小N/复盘官 | 四角色分职、三字段、30 天过期、disputed | 2026-10-20 | `PROTOCOL.md` |
| Cursor 备用助手资料包（草稿） | 首席 | 把 Cursor 当另一入口时的角色规则/入口/验收清单（未生效） | 2026-11-23 | `desk/drafts/cursor-backup-20261123/` |
| cta-path-a 规则（只读检出） | 小G | 路径 A 只升级/迭代反馈规则，formal 硬约束 | 无文内日期 | `/workspace/cta-path-a-readonly/.cursor/rules/upgrade-iteration-feedback.mdc` |

## 四、已知的 routine（说明在记忆/交件里，提示词不在文件里）

| routine | 角色 | 状态 | 出处 |
|---|---|---|---|
| 08:30 晨报 | 首席/小秘 | 正式（10/26 起） | 首席记忆 |
| 07:15 期货新闻信息捕捉 | 小秘 | 恢复，只落盘不发磊 | 首席记忆（10/26） |
| 06:49 现货人工巡检 | 小秘 | 暂停不删 | 首席记忆（10/26） |
| 棉花变动 00:05 / 12:05 / 16:05 | 小秘 | 00:05 保留；其余是否仍在跑 **待核** | 首席记忆（10/26）；`2026-11-02-周复盘-技能门禁.md` |
| 单边观察·盘前（`automation-1792315798386`） | 小G/期货分析 | 正式，含期权波动率评估；副本 `automation-1793414110977` 暂停不删 | `2026-11-02-期权波动率并入正式盘前.md` |
| 持仓异动盯盘-试跑 日盘（`cf2701`）/ 夜盘（`automation-1796122580478`） | 期货分析 | 试跑，不外发；12/03 已同步新持仓文件 | 首席记忆（12/01、12/03） |
| 套利筛选（工作日约 20:06） | 小G | 试跑（11/09 起）；12/04 批量订阅试跑改法 | 首席记忆 |
| 前向纸面（每周五收盘后） | 小G → 小N | 试跑，不转正式（11/20 起） | 首席记忆 |
| 第二大脑夜间矛盾检查 | 复盘官/小N | 试跑（11/09 起） | `desk/drafts/second-brain-integrity/` |
| 团队周复盘（周一 09:00）/ 周日审计 | 复盘官 | 有记录到 11/02；之后落盘 **待核** | 首席记忆；project-log |
| 收盘异动清单（约 15:20–15:30） | 小G → 小N | 运行中，阈值 ±2% | `project-log/…-1520-收盘异动清单*.md` |

## Links

- Related: [`role-cards.md`](./role-cards.md) · [`self-evolution.md`](./self-evolution.md) · [`wiki/trading/rules-timeline.md`](../trading/rules-timeline.md)
