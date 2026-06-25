# 从 Copilot 到 Agentic Engineering：AI 编程的实战工作流

## 一、为什么只会用 Copilot 补全代码是不够的？

很多人刚开始用 GitHub Copilot，只把它当成代码补全工具：写一行注释，让它补几行代码；遇到报错，把错误粘进去问原因；写单元测试时，让它生成几个 case。

这些当然有用，但这只是 AI 编程的第一层。

真正的效率提升，不是让 AI 偶尔帮你写几行代码，而是把 AI 接入完整开发流程：

```text
需求理解 → 代码库阅读 → 方案设计 → 任务拆分 → 代码修改 → 测试验证 → Review → PR 描述 → 经验沉淀
```

这就是现在很多人说的 **Agentic Engineering**。

它和普通“用 AI 写代码”的区别是：

普通用法是：

```text
我问一句，AI 答一句。
```

Agentic Engineering 是：

```text
我给目标、上下文和边界，AI 自己读取项目、制定计划、修改代码、运行测试、根据反馈继续修正。
```

人的角色也发生变化：
以前人是主要执行者，AI 是辅助工具；
现在人更像产品经理、架构师和 reviewer，负责方向、判断、约束和验收。

------

## 二、核心心法：不要直接让 AI 写代码，先让它写计划

Agentic Engineering 最重要的实践是：

```text
除了一行小改动之外，任何任务都先生成 plan.md。
```

为什么？

因为直接让 AI 写代码，容易出现几个问题：

1. 它不知道要改哪些文件；
2. 它可能过早开始实现；
3. 它容易遗漏边界条件；
4. 它可能改得太大；
5. 上下文一长就忘记最初目标；
6. 人很难判断它到底是不是按正确方向做。

所以更好的流程是：

```text
先计划，再执行。
```

推荐 prompt：

```text
请先不要修改代码。

请基于当前项目，为这个需求生成一个 implementation plan。

计划中必须包括：
1. 当前逻辑理解；
2. 需要修改的文件；
3. 推荐实现方案；
4. 不建议修改的地方；
5. 风险点；
6. 测试方案；
7. 验收标准 checklist。

等我确认后，再开始修改。
```

这个 plan 的价值不只是给人看的，更重要的是给 agent 自己看的。
它相当于 AI 的任务边界、执行地图和上下文 checkpoint。

------

## 三、plan.md 应该怎么写？

一个好的 `plan.md` 不应该只是“我要修改 A、B、C”。

它应该至少包含这些部分：

```markdown
# Implementation Plan

## 1. Goal
本次任务要解决什么问题。

## 2. Current Behavior
当前代码是怎么工作的。

## 3. Target Behavior
修改后应该是什么效果。

## 4. Files to Inspect
需要先阅读哪些文件。

## 5. Files to Change
预计会修改哪些文件。

## 6. Constraints
不能破坏哪些接口、不能引入哪些依赖、不能改变哪些行为。

## 7. Implementation Steps
分步骤执行。

## 8. Test Plan
需要新增或修改哪些测试。

## 9. Acceptance Criteria
- [ ] 现有测试通过
- [ ] 新增测试覆盖关键场景
- [ ] 不改变现有接口返回结构
- [ ] 不泄露敏感日志
- [ ] PR 描述说明风险和测试结果

## 10. Risks
潜在风险和回滚方式。
```

团队可以要求：
**所有 AI 参与的中等以上改动，都必须先有 implementation plan。**

------

## 四、“Plan for the Plan”：复杂任务不要直接规划，要先规划如何规划

对于复杂任务，比如：

- 系统重构；
- 接入新工具；
- 改造旧模块；
- 分析一批历史代码；
- 梳理一个业务流程；
- 写技术方案；
- 做架构选型；

不要直接问：

```text
请帮我写一个方案。
```

更好的问法是：

```text
请先帮我制定一个“如何产出方案”的计划。

你需要说明：
1. 应该先阅读哪些资料；
2. 应该分析哪些代码；
3. 应该比较哪些方案；
4. 应该向我确认哪些问题；
5. 最终方案应该包含哪些章节；
6. 哪些地方需要特别验证。

现在不要直接写最终方案。
```

这叫 **plan for the plan**。

它的作用是逼 AI 先做问题分解，不要一上来生成一篇看似完整但很浅的文档。

------

## 五、上下文工程：AI 编程的质量取决于你给了什么上下文

很多人抱怨 Copilot 不准，本质上是上下文不够。

正确做法不是简单说：

```text
帮我修这个 bug。
```

而是给它完整上下文：

```text
这是报错日志：
...

这是复现步骤：
...

这是相关文件：
- user_controller.py
- auth_service.py
- test_auth_service.py

这是约束：
1. 不改变接口返回格式；
2. 不改数据库 schema；
3. 不引入新依赖；
4. 需要补测试。

请先分析根因，不要直接改代码。
```

上下文可以包括：

1. 需求描述；
2. 截图；
3. 报错日志；
4. 终端输出；
5. 相关文件；
6. git diff；
7. API 文档；
8. 数据库表结构；
9. 测试结果；
10. 历史决策；
11. 会议纪要；
12. 团队代码规范。

一句话：

```text
AI 不是不聪明，是经常不知道你到底在什么环境里做事。
```

------

## 六、不要过度总结原始材料

很多人会先把会议纪要、需求文档、报错日志总结一遍，再给 AI。

这有时反而会损失信息。

更好的做法是：
在脱敏的前提下，把原始材料直接给 AI，让它自己抽取重点。

比如需求会议后，可以这样问：

```text
下面是一次需求讨论的原始纪要。我没有提前总结。

请你完成：
1. 提取明确需求；
2. 提取未确认问题；
3. 提取潜在技术风险；
4. 转化为开发任务列表；
5. 生成 implementation plan；
6. 标注需要我确认的地方。

注意：不要编造会议中没有提到的需求。
```

这对团队很有用，因为很多需求不是写在正式文档里，而是散落在会议、聊天记录、issue、评论和报错截图里。

------

## 七、把人从“敲代码的人”变成“给方向的人”

Agentic Engineering 的关键不是让人完全不写代码，而是改变人的工作重心。

以前人的主要工作是：

```text
搜索文件 → 理解代码 → 写代码 → 改 bug → 写测试 → 写 PR
```

现在可以变成：

```text
定义目标 → 给上下文 → 约束边界 → 判断方案 → 检查 diff → 验收结果
```

人最重要的价值变成：

1. 判断这个方向对不对；
2. 判断方案是否过度设计；
3. 判断边界条件是否完整；
4. 判断生成代码是否符合团队风格；
5. 判断业务逻辑是否真的正确；
6. 判断风险是否可以接受。

可以给团队一句话：

```text
AI 负责 volume，人负责 signal。
```

也就是说，AI 可以生成大量方案、代码、测试、文档，但真正有价值的是人的判断信号。

------

## 八、让 Copilot 先读项目，而不是直接写功能

团队成员接手陌生项目时，不要先自己硬看，也不要让 Copilot 直接改。

推荐第一步问：

```text
@workspace 请帮我理解这个项目。

请输出：
1. 项目主要功能；
2. 启动入口；
3. 核心模块；
4. 主要数据流；
5. 认证/权限逻辑在哪里；
6. 测试如何运行；
7. 如果我要修改某个功能，应该先看哪些文件。
```

然后再问：

```text
请找出 createOrder 的完整调用链。
要求：
1. 从 API 层开始；
2. 到 service；
3. 到 repository；
4. 到数据库操作；
5. 标注每一层的职责。
```

再进一步：

```text
请基于你刚才找到的调用链，生成一个修改计划。
现在不要改代码。
```

这比直接“帮我改订单逻辑”稳定很多。

------

## 九、把高频任务沉淀成团队 Prompt

如果一个 prompt 用了两次以上，就应该沉淀下来。

比如团队可以维护这些 prompt：

```text
.github/prompts/explain-module.prompt.md
.github/prompts/bugfix-plan.prompt.md
.github/prompts/generate-tests.prompt.md
.github/prompts/review-api.prompt.md
.github/prompts/pr-description.prompt.md
.github/prompts/refactor-service.prompt.md
```

示例：`bugfix-plan.prompt.md`

```markdown
---
description: Generate a bugfix implementation plan
---

You are helping diagnose and fix a bug in this repository.

Do not edit code yet.

Please produce:
1. Problem summary
2. Likely root cause
3. Files to inspect
4. Files likely to change
5. Minimal fix strategy
6. Test plan
7. Acceptance criteria
8. Risk and rollback notes

Rules:
- Prefer minimal changes.
- Do not introduce new dependencies unless required.
- Preserve public API behavior.
- Ask for clarification only if the task is impossible without it.
```

这样新同事不需要自己学复杂 prompt，只要调用团队模板即可。

------

## 十、维护 copilot-instructions.md：给 AI 一份团队开发手册

团队应该在仓库里加：

```text
.github/copilot-instructions.md
```

这个文件不是写给人看的 README，而是写给 AI 的开发规范。

建议包括：

```markdown
# Copilot Instructions

## Project Overview
这个项目的业务目标是什么。

## Tech Stack
使用哪些语言、框架、数据库、测试工具。

## Architecture
项目分层结构，例如 controller / service / repository。

## Coding Rules
- 保持现有接口兼容；
- 使用类型注解；
- 不引入不必要依赖；
- 遵守现有命名风格；
- 小函数优先。

## Security Rules
- 不记录敏感信息；
- 不绕过鉴权；
- 不拼接 SQL；
- 不输出 token、密码、客户信息；
- 所有外部输入必须校验。

## Testing Rules
- 行为变化必须补测试；
- 修 bug 必须增加回归测试；
- 修改后说明测试命令和结果。

## Workflow Rules
- 中等以上改动先生成 plan；
- 修改后总结 changed files；
- PR 描述必须包含风险和测试结果；
```

这个文件相当于团队给 AI 的“长期记忆”。

没有它，每个人的 Copilot 输出风格都会不一样；有了它，AI 至少知道团队默认规则。

------

## 十一、并行 agent：高级用户可以同时跑多个任务，但要隔离

Agentic Engineering 里一个很重要的技巧是并行化：
一个 agent 写计划，一个 agent 改代码，一个 agent 补测试，一个 agent 做 review。

但是团队里不能一开始就这么激进。

推荐分级：

### 初级

一个 Copilot Chat，只做解释和小修改。

### 中级

一个任务一个 Chat，会话里先 plan，再 edit，再 test。

### 高级

多个任务并行，但必须做到：

1. 每个任务独立分支；
2. 每个任务有自己的 plan；
3. 不允许多个 agent 同时改同一批文件；
4. 每个 PR 都要人工 review；
5. 必须有测试结果；
6. 必须能回滚。

不要让多个 agent 在同一个工作区里同时乱改代码。

------

## 十二、研究先于规划：涉及新库、新框架、新方案时，先查资料

如果任务涉及：

- 新版本 API；
- 新框架；
- 新库；
- 云服务；
- 安全规则；
- 浏览器兼容；
- 第三方系统；
- 最近更新的工具；

不要直接让 AI 基于记忆写代码。

推荐流程：

```text
先查最新资料 → 再生成 plan → 再改代码。
```

推荐 prompt：

```text
这个任务涉及一个可能近期变化的库/工具。请先基于最新官方文档或项目 README 总结当前推荐做法，再生成 implementation plan。不要只依赖模型记忆。
```

这点对 Copilot、Claude Code、Codex 都很重要，因为模型训练数据不一定覆盖最新 API。

------

## 十三、让 AI 自己做一轮 Review

代码改完后，不要马上提交。
先让 AI 自己审查一遍自己的 diff。

推荐 prompt：

```text
请 review 你刚才的修改。

重点检查：
1. 是否完全符合原始需求；
2. 是否改动过大；
3. 是否破坏现有接口；
4. 是否遗漏边界条件；
5. 是否缺少测试；
6. 是否有安全风险；
7. 是否有更小的实现方式。

请只输出问题和建议，不要继续改代码。
```

然后再让它根据 review 修正：

```text
请只修复 review 中确认的问题，不要做额外重构。
```

这个流程很实用，因为 AI 第一次生成代码经常会“看起来对”，但自己 review 时能发现一部分明显问题。

------

## 十四、测试是 Agentic Engineering 的安全带

如果没有测试，Agentic Engineering 很容易变成“AI 写一堆代码，人看不完”。

团队应该要求：

```text
没有测试，就不要相信 AI 改动。
```

推荐 prompt：

```text
请为本次改动补充测试。

要求：
1. 覆盖正常路径；
2. 覆盖异常路径；
3. 覆盖边界值；
4. 覆盖权限/鉴权问题；
5. 添加一个能防止该 bug 复发的回归测试；
6. 使用项目已有测试框架和命名风格。
```

如果项目测试体系很弱，可以先让 AI 帮你补测试基建：

```text
请分析当前项目测试体系，告诉我：
1. 测试入口在哪里；
2. 使用什么测试框架；
3. 哪些核心模块缺少测试；
4. 如果要补测试，最小可行方案是什么。
```

------

## 十五、企业环境不要照搬“跳过权限”的激进做法

有些个人开发者会为了效率，让 agent 自动执行命令、自动修改文件、跳过权限确认。

这在个人 side project 里可能很爽，但在企业项目，尤其是银行、客户系统、生产代码里，不建议默认这样做。

团队应该采用更稳妥的策略：

```text
读代码可以放宽；
写代码要 review；
执行命令要确认；
删除文件要禁止；
访问密钥要禁止；
生产环境操作必须禁止。
```

推荐团队规则：

1. AI 不允许接触生产密钥；
2. AI 不允许直接操作生产数据库；
3. AI 不允许跳过鉴权逻辑；
4. AI 不允许自动删除大量文件；
5. AI 不允许提交未 review 的代码；
6. AI 生成代码必须经过测试；
7. 涉及客户数据必须脱敏。

一句话：

```text
个人项目可以 YOLO，企业项目必须 Guardrail。
```

------

## 十六、适合团队落地的标准流程

建议团队统一采用这套流程：

```text
1. Capture
收集需求、截图、日志、issue、相关文件。

2. Plan
让 Copilot 生成 implementation plan。

3. Align
人快速确认方向、边界和风险。

4. Execute
让 Copilot 小步修改代码。

5. Test
让 Copilot 补测试并运行测试。

6. Review
AI 自查 + 人工 review。

7. PR
生成 PR 描述，说明改动、测试和风险。

8. Learn
把高频经验沉淀到 prompt files 或 copilot-instructions.md。
```

这个流程可以直接作为团队 AI 开发规范。

------

## 十七、团队成熟度模型

### Level 1：会问 Copilot

表现：

- 会解释代码；
- 会生成函数；
- 会问报错；
- 会写简单测试。

问题：

- 依赖个人 prompt；
- 输出不稳定；
- 很少沉淀经验。

------

### Level 2：会用 Copilot 做任务

表现：

- 会先让 AI 分析；
- 会让 AI 给修改计划；
- 会让 AI 改小范围代码；
- 会让 AI 补测试；
- 会 review AI 输出。

这是大多数团队应该先达到的阶段。

------

### Level 3：Agentic Engineering

表现：

- 每个中等任务都有 plan；
- 有团队级 copilot-instructions；
- 有可复用 prompt files；
- 有测试和 review 闭环；
- 有明确安全边界；
- AI 可以参与完整开发流程；
- 人主要负责判断、验收和方向。

这才是真正的 AI 开发工作流。

------

## 十八、现场 Demo 建议

团队分享最好不要只讲概念，必须做 demo。

建议做 4 个 demo：

### Demo 1：读陌生代码

```text
@workspace 请帮我理解这个项目的认证逻辑在哪里，并列出相关调用链。
```

### Demo 2：生成 plan

```text
请基于刚才找到的认证逻辑，为“增加登录失败次数限制”生成 implementation plan。现在不要改代码。
```

### Demo 3：执行小改动

```text
请按 plan 进行最小修改，不改变现有 response schema，并补充单元测试。
```

### Demo 4：Review 和 PR

```text
请 review 当前改动，检查安全、边界、测试和兼容性问题。然后生成 PR 描述。
```

这样大家能看到完整闭环，而不是只看到“AI 写代码”。

------

## 十九、给团队的最终结论

这次分享希望大家记住：

1. Copilot 不只是代码补全工具，而是开发流程助手；
2. 中等以上任务不要直接写代码，先生成 plan；
3. AI 输出质量取决于上下文质量；
4. 人的价值不是打字，而是判断方向和验收结果；
5. 高频 prompt 要沉淀，团队规则要写进 copilot-instructions；
6. 没有测试和 review，AI 编程就是风险；
7. 个人可以激进，企业必须有边界；
8. 真正的效率提升来自工作流，而不是某一句神奇 prompt。

一句话总结：

```text
从今天开始，不要只问 Copilot “帮我写代码”，而要让它参与“计划、执行、测试、Review、沉淀”的完整工程流程。
```