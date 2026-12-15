# grill-me-prompt

> 先盘问、后编译：把模糊需求问清楚，再编译成可直接粘贴给任务 AI 的精准提示词。

一个面向 **Agent Skills 规范** 的提示词工程技能：运行在线上强模型一侧，先以「单轮单问 + 选项 + 推荐答案」的方式把需求问透，再按模板库编译出**零解释、抗弱模型、可验收**的提示词，交给下游任务 AI（本地小模型 / 本地 Agent / 线上弱模型）。

> **English summary**: A requirement-interview + prompt-compiler Agent Skill. It interviews you one question at a time (with options and a recommended answer, max 8 rounds), confirms a requirement snapshot, then compiles a ready-to-paste prompt using 31 domain templates (T1–T31), 7 continuation/edit templates (C1–C7), a 3-axis model (domain × scenario × operation-risk L0–L3), weak-model hardening, and an on-the-fly fallback (T-Dyn) for unmapped tasks. See [English](#english) at the end.

---

## 为什么需要它

下游小模型 / 弱模型常见 5 类失败模式，本技能在编译阶段全部针对处理：

| 失败模式 | 加固方式 |
|---|---|
| 忽略格式 / 字数 / 结构 | 逐字段模板 + 最小样例，声明「只输出该结构」 |
| 做一步就停 | 步骤编号 + 每步「完成标准」+ 全部完成后一次输出 |
| 不会拆解复杂任务 | 子任务预先在步骤里拆好 |
| 幻觉 / 谎称执行 | 「只用输入事实」「不确定写 `不确定`」「不得编造已执行」 |
| 不会用工具 / 写文件 | 工具调用写死：哪个工具、参数、结果如何检查 |

另外针对**续作 / 修改**任务，额外防「擅自整篇重写」「改动必须保留项」；针对**有副作用的操作**（写文件、跑命令、发消息等），强制「计划确认 → dry-run → 备份 → 执行日志 → 校验」。

## 核心机制

### 1. 三轴分类

- **轴 A · 领域**：主域 9 类（T1–T10）→ 扩展域 14 类（T11–T24）→ 次级扩展域 7 类（T25–T31）→ 仍未命中 → **T-Dyn 现场生成**
- **轴 B · 情景**：新建 / 续作 / 修改 / 审查 / 转换（C1–C7）
- **轴 C · 工具与副作用等级**：L0 纯生成 / L1 只读 / L2 写本地 / L3 执行·对外

| 级别 | 含义 | 提示词必含 |
|---|---|---|
| L0 | 纯文本生成（无工具、无副作用） | 常规约束 + 自检 |
| L1 | 只读（读文件 / 检索 / 看数据） | 禁写、标来源与时间 |
| L2 | 写本地（改文件 / 批量操作） | 计划确认、dry-run、备份、日志、数量校验 |
| L3 | 执行 / 对外（命令、消息、发布、支付、删除） | 逐项确认门、最小权限、回滚、不可逆操作二次确认 |

### 2. 盘问规则（grill-me 风格）

- 默认**单轮单问**：2–4 个选项 + 1 个推荐项，并先给推荐理由
- **最多 8 轮**强制收敛；你说「直接出 / 够了」立即停止
- 盘问后先出 **《需求快照》** 表格，确认或修订后才编译
- 已观察事实直接采信，不重复求证；拿不到基线先问，不编造

### 3. 模板库规模

- **31 个领域模板**：T1–T31（见下方总览）
- **7 个情景模板**：C1 任务续作 / C2 文档改稿·续写 / C3 软件修改 / C4 图片·视频修改 / C5 审查诊断 / C6 转换迁移 / C7 PPT·表格·数据修改
- **动态兜底 T-Dyn**：模板库未命中的任务，由 AI 当场在后台按母版合成临时模板，不阻塞、不拒答

## 安装

将本目录复制到技能目录即可：

```bash
# 用户级（WorkBuddy）
~/.workbuddy/skills/grill-me-prompt/

# 或项目级
<your-project>/.workbuddy/skills/grill-me-prompt/
```

重启会话或重载技能列表后，用触发词调用：

```
@skill:grill-me-prompt 帮我给本地模型写一段精准提示词，做周报
```

也可直接用触发词：「盘问我」「先问清楚再写提示词」「grill me prompt」「帮我生成精准提示词」。

## 目录结构

```
grill-me-prompt/
├── SKILL.md                          # 技能主文件（角色 / 铁律 / 工作流 / 速查表）
├── README.md
├── LICENSE
├── CHANGELOG.md
├── EXAMPLES.md
└── references/
    ├── templates.md                  # T1–T10 主域模板
    ├── continuation.md               # C1–C7 情景（续作 / 修改 / 审查 / 转换）模板
    ├── extended-domains.md           # T11–T24 扩展域模板
    └── specialty-domains.md          # T25–T31 次级扩展域模板
```

## 模板总览

### 主域 9 类（`references/templates.md`，T1–T10）

| 模板 | 领域 | 模板 | 领域 |
|---|---|---|---|
| T1 | 深度研究 / 逆向安全审计（六段式母版） | T6 | 生图生视频 |
| T2 | 代码开发 | T7 | 制作 PPT |
| T3 | 分析数据 | T8 | 金融服务 |
| T4 | 创作文档 | T9 | 生活咨询 |
| T5 | 设计创意 | T10 | 通用兜底 |

### 扩展域 14 类（`references/extended-domains.md`，T11–T24）

翻译/本地化 · 学习/教学 · 操作/自动化执行 · 运维/部署/排障 · 音频/音乐/语音 · 多模态理解/文档解析 · 营销/运营/电商 · 产品/项目/规划 · 检索/事实核查 · 提示词/Agent/AI 应用设计 · 3D/CAD/硬件电子 · 求职/学术/专业文书 · 个人助理/会议/邮件/日程 · 数据科学/机器学习

### 次级扩展域 7 类（`references/specialty-domains.md`，T25–T31）

角色扮演/陪伴 · 游戏设计 · 创意策划/命名/品牌 · 长篇/设定圣经/连续性 · 合规/风控/审计 · 量化研究（禁实盘）· 多智能体编排/工作流

### 情景 5 类（`references/continuation.md`，C1–C7）

新建 = 只用 T#；**非新建 = T# + C# 组合**，C 的「基线 / 保留项 / 改动范围 / 差异清单 / 回归校验」为必含段。

## 快速示例

| 你说 | 命中 | 产出要点 |
|---|---|---|
| 帮我给本地模型写个提示词，做周报 | T4 创作文档 + 新建 | 先问读者/用途 → 快照 → 严格输出格式的周报提示词 |
| 把我那篇周报改得口语一点，只改措辞 | T4 + C2 | 先锁定原文版本与保留项 → 改动清单（位置\|改前\|改后\|原因）→ 保留项核对表 |
| 看这张截图，把表抽成 JSON | T16 多模态理解 | 固定 schema，每字段带依据（页/区域/时间戳）+ 置信 |
| 把下载文件夹里的图片批量重命名 | T13 自动化操作 | 计划表 → dry-run → 确认门 → 逐条日志 → 计数校验（删除走回收站） |
| 按我口述给播客做后期剪辑提示词 | **T-Dyn** 现场生成 | 不拒答：按母版合成 `T-Dyn-播客剪辑`，交付时提示可固化 |

更多见 [EXAMPLES.md](EXAMPLES.md)。

## 设计边界与禁止项

- 先盘问后编译，不跳过《需求快照》确认
- 不编造用户未提供的约束、数据、经历、文献或工具执行结果
- 非新建任务必须先拿到现有产物 / 基线；不得让下游模型猜原文
- 默认不覆盖既有产物：只给改动清单或写新文件，覆盖须明确同意
- L2+：计划确认 / dry-run / 备份 / 日志 / 校验缺一不可；删除优先回收站
- 金融服务、生活咨询必须带风险 / 专业免责声明
- 量化类禁止提供实盘或自动下单指令
- 输出内容不得包含违法违规或伤害性操作指引

## 致谢

- 追问风格参考了 `grill-me`（mattpocock/skills）的「逐题推进 + 给推荐答案」思路
- 六段式母版提炼自一份 SC2 反作弊防御研究提示词（研究型任务的样板）

## License

[MIT](LICENSE)

---

<a id="english"></a>

## English

**grill-me-prompt** is an Agent Skill that interviews you about a vague requirement — one question at a time, with 2–4 options and a recommended answer, at most 8 rounds — confirms a requirement snapshot, then compiles a precise, zero-explanation, weak-model-safe prompt for the downstream task AI (local small models, local agents, or weaker online models).

- **3 axes**: domain (9 primary + 14 extended + 7 specialty templates) × scenario (new / continue / edit / review / convert) × operation-risk level (L0 pure generation, L1 read-only, L2 local write, L3 execute/outward).
- **31 domain templates (T1–T31), 7 scenario templates (C1–C7), and T-Dyn**: an on-the-fly template synthesized in the background when nothing in the library fits (never refuse, never block).
- **Hardening** for weak models: hard-coded steps with completion criteria, strict output formats with minimal examples, pre-output self-check, failure fallbacks, tool-call contracts.
- **Safety**: no fabricated facts, no silent overwrites, confirmation gates and backups for side-effecting operations (L2+), second confirmation for deletes/sends/payments (L3), no live-trading instructions.

Install by copying this folder to `~/.workbuddy/skills/grill-me-prompt/` (or `<project>/.workbuddy/skills/`), then invoke `@skill:grill-me-prompt` or say "grill me prompt".

MIT License.
