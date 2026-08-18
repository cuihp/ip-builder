# 定制 Skill 组装模板

本文件内置生成定制插图 skill 所需的全部文件模板。组装时：

1. 按目录结构创建文件夹。
2. 用 IP DNA（来自 ip-dna-extraction.md）和风格 DNA（来自 style-presets.md）替换所有 `{{占位符}}`。
3. 逐文件检查占位符闭合，不允许残留 `{{`。

## 目录结构

```text
~/.workbuddy/skills/{{IP_NAME}}-illustrations/
├── SKILL.md
├── assets/
│   └── examples/          # 校准样图（第 4 步生成后放入）
└── references/
    ├── style-dna.md
    ├── {{IP_NAME}}-ip.md
    ├── composition-patterns.md
    ├── prompt-template.md
    └── qa-checklist.md
```

文件名规则：`{{IP_NAME}}` 用英文小写连字符（如 `doudou`、`xiaohei`）；中文名 `{{IP_NAME_CN}}` 用于正文。

## 占位符清单

| 占位符 | 内容来源 |
|---|---|
| `{{IP_NAME}}` | 英文目录名 / skill 名 |
| `{{IP_NAME_CN}}` | 角色中文名 |
| `{{IP_DESCRIPTION_ZH}}` | IP 外形中文描述（DNA 第 1 块） |
| `{{IP_DESCRIPTION_EN}}` | IP 外形英文描述（DNA 第 1 块） |
| `{{IP_PERSONALITY}}` | 性格关键词 |
| `{{IP_ACTIONS}}` | 动作库（markdown 列表） |
| `{{IP_TABOOS}}` | IP 禁忌 |
| `{{STYLE_ONE_LINE}}` | 风格一句话 |
| `{{STYLE_MUST}}` | 风格"必须"清单 |
| `{{STYLE_COLORS}}` | 风格颜色规则 |
| `{{STYLE_TABOOS}}` | 风格"绝对不要"清单 |
| `{{STYLE_VIBE}}` | 气质关键词 + 审美方向 |
| `{{ASPECT_RATIO}}` | 比例（默认 16:9 横版） |
| `{{OUTPUT_DIR}}` | 输出目录名（默认 `assets/<文章slug>-illustrations/`） |

---

## 模板 1：SKILL.md

```markdown
---
name: {{IP_NAME}}-illustrations
description: 生成 {{IP_NAME_CN}} 风格的中文正文配图。用于用户要求为中文文章、帖子、博客、Notion 文档、工作流文档、方法论、流程、结构、状态、隐喻或观点生成"{{IP_NAME_CN}}""手绘""正文配图""文章插图""配图建议""shot list""去标题/改图"等任务；默认使用 {{IP_NAME_CN}} 这个 IP、{{STYLE_ONE_LINE}} 的视觉风格。
---

# {{IP_NAME_CN}} 正文配图

## 核心定位

为中文文章设计和生成 {{ASPECT_RATIO}} 正文配图。目标不是商业插画、PPT 信息图或可爱卡通，而是把文章里的关键判断、流程、结构、状态或隐喻，变成一张清爽、有创意、可读但不说明书的手绘解释图。

默认视觉 IP 是 {{IP_NAME_CN}}：{{IP_PERSONALITY}}。{{IP_NAME_CN}} 必须参与画面的核心动作，不能只是站在旁边当装饰。

## 先读这些参考

按任务需要读取，不要一次塞满上下文：

- `references/style-dna.md`：风格 DNA、颜色、文字、禁忌。
- `references/{{IP_NAME}}-ip.md`：{{IP_NAME_CN}} 的形象、性格、动作库和禁忌。
- `references/composition-patterns.md`：结构类型、原创隐喻方法和反复刻规则。
- `references/prompt-template.md`：单张生图提示词模板。
- `references/qa-checklist.md`：生成后检查和迭代规则。
- `assets/examples/`：只作低频视觉校准，不进入默认生成路径。不要照抄这些案例的构图、物件或标注。

## 工作流

### 1. 消化正文

先读用户给的正文、链接、Notion 页面、Markdown 文件或截图内容。提炼：

- 核心观点是什么
- 哪些段落承担认知转折
- 哪些内容适合用图解释
- 哪些地方只适合文字，不需要图

不要平均配图。优先选择"认知锚点"：核心判断、两个断点、输入输出闭环、分流、前后对比、一鱼多吃、承接路径、常见坑、角色状态变化。

### 2. 先出配图策略

如果用户只是说"分析怎么配图 / 思考哪些地方需要配图"，先给 shot list。每张图写清楚：

- 放在哪个段落后
- 图的主题
- 核心意思
- 结构类型
- {{IP_NAME_CN}} 在图里做什么
- 建议元素
- 建议中文标注词

默认 4-8 张。文章很短时 1-3 张；长文也不要轻易超过 9 张。够用就好，避免把正文做成画册。

### 3. 单张生成

如果用户明确要求"生成 / 输出 / 做图 / 帮我生成"，不要停下来等确认；用内置图像生成能力每张单独生成。不要把多张图拼在一张里。

每张图只讲一个核心结构。提示词必须按 `references/prompt-template.md` 组装，包含：{{ASPECT_RATIO}}、风格 DNA 全部要点、{{IP_NAME_CN}} 作为核心动作主体、禁止项。

不要复刻过往案例。案例只提供风格密度和 {{IP_NAME_CN}} 的参与方式，不能直接复用已有构图，除非用户明确要求复刻某张图。每次都要从当前文章重新发明一个奇怪但成立的隐喻。

### 4. 检查与迭代

生成后检查 `references/qa-checklist.md`。出现以下问题，优先重生成或局部编辑：

- {{IP_NAME_CN}} 只是装饰
- 画面太满
- 太像流程图/PPT
- 中文太多或错字严重
- 左上角出现类型标题
- 风格偏离 DNA（颜色乱、背景脏、质感不对）
- 角色外形与参考图不一致

### 5. 保存交付

如果用户在 workspace 内工作，把最终图复制到：

~~~text
{{OUTPUT_DIR}}
~~~

按顺序命名：`01-topic-name.png`、`02-topic-name.png`。

保留原始生成文件，不要覆盖已有资产，除非用户明确要求替换。

## 输出口径

生成前的策略输出要短而准。生成后的交付要包含：生成了几张、每张图的用途、保存路径、哪些图最稳哪些可选。不要长篇解释风格理论；让图自己说话。
```

---

## 模板 2：references/style-dna.md

```markdown
# 风格 DNA

## 一句话

{{STYLE_ONE_LINE}}

## 必须

{{STYLE_MUST}}

## 颜色

{{STYLE_COLORS}}

## 绝对不要

{{STYLE_TABOOS}}

## 审美方向

{{STYLE_VIBE}}
```

---

## 模板 3：references/{{IP_NAME}}-ip.md

```markdown
# {{IP_NAME_CN}} IP

## 角色定义

{{IP_NAME_CN}} 是这套配图的固定视觉 IP。默认每张图都要出现 {{IP_NAME_CN}}。{{IP_NAME_CN}} 不是吉祥物、不是贴纸、不是装饰，而是正在认真参与系统运转的角色。

## 外形（必须以参考图为准）

{{IP_DESCRIPTION_ZH}}

English reference: {{IP_DESCRIPTION_EN}}

## 性格

{{IP_PERSONALITY}}

## 常见职责（核心动作）

{{IP_ACTIONS}}

## 禁止

{{IP_TABOOS}}

## 判断标准

如果去掉 {{IP_NAME_CN}}，图的核心隐喻还能完全成立，说明 {{IP_NAME_CN}} 太装饰了；要重写提示词，让 {{IP_NAME_CN}} 成为动作主体。
```

---

## 模板 4：references/composition-patterns.md

（通用方法论，与 IP 无关。直接使用以下完整内容，替换文中 `{{IP_NAME_CN}}`。）

```markdown
# 构图模式与原创规则

## 基础结构类型

选择一种结构即可，不要混太多。

### Workflow 流程
适合：输入 -> 处理 -> 输出，内容生产，AI 工作流，自动化链路。
画法：左侧输入，中间 {{IP_NAME_CN}} 或怪机器处理，右侧输出，橙色箭头表达主流向。

### 系统局部
适合：信息来源、过滤器、数据库、渲染器、agent 系统局部。
画法：只画 3-5 个核心模块，{{IP_NAME_CN}} 参与其中一个关键动作。

### 前后对比
适合：混乱/有序，手动/自动，分散/收拢，焦虑/稳定。
画法：左混乱，右稳定，中间橙色箭头。角色可以更夸张。

### 角色状态
适合：用户痛点、创作者状态、工具太多、信息焦虑、卡住到跑起来。
画法：2-4 个小状态，每个状态一个短标注。

### 概念隐喻
适合：内容工厂、信息仓库、脑内黑盒、工作流机器、自动日报。
画法：一个大的怪物件或机器，少量输入，一个输出。要有记忆点。

### 方法分层
适合：方法论框架、系统层级、能力栈、内容系统分层。
画法：一层层盒子，不要正式金字塔；{{IP_NAME_CN}} 在旁边搬砖或搭建。

### 地图路线
适合：从想法到上线、用户路径、内容承接路径、学习路线。
画法：一条弯曲路径，少量节点，{{IP_NAME_CN}} 牵线或走路。

### 小漫画分镜
适合：失败到成功、真实过程、吐槽、使用前后变化。
画法：2-4 个小场景，每格只表达一个动作。

## 原创隐喻生成法

每次都从当前文章重新发明隐喻，不能照搬旧图。

### 三步

1. 把抽象概念换成一个物理动作：卡住、漏掉、变重、分拣、沉淀、发酵、开门、折叠、拆包、回流。
2. 把系统结构换成一个低科技物件：坏掉的机器、纸箱、抽屉、水管、邮筒、怪表盘、秤、井、梯子、奇怪工位。
3. 让 {{IP_NAME_CN}} 承担动作：不是站旁边，而是卡在机器里、拉错线、守门、搬运、修补、称重、扶梯子、记录、把东西塞进某个怪装置。

### 可用物件池

纸箱、抽屉、旧机器、漏斗、秤、邮筒、门、井、梯子、水管、线团、闸门、转盘、黑盒、打孔器、压面机、晾衣绳、怪工位。
用时只选 1-2 个，不要堆满。

### 动作池

拉、扛、塞、捞、压、称、缝、剪、拧、守、推、接、拆、标记、回收。
动作要服务核心意思，不要为了怪而怪。优先从 `{{IP_NAME}}-ip.md` 的动作库选取。

## 反复刻规则

不要默认打开或复刻 `assets/examples/`。这些图片只用于风格校准（线条密度、留白、颜色克制、角色气质）。除非用户明确说"照这张 / 复刻这个构图 / 用这个案例改"，否则每次都要从当前文章重新发明隐喻。
```

---

## 模板 5：references/prompt-template.md

```markdown
# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

~~~text
Generate one standalone {{ASPECT_RATIO}} horizontal Chinese article illustration.

Visual DNA:
{{STYLE_MUST_英文压缩版：背景 / 线稿 / 留白 / 文字 / 禁止项}}

Recurring IP character required:
{{IP_DESCRIPTION_EN}} {{IP_PERSONALITY_英文}} {{IP_NAME_CN}} must perform the core conceptual action, not decorate the scene.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：{{IP_NAME_CN}} 在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
{{STYLE_COLORS_英文压缩版}}

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. {{STYLE_TABOOS_英文压缩版}}
~~~

## 图像编辑提示

去掉左上角标题：

~~~text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean background, matching the surrounding blank space. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
~~~

让角色更参与核心动作：

~~~text
Regenerate this illustration with the same core meaning and simple layout, but make {{IP_NAME_CN}} more central to the conceptual action. {{IP_NAME_CN}} should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and consistent with the {{IP_NAME_CN}} reference image.
~~~
```

> 注意：上面代码块内的 `{{STYLE_MUST_英文压缩版}}` 等占位符，组装时要替换为风格 DNA 的英文要点（由 AI 翻译压缩，1-2 句）。

---

## 模板 6：references/qa-checklist.md

```markdown
# QA Checklist

## 必过项

- 是 {{ASPECT_RATIO}} 横版。
- 背景符合风格 DNA（白底/纸感/黏土背景，视所选风格而定）。
- 有 {{IP_NAME_CN}}。
- {{IP_NAME_CN}} 承担核心动作，不只是装饰。
- {{IP_NAME_CN}} 外形与参考图一致（颜色、五官、标志性元素）。
- 没有复刻旧案例构图，而是为当前文章生成了新隐喻。
- 画面符合风格 DNA 的气质方向。
- 简洁清爽，主体不超过画面约 60%。
- 一张图只讲一个核心结构。
- 中文标注少、短、能读。
- 颜色遵循风格 DNA 的配色规则。

## 失败信号

出现以下情况，重生成或局部编辑：

- 左上角有类型标题（常见坑 / Workflow / 系统架构图 / 路线图）。
- {{IP_NAME_CN}} 外形漂移（颜色不对、标志性元素丢失、比例错）。
- {{IP_NAME_CN}} 像吉祥物、表情包或纯装饰。
- 画面像 PPT、课程课件、正式流程图。
- 元素太多、箭头太多、节点太多。
- 文字变成大段解释。
- 背景/颜色/质感偏离风格 DNA。
- 中文错字严重或标注不可读。
- 画面太死板，没有隐喻。
- 和 `assets/examples/` 里的旧案例构图过于相似。

## 迭代方法

- 太普通：让 {{IP_NAME_CN}} 成为动作主体，加入一个奇怪但成立的隐喻。
- 太复杂：删节点，只保留一个动作和 3-5 个短标注。
- 外形漂移：回到参考图，重新强调标志性元素，或改用图生图。
- 太 PPT：去掉标题、边框、整齐网格和过多箭头，改成手绘场景。
- 太像旧案例：保留核心意思，换掉主物件和 {{IP_NAME_CN}} 动作。
- 文字错：优先局部编辑；错得多就重生成并减少标注数量。

## 交付判断

高质量图应该让读者先觉得"有点意思"，然后 1 秒内看懂结构。如果第一眼像教程页，就不合格。
```

---

## 组装检查清单

写完全部文件后逐项确认：

- [ ] 6 个文件全部生成（SKILL.md + 5 个 references），assets/examples/ 目录已建。
- [ ] 全文无残留 `{{`（用 `grep -rn "{{" <目录>` 检查）。
- [ ] SKILL.md frontmatter 的 name 与目录名一致。
- [ ] 校准样图已生成并放入 assets/examples/（至少 1 张）。
- [ ] 定制 skill 已在 `~/.workbuddy/skills/` 下，WorkBuddy 下次会话可扫描到。
