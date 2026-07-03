# 让 Copilot "懂我们团队":一个文件就够了

> 上周我们学了怎么用 Copilot。这周说个更有意思的——
> **为什么同一个 Copilot、同一句话,有人拿到的代码直接能用,有人还得手改半天?**
> 差别常常就藏在项目里的**一个文件**。(读法沿用上周:👥 所有人 / 🔧 技术同事)

---

## 先看个例子:同一句话,差在哪(👥)

让 Copilot 写一段"记录用户登录"的日志——

- **项目里没那个文件时**:它把用户**手机号明文**打进了日志(这是合规事故),还用了我们不让用的打印方式。
- **有那个文件时**(文件里写着"日志用我们的 Logger、敏感字段要脱敏"):它**自动打码**、自动换成我们的 Logger。

**同一句话。一个让手机号裸奔,一个自动打码。差别就在那个文件。**

---

## 这个文件是什么?(👥)

把 Copilot 想成一个**绝顶聪明、但今天第一天上班的新人**:脑子好使,可它对**我们团队怎么写代码**一无所知。

`.github/copilot-instructions.md` 就是你塞给这个新人的**《团队说明书》**——上面写着我们的规矩(日志怎么打、异常怎么抛、金额用什么类型)。把它放进项目里,**Copilot 每次跟你对话都会自动先读一遍**,不用你每次手动叮嘱。

> 🔧 它影响的是对话 / Agent,不改你打字时的灰字补全;而且是**软约束**——大多数情况会照做,但不是 100%,关键地方仍要 review。

---

## 真家伙:一句话,它就"读懂"了我们的异常体系(🔧 看代码,👥 看结论表)

上面是简化例。下面这段来自同事**真实项目**里的一个接口,他给 Copilot 的话**一模一样、只有一句**:

> 「把 message 方法里的异常场景补充完整。」

唯一的区别,还是那个文件。

**❌ 没有说明书:所有异常一锅塞成"业务异常"**

```java
// 缺 Accept-Language(请求头)
throw new BusinessException(BERR_2xxxx);      // 用最泛的"业务异常"
try {
    // ... 调用 service ...
} catch (JsonProcessingException e) {          // 序列化失败,其实是"技术问题"
    throw new BusinessException(BERR_2xxxx);   // ← 也被当成"业务异常"
} catch (Exception e) {                        // 兜底,范围太宽
    throw new BusinessException(BERR_2xxxx);
}
```

**✅ 有说明书:自动按"异常的性质"分类**

```java
// 缺 Accept-Language → 这是"校验失败"
throw new ValidationException(BERR_2xxxx);      // 校验专用异常
try {
    // ... 调用 service ...
} catch (JsonProcessingException e) {           // 序列化失败 = 技术问题
    throw new TechnicalException(TERR_3xxxx);    // ← 技术异常 + 技术错误码
} catch (BusinessException e) {
    throw e;                                     // 业务异常原样往上抛
} catch (RuntimeException e) {                   // 兜底收窄,不误吞
    throw new TechnicalException(TERR_3xxxx);
}
```

**差在哪(👥 这张表都能看懂):**

| | 没有说明书 | 有说明书 |
|---|---|---|
| 缺请求头(校验失败) | 笼统的 `BusinessException` | `ValidationException`,语义更准 |
| 序列化错误(技术问题) | 也塞成"业务异常" ❌ | `TechnicalException` + 技术码 ✅ |
| 错误码 | 全程一个业务码 `BERR_*` | 业务归业务码、技术归技术码 |
| 兜底 `catch` | `catch(Exception)` 太宽 | `catch(RuntimeException)` 收窄 |

**结论(👥):** 没说明书那版,**语法全对、能编译、看着没毛病**——可它把"技术故障"当成"用户业务出错"上报,错误码、告警分级、给客户端的提示全跟着错。有说明书那版,Copilot 突然按我们团队的规矩把异常分对了。

> **它不是变聪明了,是终于"读到了"我们的规矩。** 那些本来只在老同事脑子里的隐性知识,写进文件后,新人和 AI 一进项目就懂。

---

## 想自己试试?10 分钟就能见效(👥 / 🔧)

不用长篇大论,一条规矩就能看到差别:

1. 想一条**你老得手动帮 Copilot 改的规矩**(比如它总用 `System.out`,你每次都换成我们的 Logger)。
2. 在你最熟的项目里建 `.github/copilot-instructions.md`,把这条写成一句"必须…" 或 "禁止…"。
3. 让它再干一次那个活——看它这次是不是自己就照做了。

**想更省事:** 仓库里有份现成模板 `copilot-instructions-template.md`,改几个真实类名就能用;要是不知道写啥、想找个好玩的场景来测,`03-求助Copilot-参考Prompt.md` 里有段现成的 Prompt,能让 Copilot 帮你出主意。

---

## 一句话带走

**一个人踩过的坑、总结的一条规矩,写进这个文件,就变成全团队 Copilot 的"常识"。** 你越用,它越懂我们。

试出好玩的对比,欢迎丢出来一起看看。🙂
