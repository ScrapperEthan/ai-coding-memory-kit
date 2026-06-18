# 实验总结:给登录日志加团队规范前后对比(示例)

> 这是一份**示例**,展示总结该长什么样(已脱敏)。opencode 可用它先试跑合并。

- 填写人:示例
- 项目 / repo:demo-service
- 日期:2026-06-18

## 1. 我想让 AI 干什么

写一段记录用户登录的日志。

## 2. 没给团队规范时,AI 给我的

```
public void logLogin(String userId, String phone){
    System.out.println("login: " + userId + ", phone=" + phone);
}
```

我数出 **4 处** 需要手动改:
- 用了 System.out(应走统一 Logger)
- userId 明文(应脱敏)
- phone 明文(应脱敏)
- 没有 traceId

## 3. 我加进 `.github/copilot-instructions.md` 的规则

- 日志统一用 Logger,禁止 System.out
- userId、手机号等敏感字段必须脱敏:mask(xxx)
- 关键日志带 traceId

## 4. 给了规范后,AI 给我的

```
public void logLogin(String userId, String phone){
    Logger.info("user login", "userId", mask(userId),
        "phone", mask(phone), "traceId", MDC.get("traceId"));
}
```

返工:从 **4 处** → **0 处**

## 5. 我的结论

- 有用:同一句话,这次直接合规。
- 值得长期固化:上面三条日志规则。
- 还没覆盖:金额必须用 BigDecimal(下次想试)。
