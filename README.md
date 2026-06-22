# AI 编码记忆工具包(ai-coding-memory-kit)

一套"让 Copilot / opencode 更懂团队"的轻量方法:给 AI 加一份"团队记忆"(`copilot-instructions.md` / `AGENTS.md`),让它生成的代码直接符合团队规范。本仓库同时提供把大家实验总结**自动合并**成团队基线的流程(给 opencode 执行)。

核心观念:**AI 工具的差距大多不在模型,在模型外面那层"脚手架";脚手架我们能自己补。**

## 目录

| 文件 | 作用 |
|---|---|
| `01-方法论与标准.md` | 为什么 + 怎么做实验 + 什么案例算数(**先读这个**) |
| `copilot-instructions-template.md` | 复制到你 repo `.github/` 的模板 |
| `02-实验总结-模板.md` | 每人复制填写的实验总结模板 |
| `03-求助Copilot-参考Prompt.md` | 不会写总结时发给 AI 的 Prompt |
| `MERGE-GUIDE.md` | ★ 给 opencode 的任务:合并大家的实验总结成团队基线 |
| `GENERATE-SDK-INSTRUCTIONS.md` | ★ 给 opencode 的任务:读一个 SDK / 共享库,生成它的使用规范 |
| `REVIEW-CHECKLIST.md` | 验收 AI 生成产物的检阅清单(不可照单全收) |
| `AGENTS.md` | opencode 进仓库自动读取的指引 |
| `summaries/` | 把收上来的实验总结放这里(含一份示例) |
| `output/` | 合并产物(opencode 生成) |
| `index.html` | 可选的可视化讲解(浏览器打开,纯离线) |

## 两种用法

### A. 个人 / 团队做实验
读 `01` → 用模板写 `.github/copilot-instructions.md` → 做 A/B 对照(把文件移走问一次、放回再问一次)→ 用 `02` 写总结(卡住就用 `03` 的 Prompt)。

### B. 用 opencode 合并大家的总结
把所有总结丢进 `summaries/`,让 opencode 按 `MERGE-GUIDE.md` 跑,产出 `output/copilot-instructions.md` + 合并报告。

把下面这句发给 opencode(具体命令以你们的 opencode 版本为准):

> 请阅读本仓库的 `MERGE-GUIDE.md`,并按其中说明,合并 `summaries/` 下所有实验总结,产出 `output/` 下的基线和报告。

### C. 用 opencode 从一个 SDK / 共享库生成使用规范
团队有一个共享库(异常处理、统一返回、字段校验……),想让其他项目的 Copilot 知道"它提供了什么、怎么用"。把 `GENERATE-SDK-INSTRUCTIONS.md` + 目标 SDK 仓库一起交给 opencode,填好文末的「待确认问题」,它会产出该 SDK 的 `copilot-instructions.md`(使用规范)+ `SDK-assessment.md`(评估报告)。生成后,照 `REVIEW-CHECKLIST.md` 逐条验收——Agent 读代码的产物不可照单全收。

## 红线

任何贴给 AI / 写进总结 / 提交的代码必须**脱敏**:无真实手机号、卡号、账号、姓名、密钥、连接串、内网地址。

## 编码说明

仓库内 `.md` 均为 **UTF-8 with BOM**,以便在中文版 Windows 编辑器中正确显示中文。
