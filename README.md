# skills

Agent Skills 集合。每个技能一个文件夹，含 `SKILL.md` 与按需加载的 `references/`。

## 技能列表

| 技能 | 说明 |
|---|---|
| [design-intelligence](design-intelligence/) | UI/UX 设计、前端实现、交互与设计审查的执行规则（界面设计、组件、导航、无障碍、文案） |

## 安装一个技能

```bash
# Codex / 通用
cp -R <技能文件夹> ~/.agents/skills/

# Claude Code
cp -R <技能文件夹> ~/.claude/skills/
```

## 接入指令文件（可选但推荐）

把对应技能的提示片段追加到项目或用户级指令文件末尾（只追加，不替换已有内容）。design-intelligence 用下面这段（亦见 `design-intelligence/` 内说明）：

```markdown
## UI/UX design workflow

When creating, modifying, implementing, or reviewing a user interface,
use the design-intelligence skill and read its relevant references.
Preserve the project's existing design system and platform conventions.
Apply only the rules relevant to the task.
When rendering and interaction tools are available, verify the actual UI,
fix confirmed issues, and report checks that could not be performed.
If the skill is unavailable, state that explicitly.
```

- Codex 常见指令文件：`AGENTS.md`；Claude Code：`CLAUDE.md`。
- 客户端不支持自动发现 Skill 时，改为显式提示：`Read <path>/SKILL.md and follow it; load only the reference modules relevant to this task.`
- 目录与触发行为随客户端版本而异，安装前请对照所用客户端的最新文档。
