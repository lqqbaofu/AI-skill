---
name: baoyu-cover-image
description: 生成文章封面图，五维定制（类型、配色、渲染、文字、情绪），组合 11 套配色与 7 种渲染风格。支持电影宽幅（2.35:1）、横版（16:9）和方图（1:1）。用户说「生成封面图」「做张文章封面」「配个题图」时使用。
version: 1.117.5
metadata:
  openclaw:
    homepage: https://github.com/JimLiu/baoyu-skills#baoyu-cover-image
---

# 封面图生成器

为文章生成有质感的封面图，支持五维定制。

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

**⛔ 绝不用涂抹的方式修复已生成图片里的文字。** 不要用 ImageMagick、Pillow、Canvas、SVG、HTML/CSS、OCR 脚本或任何程序化叠加，去遮盖、改写、擦除、描边或替换已生成封面里的标题、副标题文字。文字错了或看不清，就改好提示词重新生成、换成文字更少或无标题的变体，或者问用户保留哪个不完美的版本。

把 `preferred_image_backend` 设成 `ask`，则每次运行都强制走第 3 步的询问，不管有没有可用后端。用户改后端的方式见下文「修改偏好」一节。

**提示词文件是硬性要求**：调用任何后端之前，先把每张图完整、最终的提示词写成独立文件放在 `prompts/` 下（命名：`NN-{type}-[slug].md`）。后端拿到的是这个提示词文件（或其内容）；这个文件是可复现记录，也是换后端时不用重写提示词的依据。

上面出现的工具名（`imagegen`、`GenerateImage`、`image_generate`、`baoyu-image-gen`）都只是示例——按同一条规则替换成本地等价工具。

## 确认策略

默认行为：**生成前先确认**。

- 明确调用技能、给了文件路径、命中关键词/预设、EXTEND.md 默认值，以及任何已写入文档的自动选择——**都只是推荐输入**，都不构成跳过确认的授权。
- 用户确认维度/画幅/语言/后端之前，**不要**开始第 3 步或第 4 步。
- 只有当前请求明确说不用确认时才跳过，比如 `--quick`、「直接生成」「不用确认」「跳过确认」「按默认出图」或同义说法。EXTEND.md 里的 `quick_mode: true` 算作长期明确选择退出——只在你希望每次运行都跳过第 2 步时才设它。
- 如果明确跳过了确认，就在生成前的那次用户可见更新里，说明你采用的维度/画幅/语言/后端。

## 选项

| 选项 | 说明 |
|--------|-------------|
| `--type <name>` | hero、conceptual、typography、metaphor、scene、minimal |
| `--palette <name>` | warm、elegant、cool、dark、earth、vivid、pastel、mono、retro、duotone、macaron |
| `--rendering <name>` | flat-vector、hand-drawn、painterly、digital、pixel、chalk、screen-print |
| `--style <name>` | 预设简写（见 [风格预设](references/style-presets.md)） |
| `--text <level>` | none、title-only、title-subtitle、text-rich |
| `--mood <level>` | subtle、balanced、bold |
| `--font <name>` | clean、handwritten、serif、display |
| `--aspect <ratio>` | 16:9（默认）、2.35:1、4:3、3:2、1:1、3:4 |
| `--lang <code>` | 标题语言（en、zh、ja 等） |
| `--no-title` | 等同于 `--text none` |
| `--quick` | 跳过确认，走自动选择 |
| `--ref <files...>` | 用于风格/构图参考的图片 |

## 五个维度

| 维度 | 取值 | 默认 |
|-----------|--------|---------|
| **类型 Type** | hero、conceptual、typography、metaphor、scene、minimal | 自动 |
| **配色 Palette** | warm、elegant、cool、dark、earth、vivid、pastel、mono、retro、duotone、macaron | 自动 |
| **渲染 Rendering** | flat-vector、hand-drawn、painterly、digital、pixel、chalk、screen-print | 自动 |
| **文字 Text** | none、title-only、title-subtitle、text-rich | title-only |
| **情绪 Mood** | subtle、balanced、bold | balanced |
| **字体 Font** | clean、handwritten、serif、display | clean |

自动选择规则：[references/auto-selection.md](references/auto-selection.md)

## 风格库

**类型**：hero、conceptual、typography、metaphor、scene、minimal
→ 详情：[references/types.md](references/types.md)

**配色**：warm、elegant、cool、dark、earth、vivid、pastel、mono、retro、duotone、macaron
→ 详情：[references/palettes/](references/palettes/)

**渲染**：flat-vector、hand-drawn、painterly、digital、pixel、chalk、screen-print
→ 详情：[references/renderings/](references/renderings/)

**文字层级**：none（纯视觉） | title-only（默认） | title-subtitle | text-rich（带标签）
→ 详情：[references/dimensions/text.md](references/dimensions/text.md)

**情绪层级**：subtle（低对比） | balanced（默认） | bold（高对比）
→ 详情：[references/dimensions/mood.md](references/dimensions/mood.md)

**字体**：clean（无衬线） | handwritten（手写） | serif（衬线） | display（加粗装饰体）
→ 详情：[references/dimensions/font.md](references/dimensions/font.md)

## 文件结构

输出目录由 `default_output_dir` 偏好决定：
- `same-dir`：`{article-dir}/`
- `imgs-subdir`：`{article-dir}/imgs/`
- `independent`（默认）：`cover-image/{topic-slug}/`

```
<output-dir>/
├── source-{slug}.{ext}    # 源文件
├── refs/                  # 参考图（如果提供了）
│   ├── ref-01-{slug}.{ext}
│   └── ref-01-{slug}.md   # 描述文件
├── prompts/cover.md       # 生成提示词
└── cover.png              # 输出图片
```

**Slug**：2–4 个词，kebab-case。撞名时追加 `-YYYYMMDD-HHMMSS`

## 工作流

### 进度清单

```
封面图进度：
- [ ] 第 0 步：检查偏好（EXTEND.md）⛔ 阻塞项
- [ ] 第 1 步：分析内容 + 保存参考图 + 确定输出目录
- [ ] 第 2 步：确认选项（6 个维度）⚠️ 除非 --quick
- [ ] 第 3 步：写提示词
- [ ] 第 4 步：生成图片
- [ ] 第 5 步：完成报告
```

### 流程

```
输入 → [第 0 步：偏好] ─┬─ 找到 → 继续
                        └─ 没找到 → 首次配置 ⛔ 阻塞项 → 保存 EXTEND.md → 继续
        ↓
分析 + 存参考图 → [输出目录] → [确认：6 个维度] → 提示词 → 生成 → 完成
                                              ↓
                                     （--quick 或全部已指定时跳过）
```

### 第 0 步：加载偏好 ⛔ 阻塞项

按优先级检查 EXTEND.md，命中第一个就用：

| 优先级 | 路径 | 作用域 |
|----------|------|-------|
| 1 | `.baoyu-skills/baoyu-cover-image/EXTEND.md` | 项目级 |
| 2 | `${XDG_CONFIG_HOME:-$HOME/.config}/baoyu-skills/baoyu-cover-image/EXTEND.md` | XDG |
| 3 | `$HOME/.baoyu-skills/baoyu-cover-image/EXTEND.md` | 用户主目录 |

| 结果 | 动作 |
|--------|--------|
| 找到 | 加载、显示摘要 → 继续 |
| 没找到 | ⛔ 跑首次配置（[references/config/first-time-setup.md](references/config/first-time-setup.md)）→ 保存 → 继续 |

**关键**：没找到的话，必须在做任何其他步骤或提问之前先完成配置。

### 第 1 步：分析内容

1. **保存参考图**（如果提供了）→ [references/workflow/reference-images.md](references/workflow/reference-images.md)
2. **保存源内容**（如果是贴进来的，存成 `source.md`）
3. **分析内容**：主题、调性、关键词、视觉隐喻
4. **深度分析参考图** ⚠️：抽出具体、可落地的元素（见 reference-images.md）
5. **判断语言**：对比源内容、用户输入、EXTEND.md 偏好
6. **确定输出目录**：按文件结构规则

**⚠️ 参考图里的人物：**

如果参考图里有**人物**、且需要出现在封面上：

- **模型支持 `--ref`**（默认）：把图复制到 `refs/`，生成时通过 `--ref` 传入。不需要描述文件——模型直接看到脸。
- **模型不支持 `--ref`**（即梦、Seedream 3.0）：建 `refs/ref-NN-{slug}.md`，逐个角色描述（发型、眼镜、肤色、穿着）。在提示词正文里以 MUST/REQUIRED 的形式嵌入。

完整决策表见 [reference-images.md](references/workflow/reference-images.md)。

### 第 2 步：确认选项 ⚠️

**硬性关卡**：按[确认策略](#确认策略)，这一步是强制的——用户确认之前，第 3–4 步不能开始（除非当前请求用 `--quick` / `quick_mode: true` / 同义说法明确跳过）。

**必须用 `AskUserQuestion` 工具**把选项做成可交互选择——不要用纯文本表格。一次 `AskUserQuestion` 调用里最多问 4 个问题（类型、配色、渲染、字体 + 设置）。每个问题先给推荐项和理由，再给备选。

完整确认流程与问题格式：[references/workflow/confirm-options.md](references/workflow/confirm-options.md)

| 条件 | 跳过 | 仍然要问 |
|-----------|---------|-------------|
| `--quick` 或 `quick_mode: true` | 6 个维度 | 画幅（除非给了 `--aspect`） |
| 6 个维度 + `--aspect` 都指定了 | 全部 | 无 |

### 第 3 步：写提示词

存到 `prompts/cover.md`。模板：[references/workflow/prompt-template.md](references/workflow/prompt-template.md)

**关键 —— 头部的参考图声明**：
- 文件已存到 `refs/` → 加进头部的 `references` 列表
- 风格是口头描述抽出、没有文件 → 不写 `references`，在正文里描述
- 写之前先校验：`test -f refs/ref-NN-{slug}.{ext}`

**正文里的参考元素**必须写细，以「MUST」/「REQUIRED」开头，并说明融合方式。

### 第 4 步：生成图片

1. **备份已有** `cover.png`（如果要重新生成）
2. **选后端**：按开头 `## 图片生成工具` 的规则——有什么用什么；装了多个就问用户一次。每个会话在生成前做一次这个判断。
3. **把完整最终提示词写进** `prompts/01-cover-[slug].md`（硬性要求），再调用后端。
4. **处理头部里的参考图**：
   - `direct` 用法 → 通过 `--ref` 传入（要用支持参考图的后端）
   - `style`/`palette` → 抽出特征，追加到提示词
5. **生成**：带提示词文件、输出路径、画幅调用选定的后端。
   - **`codex-imagegen`**：调用契约见 [references/codex-imagegen.md](references/codex-imagegen.md)（首选 `baoyu-image-gen --provider codex-cli` 路径、运行时包装脚本探测、参数说明、标准输出结构、批量语义）。
   - **Codex `imagegen`（原生）**或运行环境自带工具 / `baoyu-image-gen` 技能：按上方 `## 图片生成工具` 的规则。
6. 失败时自动重试一次

### 第 5 步：完成报告

```
封面已生成！

主题：[topic]
类型：[type] | 配色：[palette] | 渲染：[rendering]
文字：[text] | 情绪：[mood] | 字体：[font] | 画幅：[ratio]
标题：[title 或「纯视觉」]
语言：[lang] | 水印：[启用/关闭]
参考图：[N 张 或「抽出的风格」 或「无」]
位置：[目录路径]

文件：
✓ source-{slug}.{ext}
✓ prompts/cover.md
✓ cover.png
```

## 修改图片

| 动作 | 步骤 |
|--------|-------|
| **重新生成** | 备份 → **先**更新提示词文件 → 重新生成 |
| **改某个维度** | 备份 → 确认新取值 → 更新提示词 → 重新生成 |

文字修正策略：

- 标题/副标题拼错、乱码、难认或视觉上偏弱，不要用代码去修补位图。
- 为修文字而重新生成时，写新的提示词文件、新的输出路径，把有问题的旧版本保留下来便于对比。
- 后处理只限裁剪、缩放、压缩或格式转换，且不得改动文字和主体构图。

## 构图原则

- **留白**：40–60% 的呼吸空间
- **视觉锚点**：主体居中或偏左
- **人物**：用简化剪影；不要写实真人
- **标题**：用用户或源文里的原标题，绝不自己编

## 修改偏好

EXTEND.md 位于**第 0 步**标注的路径。三种改法：

- **直接编辑** —— 打开 EXTEND.md 改字段。完整结构：[references/config/preferences-schema.md](references/config/preferences-schema.md)。
- **交互式重配** —— 删掉 EXTEND.md（或者说「重新配置 baoyu-cover-image 的偏好」）。下次运行会重新触发首次配置。
- **常见单行改动**：
  - `preferred_image_backend: auto` —— 默认；运行环境原生工具优先，没有就落到唯一安装的后端，装了多个非原生后端时才问。
  - `preferred_image_backend: codex-imagegen` —— 固定用 Codex 自带的。
  - `preferred_image_backend: baoyu-image-gen` —— 固定用 baoyu-image-gen 技能。
  - `preferred_image_backend: ask` —— 每次运行都确认后端。
  - `watermark.enabled: true`、`preferred_type`、`preferred_palette`、`preferred_rendering`、`default_aspect`、`quick_mode: true`、`language` —— 调整自动选择的默认值和确认流程。

## 参考资料

**维度**：[text.md](references/dimensions/text.md) | [mood.md](references/dimensions/mood.md) | [font.md](references/dimensions/font.md)
**配色**：[references/palettes/](references/palettes/)
**渲染**：[references/renderings/](references/renderings/)
**类型**：[references/types.md](references/types.md)
**自动选择**：[references/auto-selection.md](references/auto-selection.md)
**风格预设**：[references/style-presets.md](references/style-presets.md)
**兼容性**：[references/compatibility.md](references/compatibility.md)
**视觉元素**：[references/visual-elements.md](references/visual-elements.md)
**工作流**：[confirm-options.md](references/workflow/confirm-options.md) | [prompt-template.md](references/workflow/prompt-template.md) | [reference-images.md](references/workflow/reference-images.md)
**配置**：[preferences-schema.md](references/config/preferences-schema.md) | [first-time-setup.md](references/config/first-time-setup.md) | [watermark-guide.md](references/config/watermark-guide.md)
