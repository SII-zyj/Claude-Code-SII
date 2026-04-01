# Claude Code 本地可运行版本

![](https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat-square) [![npm]](https://www.npmjs.com/package/@anthropic-ai/claude-code)

[npm]: https://img.shields.io/npm/v/@anthropic-ai/claude-code.svg?style=flat-square

这是一个面向本地运行与后续恢复扩展的 Claude Code 仓库版本。

我们这次保留的重点不是“源码分析材料”，而是**已经可以直接启动和使用的本地 Claude Code**：

- 当前目录下的 `cli.js` 可以直接运行
- `vendor/` 中保留了运行所需的配套内容
- 适合作为后续继续恢复功能、做应用层扩展、补齐运行链路的基础版本

## 当前状态

我们已经验证通过的最小可运行方式如下：

```bash
node cli.js --version
node cli.js --bare -p "hello" --output-format text
node cli.js --bare
```

其中：

- `--version` 可以正常输出版本号
- `--bare -p "hello"` 可以正常返回文本结果
- `--bare` 可以作为最轻量的本地启动入口

## 为什么这个仓库版本更适合作为当前基础

和单纯的源码快照相比，这个目录里保留的是**已经构建好的可运行 CLI 产物**。

这意味着我们现在不用先补齐整套官方内部构建链，也不用先恢复所有缺失的源码模块，就可以先把 Claude Code 在本地跑起来，再继续围绕：

- 功能恢复
- 本地调试
- 应用层扩展
- 后续仓库整理

这些工作往前推进。

## 快速开始

### 1. 确认 Node.js 版本

建议 Node.js 18+。

### 2. 直接运行

```bash
node cli.js --bare
```

### 3. 进行一次最小调用测试

```bash
node cli.js --bare -p "hello" --output-format text
```

如果你已经配置好了 `ANTHROPIC_API_KEY`，这条链路就可以直接工作。

## 目录说明

- `cli.js`：预构建好的 Claude Code CLI 主入口
- `cli.js.map`：对应 sourcemap
- `vendor/`：运行所需的配套二进制与资源
- `package.json`：当前包元信息
- `sdk-tools.d.ts`：相关类型声明

## 接下来我们会继续做什么

这个仓库接下来的重点不是停留在“能启动”这一步，而是继续推进：

1. 尽量恢复更多 Claude Code 能力
2. 补齐缺失的功能链路
3. 在应用层面继续扩展和实验
4. 在保持可运行的前提下逐步整理工程结构

## 说明

这个仓库当前重点是“本地可运行 + 后续可扩展”。

如果目标是研究完整源码恢复，仍然需要结合另一份源码快照继续推进；但如果目标是**先真正把 Claude Code 在本地跑起来并作为后续工作的基础**，这个版本就是更合适的起点。
