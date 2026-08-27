# DeepSeek Harness 面试提纲

结合 `notes/deepseek-harness/architecture.md` 自问自答。

## 30 秒介绍

DeepSeek Harness（dsh）是开源 Agent harness。它用 Cordis 把产品做成一棵插件树：模型、工具、会话、loop 都是可替换插件。扩展靠挂载插件和监听事件，而不是改内核。会话日志是模型上下文的唯一真相源——模型看见的都必须能从日志重建。

## 高频问题

**Q: 和 LangChain / 自研 agent loop 最大的差别？**  
A: 没有特权内核。Loop 也是插件。新能力走 seam（Definition / Provider / Consumer）和事件，而不是在循环里加 if。

**Q: 为什么强调「注册是可逆副作用」？**  
A: 插件热替换、卸载、profile 叠加都依赖撤销。全局单例和不可逆 monkey patch 会让组合包无法安全叠层。

**Q: Waterfall 和 emit 怎么选？**  
A: 观察用 emit。需要包装、改写或短路（审批、改 prompt、拦工具）用 waterfall，且必须 `next()` 才能委托。

**Q: 「模型可见即已记录」解决什么问题？**  
A: 回放、fork、UI、遥测、恢复都从同一日志投影。避免「模型看过但日志没有」导致的不可复现。

**Q: 什么是能力 seam？举一个换实现的例子。**  
A: 接口 + 提供方 + 消费方三者齐全。把 `ctx.fs` / subprocess 指到远程沙箱后，Bash、PTY、LSP 一起远程化，不必为每个工具 fork 一份。

**Q: Profile 和 Bundle 是什么关系？**  
A: Bundle 是一层可 patch 的插件配置包。Profile 按顺序列出 Bundle，再叠用户 patch。`dsh-base` 永远是第一层。

**Q: Turn 和 Step 的区别？**  
A: Step = 一次 LLM 请求 + 工具调用。Turn = 从领取输入到不再欠工作的整段，可含 0..n 个 Step。

**Q: 为什么 Host / Client 要拆成两个 TypeScript program？**  
A: 两侧对 Cordis `Context` 做声明合并，同一 program 会冲突。模块解析不会冲突，但 `ts.Program` 会。

## 追问到代码

1. `agent/pre-step` 拒绝消息时，为什么还要写一个空 turn？  
2. Patch 为什么不做深度 merge？覆盖时要注意什么？  
3. 新增一个面向模型的工具，要改哪些 ctx，要不要加 SessionEvent？
