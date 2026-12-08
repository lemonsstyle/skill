---
name: design-intelligence
description: >
  Guides UI/UX design, frontend implementation, UI refactoring, interaction
  design, and design review for websites, web apps, mobile apps, and desktop
  software. Use for interface design, visual polish, components, navigation,
  responsive layouts, accessibility, and design audits. 界面设计、前端开发、
  设计审查、交互设计、UI 重构、组件与布局、无障碍检查。
---

# design-intelligence

从 Apple 开发者公开演讲字幕中归纳的设计执行规则（原创归纳，非 Apple 背书；无全文字幕；不含外部资料冒充来源）。规则分 MUST / SHOULD / MAY，由本 Skill 定义，不代表原讲者赋予同等强制性。

## 适用 / 不适用

**适用**：UI 设计、前端实现、UI 重构、交互设计、设计审查、组件与布局决策、文案与无障碍检查；网站、Web App、移动端、桌面软件。

**不适用**：纯后端、数据管道、算法优化等无界面任务——不要加载本 Skill 的 references。

## 铁律

1. **先识别既有设计系统**：动手前查找项目中的 tokens、组件库、DESIGN.md、品牌规范；既有系统与用户明确约束 > 本 Skill 的可选风格建议。
2. **平台惯例优先**：目标是 iOS 就按 iOS 惯例，Web 按 Web 惯例；Liquid Glass、SF Symbols 等仅在对应平台且需求适合时启用（scope 字段标明）。
3. **只加载相关模块**：按下方路由表按需读取 references，不整套倾倒。
4. **区分证据等级**：规则标注 direct（字幕明说）/ synthesis（跨段归纳）/ adaptation（跨平台推导）；缺视觉证据的不作为确定规则执行。
5. **不强制统一视觉风格**：渐变、玻璃、卡片、胶囊、大圆角、配色都不是默认要求；品牌与场景说了算。

## 工作流（按任务复杂度裁剪）

1. **理解**：用户是谁、核心任务、平台、约束；有既有项目则先读相关 UI、组件、tokens 与交互约定。
2. **加载**：读 `references/principles.md` + 路由表命中的 1–3 个模块；记下适用的 MUST/SHOULD。
3. **设计**：定信息层级、布局、品牌语言、主要操作、组件、状态、响应式与动效；砍掉无关功能与无意义装饰。
4. **实现**：用项目技术栈，优先复用既有组件与 tokens；落实正常/加载/空/错误/禁用/成功状态。
5. **审查**：有浏览器/设备工具就实际运行查看，查尺寸、一致性、输入方式、状态与交互；修复确认的问题并复查。无工具则做静态审查并明确标记未验证，不假装已渲染。
6. **交付**：说明关键决定、实际修改、已验证项与未验证限制；重大取舍可引用规则 ID（如 `LAY-003`）。小改动走轻量说明，不强制长报告。

## 路由表

| 任务 | 先读 |
|---|---|
| 任何设计任务 | `references/principles.md` |
| 配色、图标、材质、品牌视觉、深浅色 | `references/visual-design.md` |
| 字体、字号层次、Dynamic Type、可读性 | `references/typography.md` |
| 布局、间距、层次、响应式、密度 | `references/layout.md` |
| 按钮/表单/列表/卡片/弹窗等组件决策 | `references/components.md` |
| 导航结构、标签栏、搜索、窗口/多任务 | `references/navigation.md` |
| 反馈、状态、容错、恢复、用户控制、手势 | `references/interaction.md` |
| 动效、转场、过渡、性能感知 | `references/motion.md` |
| 界面文案、命名、微文案、语气 | `references/ux-writing.md` |
| 无障碍、包容性、字体放大、输入方式 | `references/accessibility.md` |
| 平台差异、iOS/macOS/Web 惯例边界 | `references/platforms.md` |
| 审查清单与验收方法 | `references/design-review.md` |
| 来源与证据索引 | `references/source-index.md` |

## 交付前检查

- 主要操作可发现、层级能回答“我在哪/能做什么/能去哪”。
- 关键状态齐全（空、错误、加载、禁用、成功），破坏性操作有反馈与恢复路径。
- 与既有设计系统一致；偏离处有理由。
- 长文本、字体放大、窄屏/宽屏至少静态推演过；能运行则实测。
- 未验证项如实列出（NOT_VERIFIED），不虚构截图或测试。

## 证据限制

- 规则来自中文字幕转写，无时间戳；引用以来源 ID + 行号为准（见 `references/source-index.md`）。
- 字幕高度依赖视频画面；凡文字未描述的视觉细节（具体颜色、间距值、动画曲线截图）一律不臆造。
- 数值（如弹性上限、点值）只在字幕明确给出时使用，并保留其平台与条件。
