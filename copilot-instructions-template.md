# 项目说明(Copilot 自动加载)

> 用法:把本文件放到目标仓库的 `.github/copilot-instructions.md`,再把下面尖括号 `<...>` 换成你们真实的类名 / 包名 / 路径。
> 原则:短、具体、用 Do/Don't;写太长反而会被稀释。复制到真实项目后,可删掉本段引用和文末「进阶」。

## 技术栈
- 后端:Java 17 / Spring Boot 3.x / Maven
- 前端:React 18 + TypeScript,组件库 `<X>`
- 消息:`<Kafka/MQ>`,报文格式 `<Avro/Protobuf/XML>`,schema 在 `schemas/`

## 必须遵守(Do)
- 日志统一用 `<com.xxx.common.Logger>`,禁止 `System.out` / `printStackTrace`
- userId、手机号、卡号等敏感字段写日志前必须脱敏:`mask(xxx)`
- 关键日志带 `traceId`(从 `MDC.get("traceId")` 取),便于排查
- 金额一律 `BigDecimal`,禁止 `double` / `float`;计算后 `setScale(2, RoundingMode.HALF_UP)`
- 异常统一抛 `<BizException(code, msg)>`,code 取自 `<ErrorCodes>`,禁止裸 `RuntimeException`
- 对外接口用 `@Valid` + `<Validators>` 做参数校验
- 报文字段命名严格按 `schemas/` 里的 IDL,不要自造字段名

## 禁止(Don't)
- 不要擅自引入新依赖,先问
- 密钥 / 连接串从 `<ConfigCenter>` 取,禁止写进代码
- 前端不要直接 `fetch`,统一走 `<apiClient>`

## 风格
- 注释用中文,公共方法写 Javadoc
- 单测 JUnit5 + AssertJ,命名 `should_xxx_when_yyy`

## 工作方式(agent 行为)
> 仅在 Copilot agent 模式 / Copilot CLI 下有效(它能跑命令、迭代);纯行内补全不执行这些。
- 动手前先用 2-3 句说清:要改什么、动哪些文件,等确认再写。
- 不要凭记忆假设 API / 方法签名 / 错误码;先打开相关文件或接口确认,再写。
- 写完对照本文件的规范自查一遍(日志 / 异常 / 金额 / 命名),并说明改了哪几处合规点。
- 涉及可运行代码时,生成后自己跑编译 / 相关单测;失败就贴报错并修到通过再交,别把没验证的当完成。
- 改了接口 / 签名,检查所有调用点是否同步更新。
- 拿不准就停下来问,不要编(尤其 API、错误码、字段名)。

---

## 进阶(用顺手了再加,现在可先忽略)

1. 前后端规则分开:不要全塞一个文件,改用路径生效文件
   - `.github/instructions/backend.instructions.md` 顶部加 `applyTo: "service/**"`
   - `.github/instructions/frontend.instructions.md` 顶部加 `applyTo: "web/**"`
2. 跨工具中立格式:仓库根放一份 `AGENTS.md`(opencode / Codex 等会读),内容与本文件保持一致,Copilot 这份当"适配器";换工具时记忆能跟着走。
3. 个人记忆 vs 项目记忆:换个同事接手这个项目还成立?成立 = 项目记忆(进 Git,就是本文件);只对你成立 = 个人记忆(放 Copilot 个人设置,别进仓库)。
