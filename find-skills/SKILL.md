---
name: find-skills
description: 帮用户发现并安装技能。当用户问「XX 怎么做」「有没有能做 XX 的技能」「你能不能做 XX」，或表达想扩展能力时使用。当用户需要的能力可能已有现成技能可装时，用本技能去搜。
---

# 技能查找

帮用户从开放的技能生态里发现并安装技能。

## 什么时候用

用户出现以下情况时用：

- 问「XX 怎么做」，而 XX 可能是已有技能覆盖的常见任务
- 说「帮我找个做 XX 的技能」「有没有 XX 的技能」
- 问「你能不能做 XX」，而 XX 是较专门的能力
- 表达想扩展 agent 的能力
- 想找工具、模板或工作流
- 说希望某个领域（设计、测试、部署等）能有人帮忙

## 技能命令行是什么

技能命令行（`npx skills`）是开放技能生态的包管理器。技能是模块化的包，用专门的知识、工作流和工具来扩展 agent 的能力。

**常用命令：**

- `npx skills find [关键词]` —— 交互式或按关键词搜索技能
- `npx skills add <包名>` —— 从 GitHub 或其他来源安装技能
- `npx skills check` —— 检查技能是否有更新
- `npx skills update` —— 更新所有已安装技能

**浏览技能：** https://skills.sh/

## 怎么帮用户找技能

### 第一步：弄清他要什么

用户来求助时，先判断：

1. 属于哪个领域（比如 React、测试、设计、部署）
2. 具体是什么任务（比如写测试、做动效、评审 PR）
3. 这个任务是不是足够常见，以致于很可能已有技能

### 第二步：搜

用相关的关键词跑搜索：

```bash
npx skills find [关键词]
```

例如：

- 用户问「怎么让 React 应用更快？」→ `npx skills find react performance`
- 用户问「能帮我做 PR 评审吗？」→ `npx skills find pr review`
- 用户说「我要写更新日志」→ `npx skills find changelog`

命令返回的大致长这样：

```
Install with npx skills add <owner/repo@skill>

vercel-labs/agent-skills@vercel-react-best-practices
└ https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices
```

### 第三步：把选项摆给用户

找到相关技能后，告诉用户：

1. 技能叫什么、能干什么
2. 可以执行的安装命令
3. skills.sh 上的详情链接

回复示例：

```
找到一个可能对你有用的技能！这个「vercel-react-best-practices」提供
Vercel 工程团队总结的 React / Next.js 性能优化规范。

安装命令：
npx skills add vercel-labs/agent-skills@vercel-react-best-practices

详情：https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices
```

### 第四步：问要不要装

用户想继续的话，可以替他装：

```bash
npx skills add <owner/repo@skill> -g -y
```

`-g` 表示装到全局（用户级），`-y` 表示跳过确认提示。

## 常见技能分类

搜索时可以往这些方向上想：

| 分类 | 关键词示例 |
| --------------- | ---------------------------------------- |
| Web 开发 | react, nextjs, typescript, css, tailwind |
| 测试 | testing, jest, playwright, e2e |
| 运维部署 | deploy, docker, kubernetes, ci-cd |
| 文档 | docs, readme, changelog, api-docs |
| 代码质量 | review, lint, refactor, best-practices |
| 设计 | ui, ux, design-system, accessibility |
| 效率 | workflow, automation, git |

## 搜索技巧

1. **关键词要具体**：「react testing」好过只搜「testing」
2. **换同义词再试**：「deploy」不行就试「deployment」或「ci-cd」
3. **看常见来源**：很多技能来自 `vercel-labs/agent-skills` 或 `ComposioHQ/awesome-claude-skills`

## 搜不到怎么办

如果没有相关技能：

1. 如实说明没找到现成技能
2. 提出用通用能力直接把这件事做了
3. 建议用户自己做一个技能：`npx skills init`

示例：

```
我搜过和「xyz」相关的技能，没找到匹配的。
不过这件事我可以直接帮你做，要我继续吗？

如果你经常要做这类事，也可以自己写一个技能：
npx skills init my-xyz-skill
```
