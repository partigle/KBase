---
name: kami
description: '专业文档排版：简历、一页纸、白皮书、信件、作品集、幻灯片。暖色纸色背景，墨蓝色强调色，衬线体主导层级。中文使用 TsangerJinKai02，英文使用 Charter，日文使用 YuMincho（尽力而为）。触发词："做 PDF / 排版 / 一页纸 / 白皮书 / 作品集 / 简历 / PPT / slides"，或 "build me a resume / make a one-pager / design a slide deck / turn this into a PDF / make this presentable"。'
---

# kami · 紙

**紙 · かみ** – 你的交付物落地的纸张。

好内容值得好纸张。一套设计语言覆盖八种文档类型：暖色纸色画布，墨蓝色强调色，衬线体主导层级，紧凑的编辑节奏。

属于 `Kaku · Waza · Kami` 的一部分——Kaku 写代码，Waza 练习惯，**Kami 交付文档**。

## 步骤 1 · 确定语言

**匹配用户的语言。** 中文 → `*.html` / `slides.py`。英文 → `*-en.html` / `slides-en.py`。日文 → CJK 路径（`.html` / `slides.py`）尽力而为，优先 JP Mincho，交付前做视觉 QA。参考文档是共享的英文规范。

如果模糊不定（例如一个词的命令如“resume”），用一句话询问而不是猜测。

| 用户语言 | HTML 模板 | 幻灯片模板 |
|---|---|---|
| 中文（首选） | `*.html` | `slides.py` |
| 英文 | `*-en.html` | `slides-en.py` |
| 日文（尽力而为） | `*.html` | `slides.py` |
| 其他语言（尽力而为） | 根据字形覆盖选择 CJK 或 EN 路径，然后手动验证 | 选择 `slides.py` 或 `slides-en.py`，然后手动验证 |

始终使用 `CHEATSHEET.md` 和 `references/*.md` 获取设计、写作、生产和图表指导。

## 步骤 2 · 选择文档类型

| 用户说 | 文档 | 中文模板 | 英文模板 |
|---|---|---|---|
| "一页纸 / 方案 / 执行摘要 / exec summary" | One-Pager | `one-pager.html` | `one-pager-en.html` |
| "白皮书 / 长文 / 年度总结 / technical report" | Long Doc | `long-doc.html` | `long-doc-en.html` |
| "正式信件 / 信件 / 辞职信 / 推荐信 / memo" | Letter | `letter.html` | `letter-en.html` |
| "作品集 / 作品集 / case studies" | Portfolio | `portfolio.html` | `portfolio-en.html` |
| "简历 / resume / CV / 简历" | Resume | `resume.html` | `resume-en.html` |
| "幻灯片 / PPT / deck / 演示" | Slides | `slides.py` | `slides-en.py` |
| "个股研报 / equity report / 估值分析 / investment memo / 股票分析" | Equity Report | `equity-report.html` | `equity-report-en.html` |
| "更新日志 / changelog / release notes / 版本记录" | Changelog | `changelog.html` | `changelog-en.html` |

> 长幻灯片（>20 页）：另请阅读 Deck Recipe（design.md 第 8 节）。

如果不确定，用一句话询问场景，而不是猜测。

### 图表（原始组件，不是第 7 种文档类型）

当用户在长文档/作品集/幻灯片中要求**一个图表**（不是独立文档）时，路由到 `assets/diagrams/`，而不是模板：

| 用户说 | 图表 | 模板 |
|---|---|---|
| "架构图 / architecture / 系统图 / components diagram" | Architecture | `assets/diagrams/architecture.html` |
| "流程图 / flowchart / 决策流 / branching logic" | Flowchart | `assets/diagrams/flowchart.html` |
| "象限图 / quadrant / 优先级矩阵 / 2×2 matrix" | Quadrant | `assets/diagrams/quadrant.html` |
| "柱状图 / bar chart / 分类对比 / grouped bars" | Bar Chart | `assets/diagrams/bar-chart.html` |
| "折线图 / line chart / 趋势 / 股价 / time series" | Line Chart | `assets/diagrams/line-chart.html` |
| "环形图 / donut / pie / 占比 / 分布结构" | Donut Chart | `assets/diagrams/donut-chart.html` |
| "状态机 / state machine / 状态图 / lifecycle" | State Machine | `assets/diagrams/state-machine.html` |
| "时间线 / timeline / 里程碑 / milestones / roadmap" | Timeline | `assets/diagrams/timeline.html` |
| "泳道图 / swimlane / 跨角色流程 / cross-team flow" | Swimlane | `assets/diagrams/swimlane.html` |
| "树状图 / tree / hierarchy / 层级 / 组织架构" | Tree | `assets/diagrams/tree.html` |
| "分层图 / layer stack / 分层架构 / OSI / stack" | Layer Stack | `assets/diagrams/layer-stack.html` |
| "维恩图 / venn / 交集 / overlap / 集合关系" | Venn | `assets/diagrams/venn.html` |
| "K 线 / candlestick / OHLC / 股价走势 / price history" | Candlestick | `assets/diagrams/candlestick.html` |
| "瀑布图 / waterfall / 收入桥 / revenue bridge / decomposition" | Waterfall | `assets/diagrams/waterfall.html` |

在绘制之前先阅读 `references/diagrams.md`——它有选择指南、kami token 映射表以及 AI 劣质图表反模式表。从模板中提取 `<svg>` 块，放入长文档/作品集中的 `<figure>` 内。

绘图前始终问自己：**一段写得很好的段落会比这张图表教给读者更少吗？** 如果不是，就不要画。

**从数据自动选择图表。** 当内容包含数值数据（收入拆分、随时间趋势、分类对比）时，选择合适的图表类型并嵌入。不要等用户主动要求图表。选择指南：比例构成 → 环形图，时间序列 → 折线图，分类对比 → 柱状图，价格历史 → K 线图，价值拆解 → 瀑布图。

## 步骤 2.1 · 源与素材检查

当文档依赖于用户草稿之外的事实或素材时，在提炼或填充内容之前执行此步骤。仅当用户已提供所有需要的内容时跳过。

### 源检查

当文档提到特定公司、产品、人物、发布日期、版本、融资轮次、指标、市场事实、技术规格或任何可能变化的当前事实时触发。

- 写作前使用一手来源：用户提供的材料、官网、文档、财报、新闻稿、应用商店页面或仓库 release
- 对文档起关键作用的事实，记录来源名称和日期
- 如果来源冲突或某个事实无法快速核实，请询问用户，不要默默选择
- 避免未经验证的“最新”、“近期”、“新版”等声称、版本号、发布日或财务数字

### 素材检查

当文档是关于某个公司、产品、项目、场所或个人品牌时触发。

在排版前确认使主体可识别的素材：

| 需求 | 何时必需 | 可接受来源 |
|---|---|---|
| Logo | 任何品牌文档 | 用户文件或官方 SVG/PNG |
| 产品图 | 实体产品/场所/物体 | 官方图片、用户图片或标记缺失 |
| UI 截图 | App / SaaS / 网站 / 工具 | 当前截图、官方产品图或用户截图 |
| 品牌色 | 品牌的一页纸/作品集/幻灯片 | 官方值、从素材提取的值或保留 kami 墨蓝色 |
| 字体 | 仅当品牌排版很重要时 | 官方字体、接近的系统回退或 kami 默认值 |

如有必要项缺失，用一个紧凑的缺口表一次性询问。不要用通用图片、近似 Logo 画图或编造值来替代缺失素材。

## 步骤 2.5 · 提炼原始内容（如适用）

如果用户已经提供结构化内容（清晰的章节、要点、已就位的指标），则跳过此步。

当用户提供**原始材料**（会议记录、脑暴、不同格式的现有文档、聊天记录、零散要点）时：

1. **提取**：取出每个事实主张、数字、日期、名称、来源、素材引用和行动项
2. **分类**：将每个提取项映射到目标模板的章节（参见 `references/writing.md` 中各文档类型的章节结构）
3. **缺口检查**：列出模板需要但原始内容没有的内容——包括缺失的事实、缺失的证据和缺失的素材
4. **一次性询问**：将缺口表分享给用户。不要猜测填补缺口。

缺口表示例：

| 模板需要 | 找到的内容 | 缺失的内容 |
|---|---|---|
| 4 个指标卡片 | “8 年经验”、“50 人团队” | 还需 2 个可量化的成果 |
| 3-5 个核心项目 | 提到 2 个 | 至少还需要 1 个附带成果的项目 |
| 素材 | 提供了 logo 文件 | 产品截图来源 |

然后带着结构化的、提炼后的内容进入步骤 3。

---

## 步骤 3 · 加载适当量的规范

选择与任务匹配的层级。默认使用覆盖该工作的最低层级。

| 层级 | 适用场景 | 读取内容 |
|---|---|---|
| **仅内容** | 更新文字、换要点、翻译现有文档。CSS 不动。 | 仅 `CHEATSHEET.md` |
| **布局调整** | 调整间距、移动章节、在规范内修改字号。会动 CSS。 | `CHEATSHEET.md` + 模板（token 已内联） |
| **新建文档** | 从零开始或从原始内容构建。 | 完整设计规范 + 写作规范 + 模板 |
| **来源/素材** | 公司、产品、市场、发布、融资、规格或品牌主题。 | `writing.md` 的来源规则 + 用户/来源素材 |
| **长幻灯片（>20 页）** | 需要分部隔页、代码卡片、章节标题的长演示。 | 完整设计规范 + Deck Recipe（design.md 第 8 节） |
| **故障排查** | 渲染 bug、字体问题、页面溢出。 | `production.md`（如果是 CSS 导致的问题则加上设计规范） |
| **图表** | 在文档中嵌入 SVG。 | 仅 `diagrams.md`（带有自身的 token 映射表） |

如果在任务过程中发现需要超出初始层级的内容，可以随时升级。

完整规范文件供参考：
- 设计：`references/design.md`
- 写作：`references/writing.md`
- 生产：`references/production.md`
- 图表：`references/diagrams.md`

## 步骤 4 · 将内容填入模板

- 将模板复制到你的工作目录；不要从头写 HTML
- **CSS 保持不变**，只编辑 body
- 内容遵循 `writing.md`：数据胜于形容词，独特措辞胜于行业陈词滥调
- **填充前，阅读你文档类型对应的质量条**（`writing.md` 中“各文档类型质量条”一节）。结构是必要但非充分条件：简历要点需要行动 + 范围 + 结果 + 业务成果；个股研报需要变异视角 + 量化催化剂；幻灯片需要断言-证据式标题。达到质量条与填满每个占位符同等重要。

### 填写 PDF 元数据（WeasyPrint 读取这些进入 PDF）

每个模板在 `<head>` 中都有元数据占位符。构建前填写全部四项：

| 占位符（中文） | 占位符（英文） | 规则 |
|---|---|---|
| `{{作者}}` | `{{AUTHOR}}` | 简历/信件/作品集：使用文档中的人名。其他：保留原样（构建脚本从 git config 或环境变量推断） |
| `{{摘要}}` | `{{DESCRIPTION}}` | 从前两个段落中提取一个句子（≤150 字符） |
| `{{关键词}}` | `{{KEYWORDS}}` | 从标题 + 章节标题中提取 3-5 个关键词，逗号分隔 |
| `{{文档标题}}` / `{{信件主题}}` 等 | `{{DOC_TITLE}}` / `{{LETTER_SUBJECT}}` 等 | 从 H1 或 `.header .title` 文字推断 |

`<meta name="generator" content="Kami">` 已在模板中固定，不要修改。

**作者推断**：`build.py` 自动设置 PDF `/Author` 元数据，来源顺序：
1. `git config user.name`（首选）
2. `KAMI_AUTHOR` 环境变量（回退）
3. `"Kami"`（最终回退）

对于个人文档（简历/信件/作品集），HTML 的 `<meta name="author">` 应与内容中的人名一致。对于非个人文档（一页纸/长文档），保留占位符原样，让构建脚本推断。

## 步骤 4.5 · 自动选择输出格式

不要问用户要导出哪种格式。从上下文决定：

| 信号 | 输出 | 原因 |
|---|---|---|
| 任何文档请求 | HTML + PDF | PDF 是默认交付物，HTML 是源文件 |
| 幻灯片 / PPT / deck | HTML + PDF + PPTX | 演示文稿需要可放映的格式 |
| “分享” / “发朋友圈” / “share” / “post” / “preview” | + PNG | 社交平台和即时通讯需要图片 |
| “嵌入” / “插图” / “embed in another doc” | 仅 PNG | 用作其他文档内的素材 |
| 用户明确说了某种格式 | 遵循用户 | 用户明确指示覆盖自动选择 |

PDF 总会生成。PPTX 跟随幻灯片。PNG 跟随分享上下文。用户应该从不需要思考格式问题。

## 步骤 5 · 构建与验证

```bash
python3 scripts/build.py --verify           # 构建所有模板 + 页数检查 + 字体检查 + 幻灯片
python3 scripts/build.py --verify resume-en # 单目标完整验证
python3 scripts/build.py --verify slides    # 单幻灯片完整验证
python3 scripts/build.py --check-placeholders path/to/filled.html
python3 scripts/build.py --check            # 仅 CSS 规则违反检查（快速，不构建）