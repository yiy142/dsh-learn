# DeepSeek Harness：设计理念与架构

> 源码：`deepseek-harness/`（上游 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)）  
> 文档：`docs/architecture.zh.md`、`docs/cordis-primer.zh.md`、`AGENTS.md`  
> 状态：开发者预览，允许破坏性变更。

## 一句话

**dsh 不是一个写死循环的 Agent 内核，而是一棵可逆插件树。** 产品的每一部分（模型适配器、工具、会话日志、agent loop 本身）都是插件，都可以被替换、叠加或卸载。

底层框架是 [Cordis](https://github.com/cordiverse/cordis)（论文 *A Programming Paradigm for Spatiotemporal Composability*）：在共享上下文上贡献服务、类型化事件和可逆副作用。

---

## 核心设计理念

### 1. 一切皆插件（Everything is a plugin）

没有需要打补丁的特权内核。扩展方式是：**把插件挂到其他插件旁边**。  
注册都是副作用；插件卸载时注册一并撤销。

### 2. 注册是可逆副作用

提示词片段、工具 schema、适配器、监听器都走 `ctx.effect()` / `ctx.on()`。  
`register()` 返回 disposer。热更新 / teardown 靠撤销，而不是全局单例残留。

### 3. 通过服务依赖表达加载顺序

插件用 `inject` 声明依赖（如 `ctx.tools`、`ctx.llm`）。  
就绪后才 `apply(ctx)`，而不是手写启动序列。

### 4. 事件就是扩展点

改行为的第一件事：选对事件域，而不是改 loop。

| 域 | 用途 |
|---|---|
| 会话事件 | 追加到日志的持久事实；重载后仍在 |
| `agent/*` | 进行中的 Agent：inbox、步骤、拦截 |
| 能力事件 `fs/*` `tools/*` | 给 seam 附加策略和适配器 |

分发模式：`emit` / `waterfall` / `parallel` / `serial`。  
Waterfall 监听器**必须** `next()` 才能委托；不调用即短路（策略层可以拦）。

### 5. 模型可见 ⟺ 已记录

抵达模型请求的一切必须能从会话日志重建。  
新增模型可见输入 = 新增 `SessionEvent`。这是运行时不变量，不是约定俗成。

### 6. 插件，而不是改循环

新能力挂到已有扩展点：`ctx.llm`、`ctx.tools`、`ctx.fs`、`agent/*`、`tools/*`。  
只有改驱动器本身时才动 `agent-loop`，并同步更新架构文档。

### 7. 能力 Seam 必须三角完整

一项可替换能力 = **Service Definition + Provider + Consumer**。  
只实现其中一个角色不算 seam。换 Provider（例如本地 FS → 远程沙箱）应带动 Bash / PTY / LSP 一起走，因为它们共享同一执行世界。

### 8. 配置可替换，且失败要响

部署相关选择是 `cordis.yml` 的 Config 字段，不是插件里的 `DEFAULT_*`。  
错误配置在加载时大声失败，不静默跳过缺失引用。  
Patch **按 id 整行替换 config**，没有深度合并。

---

## 组装：Profile × 组合包 × Patch

运行中的 `dsh` 是一棵插件树，启动时按层叠加：

```
空条目列表
  → profile 列出的各组合包（按顺序）
  → profile 自己的 cordis.patch.yml
  → home 级 patch
  → 任意 --patch overlay
```

- **profile**：具名组装（发行版模板：`web`、`headless`），含组合包列表、树外插件、用户 patch。
- **组合包（bundle）**：Cordis 配置 + 挂载代码的分发单位；上层始终可以 patch。

典型层：

1. `dsh-base`：模型适配器、工具、持久化、沙箱与审批、设置、凭据、遥测。
2. `dsh-web-app`：浏览器应用。
3. `dsh-headless`：一次性运行器，无服务器。

查看本机真实配置树：`dsh --profile web --dump-config`。

---

## 核心包与 ctx 键

| 包 | 职责 | ctx |
|---|---|---|
| `core/session` | 仅追加的 SessionEvent 日志 | `ctx.sessions` |
| `core/system-prompt` | 提示词片段 + 工具 schema 组装 | `ctx.systemPrompt` |
| `core/tools` | 作用域工具注册表 + 把关执行流水线 | `ctx.tools` |
| `core/agent` | Agent 接口、注册表、`agent/*` | `ctx.agents` |
| `core/agent-loop` | 默认驱动器 | `ctx.agentLoop` |
| `core/scope` | 按 agent 划分作用域的注册原语 | 无 ctx 键 |
| `llm/llm` | 消息/流式词汇表 + 适配器 seam | `ctx.llm` |

仓库布局要点：`packages/` 按能力分组；`vendor/` 是 vendored Cordis；Host / Client 两套 TypeScript aggregate（同一 `Context` 在两侧声明合并，不能进同一个 `ts.Program`）。

---

## Agent 轮次（Turn / Step）

- **步骤（step）**：一次模型请求 + 它调用的工具。
- **轮次（turn）**：零个或多个步骤；领取首条输入时打开，不再欠工作时关闭。

简化流程：

```
turn/start
  领取 next-step 输入 + 一条排队消息
  组装 prompt + tool schemas
  agent/pre-step  → reject | enter(messages)
  step/start
    进入的消息写入日志（user/message）
    从日志 derive 模型历史
    agent/request → llm/stream → assistant/chunk* → assistant/message
    tool/call* → tools/pre-execute → tools/execute → tools/post-execute → tool/result*
  step/end
  若工具还欠一次请求，或又来了 next-step 输入 → 下一 step
  agent/turn-stopping
turn/end
```

`agent/pre-step` 决定模型看见什么：可改写已领取消息，也可拒绝。首次领取被拒绝或改写为空，仍会关闭一个**不含步骤**的持久轮次——日志记录这次尝试。

会话日志是模型上下文的唯一来源：`deriveMessages()` 投影历史；`assistant/chunk` 保证回放和 UI 保真。fork、恢复、transcript、遥测都派生自同一事件流。

---

## 思想对照（面试可用）

| 常见 Agent 框架 | DeepSeek Harness |
|---|---|
| 内核循环 + 外围工具插件 | 循环本身也是插件 |
| 隐式全局单例 / monkey patch | 可逆 effect，卸载即撤销 |
| 提示词散落在代码里 | 模型可见内容必须是会话事件 |
| 换沙箱要改 Bash/FS/LSP 各一份 | 共享执行世界的 seam，换 Provider 整组搬走 |
| 配置深度 merge | 按 id 整行 patch，意图显式 |

Cordis 强调的 **spatiotemporal composability**：空间上插件并排挂载，时间上副作用可逆、可按生命周期撤销。

---

## 运行面

- CLI：`npx @deepseek-ai/dsh web` → 默认 `http://127.0.0.1:3080`
- Headless：`pnpm dsh --profile headless "task"`（需 API Key）
- 真实模型：`DEEPSEEK_API_KEY`（可选 `DEEPSEEK_BASE_URL`）
- Node：`^22.19 || >=24`；包管理器 `pnpm@11.7.0`（Corepack）
