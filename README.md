# my_skills · 许愿式提示词技能库

## 这个仓库是干什么的

这是一个存放**通用 AI Agent 技能（Skill）** 的仓库，主题是“**许愿式提示词**”：

> 把“差不多能用”的模糊需求，升级成 **目标足够大、底线足够硬、验收靠数字** 的工作方式。

每个 Skill 都是一份写给 AI 看的「工作手册 + 提示词模板」：告诉 AI 在什么场景下怎么做、先做什么后做什么、哪些底线不能碰、最后要交付什么证据。内容都是标准 Markdown + YAML frontmatter，**不绑定特定平台**——支持 Skill / 自定义规则的 Agent 可以直接加载，任何对话式 AI 工具也能直接复制里面的提示词模板使用。

灵感来自 Lauren Tan（@poteto）的 *your prompts should feel a little delusional* 及社区扩展，中文整理见向阳乔木《全球最强许愿式提示词：一场改变 AI 圈的暴走实验》。

**重要：每个 Skill 目录都是独立完整的，互不依赖。你只需要哪个，就只拉取哪个目录，不用把整个仓库都拉下来。**

---

## 每个 Skill 是干什么的（简单版）

- **`wish-prompt`**：提示词改写器（总纲）。你只有一句模糊需求时，把它改写成“夸张量化目标 + 底线 + 实证交付”的完整提示词；里面还附带一份可复制的提示词库（`references/prompt-library.md`）。
- **`perf-refactor`**：代码性能与精简。对慢接口/臃肿代码提出“100 倍提速、删一半代码、根因重构”这样的硬目标，要求先建基准再改，最后给前后对比数据。
- **`bug-test`**：修 Bug 与补测试。不只改一行让报错消失，而是追到根因、先写复现用例，再把踩过的坑变成属性测试/回归测试，顺便揪出隐含假设和反例。
- **`code-review`**：挑刺的评审员。以红队视角审查架构、方案或代码，找隐藏风险与反例；也可以用来接手陌生项目——先讲清架构，再列风险清单。
- **`autopilot`**：过夜/无人值守执行合同。适合“我去睡了，你把它做完”：提前写清目标、验收标准、决策日志、能否提交、卡住多久要停，让 AI 自己循环做到通过。
- **`vocab-coach`**：专业词汇教练。你说不清想要什么、只能说“感觉不对”时，它教你该领域的精确术语，并把模糊需求改写成可执行的精确指令。
- **`wish-writing`**：非代码写作与答辩。论文/报告压缩润色、会议纪要/周报一页纸、答辩评委问题预测、方案对比决策；坚持不编造数据与文献。
- **`spec-forge`**：规格锻造。把模糊需求锻造成经得起挑刺的设计文档：访谈建背景 → grilling 压决策 → brainstorming 出 spec → 毒舌压力测试 → 修订 → 复审（最多 2 轮）；带退出条件、客观风险判据和回退出口。

---

## 只拉取你需要的 Skill（不用全部拉取）

每个目录自包含：`xxx/SKILL.md`（使用 `wish-prompt` 时连同 `references/` 一起）。只需要某个 Skill 时，任选一种方式：

### 方式 A：sparse-checkout 只拉某一个（推荐）

以只拉取 `perf-refactor` 为例：

```bash
git clone --no-checkout --filter=blob:none https://github.com/jiudianbiqi/my_skills.git
cd my_skills
git sparse-checkout init --cone
git sparse-checkout set perf-refactor
git checkout main
```

执行后本地只有 `README.md` 和你指定的 `perf-refactor/` 目录（换成其他名字即可拉取其他 Skill；`wish-prompt` 会连同 `references/` 一起拉下）。

### 方式 B：网页直接下载/复制单个目录

在 GitHub 页面点进需要的目录，复制或下载该目录（`wish-prompt` 记得包含 `references/prompt-library.md`）。

### 在任何 Agent / AI 工具中使用（不限于 WorkBuddy）

Skill 目录就是普通的 Markdown 文件（`SKILL.md` + 可选 `references/`），不依赖特定平台：

| 你的工具 | 怎么用 |
|---|---|
| WorkBuddy | 把整个 `<技能名>/` 目录放进 `~/.workbuddy/skills/`（Windows：`%USERPROFILE%\.workbuddy\skills\`），刷新后按场景自动加载 |
| Claude Code | 放进 `~/.claude/skills/`（或项目内 `.claude/skills/`），也可在对话中直接指定使用该 Skill |
| Cursor / Windsurf 等 IDE Agent | 把 `SKILL.md` 加入 Rules / 自定义指令，或在对话中 `@SKILL.md` 作为上下文引用 |
| ChatGPT / 其他对话模型 | 打开 `SKILL.md`，把「提示词模板」复制进对话；或把整份 `SKILL.md` 贴到对话开头作为工作规则 |
| 其他支持 Skills 的 Agent | 按官方文档找到它的 skills 目录，把整个 `<技能名>/` 放进去（不同工具目录名略有差异） |

**通用要点：**

- 只需要哪个 Skill 就拉取/复制哪个目录，不必全拉；`wish-prompt` 需连同 `references/` 一起。
- 支持自动加载的 Agent 依据 `SKILL.md` 顶部 YAML 里的 `name` / `description` 判断何时触发；`agent_created: true` 是某个平台的附加标记，其他工具忽略即可。
- 完全不支持 Skill 的 AI 工具：直接把 `SKILL.md` 里的提示词模板粘贴进对话即可使用。

安装示例（把目标路径换成你所用的 Agent 的技能目录）：

```bash
# macOS / Linux
mkdir -p ~/.workbuddy/skills ~/.claude/skills
cp -r perf-refactor ~/.workbuddy/skills/     # WorkBuddy
cp -r perf-refactor ~/.claude/skills/        # Claude Code
```

```powershell
# Windows（PowerShell）- WorkBuddy 用户技能目录
Copy-Item -Recurse -Force ".\perf-refactor" "$env:USERPROFILE\.workbuddy\skills\"
# Windows（PowerShell）- Claude Code 用户技能目录
Copy-Item -Recurse -Force ".\perf-refactor" "$env:USERPROFILE\.claude\skills\"
```

---

## 技能总览：什么时候用哪个

| Skill | 一句话定位 | 什么时候用 / 适用场景 | 典型触发词 |
|---|---|---|---|
| [`wish-prompt`](./wish-prompt/SKILL.md) | 许愿式提示词改写器（总纲） | 只有一句模糊需求，想升级成高质量提示词；想要可直接复制的万能模板；内部含完整提示词库 `references/prompt-library.md` | “把需求写强一点”“帮我写提示词”“目标喊大点”“be delusional” |
| [`perf-refactor`](./perf-refactor/SKILL.md) | 性能 100 倍优化 + 精简重构 | 接口/页面/查询太慢；代码库臃肿要精简；要做根因重构、查内存泄漏；要求先基准后改、给前后对比表 | “太慢了”“优化性能”“重构”“精简代码”“删一半代码”“100 倍” |
| [`bug-test`](./bug-test/SKILL.md) | 根因修复 + 属性测试加固 | 修报错/偶现 Bug；补测试与属性测试；挖隐含不变量与反例；把踩过的坑变成回归测试 | “修 bug”“报错了”“补测试”“属性测试”“不变量”“反例” |
| [`code-review`](./code-review/SKILL.md) | 对抗式评审 + 代码讲解 | 评审架构/技术方案/代码；上线前红队挑刺；双模型互辩；接手陌生项目先讲架构再列风险 | “评审一下”“挑刺”“找漏洞”“安全吗”“review”“讲讲这个项目” |
| [`autopilot`](./autopilot/SKILL.md) | 过夜/无人值守执行合同 | 用户要离开，让 AI 连续自主完成多步骤任务；需要验收标准、决策日志、卡住时写原因、不中途打扰 | “我去睡了，你做完”“自动跑完”“通宵”“别问我”“loop until done” |
| [`vocab-coach`](./vocab-coach/SKILL.md) | 词汇即能力（专家术语教练） | 说不清想要什么，只会说“感觉不对”；进入新领域想快速掌握术语；把模糊需求改写成精确指令 | “教我术语”“怎么描述”“学新词”“需求写不精确”“读字典” |
| [`wish-writing`](./wish-writing/SKILL.md) | 非代码写作与答辩 | 论文/报告压缩润色；会议纪要/周报一页纸；答辩评委问题预测；技术方案对比；坚持不编造数据与文献 | “压缩论文”“整理纪要”“写周报”“答辩准备”“评委可能问什么” |
| [`spec-forge`](./spec-forge/SKILL.md) | 需求锻造 → 设计文档 | 从 0 起新需求/新项目、接手完全不懂的业务、要一份经得起挑刺的设计 spec；访谈 → grilling 压决策 → brainstorming 出 spec → 毒舌审 → 修订 → 复审 | “/spec-forge”“走一遍需求锻造”“帮我做需求分析到设计文档” |

---

## 目录结构

```text
my_skills/
├── README.md
├── wish-prompt/
│   ├── SKILL.md
│   └── references/prompt-library.md    # 可直接复制的完整提示词库
├── perf-refactor/SKILL.md
├── bug-test/SKILL.md
├── code-review/SKILL.md
├── autopilot/SKILL.md
├── vocab-coach/SKILL.md
├── wish-writing/SKILL.md
└── spec-forge/SKILL.md
```

每个 Skill 的 `SKILL.md` 包含：YAML frontmatter（`name` / `description` / `agent_created`）、一句话介绍、适用场景、执行步骤、可直接复制的提示词模板、底线与反作弊规则、交付格式。

---

## 常用场景示例

- 优化慢接口 → 触发 `perf-refactor`：“这个接口太慢了，帮我按 100 倍目标优化，先给基准数据。”
- 修一个偶现 Bug → 触发 `bug-test`：“这个 Bug 偶现，帮我找根因并变成属性测试。”
- 睡前交代任务 → 触发 `autopilot`：“我去睡了，把测试全部修绿，保留决策日志，不许 push。”
- 写论文卡住 → 触发 `wish-writing`：“把第三章压到 3000 字，保留所有数据，不编文献。”
- 不知道怎么写提示词 → 触发 `wish-prompt`：“帮我改写成许愿式提示词：把这个页面做得高级一点。”
- 觉得方案不靠谱 → 触发 `code-review`：“帮我用挑刺的视角评审这个接口设计，按 P0/P1/P2 列问题。”
- 接到一个说不清的新需求 → 触发 `spec-forge`：“/spec-forge：帮我从需求访谈一路做到经得起挑刺的设计文档。”

---

## 使用原则与边界

- **目标喊大，底线写死**：没有底线的“100 倍 / 删一半代码”容易诱发删功能、删测试、写死数据来凑数。
- **必须可验收**：适合已有项目、有测试、能量化指标的场景；新项目先补测试基线再许愿。
- **别信“应该”**：要求前后对比数据与测试证据；达不到指标要说明卡点。
- **不编造**：不虚构数据、文献、引用与实验结果；不确定的内容明确标注。
- **高风险操作需人工确认**：批量删除、生产变更、对外发布、付费操作不纳入默认无人值守。

---

## Git 工作流

远程仓库：`https://github.com/jiudianbiqi/my_skills.git`。

- `main`：稳定主干（只接收合并）
- `dev`：日常集成分支
- `feat/*`、`fix/*`、`docs/*`：功能/修复/文档分支，通过 `--no-ff` 合入 `dev` 后即删除
- 发版时 `dev` 通过 `--no-ff` 合入 `main` 并打附注 tag
- 提交信息格式：`<type>: <描述>`（`feat` / `fix` / `docs` / `style` / `chore`）
- 禁止 `push --force`

常见命令：

```bash
git checkout dev && git pull origin dev
git checkout -b docs/<short-name>
# 修改 / 校验
git add . && git commit -m "docs: <描述>"
git checkout dev && git merge --no-ff docs/<short-name> && git branch -d docs/<short-name>
git checkout main && git merge --no-ff dev
git push origin main dev
```

---

## 版本记录

| 版本 | 日期 | 内容 |
|---|---|---|
| `v1.0.0` | 2026-12-21 | 初始化 7 个许愿式提示词 Skill 与 README（wish-prompt / perf-refactor / bug-test / code-review / autopilot / vocab-coach / wish-writing）；补充 README 仓库定位、每个 Skill 简单说明、单 Skill 拉取方式，并适配通用 Agent 使用说明（WorkBuddy / Claude Code / Cursor / ChatGPT 等） |
| `v1.1.0` | 2026-12-26 | 新增 `spec-forge`（规格锻造：访谈 → grilling → brainstorming → 毒舌 → 修订 → 复审，产出经得起挑刺的设计文档）；README 同步 Skill 清单、总览表、目录结构 |
