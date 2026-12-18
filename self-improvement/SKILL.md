---
name: self-improvement
description: "记录经验、错误和纠正，实现持续改进。适用于：(1) 命令或操作意外失败；(2) 用户纠正 Claude（「不对，应该是……」「其实是……」）；(3) 用户提出当前不存在的能力；(4) 外部 API 或工具调用失败；(5) Claude 发现自己的知识过期或错误；(6) 找到了处理重复任务的更好做法。大任务开始前也应先回看已记录的经验。"
metadata:
---

# 自我改进技能

把经验和错误记进 Markdown 文件，形成持续改进。编程类 agent 之后可以据此做修复，重要的经验会被提升为项目记忆。

## 首次使用初始化

记录之前，先确认项目或工作区根目录下已有 `.learnings/` 目录和对应文件。缺哪个就建哪个：

```bash
mkdir -p .learnings
[ -f .learnings/LEARNINGS.md ] || printf "# Learnings\n\nCorrections, insights, and knowledge gaps captured during development.\n\n**Categories**: correction | insight | knowledge_gap | best_practice\n\n---\n" > .learnings/LEARNINGS.md
[ -f .learnings/ERRORS.md ] || printf "# Errors\n\nCommand failures and integration errors.\n\n---\n" > .learnings/ERRORS.md
[ -f .learnings/FEATURE_REQUESTS.md ] || printf "# Feature Requests\n\nCapabilities requested by the user.\n\n---\n" > .learnings/FEATURE_REQUESTS.md
```

绝不覆盖已有文件。`.learnings/` 已初始化过的话，这段等于空操作。

不要记录密钥、token、私钥、环境变量或完整的源码/配置文件，除非用户明确要求这么细。优先写简短摘要或脱敏摘录，而不是原始命令输出或完整对话记录。

想要自动提醒或配置协助，用 [钩子集成](#钩子集成) 里那套需要主动开启的流程。

## 速查表

| 情况 | 动作 |
|-----------|--------|
| 命令/操作失败 | 记到 `.learnings/ERRORS.md` |
| 用户纠正你 | 记到 `.learnings/LEARNINGS.md`，分类 `correction` |
| 用户想要没有的功能 | 记到 `.learnings/FEATURE_REQUESTS.md` |
| API/外部工具失败 | 记到 `.learnings/ERRORS.md`，附集成细节 |
| 知识已过时 | 记到 `.learnings/LEARNINGS.md`，分类 `knowledge_gap` |
| 发现更好的做法 | 记到 `.learnings/LEARNINGS.md`，分类 `best_practice` |
| 简化/加固重复出现的问题 | 记或更新 `.learnings/LEARNINGS.md`，标注 `Source: simplify-and-harden` 和稳定的 `Pattern-Key` |
| 类似已有条目 | 用 `**See Also**` 互链，考虑提优先级 |
| 经验有普适性 | 提升到 `CLAUDE.md`、`AGENTS.md` 和/或 `.github/copilot-instructions.md` |
| 工作流改进 | 提升到 `AGENTS.md`（OpenClaw 工作区） |
| 工具坑 | 提升到 `TOOLS.md`（OpenClaw 工作区） |
| 行为模式 | 提升到 `SOUL.md`（OpenClaw 工作区） |

## OpenClaw 配置（推荐）

OpenClaw 是本技能的主平台，用工作区级的 prompt 注入，技能自动加载。

### 安装

**通过 ClawdHub（推荐）：**
```bash
clawdhub install self-improving-agent
```

**手动：**
```bash
git clone https://github.com/peterskoett/self-improving-agent.git ~/.openclaw/skills/self-improving-agent
```

改编自原始仓库：https://github.com/pskoett/pskoett-ai-skills - https://github.com/pskoett/pskoett-ai-skills/tree/main/skills/self-improvement

### 工作区结构

OpenClaw 会把以下文件注入每次会话：

```
~/.openclaw/workspace/
├── AGENTS.md          # 多 agent 工作流、委派模式
├── SOUL.md            # 行为规范、性格、原则
├── TOOLS.md           # 工具能力、集成坑位
├── MEMORY.md          # 长期记忆（仅主会话）
├── memory/            # 每日记忆文件
│   └── YYYY-MM-DD.md
└── .learnings/        # 本技能的日志文件
    ├── LEARNINGS.md
    ├── ERRORS.md
    └── FEATURE_REQUESTS.md
```

### 创建记录文件

```bash
mkdir -p ~/.openclaw/workspace/.learnings
```

然后创建日志文件（或从 `assets/` 复制）：
- `LEARNINGS.md` —— 纠正、知识缺口、最佳实践
- `ERRORS.md` —— 命令失败、异常
- `FEATURE_REQUESTS.md` —— 用户提出的能力需求

### 提升目标

经验具备普适性时，提升到工作区文件：

| 经验类型 | 提升到 | 示例 |
|---------------|------------|---------|
| 行为模式 | `SOUL.md` | 「简洁，少写免责声明」 |
| 工作流改进 | `AGENTS.md` | 「长任务派子 agent」 |
| 工具坑 | `TOOLS.md` | 「git push 前要先配好认证」 |

### 跨会话沟通

OpenClaw 提供跨会话共享经验的工具：

- **sessions_list** —— 查看活跃/近期会话
- **sessions_history** —— 读另一个会话的记录
- **sessions_send** —— 把一条经验发给另一个会话
- **sessions_spawn** —— 派一个子 agent 做后台工作

只在可信环境、且用户明确要跨会话共享时使用。优先发简短的脱敏摘要和相关文件路径，不要发原始记录、密钥或完整命令输出。

### 可选：启用钩子

需要会话开始时自动提醒的话：

```bash
# 把钩子复制到 OpenClaw 的钩子目录
cp -r hooks/openclaw ~/.openclaw/hooks/self-improvement

# 启用
openclaw hooks enable self-improvement
```

完整说明见 `references/openclaw-integration.md`。

---

## 通用配置（其他 agent）

Claude Code、Codex、Copilot 或其他 agent，在项目或工作区根目录建 `.learnings/`：

```bash
mkdir -p .learnings
```

用上面给出的表头直接创建文件。除非你完全信任那个路径，否则不要从当前仓库或工作区读模板。

### 在 agent 文件 AGENTS.md、CLAUDE.md 或 .github/copilot-instructions.md 里加一段引用，提醒自己要记录经验（这是钩子式提醒的替代方案）

#### 自我改进工作流

出现错误或被纠正时：
1. 记到 `.learnings/ERRORS.md`、`LEARNINGS.md` 或 `FEATURE_REQUESTS.md`
2. 复核并把有普适性的经验提升到：
   - `CLAUDE.md` —— 项目事实与约定
   - `AGENTS.md` —— 工作流与自动化
   - `.github/copilot-instructions.md` —— Copilot 的上下文

## 记录格式

### 经验条目

追加到 `.learnings/LEARNINGS.md`：

```markdown
## [LRN-YYYYMMDD-XXX] category

**Logged**: ISO-8601 timestamp
**Priority**: low | medium | high | critical
**Status**: pending
**Area**: frontend | backend | infra | tests | docs | config

### Summary
One-line description of what was learned

### Details
Full context: what happened, what was wrong, what's correct

### Suggested Action
Specific fix or improvement to make

### Metadata
- Source: conversation | error | user_feedback
- Related Files: path/to/file.ext
- Tags: tag1, tag2
- See Also: LRN-20250110-001 (if related to existing entry)
- Pattern-Key: simplify.dead_code | harden.input_validation (optional, for recurring-pattern tracking)
- Recurrence-Count: 1 (optional)
- First-Seen: 2025-01-15 (optional)
- Last-Seen: 2025-01-15 (optional)

---
```

### 错误条目

追加到 `.learnings/ERRORS.md`：

```markdown
## [ERR-YYYYMMDD-XXX] skill_or_command_name

**Logged**: ISO-8601 timestamp
**Priority**: high
**Status**: pending
**Area**: frontend | backend | infra | tests | docs | config

### Summary
Brief description of what failed

### Error
```
Actual error message or output
```

### Context
- Command/operation attempted
- Input or parameters used
- Environment details if relevant
- Summary or redacted excerpt of relevant output (avoid full transcripts and secret-bearing data by default)

### Suggested Fix
If identifiable, what might resolve this

### Metadata
- Reproducible: yes | no | unknown
- Related Files: path/to/file.ext
- See Also: ERR-20250110-001 (if recurring)

---
```

### 功能需求条目

追加到 `.learnings/FEATURE_REQUESTS.md`：

```markdown
## [FEAT-YYYYMMDD-XXX] capability_name

**Logged**: ISO-8601 timestamp
**Priority**: medium
**Status**: pending
**Area**: frontend | backend | infra | tests | docs | config

### Requested Capability
What the user wanted to do

### User Context
Why they needed it, what problem they're solving

### Complexity Estimate
simple | medium | complex

### Suggested Implementation
How this could be built, what it might extend

### Metadata
- Frequency: first_time | recurring
- Related Features: existing_feature_name

---
```

## ID 生成

格式：`TYPE-YYYYMMDD-XXX`
- TYPE：`LRN`（经验）、`ERR`（错误）、`FEAT`（功能）
- YYYYMMDD：当天日期
- XXX：顺序号或随机 3 位字符（例如 `001`、`A7B`）

示例：`LRN-20250115-001`、`ERR-20250115-A3F`、`FEAT-20250115-002`

## 结清条目

问题修好后更新条目：

1. 把 `**Status**: pending` 改成 `**Status**: resolved`
2. 在 Metadata 后面加结清块：

```markdown
### Resolution
- **Resolved**: 2025-01-16T09:00:00Z
- **Commit/PR**: abc123 or #42
- **Notes**: Brief description of what was done
```

其他状态值：
- `in_progress` —— 正在处理
- `wont_fix` —— 决定不处理（在 Resolution notes 里写理由）
- `promoted` —— 已提升到 CLAUDE.md、AGENTS.md 或 .github/copilot-instructions.md

## 提升为项目记忆

当一条经验有普适性（不是一次性修补），就把它提升为项目的长期记忆。

### 什么时候提升

- 这条经验跨多个文件/功能都成立
- 任何贡献者（人或 AI）都该知道
- 能防止重复犯错
- 记录了项目特有的约定

### 提升目标

| 目标文件 | 放什么 |
|--------|-------------------|
| `CLAUDE.md` | 项目事实、约定、与 Claude 交互时的坑 |
| `AGENTS.md` | agent 专属工作流、工具用法、自动化规则 |
| `.github/copilot-instructions.md` | 给 GitHub Copilot 的项目上下文与约定 |
| `SOUL.md` | 行为规范、沟通风格、原则（OpenClaw 工作区） |
| `TOOLS.md` | 工具能力、用法、集成坑位（OpenClaw 工作区） |

### 怎么提升

1. **提炼**：把经验压缩成一句规则或事实
2. **写入**：加到目标文件的相应章节（没有文件就建）
3. **回填**：更新原条目
   - 把 `**Status**: pending` 改成 `**Status**: promoted`
   - 加上 `**Promoted**: CLAUDE.md`、`AGENTS.md` 或 `.github/copilot-instructions.md`

### 提升示例

**经验**（啰嗦版）：
> 项目用 pnpm workspaces。试了 `npm install` 但失败了。
> 锁文件是 `pnpm-lock.yaml`。必须用 `pnpm install`。

**写进 CLAUDE.md**（精炼版）：
```markdown
## Build & Dependencies
- Package manager: pnpm (not npm) - use `pnpm install`
```

**经验**（啰嗦版）：
> 改 API 端点时必须重新生成 TypeScript 客户端。
> 忘了这步运行时会类型不匹配。

**写进 AGENTS.md**（可执行版）：
```markdown
## After API Changes
1. Regenerate client: `pnpm run generate:api`
2. Check for type errors: `pnpm tsc --noEmit`
```

## 识别重复出现的问题

要记的东西和已有条目类似时：

1. **先搜**：`grep -r "keyword" .learnings/`
2. **互链**：在 Metadata 里加 `**See Also**: ERR-20250110-001`
3. **提优先级**：问题反复出现就往上调
4. **考虑系统性修复**：反复出现通常意味着：
   - 文档缺失（→ 提升到 CLAUDE.md 或 .github/copilot-instructions.md）
   - 自动化缺失（→ 加进 AGENTS.md）
   - 架构问题（→ 立一个技术债工单）

## 简化与加固数据流

这套流程用来把 `simplify-and-harden` 技能里反复出现的模式吸收进来，转成持久的提示词规则。

### 吸收流程

1. 从任务总结里读 `simplify_and_harden.learning_loop.candidates`。
2. 每个候选用它的 `pattern_key` 作为固定去重键。
3. 在 `.learnings/LEARNINGS.md` 里搜已有条目：
   - `grep -n "Pattern-Key: <pattern_key>" .learnings/LEARNINGS.md`
4. 找到了：
   - `Recurrence-Count` 加一
   - 更新 `Last-Seen`
   - 给相关条目/任务加 `See Also` 链接
5. 没找到：
   - 新建一条 `LRN-...` 条目
   - 设 `Source: simplify-and-harden`
   - 设 `Pattern-Key`、`Recurrence-Count: 1`、`First-Seen`/`Last-Seen`

### 提升规则（反馈进系统提示词）

以下条件全部满足时，把重复出现的模式提升进 agent 上下文/系统提示词文件：

- `Recurrence-Count >= 3`
- 至少在 2 个不同任务里出现过
- 发生在 30 天窗口内

提升目标：
- `CLAUDE.md`
- `AGENTS.md`
- `.github/copilot-instructions.md`
- 适用时也可以用 `SOUL.md` / `TOOLS.md` 做 OpenClaw 工作区级指引

提升写进去的规则要写成简短的预防规则（写代码前/写的过程中该怎么做），不要写成长篇事故报告。

## 定期回顾

在自然的节点回顾 `.learnings/`：

### 什么时候回顾
- 开始一个新的大任务之前
- 完成一个功能之后
- 在有过往经验的领域里干活时
- 开发活跃期每周一次

### 快速状态检查
```bash
# 数待处理条目
grep -h "Status\*\*: pending" .learnings/*.md | wc -l

# 列出待处理的高优先级条目
grep -B5 "Priority\*\*: high" .learnings/*.md | grep "^## \["

# 找某个领域的经验
grep -l "Area\*\*: backend" .learnings/*.md
```

### 回顾时该做的
- 把已修的条目标为结清
- 把有普适性的经验提升
- 给相关条目互链
- 升级反复出现的问题

## 自动记录触发条件

发现以下情况时自动记录：

**纠正**（→ 分类为 `correction` 的经验）：
- 「不对，不是这样……」
- 「其实应该是……」
- 「你这里搞错了……」
- 「那个说法过时了……」

**功能需求**（→ 功能需求条目）：
- 「能不能顺便……」
- 「要是你能……就好了」
- 「有没有办法……」
- 「为什么不能……」

**知识缺口**（→ 分类为 `knowledge_gap` 的经验）：
- 用户提供了你不知道的信息
- 你引用的文档已过时
- API 行为和你理解的不一样

**错误**（→ 错误条目）：
- 命令返回非零退出码
- 抛出异常或堆栈
- 输出或行为不符合预期
- 超时或连接失败

## 优先级判定

| 优先级 | 什么时候用 |
|----------|-------------|
| `critical` | 阻断核心功能、有数据丢失风险、安全问题 |
| `high` | 影响显著、影响常用流程、反复出现 |
| `medium` | 影响中等、有绕行方案 |
| `low` | 轻微不便、边缘情况、锦上添花 |

## 领域标签

用来按代码区域筛选经验：

| 领域 | 范围 |
|------|-------|
| `frontend` | UI、组件、客户端代码 |
| `backend` | API、服务、服务端代码 |
| `infra` | CI/CD、部署、Docker、云 |
| `tests` | 测试文件、测试工具、覆盖率 |
| `docs` | 文档、注释、README |
| `config` | 配置文件、环境、设置 |

## 最佳实践

1. **立刻记** —— 事情刚发生时上下文最新鲜
2. **写具体** —— 后来的 agent 要能快速看懂
3. **带上复现步骤** —— 尤其是错误
4. **链上相关文件** —— 修起来更快
5. **给具体修法** —— 不要只写「排查一下」
6. **分类保持一致** —— 方便筛选
7. **积极提升** —— 拿不准就写进 CLAUDE.md 或 .github/copilot-instructions.md
8. **定期回顾** —— 过期的经验会贬值

## Gitignore 选项

**经验只留在本地**（每个开发者各自保留）：
```gitignore
.learnings/
```

本仓库就用这个默认值，避免误把敏感或噪音大的本地日志提交上去。

**经验跟仓库一起走**（团队共享）：
不要加进 .gitignore —— 经验变成共享知识。

**混合方案**（跟踪模板，忽略条目）：
```gitignore
.learnings/*.md
!.learnings/.gitkeep
```

## 钩子集成

通过 agent 钩子实现自动提醒。这是**主动开启**的 —— 必须明确配置。

### 快速配置（Claude Code / Codex）

在项目里创建 `.claude/settings.json`：

```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "matcher": "",
      "hooks": [{
        "type": "command",
        "command": "./skills/self-improvement/scripts/activator.sh"
      }]
    }]
  }
}
```

这样每次提交 prompt 后会注入一条「该不该记录经验」的提醒（约 50–100 token 开销）。

### 进阶配置（带错误检测）

```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "matcher": "",
      "hooks": [{
        "type": "command",
        "command": "./skills/self-improvement/scripts/activator.sh"
      }]
    }],
    "PostToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "./skills/self-improvement/scripts/error-detector.sh"
      }]
    }]
  }
}
```

这是可选项。推荐的默认只用 activator；只有当你接受钩子脚本去检查命令输出里的错误特征时，才开 `PostToolUse`。

### 可用的钩子脚本

| 脚本 | 钩子类型 | 作用 |
|--------|-----------|---------|
| `scripts/activator.sh` | UserPromptSubmit | 提醒任务结束后评估是否要记录经验 |
| `scripts/error-detector.sh` | PostToolUse (Bash) | 命令报错时触发 |

详细配置和排错见 `references/hooks-setup.md`。

## 自动提取技能

当一条经验有价值到可以做成可复用技能时，用自带的辅助脚本提取出来。

### 技能提取标准

满足以下任一条即够格：

| 标准 | 说明 |
|-----------|-------------|
| **反复出现** | 有 `See Also` 链到 2 个以上同类问题 |
| **已验证** | 状态为 `resolved`，且修法有效 |
| **不显然** | 是经过实际调试/排查才发现的 |
| **有普适性** | 不是项目特有，跨代码库也有用 |
| **用户点明** | 用户说「把这个存成技能」之类 |

### 提取流程

1. **确认候选**：这条经验符合提取标准
2. **跑辅助脚本**（或手工创建）：
   ```bash
   ./skills/self-improvement/scripts/extract-skill.sh skill-name --dry-run
   ./skills/self-improvement/scripts/extract-skill.sh skill-name
   ```
3. **定制 SKILL.md**：用经验内容填模板
4. **回填经验**：状态改成 `promoted_to_skill`，加上 `Skill-Path`
5. **验证**：在新会话里读这个技能，确认它是自洽的

### 手工提取

想自己建的话：

1. 建 `skills/<skill-name>/SKILL.md`
2. 用 `assets/SKILL-TEMPLATE.md` 的模板
3. 遵循 [Agent Skills 规范](https://agentskills.io/specification)：
   - YAML 头部包含 `name` 和 `description`
   - 名称必须与文件夹名一致
   - 技能文件夹里不要放 README.md

### 提取触发信号

注意这些「该做成技能了」的信号：

**对话里：**
- 「把这个存成技能」
- 「我老碰上这个问题」
- 「这个别的项目也用得上」
- 「记住这个模式」

**经验条目里：**
- 多个 `See Also` 链接（反复出现）
- 高优先级 + 已结清
- 分类是 `best_practice` 且有普适性
- 用户对该方案有正面反馈

### 技能质量标准

提取前确认：

- [ ] 方案已验证可用
- [ ] 脱离原始上下文也能看懂描述
- [ ] 代码示例是自洽的
- [ ] 没有项目特有的硬编码值
- [ ] 符合技能命名规范（小写、连字符）

## 多 agent 支持

本技能能在不同的 AI 编程 agent 上工作，激活方式各异。

### Claude Code

**激活方式**：钩子（UserPromptSubmit、PostToolUse）
**配置**：`.claude/settings.json` 里配钩子
**检测**：由钩子脚本自动完成

### Codex CLI

**激活方式**：钩子（与 Claude Code 同一套模式）
**配置**：`.codex/settings.json` 里配钩子
**检测**：由钩子脚本自动完成

### GitHub Copilot

**激活方式**：手动（不支持钩子）
**配置**：在 `.github/copilot-instructions.md` 里加：

```markdown
## Self-Improvement

After solving non-obvious issues, consider logging to `.learnings/`:
1. Use format from self-improvement skill
2. Link related entries with See Also
3. Promote high-value learnings to skills

Ask in chat: "Should I log this as a learning?"
```

**检测**：会话结束时人工回顾

### OpenClaw

**激活方式**：工作区注入 + agent 间消息
**配置**：见上文「OpenClaw 配置」
**检测**：通过会话工具和工作区文件

### 不分 agent 的通用建议

不管你用哪个 agent，遇到以下情况都该做自我改进：

1. **发现了不显然的东西** —— 解决方案不是一下子想到的
2. **纠正了自己** —— 最初的思路是错的
3. **摸清了项目约定** —— 发现了没写下来的模式
4. **撞上意外错误** —— 尤其是诊断很费劲的
5. **找到更好的做法** —— 比原来的方案更优

### Copilot Chat 集成

Copilot 用户可以在需要时把这段加进 prompt：

> 完成这个任务后，评估一下有没有经验该按 self-improvement 技能的格式记进 `.learnings/`。

或者用这些短指令：
- 「把这个记进经验」
- 「用这个方案生成一个技能」
- 「查一下 .learnings/ 里有没有相关问题」
