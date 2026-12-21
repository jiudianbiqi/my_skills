# 许愿式提示词库（可直接复制）

> 来源灵感：Lauren Tan（@poteto）2026-11-28 推文 *your prompts should feel a little delusional* 及后续社区扩展（OrcDev、rchen 等）；中文整理见向阳乔木《全球最强许愿式提示词：一场改变 AI 圈的暴走实验》。
> 使用原则：**目标喊大 + 底线写死 + 实证验收**。把 `<...>` 替换成你的对象与指标。

## 1. 核心四条（原版 + 中文）

```text
make this 100x faster
```
```text
delete half the codebase without breaking anything
```
```text
turn every bug we've ever fixed into a property test
```
```text
find all implicit invariants, formally prove them or find counterexamples
```

## 2. 性能优化

```text
把 <接口/页面/任务> 的性能提升 100 倍（P95 从 <X>ms 降到 ≤<Y>ms，或吞吐提升 100 倍）。
要求：先跑基准拿到现状数据，再定位瓶颈（火焰图 / EXPLAIN / profile）；禁止只加缓存掩盖问题或写死数据。
底线：功能不变、对外接口与返回结构不变、现有测试与构建全绿、保留可读性。
交付：同一套压测/基准脚本的前后对比表、热点分析、改动文件与行数、回滚方案；达不到就说明卡在哪里。
Be empirical. Prove it with numbers.
```

## 3. 代码精简 / 重构

```text
在不破坏任何功能的前提下，删掉 <模块/项目> 一半的代码。
找出：死代码、过度抽象、"以防万一"的兜底、绕过问题的补丁；每个删除项说明为什么安全。
底线：每次提交后测试 / 类型检查 / lint / 构建与基线一致；不允许删测试或改对外行为。
交付：删除清单（文件 + 行数 + 理由）、前后行数对比、测试结果。
```

```text
If you were starting this system today, what would it look like?
在不做大爆炸式重写的前提下，用可发布的小步改进把现状迁移过去：每步带开关、退出标准、回滚方案，全程测试保持绿色。
```

## 4. 测试与 Bug

```text
Quick fixes considered harmful. 不要打补丁，找到根因并修掉，哪怕改动更大。
先写一个能复现问题的最小用例（修复前必须失败），修完后让它通过；把这类 Bug 变成属性测试（任意合法输入下规则恒成立），覆盖边界与异常。
底线：不改变无关行为、不吞异常、不删已有测试。
交付：根因说明（带证据/行号）+ 复现用例 + 修复 diff + 修复前失败/修复后通过的测试证据。
```

```text
Turn every bug we've ever fixed into a property test.
Each property must fail on the pre-fix commit and pass now. 不允许只针对单个样例写死断言。
```

```text
Find all implicit invariants in <模块>. 对每个不变量：要么给出形式化论证或测试证明，要么给出一个能打破它的具体反例。
```

## 5. 架构评审 / 双模型互辩

```text
你现在是苛刻的资深架构师 / 安全审计员，不要替我辩护。
审视以下方案：列出所有隐含假设、边界条件、失败模式、并发/安全问题、维护成本；每条给出严重级别（P0/P1/P2）、证据（文件:行号或场景）、反例或攻击路径、修复建议。能证明的给依据，不能证明的给反例。
最后再让"写方案的角色"和"审查角色"各陈述一次并互相反驳，输出必须修的 P0 清单与待确认问题。
Be empirical. Prove it with numbers.
方案：<粘贴方案>
```

```text
never let the model that wrote the code review it. use a different model.
let two different models decide on their own. then make them argue.
```

## 6. 过夜无人值守执行合同

```text
我要去睡觉了。目标是 <目标描述>，在 <分支/worktree> 里做；完成的标准是 <可执行的验收条件：测试/脚本/指标>。
保留一份决策日志（改了什么、为什么、放弃了什么），我早上审查。
提交前不要问我；允许本地 commit，不允许 push / 不改 main。
循环执行直到所有验收条件通过；如果连续卡住 <N> 小时，停下来写清楚卡在哪里、试过什么、下一步建议。
```

英文原版（/poteto-mode 风格）：

```text
/poteto-mode
im going to bed.
target: <goal>
do it in a fresh worktree off <branch>.
.done means <acceptance criteria>.
keep a decision log.
don't ask me before committing.
/loop until done.
if you're truly stuck after a few hours, stop and write up why.
```

## 7. 词汇即能力

```text
learn new words. you can only ask for what you can imagine.
针对 <领域> 给我 8~12 个专家术语，按"知道它之后能改变成品多少"排序。
每个词给出：中英文名、一句话解释、模糊说法 vs 精确指令的对比示例。
然后用这些词把我下面的模糊需求重写成 3 个可执行的精确提示词：<模糊需求>
```

## 8. 万能实证作弊码

```text
Be empirical. Prove it with numbers.
```
```text
prove empirically — 用基准前后对比表、测试通过率、日志证据代替"应该""可能"。
```

## 9. 非代码场景

### 论文 / 报告压缩

```text
在不编造数据、不新增未做过的功能、不改变原意的前提下，把 <第 X 章/这篇文档> 压缩到 ≤<3000> 字。
保留所有关键数据、技术选型理由与前后对比；逻辑链完整、语言去口语化、符合 <毕业论文/汇报> 规范。
交付：压缩稿 + 被删减内容清单及删除理由 + 仍需补充的证据点。写不清楚的地方单独列出，禁止脑补。
```

### 会议纪要 / 周报

```text
在不漏掉任何待办、负责人、日期和数字的前提下，把这份 <纪要/周报> 压缩到一页纸：
结论 ≤5 条；待办表格（事项 / 负责人 / 截止时间）；未决问题单列。
写清楚的和没写清楚的分开列，禁止脑补。
```

### 答辩 / 面试预测

```text
你是答辩评委，请针对我的 <项目/论文> 提出 15 个最可能被问倒的问题，按难度排序。
对每个问题给出：我的回答可能存在的漏洞 + 建议回答要点 + 需要准备的实证数据。
不要客套，优先指出最致命的 3 个问题。
```

### 方案对比

```text
给出 ≤3 个方案，用同一组标准（成本/收益/风险/可回滚性）做对比表并给出推荐；
说明各自的隐含假设和失败条件，能实测的就用数据说话，不能实测的标明为估计。
```

## 10. 常见反模式

- 只喊大目标、不设底线：AI 可能删功能、删测试、改接口来凑数字。
- 目标不可验收：只写"更专业、更漂亮"等于没写。
- 新项目没有测试就要求"删一半代码"：先补测试基线再许愿。
- 不看数字就验收：要求前后对比表，不接受"应该更快/应该没问题"。
