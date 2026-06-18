# AGENTS.md

本仓库用于:收集团队"AI 编码实验"总结,并把它们合并成统一的团队 `copilot-instructions.md` 基线。

如果你(agent)被要求执行**合并任务**,请严格按 `MERGE-GUIDE.md` 操作:

- 输入:`summaries/` 下的所有总结(格式见 `02-实验总结-模板.md`,示例见 `summaries/EXAMPLE-实验总结.md`)
- 输出:`output/copilot-instructions.md`、`output/AGENTS.md`、`output/merge-report.md`
- 安全红线:**绝不**把疑似真实数据(手机号 / 卡号 / 账号 / 密钥 / 连接串 / 内网地址)写进任何输出;发现就在报告里只标来源位置。
- 不删除输入;产物放 `output/`,新建分支提交,等人 review,不直接推 main。

背景与判断标准见 `01-方法论与标准.md`。
