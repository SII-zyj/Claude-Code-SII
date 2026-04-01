# Claude Code 本地可运行恢复版

![](https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat-square) [![npm]](https://www.npmjs.com/package/@anthropic-ai/claude-code)

[npm]: https://img.shields.io/npm/v/@anthropic-ai/claude-code.svg?style=flat-square

这是一个面向**本地可运行**与**持续恢复**的 Claude Code 仓库版本。

我们当前保留的是已经可以直接运行的 CLI 产物，同时把另一份 sourcemap 对应源码快照作为恢复工作区持续补全。也就是说，这里不是“完整官方源码”，而是一个已经能跑、并且还在继续恢复功能的工程基础。

## 当前已经确认可用的功能

我们已经实际验证通过：

```bash
node cli.js --version
node cli.js --bare
node cli.js --bare -p "say the word: verified" --output-format text
```

当前可以确认：

- `--version` 正常输出版本号
- `--bare` 可以作为最轻量启动入口
- `--bare -p ... --output-format text` 可以完成最小文本调用
- `vendor/` 运行配套内容完整，当前预构建产物没有被恢复工作破坏

## 这轮恢复已经做完了什么

这一轮的工作重点已经不是单纯证明 `cli.js` 能启动，而是开始把 sourcemap 还原出来的源码快照往“更完整、可校验”的方向推进。

已经完成的部分包括：

- 补齐了一批恢复工程必需的公开依赖
- 建立了 `restored-src/` 的 TypeScript 校验入口
- 恢复了一批核心消息 / SDK / bridge 类型桶
- 收窄了 `QueryEngine`、bridge、SDK control/message 这几条关键链路里的大量 `unknown` 类型错误
- 补上了一批最小缺失源码模块，用来继续压缩 `typecheck` 的前排 blocker

当前恢复工作主要发生在仓库外层的 `restored-src/` 工作区；这个 `package/` 目录则继续作为稳定、可运行、可验证、可推送的参考产物仓库。

## 当前结构说明

- `cli.js`：预构建好的 Claude Code CLI 主入口
- `cli.js.map`：对应 sourcemap
- `vendor/`：运行所需的配套二进制与资源
- `package.json`：当前包元信息
- `sdk-tools.d.ts`：相关类型声明

在上一级目录中还保留了：

- `restored-src/`：基于 sourcemap 持续恢复的源码工作区
- `docs/`：恢复过程中的记录与验证文档

## 当前还没有完成的部分

我们现在明确区分了两件事：

1. **预构建运行链路是否可用**
2. **源码快照是否已经恢复到可以独立构建**

第 1 点目前已经可用；第 2 点还在持续推进中。

还未完成的主要内容包括：

- `restored-src/` 仍存在大量 TypeScript 错误
- 一部分内部/私有模块仍然缺失，无法直接从公开依赖恢复
- `react/compiler-runtime`、部分 bridge/runtime 适配、部分 plugin 相关模块仍是前排 blocker
- teams / memory / remote / buddy 等更完整能力还没有完成源码闭环恢复

所以当前状态更准确的描述是：**可运行的本地版本已经稳定，源码恢复仍在持续进行。**

## 为什么这个版本适合作为当前基础

和单纯的源码快照相比，这里保留的是**已经构建好的可运行 CLI**。这让我们可以：

- 先稳定使用本地 Claude Code
- 先验证关键用户功能没有坏掉
- 再围绕 sourcemap 快照逐步恢复源码
- 在每一轮恢复后，用这个可运行版本做回归验证

这样推进，节奏会比一开始就强行补齐整套内部构建链更稳。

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

## 接下来我们会继续做什么

接下来我们会继续按“先验证、再推进”的方式迭代：

1. 继续压缩 `restored-src/` 的 typecheck 错误面
2. 优先恢复高价值用户功能链路，而不是只按目录补文件
3. 持续把已恢复、已验证、未恢复部分写回文档
4. 在不破坏当前可运行版本的前提下逐步推进更多功能恢复

## 说明

这个仓库当前重点是：**我们先保住一个可运行版本，再持续恢复源码与功能。**

如果目标是研究完整源码恢复，仍然需要结合上一级目录中的恢复工作区继续推进；但如果目标是先真正把 Claude Code 在本地跑起来，并以此为基础继续恢复和扩展，这个版本就是当前最合适的落点。
