# Meira Skills

史丽梅（Meira）日常工作里最常用的 9 个 AI Skill 和 24 条提示词：做演示、写需求、改文案、出图文、存资料、理思路、转画风。

每个 Skill 是一个文件夹，里面的 `SKILL.md` 写清了它什么时候触发、按什么步骤做、交付前怎么自检，结构统一为：输入 → 流程 → 规则 → 自检 → 交付。可以装进 Claude、Gemini、Codex 等支持 Skill 的 AI，也可以把内容当作提示词交给任何大模型。

## Skill 目录

| Skill | 用途 | 触发示例 | 安装包 |
|---|---|---|---|
| [magazine-deck](skills/magazine-deck/SKILL.md) | 杂志质感的横向翻页网页 PPT | "做一份杂志风 PPT" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/magazine-deck.zip) |
| [web-slides](skills/web-slides/SKILL.md) | 先看三种风格小样再生成网页幻灯片，也能迁移现有 PPT | "做一份路演 PPT" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/web-slides.zip) |
| [prd-writer](skills/prd-writer/SKILL.md) | 把零散需求整理成研发能直接开工的 PRD | "帮我把这些需求写成 PRD" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/prd-writer.zip) |
| [de-ai-tone](skills/de-ai-tone/SKILL.md) | 去掉 AI 腔，改得像真人写的，可模仿个人文风 | "这段去一下 AI 味" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/de-ai-tone.zip) |
| [xhs-cards](skills/xhs-cards/SKILL.md) | 把内容拆成一组小红书图文卡片并配好文案 | "做成小红书图片" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/xhs-cards.zip) |
| [infographic](skills/infographic/SKILL.md) | 把总结、复盘提炼成一眼能看懂的信息图 | "把这份复盘做成信息图" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/infographic.zip) |
| [web-clipper](skills/web-clipper/SKILL.md) | 网页正文提取成干净的 Markdown | "把这篇文章存下来" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/web-clipper.zip) |
| [brainstorm](skills/brainstorm/SKILL.md) | 一问一答把想法聊清楚，发散后收敛成方案 | "帮我头脑风暴一下" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/brainstorm.zip) |
| [rule-checkup](skills/rule-checkup/SKILL.md) | AI 不做、少做或老来问你时，查清限制从哪来，误加的就放下接着做 | "为什么不能帮我？" | [下载](https://github.com/shirleyzhou421-spec/meira-skills/releases/download/packages/rule-checkup.zip) |

## 提示词目录

**文字提示词**（`{{ }}` 里的内容替换成你的信息）

| 提示词 | 用途 |
|---|---|
| [Agent 项目记忆与上下文恢复](prompts/text/agent-memory.md) | 装一次就够：换窗口、重开会话或压缩上下文后，Agent 都能从项目状态文档接着干。 |
| [PRD 评审官](prompts/text/prd-reviewer.md) | 找出会导致返工或上线事故的问题，按严重程度排序。 |
| [Agent 系统提示词骨架](prompts/text/agent-system-prompt.md) | 身份、目标、工具、流程、边界：一个可靠 Agent 的起点。 |
| [评测集构建](prompts/text/eval-set-builder.md) | 从真实样本出发，生成分层、可客观判定的离线评测集。 |
| [用户访谈提纲](prompts/text/user-interview-guide.md) | 只问发生过的事，不问假设；每个问题都对应一个待验证的假设。 |
| [竞品速读](prompts/text/competitor-brief.md) | 只用给定资料，结构化读懂一个竞品，并落到对我们的启发。 |
| [会议纪要 → 行动项](prompts/text/meeting-notes-to-actions.md) | 把转写稿变成结论、决策和有人负责的行动项。 |

**风格转换**（上传照片后直接发送；画幅、标题、署名在「可调项」里改）

[浓色马克笔人物画](prompts/style/bold-marker-portrait.md) · [蜡笔手绘儿童插画](prompts/style/crayon-kids.md) · [巨型字体杂志](prompts/style/editorial-type.md) · [日系游戏立绘](prompts/style/game-key-visual.md) · [钢笔速写照片海报](prompts/style/ink-sketch-poster.md) · [日系复古极简手绘](prompts/style/japanese-retro-line.md) · [包豪斯运动制图](prompts/style/kinetic-blueprint.md) · [稚拙彩铅头像插画](prompts/style/naive-crayon-avatar.md) · [稚拙几何手绘](prompts/style/naive-geometric.md) · [摄影 × 稚趣插画](prompts/style/photo-and-play.md) · [美式波普漫画](prompts/style/pop-art-comic.md) · [玻璃棱镜折射](prompts/style/prism-refraction.md) · [复古几何插画](prompts/style/retro-geometric.md) · [复古 Risograph 插画](prompts/style/retro-risograph.md) · [梦境光谱](prompts/style/spectrum-dream.md) · [极简旅行海报](prompts/style/travel-poster.md) · [潮流杂志拼贴](prompts/style/urban-collage.md)

## 安装和使用

先在上面的目录里点「下载」，得到 zip，再安装到你的 AI。装一次，以后都能用。

**Claude**

1. 打开 [Claude 的 Plugins 页](https://claude.ai/plugins)，点 Add，选 Upload plugin，上传这个 zip。如果侧边栏显示的是 Customize，就进 Customize > Skills，点「+」，选 Create skill，再选 Upload a skill。
2. 新开一个对话，说出触发示例里的话就能用。

上传前，先在 Claude 的 Settings > Capabilities 里打开代码执行（Code execution and file creation）。

**Gemini**：解压 zip，打开 [gemini.google.com](https://gemini.google.com)，进 Customize > Skills，点 Create，再点 Upload，上传里面的 `SKILL.md`。

**Codex**：解压 zip，把文件夹放进 `~/.agents/skills/`。

**Claude Code**：解压 zip，把文件夹放进 `~/.claude/skills/`。

**其他 AI**：打开对应的 `SKILL.md`，把全文粘贴到对话开头，只在这次对话里有效。

**为什么只有一个 `SKILL.md`**：这 9 个 Skill 教的是做事的方法，用文字就能写清，不需要额外的脚本和附件。其中 xhs-cards 导出图片、web-clipper 读取部分网页时，需要 AI 能使用浏览器；做不到时，它们会按 `SKILL.md` 里写的办法处理。

**使用提示词**：打开对应文件，复制顶部信息栏（两条 `---` 之间）以下的正文。

## 更新

这些 Skill 和提示词会随我的实际使用持续打磨。更多作品与提示词见我的个人网站：[史丽梅.com](https://史丽梅.com)

## 许可

[MIT](LICENSE) © 2026 史丽梅 Meira
