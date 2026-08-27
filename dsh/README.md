# dsh-learn

知识学习与面试笔记仓库。从 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 开始。

## 目录

| 路径 | 内容 |
|---|---|
| `notes/deepseek-harness/` | 架构、设计原则、面试要点 |
| `interview/` | 面试问答提纲 |
| `deepseek-harness/` | 上游源码（git submodule） |

## 运行 DeepSeek Harness

需要 **Node.js 22.19+ 或 24+**（本机 Homebrew `node` 24 可用）。

最快启动（官方预览）：

```sh
export PATH="/opt/homebrew/opt/node/bin:$PATH"
npx @deepseek-ai/dsh web --no-open
```

浏览器打开 `http://127.0.0.1:3080`。完整对话需要 `DEEPSEEK_API_KEY`。

从源码：

```sh
cd deepseek-harness
corepack enable
corepack prepare pnpm@11.7.0 --activate
pnpm install
pnpm run build
pnpm dsh web --no-open
```

## 笔记入口

- [设计理念与架构](notes/deepseek-harness/architecture.md)
- [面试提纲](interview/deepseek-harness.md)
