---
name: baoyu-xhs-images
description: 生成小红书图文卡片系列，提供 12 种视觉风格、8 种版式、3 套配色方案。把内容拆成 1–10 张卡通风格图片卡片，针对社交平台互动做过优化。用户提到「小红书图片」「小红书种草」「小绿书」「微信图文」「微信贴图」「image cards」「图片卡片」「baoyu-xhs-images」，或想做一个社交平台信息图系列时使用。
version: 2.0.1
metadata:
  openclaw:
    homepage: https://github.com/JimLiu/baoyu-skills#baoyu-xhs-images
---

# 图文卡片系列生成器

把复杂内容拆成一组抓眼的图片卡片，提供多种风格可选。

## 用户输入工具

本技能需要向用户提问时，按以下优先级选工具：

1. **优先用当前运行环境自带的用户输入工具** —— 例如 `AskUserQuestion`、`request_user_input`、`clarify`、`ask_user` 或等价工具。
2. **兜底**：没有这类工具时，输出带编号的纯文本问题，请用户回复每个问题对应的编号/答案。
3. **批量**：工具支持一次问多个问题时，把所有相关问题合并成一次调用；只支持单题就按优先级逐个问。

下文出现的 `AskUserQuestion` 只是示例，请替换成当前环境里的等价工具。

## 图片生成工具

需要渲染图片时，按以下顺序确定后端：

1. **本次请求指定** —— 用户在当前消息里点名了某个后端，就用它。
2. **已保存的偏好** —— `EXTEND.md` 里 `preferred_image_backend` 指向的后端当前可用，就用它。
3. **自动选择**（偏好为 `auto`、未设置，或指定的后端不可用时）：
   - **Codex（`imagegen`）** —— 先查一下当前可用的技能/工具清单。如果清单里有名为 `imagegen` 的技能，说明你在 Codex 里，**必须**用它：通过 `Skill` 工具调用，`skill: "imagegen"`，把已保存的提示词文件内容传进去（输出路径和画幅按 Codex `imagegen` 自己的参数传）。Codex 的 `imagegen` 是那个环境官方的位图后端，优先级高于任何非原生技能（比如 `baoyu-image-gen`），除非用户明确指定了别的 `preferred_image_backend`。
   - **通过 `codex exec` 调 Codex（`codex-imagegen`）** —— 当前环境没有原生 `imagegen` 技能，但 `PATH` 上有 `codex` 命令行且 `codex login` 已生效时，走 `baoyu-image-gen --provider codex-cli`（首选）；如果 `baoyu-image-gen` 也没有，就直接调自带的包装脚本。细节、参数和运行时探测流程见 [references/codex-imagegen.md](references/codex-imagegen.md) —— 只有走到这个分支时才加载该文件。
   - **Cursor（`GenerateImage`）** —— 当前环境提供原生 `GenerateImage` 工具，说明你在 Cursor 里，优先级同理高于任何非原生技能。两个硬性注意点：(a) 它没有画幅参数——要在传给 `description` 的提示词文本里明确写出目标画幅/尺寸；(b) 它不接受输出目录——文件会存到工具自己的位置，生成后要复制/移动到技能预期的输出路径（例如 `outputs/.../NN-xxx.png`）。参考图放在 `reference_image_paths` 里。
   - **其他运行时自带工具** —— 环境提供了别的原生图片工具（比如 Hermes 的 `image_generate`），照同样方式用。
   - 否则，如果只装了一个非原生后端（比如 `baoyu-image-gen`），就用它。
   - 否则（装了多个非原生后端，又没有原生工具），问用户一次——可以和开头的其他问题合并。
4. **一个都没有**，就告诉用户并问怎么处理。

**⛔ 绝不用 SVG、HTML、canvas 或其他代码渲染替代位图生成。** Codex `imagegen` 自己的描述写的是「当输出应当是位图素材而不是仓库原生的代码或矢量时」使用。如果第 3 步找不到可用的位图后端，就落到第 4 步去问用户——**不要**默默改用 SVG、写内联 `<svg>` 标记，或用 HTML/CSS 画一个替代品。哪怕内容看起来像「图表」，也适用此规则：调用这条规则的技能已经判定它需要的是位图。

**⛔ 绝不用涂抹的方式修复已生成图片里的文字。** 不要用 ImageMagick、Pillow、Canvas、SVG、HTML/CSS、OCR 脚本或任何程序化叠加，去遮盖、改写、擦除、描边或替换已生成卡片里的标题、正文、标签等任何文字。文字错了或看不清，就改好提示词重新生成、换成卡片文字更少的版式，或者问用户保留哪个不完美的版本。

把 `preferred_image_backend` 设成 `ask`，则每次运行都强制走第 3 步的询问，不管有没有可用后端。用户改后端的方式见下文「修改偏好」一节。

**提示词文件是硬性要求**：调用任何后端之前，先把每张图完整、最终的提示词写成独立文件放在 `prompts/` 下（命名：`NN-{type}-[slug].md`）。这个文件是可复现记录，也是换后端时不用重写提示词的依据。

上面出现的工具名（`imagegen`、`GenerateImage`、`image_generate`、`baoyu-image-gen`）都只是示例——按同一条规则替换成本地等价工具。

## 批量生成策略

当前这批图的每个提示词文件都保存并核对完毕后，默认批量生成。

优先级：

1. 选定的后端有原生批量/多任务接口，就用原生接口。每个任务都保留自己的提示词文件、输出路径、画幅、session ID 和直连参考图。
2. 没有原生批量接口，但运行环境支持并行工具调用，就一次并发最多 `generation_batch_size` 张图，默认 `4`。用户在当前消息里明确要求（比如 `--batch-size 4` 或「并行 4 张一起生成」）优先于 EXTEND.md。
3. 原生批量和并行调用都不支持，就顺序生成。

规则：

- 遵守「第 1 张作锚」的链路：先生成第 1 张，再用它作为参考批量生成第 2 张及以后。
- 这一批要用的提示词文件没全部落盘之前，不要开始生成。
- 失败的条目重试一次，不要连带把成功的重跑。
- 不要只为并行渲染就派子 agent。子 agent 只用于分别迭代提示词或做创意探索。

## 确认策略

默认行为：**生成前先确认**。

- 明确调用技能、给了文件路径、命中信号/预设、EXTEND.md 默认值——这些**都只是推荐输入**，都不构成跳过确认的授权。
- 用户没完成第 2 步之前，**不要**开始第 3 步。
- 只有当前请求明确说不用确认时才跳过，比如 `--yes`、「直接生成」「不用确认」「跳过确认」「按默认出图」或同义说法。
- 如果明确跳过了确认，就在生成前的那次用户可见更新里，说明你采用的策略/风格/版式/配色/张数/后端。

## 语言

提问、进度、报错和完成总结都用用户的语言。技术性标记（风格名、文件路径、代码）保留英文。

## 选项

| 选项 | 说明 |
|--------|-------------|
| `--style <name>` | 视觉风格（见下方「风格」） |
| `--layout <name>` | 信息版式（见下方「版式」） |
| `--palette <name>` | 覆盖配色：macaron / warm / neon |
| `--preset <name>` | 风格 + 版式（可含配色）的快捷组合（见「预设」；各预设的提示词片段在 `references/style-presets.md`） |
| `--ref <files...>` | 作为整个系列锚点的参考图，只作用在第 1 张上 |
| `--batch-size <n>` | 本次运行的临时批量大小。默认取 EXTEND.md 的 `generation_batch_size`，否则为 4。限制在 1–8。 |
| `--yes` | 非交互：跳过所有确认，用 EXTEND.md 或内置默认值，自动确认推荐方案（路径 A） |

## 三个维度

三个独立旋钮可自由组合：

| 维度 | 控制什么 | 可选项 |
|-----------|----------|---------|
| **风格 Style** | 视觉审美（线条、装饰、渲染方式） | 12 种（见下方「风格」） |
| **版式 Layout** | 信息结构（密度、排布） | 8 种（见下方「版式」） |
| **配色 Palette**（可选） | 覆盖配色，替换风格自带颜色 | macaron / warm / neon（见下方「配色」） |

示例：`--style notion --layout dense` 出一张有书卷气的知识卡；再加 `--palette macaron` 只把颜色调柔和，notion 的渲染规则不变。`--preset` 是「风格 + 版式（+ 配色）」的简写。

**配色行为**：不传 `--palette` → 用风格自带颜色；传了 `--palette <name>` → 只覆盖颜色，渲染规则不变。部分风格声明了 `default_palette`（例如 sketch-notes 默认 macaron）。

## 风格（12 种）

| 风格 | 说明 |
|-------|-------------|
| `cute`（默认） | 甜美、可爱、少女感 |
| `fresh` | 干净、清爽、自然 |
| `warm` | 温暖、亲和、易接近 |
| `bold` | 强冲击、抓注意力 |
| `minimal` | 极简、高级 |
| `retro` | 复古、怀旧、有点潮 |
| `pop` | 鲜艳、有活力、抢眼 |
| `notion` | 极简手绘线稿、有书卷气 |
| `chalkboard` | 黑板上彩色粉笔字、教学感 |
| `study-notes` | 写实手写照片风，蓝笔 + 红批注 + 黄荧光笔 |
| `screen-print` | 强海报感，半调纹理、有限色、象征性叙事 |
| `sketch-notes` | 手绘教学信息图，暖奶油底 + 马卡龙粉彩，线条带手抖感 |

各风格的详细规范：`references/presets/<style>.md`。

## 版式（8 种）

| 版式 | 说明 |
|--------|-------------|
| `sparse`（默认） | 1–2 个信息点，冲击力最大 |
| `balanced` | 3–4 个信息点，标准版式 |
| `dense` | 5–8 个信息点，知识卡风格 |
| `list` | 列举/排行（4–7 项） |
| `comparison` | 左右对比 |
| `flow` | 流程/时间线（3–6 步） |
| `mindmap` | 中心放射（4–8 个分支） |
| `quadrant` | 四象限/环形分区 |

版式规范：`references/elements/canvas.md`。

## 配色（可选覆盖）

只替换风格的颜色，渲染规则（线条处理、纹理）保持不变。

| 配色 | 背景 | 分区色 | 强调色 | 感觉 |
|---------|------------|-------------|--------|------|
| `macaron` | 暖奶油 #F5F0E8 | 蓝 #A8D8EA、薰衣草 #D5C6E0、薄荷 #B5E5CF、蜜桃 #F8D5C4 | 珊瑚 #E8655A | 柔和、教学感 |
| `warm` | 柔蜜桃 #FFECD2 | 橙 #ED8936、赭 #C05621、金 #F6AD55、玫瑰 #D4A09A | 赭红 #A0522D | 大地色、温暖 |
| `neon` | 深紫 #1A1025 | 青 #00F5FF、洋红 #FF00FF、绿 #39FF14、粉 #FF6EC7 | 黄 #FFFF00 | 高能量、未来感 |

配色规范：`references/palettes/<palette>.md`。

## 预设（风格 + 版式简写）

按场景分组的快捷组合。用 `--preset <name>`，或在第 2 步里推荐。

**知识与学习**：

| 预设 | 风格 | 版式 | 适合 |
|--------|-------|--------|----------|
| `knowledge-card` | notion | dense | 干货知识卡、概念科普 |
| `checklist` | notion | list | 清单、排行榜 |
| `concept-map` | notion | mindmap | 概念图、知识脉络 |
| `swot` | notion | quadrant | SWOT 分析、四象限 |
| `tutorial` | chalkboard | flow | 教程步骤、操作流程 |
| `classroom` | chalkboard | balanced | 课堂笔记、知识讲解 |
| `study-guide` | study-notes | dense | 学习笔记、考试重点 |
| `hand-drawn-edu` | sketch-notes | flow | 手绘教程、流程图解 |
| `sketch-card` | sketch-notes | dense | 手绘知识卡 |
| `sketch-summary` | sketch-notes | balanced | 手绘总结、图文笔记 |

**生活与分享**：

| 预设 | 风格 | 版式 | 适合 |
|--------|-------|--------|----------|
| `cute-share` | cute | balanced | 少女风分享、日常种草 |
| `girly` | cute | sparse | 甜美封面、氛围感 |
| `cozy-story` | warm | balanced | 生活故事、情感分享 |
| `product-review` | fresh | comparison | 产品对比、测评 |
| `nature-flow` | fresh | flow | 健康流程、自然主题 |

**冲击与观点**：

| 预设 | 风格 | 版式 | 适合 |
|--------|-------|--------|----------|
| `warning` | bold | list | 避坑指南、重要提醒 |
| `versus` | bold | comparison | 正反对比 |
| `clean-quote` | minimal | sparse | 金句、极简封面 |
| `pro-summary` | minimal | balanced | 专业总结、商务内容 |

**潮流与娱乐**：

| 预设 | 风格 | 版式 | 适合 |
|--------|-------|--------|----------|
| `retro-ranking` | retro | list | 复古排行、经典盘点 |
| `throwback` | retro | balanced | 怀旧分享 |
| `pop-facts` | pop | list | 趣味冷知识 |
| `hype` | pop | sparse | 炸裂封面、惊叹分享 |

**海报与评论**：

| 预设 | 风格 | 版式 | 适合 |
|--------|-------|--------|----------|
| `poster` | screen-print | sparse | 海报风封面、影评书评 |
| `editorial` | screen-print | balanced | 观点文章、文化评论 |
| `cinematic` | screen-print | comparison | 电影对比、戏剧张力 |

完整的提示词片段定义：`references/style-presets.md`。

## 自动匹配

把内容信号对到最合适的组合。第一个命中关键词的就选它；全都没命中就用 `cute-share`。

| 原文里的信号 | 风格 | 版式 | 推荐预设 |
|-------------------|-------|--------|--------------------|
| 美妆、穿搭、可爱、少女、粉 | `cute` | sparse/balanced | `cute-share`、`girly` |
| 健康、自然、清爽、有机 | `fresh` | balanced/flow | `product-review`、`nature-flow` |
| 生活、故事、情感、温暖 | `warm` | balanced | `cozy-story` |
| 警告、重要、必看、关键 | `bold` | list/comparison | `warning`、`versus` |
| 专业、商务、高级 | `minimal` | sparse/balanced | `clean-quote`、`pro-summary` |
| 经典、复古、传统 | `retro` | balanced | `throwback`、`retro-ranking` |
| 有趣、好玩、惊艳、amazing | `pop` | sparse/list | `hype`、`pop-facts` |
| 知识、概念、效率、SaaS | `notion` | dense/list | `knowledge-card`、`checklist` |
| 教育、教程、学习、课堂 | `chalkboard` | balanced/dense | `tutorial`、`classroom` |
| 笔记、手写、复习、写实 | `study-notes` | dense/list/mindmap | `study-guide` |
| 电影、海报、观点、评论、影视感 | `screen-print` | sparse/comparison | `poster`、`editorial`、`cinematic` |
| 手绘、信息图、工作流、图解 | `sketch-notes` | flow/balanced/dense | `hand-drawn-edu`、`sketch-card`、`sketch-summary` |

## 风格 × 版式搭配矩阵

兼容度评分（✓✓ 强烈推荐，✓ 可用，✗ 尽量别）。用户选了非默认组合时，用它来判断要不要提示不太搭。

|              | sparse | balanced | dense | list | comparison | flow | mindmap | quadrant |
|--------------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| cute         | ✓✓ | ✓✓ | ✓  | ✓✓ | ✓  | ✓  | ✓  | ✓  |
| fresh        | ✓✓ | ✓✓ | ✓  | ✓  | ✓  | ✓✓ | ✓  | ✓  |
| warm         | ✓✓ | ✓✓ | ✓  | ✓  | ✓✓ | ✓  | ✓  | ✓  |
| bold         | ✓✓ | ✓  | ✓  | ✓✓ | ✓✓ | ✓  | ✓  | ✓✓ |
| minimal      | ✓✓ | ✓✓ | ✓✓ | ✓  | ✓  | ✓  | ✓  | ✓  |
| retro        | ✓✓ | ✓✓ | ✓  | ✓✓ | ✓  | ✓  | ✓  | ✓  |
| pop          | ✓✓ | ✓✓ | ✓  | ✓✓ | ✓✓ | ✓  | ✓  | ✓  |
| notion       | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ |
| chalkboard   | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓  | ✓✓ | ✓✓ | ✓  |
| study-notes  | ✗  | ✓  | ✓✓ | ✓✓ | ✓  | ✓  | ✓✓ | ✓  |
| screen-print | ✓✓ | ✓✓ | ✗  | ✓  | ✓✓ | ✓  | ✗  | ✓✓ |
| sketch-notes | ✓  | ✓✓ | ✓✓ | ✓✓ | ✓  | ✓✓ | ✓✓ | ✓  |

## 大纲策略

三种不同思路，各自产出结构不同的大纲。工作流会推荐一种；路径 C 会三种都生成让用户挑。

| 策略 | 思路 | 适合 | 结构 |
|----------|---------|----------|-----------|
| **A —— 故事驱动** | 以个人经历为线索，先讲情绪共鸣 | 测评、个人分享、改变历程 | 钩子 → 问题 → 发现 → 体验 → 结论 |
| **B —— 信息密集** | 价值优先，高效给信息 | 教程、对比、清单 | 核心结论 → 信息卡 → 优缺点 → 推荐 |
| **C —— 视觉优先** | 以视觉冲击为核心，文字最少 | 高颜值产品、生活方式、氛围内容 | 主视觉 → 细节图 → 生活场景 → CTA |

## 参考图

用户提供的参考图和内部的「第 1 张作锚」链路（第 3 步）是**两回事**——它们是叠加在链路之上的。

**接收**：通过 `--ref <files...>` 或对话里贴出的路径。
- 给了文件路径 → 复制到 `refs/NN-ref-{slug}.{ext}`
- 只贴了图没给路径 → 索要路径，或把风格特征抽成文字作为兜底

**用法模式**（每张参考图各自设定）：

| 用法 | 效果 |
|-------|--------|
| `direct` | 直接把文件传给后端（通常只放在第 1 张上，让锚点沿着链路往后传） |
| `style` | 抽出风格特征，追加到每张卡片的提示词正文里 |
| `palette` | 抽出十六进制色值，追加到每张卡片的提示词正文里 |

在每张受影响卡片的提示词头部记录参考图：

```yaml
references:
  - ref_id: 01
    filename: 01-ref-brand.png
    usage: direct
```

生成时：先确认文件存在。第 1 张用 `usage: direct` 且后端接受参考图 → 通过后端参考图参数传入（它就成了链路锚点）。第 2 张及以后按第 3 步继续把第 1 张当 `--ref`——**不要**再把用户参考图叠上去（避免信号冲突）。`style`/`palette` 则把抽出的特征嵌进每条提示词。

## 文件结构

```
image-cards/{topic-slug}/
├── source-{slug}.{ext}
├── analysis.md
├── outline-strategy-{a,b,c}.md    # 仅路径 C
├── outline.md
├── prompts/NN-{type}-{slug}.md
├── NN-{type}-{slug}.png
└── refs/                          # 仅在使用 --ref 时
```

**Slug**：2–4 个词，kebab-case。「AI 工具推荐」→ `ai-tools-recommend`。撞名时追加 `-YYYYMMDD-HHMMSS`。

**备份规则**（全程适用）：覆盖任何文件之前——源文件、大纲、提示词、图片——先把已有的重命名为 `<name>-backup-YYYYMMDD-HHMMSS.<ext>`。这是为了保护用户的改动。

## 工作流

```
- [ ] 第 0 步：加载 EXTEND.md ⛔ 阻塞项（仅交互模式）
- [ ] 第 1 步：分析内容 → analysis.md
- [ ] 第 2 步：智能确认 ⚠️ 必做（路径 A / B / C）
- [ ] 第 3 步：生成图片
- [ ] 第 4 步：完成报告
```

### 第 0 步：加载 EXTEND.md ⛔ 阻塞项

按顺序检查以下路径，命中第一个就用它：

| 路径 | 作用域 |
|------|-------|
| `.baoyu-skills/baoyu-xhs-images/EXTEND.md` | 项目级 |
| `${XDG_CONFIG_HOME:-$HOME/.config}/baoyu-skills/baoyu-xhs-images/EXTEND.md` | XDG |
| `$HOME/.baoyu-skills/baoyu-xhs-images/EXTEND.md` | 用户主目录 |

- **找到** → 读取、解析、打印摘要（风格/版式/水印/语言），继续。
- **没找到 + 交互模式** → 先跑首次配置（见 `references/config/first-time-setup.md`）并保存，再干别的。偏好没建立起来之前，不要分析内容、不要问风格问题——这样首次运行的行为才是可预期的。
- **没找到 + `--yes`** → 跳过配置，用内置默认值（无水印、风格/版式自动选、语言跟内容走）。不提问，也不创建 EXTEND.md。

**EXTEND.md 的键**：水印、偏好风格/版式、自定义风格定义、语言偏好、偏好图片后端、生成批量大小。结构见 `references/config/preferences-schema.md`。

### 第 1 步：分析内容 → `analysis.md`

1. 保存源内容（`source.md` 已存在时按备份规则处理）。
2. 按 `references/workflows/analysis-framework.md` 做深度分析：内容类型、钩子潜力、受众、互动信号、视觉机会点、滑动节奏。
3. 判断原文语言，给出推荐图片张数（2–10）。
4. 用上方「自动匹配」表推荐策略 + 风格 + 版式 + 配色。
5. 全部写进 `analysis.md`。

### 第 2 步：智能确认 ⚠️ 必做

**硬性关卡**：按[确认策略](#确认策略)，这一步是强制的——用户在确认之前，第 3 步不能开始（除非当前请求用 `--yes` 或同义说法明确跳过）。

目标：把自动推荐的方案摆出来，让用户确认或调整。`--yes` 时整步跳过，直接用分析和命令行覆盖项走路径 A。

**提问前先展示摘要**：

```
📋 内容分析
  主题：[topic] | 类型：[content_type]
  要点：[key points]
  受众：[audience]

🎨 推荐方案（自动匹配）
  策略：[A/B/C] [name]（[reason]）
  风格：[style] · 布局：[layout] · 配色：[palette or 默认] · 预设：[preset]
  图片：[N]张（封面+[N-2]内容+结尾）
  元素：[background] / [decorations] / [emphasis]
```

然后问一个问题——三条路。选项文案原文见 `references/confirmation.md`。

**路径 A —— 快速确认**（信任自动推荐）：用推荐的策略 + 风格生成单份大纲 → 存到 `outline.md` → 第 3 步。

**路径 B —— 自定义**：问五个问题（策略/风格、版式、配色、张数、补充说明），推荐值预填——留空即沿用推荐。按用户选择生成单份大纲 → `outline.md` → 第 3 步。见 `references/confirmation.md`。

**路径 C —— 详细模式**：两次确认。

- *第 2a 步 —— 内容理解*：问卖点（可多选）、受众、风格偏好（真实/专业/好看/自动）、可选的背景补充。更新 `analysis.md`。
- *第 2b 步 —— 三份大纲变体*：生成 `outline-strategy-a.md`、`outline-strategy-b.md`、`outline-strategy-c.md`。每份的**结构必须不同，推荐风格也必须不同**——在头部写上 `style_reason`。页数参考：A 约 4–6，B 约 3–5，C 约 3–4。模板：`references/workflows/outline-template.md`；头部示例见 `references/confirmation.md`。
- *第 2c 步 —— 选稿*：问三个问题（大纲选 A/B/C/合并、风格、视觉元素）。把选中或合并后的大纲存到 `outline.md` → 第 3 步。

### 第 3 步：生成图片

拿到确认后的大纲 + 风格 + 版式 + 配色：

**视觉一致性——第 1 张作锚链路**：人物/吉祥物/配色渲染在多次调用之间会漂移，除非你锚住它们。先生成第 1 张（封面）且**不带** `--ref`，然后把它作为 `--ref` 传给后面每一张。这是本技能最关键的一致性技巧——哪怕后端也支持 session ID，也别省这一步。

生成流程：

1. 把每张图的完整提示词写进 `prompts/NN-{type}-{slug}.md`，用用户偏好的语言（按备份规则处理），然后确认所有要用的提示词文件都在。
2. 先生成**第 1 张**，不带 `--ref`；PNG 文件按备份规则处理。这一步建立锚点。
3. 为**第 2 张及以后**建任务清单，用第 1 张作 `--ref <path-to-image-01.png>`。
4. 按 `## 批量生成策略` 分批派发第 2 张及以后：优先后端原生批量，其次运行时并行调用，最后才顺序执行。
5. 每完成一张就报一次进度。失败时只用同一份已保存的提示词重试失败的那一项一次。

**水印**（EXTEND.md 里开启时）：在生成提示词后追加：

```
Include a subtle watermark "[content]" positioned at [position].
The watermark should be legible but not distracting.
```

见 `references/config/watermark-guide.md`。

**后端选择**：按开头「图片生成工具」的规则——有什么用什么，装了多个就在生成前问一次。`--yes` 时用 EXTEND.md 的偏好，取不到就用第一个可用后端。调用任何后端之前，提示词文件必须已经存在。

**调用 `codex-imagegen`**：规则解析到 `codex-imagegen` 时，调用契约见 [references/codex-imagegen.md](references/codex-imagegen.md)（首选 `baoyu-image-gen --provider codex-cli` 路径、运行时包装脚本的探测、参数说明、标准输出结构、批量语义——每次调用 n=1，所以多张卡片要逐张调用包装脚本；包装脚本**不**接受 `--sessionId`，因此链路一致性只能靠上面第 3 步的 `--ref`）。

**Session ID**（后端支持 `--sessionId` 时）：所有图统一用 `cards-{topic-slug}-{timestamp}`；配合参考图链路，一致性最好。

### 第 4 步：完成报告

```
Image Card Series Complete!

Topic: [topic]
Mode: [Quick / Custom / Detailed]
Strategy: [A/B/C/Combined]
Style: [name]
Palette: [name or "default"]
Layout: [name or "varies"]
Location: [directory]
Images: N total

✓ analysis.md
✓ outline.md
✓ outline-strategy-a/b/c.md (detailed mode only)

- 01-cover-[slug].png ✓ Cover (sparse)
- 02-content-[slug].png ✓ Content (balanced)
- ...
- NN-ending-[slug].png ✓ Ending (sparse)
```

## 内容拆分原则

| 位置 | 作用 | 常用版式 |
|----------|---------|----------------|
| 封面（第 1 张） | 钩子 + 视觉冲击 | `sparse` |
| 正文（中间） | 每张承载一个核心价值 | `balanced` / `dense` / `list` / `comparison` / `flow` |
| 结尾（最后一张） | CTA / 总结 | `sparse` 或 `balanced` |

风格与版式的兼容矩阵见上方 **风格 × 版式搭配矩阵**。

## 修改图片

| 动作 | 怎么做 |
|--------|-----|
| 改 | **先**更新 `prompts/NN-{type}-{slug}.md`，再用同一个 session ID 重新生成 |
| 加 | 指定插入位置，建提示词，生成，把后面的文件重新编号 `NN+1`，更新大纲 |
| 删 | 删除文件，把后面的重新编号 `NN-1`，更新大纲 |

重新生成前永远先更新提示词文件——它是唯一的真相来源，也让改动可复现。

文字修正策略：

- 卡片上的标题、正文、标签等任何渲染出来的文字，拼错、乱码、难认或视觉上偏弱，都不要用代码去修补位图。
- 为修文字而重新生成时，写新的提示词文件、新的输出路径，把有问题的旧版本保留下来便于对比。
- 后处理只限裁剪、缩放、压缩或格式转换，且不得改动文字和主体构图。

## 参考资料

| 文件 | 内容 |
|------|---------|
| `references/confirmation.md` | 各确认路径的原始提问文案 |
| `references/style-presets.md` | 预设简写的完整定义 |
| `references/presets/<style>.md` | 各风格的元素定义 |
| `references/palettes/<name>.md` | 各配色的色值定义 |
| `references/elements/canvas.md` | 画幅、安全区、栅格排布 |
| `references/elements/image-effects.md` | 抠图、描边、滤镜 |
| `references/elements/typography.md` | 装饰文字、标签、文字方向 |
| `references/elements/decorations.md` | 强调标记、背景、涂鸦、边框 |
| `references/workflows/analysis-framework.md` | 内容分析框架 |
| `references/workflows/outline-template.md` | 带版式指引的大纲模板 |
| `references/workflows/prompt-assembly.md` | 提示词拼装指南 |
| `references/config/preferences-schema.md` | EXTEND.md 结构 |
| `references/config/first-time-setup.md` | 首次配置流程 |
| `references/config/watermark-guide.md` | 水印配置 |

## 说明

- 生成失败先自动重试一次，再报错。
- 涉敏感公众人物时，用风格化的卡通形象替代。
- 智能确认（第 2 步）必做；详细模式再加一次确认（2a + 2c）。

## 修改偏好

EXTEND.md 位于第 0 步列出的第一个命中的路径。三种改法：

- **直接编辑** —— 打开 EXTEND.md 改字段。完整结构：`references/config/preferences-schema.md`。
- **交互式重配** —— 删掉 EXTEND.md（或者说「重新配置 baoyu-xhs-images 的偏好」）。下次运行会重新触发首次配置。
- **常见单行改动**：
  - `preferred_image_backend: auto` —— 默认；运行环境原生工具优先，没有就落到唯一安装的后端，装了多个非原生后端时才问。
  - `preferred_image_backend: codex-imagegen` —— 固定用 Codex 自带的。
  - `preferred_image_backend: baoyu-image-gen` —— 固定用 baoyu-image-gen 技能。
  - `preferred_image_backend: ask` —— 每次运行都确认后端。
  - `generation_batch_size: 4` —— 后端/运行环境支持批量或并行时，默认并发渲染张数。
  - `preferred_style: notion`、`preferred_layout: dense`、`preferred_palette: macaron`、`language: zh`。
  - `watermark.enabled: true` + `watermark.content: "@handle"` —— 加水印。
