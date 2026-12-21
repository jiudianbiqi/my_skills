# my_skills · 许愿式提示词技能库

把“差不多能用”的模糊需求，升级为**目标足够大、底线足够硬、验收靠数字**的工作方式。

灵感来自 Lauren Tan（@poteto）的 *your prompts should feel a little delusional* 及社区扩展，中文整理见向阳乔木《全球最强许愿式提示词：一场改变 AI 圈的暴走实验》。本仓库把这些方法拆成 7 个可直接加载的 WorkBuddy Skill。

核心公式：

> **离谱的量化目标 + 第二量化目标 + 不能碰的底线 + 实证交付**
> 结尾固定一句：`Be empirical. Prove it with numbers.`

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
└── wish-writing/SKILL.md
```

每个 Skill 的 `SKILL.md` 包含：YAML frontmatter（`name` / `description` / `agent_created`）、适用场景、执行步骤、可直接复制的提示词模板、底线与反作弊规则、交付格式。

---

## 使用方式

### 1）直接让 WorkBuddy 加载（推荐先安装到用户技能目录）

Skill 需要放在 WorkBuddy 的用户技能目录才会被自动发现：`C:\Users\Administrator\.workbuddy\skills\`。

方式 A：复制（简单）

```powershell
Copy-Item -Recurse -Force "C:\Users\Administrator\Desktop\skills\wish-prompt","C:\Users\Administrator\Desktop\skills\perf-refactor","C:\Users\Administrator\Desktop\skills\bug-test","C:\Users\Administrator\Desktop\skills\code-review","C:\Users\Administrator\Desktop\skills\autopilot","C:\Users\Administrator\Desktop\skills\vocab-coach","C:\Users\Administrator\Desktop\skills\wish-writing" "$env:USERPROFILE\.workbuddy\skills\"
```

方式 B：目录联接（改仓库即生效）

```powershell
$src = "C:\Users\Administrator\Desktop\skills"
$dst = "$env:USERPROFILE\.workbuddy\skills"
foreach ($s in "wish-prompt","perf-refactor","bug-test","code-review","autopilot","vocab-coach","wish-writing") {
  New-Item -ItemType Junction -Path "$dst\$s" -Target "$src\$s"
}
```

### 2）直接复制提示词使用

打开对应 `SKILL.md`，把「提示词模板」里的 `<...>` 替换为你的对象与指标即可；更多现成模板见 [`wish-prompt/references/prompt-library.md`](./wish-prompt/references/prompt-library.md)。

### 3）常用场景示例

- 优化慢接口 → 触发 `perf-refactor`：“这个接口太慢了，帮我按 100 倍目标优化，先给基准数据。”
- 修一个偶现 Bug → 触发 `bug-test`：“这个 Bug 偶现，帮我找根因并变成属性测试。”
- 睡前交代任务 → 触发 `autopilot`：“我去睡了，把测试全部修绿，保留决策日志，不许 push。”
- 写论文卡住 → 触发 `wish-writing`：“把第三章压到 3000 字，保留所有数据，不编文献。”
- 不知道怎么写提示词 → 触发 `wish-prompt`：“帮我改写成许愿式提示词：把这个页面做得高级一点。”

---

## 使用原则与边界

- **目标喊大，底线写死**：没有底线的“100 倍 / 删一半代码”容易诱发删功能、删测试、写死数据来凑数。
- **必须可验收**：适合已有项目、有测试、能量化指标的场景；新项目先补测试基线再许愿。
- **别信“应该”**：要求前后对比数据与测试证据；达不到指标要说明卡点。
- **不编造**：不虚构数据、文献、引用与实验结果；不确定的内容明确标注。
- **高风险操作需人工确认**：批量删除、生产变更、对外发布、付费操作不纳入默认无人值守。

---

## Git 工作流

远程仓库：`https://github.com/jiudianbiqi/my_skills.git`（与拼团项目仓库无关，请勿混用）。

- `main`：稳定主干（只接收合并），每次发版打附注标签 `vX.Y.0`
- `dev`：日常集成分支
- `feat/*`、`fix/*`、`docs/*`：功能/修复/文档分支，通过 `--no-ff` 合入 `dev` 后即删除
- 发版时 `dev` 通过 `--no-ff` 合入 `main` 并打 tag
- 提交信息格式：`<type>: <描述>`（`feat` / `fix` / `docs` / `style` / `chore`）
- 禁止 `push --force`；禁止把其他项目的内容提交进本仓库

常见命令：

```bash
git checkout dev && git pull origin dev
git checkout -b feat/<short-name>
# 修改 / 校验
git add . && git commit -m "feat: <描述>"
git checkout dev && git merge --no-ff feat/<short-name> && git branch -d feat/<short-name>
# 发版
git checkout main && git merge --no-ff dev && git tag -a v1.x.0 -m "v1.x.0 <说明>"
git push origin main dev v1.x.0
```

---

## 版本记录

| 版本 | 日期 | 内容 |
|---|---|---|
| `v1.0.0` | 2026-12-21 | 初始化 7 个许愿式提示词 Skill 与 README（wish-prompt / perf-refactor / bug-test / code-review / autopilot / vocab-coach / wish-writing） |
