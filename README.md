# CTIA — Clinical Trial Integrity Audit（临床试验智能审计平台）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/sylva-ctia/commits/main) · **审计工具族**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

可运行的研究诚信智能审计工程原型：**多信号融合 + 期刊内混杂控制 + 基率感知分诊**。
v0.2.0 · 生成 2026-12-04 · 零第三方依赖 · 离线可跑

## v0.2 新增（本轮，全部实测）
- **RBAC + 防篡改审计日志**（4 角色最小权限；hash 链式 append-only，篡改可检测，复用 FLORA lineage 思想）。
- **多模型在线编排**（gpt/claude/gemini/qwen 并发，median 集成 + 分歧 + 缺模型降级）。
- **EuropePMC 全文抽取 CARMA**（撤稿组全文可抽率 ~87%，远优于摘要级）。
- **CrossRef 撤稿交叉核对 + 增量监控**。
- 合规实验室页：`http://localhost:8770/lab.html`。**`FINDINGS.md` 共五项实测结果：一项全绿（RBAC + 篡改检测），四项带负结果**（CARMA flag 无判别力：clean 组 50% 高于撤稿组 38%；CrossRef 对历史/批量撤稿 agreement=0；编排绝对分校准偏；stacking/加权集成不敌最佳单模型，均如实标注）。

演示账号（仅本机；`data/users.json`/`audit.jsonl` 不入库）：`admin/reviewer/auditor/viewer`，密码 `ctia-demo`（或设 `CTIA_DEMO_PASSWORD`）。

## 快速开始（Windows）
```powershell
# 方式一：一键（推荐）
.\start.ps1
# 方式二：手动
python build_dataset.py     # 从 data/audit_dataset.json 重建（改了脚本后）
python server.py 8770       # 起服务
# 浏览器打开 http://localhost:8770
```
`build_dataset.py` 需要 numpy（本机用 `$env:PYTHONPATH="D:\sylva_tools\python_libs"` 或 `pip install numpy`）。
`server.py` 只用标准库，**运行时无需 numpy / 外网**。

## 它做什么
输入：临床试验集合（内置 11 刊撤稿 RCT 金标，n≈778，含已缓存的多信号）。
输出：按“期刊内分位 + 融合风险分”排序的**人工复核队列**，每篇一张**可追溯证据卡片**，
并按真实撤稿率/复核预算给出**阈值、PPV、每命中复核数(NRR)**。

## 架构
```
modules/carma.py     统计取证：CARMA(n/SD, 含 CI→SD 反推) + 数值透明度   —— 确定性、离线
modules/ensemble.py  多信号融合：RIA+CARMA+注册/元数据 → final_risk + 期刊内百分位 + Tier
build_dataset.py     数据装配 + 分层 AUC / 基率曲线 → data/audit_dataset.json
server.py            标准库 REST API + 静态托管 (/api/summary|trials|trial/{id}|triage)
web/                 深色看板：KPI · 队列 · 证据卡 modal · 分诊台 · 可证伪性能面板
```

## 设计原则（为何可信，而非“又一个 AI 工具”）
1. **可证伪评估护甲**：内置期刊内分层 AUC（≈0.672, p=0.0003）与基率 PPV 曲线，把“能不能用”量化。
2. **混杂控制是方法学护城河**：元数据 AUC 0.979 是年份假象，年份匹配后 0.863 仍是期刊假象 →
   必须 within-journal 分层，真幅度≈0.70。
3. **基率诚实**：真实低撤稿率(π=1%)下 PPV 仅 ~2%、对阈值不敏感 → 明确“只作高先验子群的排序预筛，
   不作独立判定”，分诊台让用户自见预算代价。
4. **确定性 + 概率双轨**：CARMA/透明度可复算、可审计；LLM RIA 提供语义级判断，两者分列展示、不混黑箱。
5. **不臆造数据**：CARMA 摘要级覆盖≈8%，其余如实标 unknown（“需全文”），并报告覆盖率。

## 已验证（本机）
- `/api/summary` → n_trials=778, within_journal_auc=0.672, p=0.0003
- `/api/trials?tier=A` → 66 条，含 wjp/ria/final_risk/carma
- `/api/triage?pi=0.05&recall=0.8` → thr=88, PPV=0.103, NRR=9.8, 每千复核137
- `index.html` / `app.js` 静态 200

## 扩展路线（工程化 next）

> 口径对齐：原路线中的 **RBAC + 审计日志**、**多模型 RIA 在线编排**、**全文 CARMA（EuropePMC 全文抽取）**、**撤稿交叉核对 + 增量监控（CrossRef）** 已在 v0.2 落地并实测（见上「v0.2 新增」与 `FINDINGS.md`），已从待办移出，不在下方重复出现。以下只保留**尚未做**的部分。

- **表1 基线均衡**：对已抽出的全文表做分组基线特征对齐/失衡检测（当前 `modules/fulltext.py` 只抽 mean±SD 与数值单元，未做基线均衡）。
- **非 OA 全文补齐**：EuropePMC 只覆盖 OA 全文（撤稿组 100% 有 PMCID），非 OA 需 PDF 解析后才能进 CARMA。
- **ClinicalTrials.gov 交叉核对**：NCT ↔ 发表 ↔ 结果回报合规（FDAAA 800）。
- **Retraction Watch 数据库直连**：权威撤稿库联动（本环境主机不可达，暂以 CrossRef publisher-declared 代偿；对历史/批量撤稿回填差，agreement=0）。
- **在线编排运营化**：成本闸/预算上限、失败重试、按需 + 缓存混合（编排与缺模型降级机制已在 v0.2 完成）。

## 免责
仅用于辅助研究者/期刊/机构的人工复核排序，不构成对任何研究“造假”的判定；
gold label 字段为演示/评估用，对真实新用户应隐藏。

## MCIA 并入（营销主张/器械层，v0.2 之后）

本仓新增**同族审计器 MCIA**，把可证伪纪律从"试验层"延伸到"营销主张层"，与 `sylva-sfra`（统计法证层）合成完整 RIA 三层。

```powershell
python modules/mcia.py selftest   # 自检（判出伪造/放行干净）
python modules/mcia.py device     # 5 例器械/临床主张审计表
```

- `modules/mcia.py` —— 主张/营销层审计器（纯 stdlib）。
- `data/mcia_device_claims.json` —— 质子重离子 / Neuralink / 医疗AI诊断 / CAR-T / NK回输 五例记录。
- `research/mcia-device-claims/MCIA_对外技术报告.md` —— 方法学 + 五例报告。
- 详见根目录 `MCIA-INTEGRATION.md`。registry 脊柱在 `YIMENGLAOSHI/evidence-schema` main。

> 免责延续：仅辅助人工复核，不构成对任何研究/产品"造假"的判定；一律 Under Suspicion，可被一手证据翻案。

## 🔗 关联项目（千界花园）

| 项目 | 关系 |
|---|---|
| [TOE-SYLVA](https://github.com/YIMENGLAOSHI/TOE-SYLVA) | 母工程 |
| [evidence-schema](https://github.com/YIMENGLAOSHI/evidence-schema) | 证据格式 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)

---

**跨线连接层**：[映射表](https://github.com/YIMENGLAOSHI/garden-crosswalk) · [领域模板](https://github.com/YIMENGLAOSHI/garden-templates) · [端到端演示](https://github.com/YIMENGLAOSHI/garden-demo) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)
