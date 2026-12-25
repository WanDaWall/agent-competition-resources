# Agent 时代：关于学科竞赛的前、中、后

学科竞赛经验分享资料汇总：高星 Skills、实用工具与模板。星数为 2026 年 12 月 GitHub 仓库 Star 数，安装前请查阅仓库说明并进行安全审查。

## 高星 Skills

### 开发与设计

| 名称 | 星数 | 用途 | 链接 |
|---|---|---|---|
| mattpocock/skills | 约 35.6 万 | TypeScript 工程实践技能集 | https://github.com/mattpocock/skills |
| obra/superpowers | 约 34.3 万 | Agent 工作流与技能框架 | https://github.com/obra/superpowers |
| anthropics/skills | 约 21.1 万 | Anthropic 官方技能库 | https://github.com/anthropics/skills |
| nextlevelbuilder/ui-ux-pro-max-skill | 约 16.9 万 | UI/UX 设计技能 | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill |
| garrytan/gstack | 约 14.5 万 | 全栈开发技能集 | https://github.com/garrytan/gstack |
| addyosmani/agent-skills | 约 12.6 万 | 前端工程技能 | https://github.com/addyosmani/agent-skills |

### 写作、科研与笔记

| 名称 | 星数 | 用途 | 链接 |
|---|---|---|---|
| blader/humanizer | 约 8.3 万 | 去除 AI 写作痕迹 | https://github.com/blader/humanizer |
| ComposioHQ/awesome-claude-skills | 约 8.2 万 | Skills 精选合集 | https://github.com/ComposioHQ/awesome-claude-skills |
| K-Dense-AI/scientific-agent-skills | 约 6.1 万 | 科研分析技能 | https://github.com/K-Dense-AI/scientific-agent-skills |
| obsidianmd/obsidian-skills | 约 5.9 万 | Obsidian 笔记技能 | https://github.com/obsidianmd/obsidian-skills |
| JimLiu/baoyu-skills | 约 2.9 万 | 中文内容创作技能 | https://github.com/JimLiu/baoyu-skills |
| op7418/Humanizer-zh | 约 2.5 万 | 中文去 AI 味 | https://github.com/op7418/Humanizer-zh |

## 实用工具清单

- 选题调研：往年获奖作品库、知网/万方查新、Google Scholar、Semantic Scholar、AI 搜索做竞品调研、GitHub 看 star 与 issue
- 需求与原型：飞书文档/腾讯文档、Mermaid 流程图、Excalidraw 原型、Figma 高保真
- 编程 Agent / IDE：Cursor、Claude Code、Codex CLI、Trae / 通义灵码
- 底层模型（API 接入）：DeepSeek、GLM、Qwen、Claude / Gemini
- 快速原型与部署：v0 / Bolt、Vercel / Cloudflare Pages / Zeabur
- 协作规范：GitHub Projects 看板、Conventional Commits、Docker 统一环境、.env.example 管理密钥
- 数据与素材：Kaggle / 天池、iconfont、Unsplash / Pexels、remove.bg、draw.io
- 文档与答辩：Overleaf / LaTeX、Zotero、演示视频备份、答辩结构「问题—方案—演示—数据」
- 复盘沉淀：Obsidian / Notion、DEVLOG 记录踩坑、把流程写成 Skill

## 硬核技巧

1. 团队规则文件：在仓库根目录建 AGENTS.md（或 .cursorrules / CLAUDE.md），写死技术栈版本、目录结构、API 响应格式与禁止修改的目录，所有队员的 Agent 干活前先读。
2. 轻量级 Harness：给 Agent 接 Playwright MCP / Chrome DevTools MCP，改完前端自己打开页面截图检查、抓控制台报错并修复；后端先写 pytest / vitest 测试，跑通才算交付。
3. Mock 兜底：代码加 DEMO_MODE=true 开关，答辩现场断网或 API 限流时一键切本地 Mock 数据。
4. Git 防冲突：每人建 feat/模块名 分支，合并前 git pull --rebase，.env、数据集、模型权重写进 .gitignore。

## PRD 模板（简版）

```markdown
# 项目名
## 问题：谁在什么场景下有什么痛点
## 方案：一句话说明怎么做
## 功能清单：P0 必须有 / P1 锦上添花
## 验收标准：每条功能如何验证完成
## 分工与排期：谁负责什么，何时交付
```

## Prompt 模板（简版）

```text
背景：【项目与技术栈】
目标：【一次只给一个可验收目标】
约束：【不要改动的目录/接口】
验收：【跑通什么测试/页面达到什么效果】
请先复述你的理解与计划，确认后再动手。
```

## 新手落地指南

### Skill 怎么装、在哪用

在项目根目录建 `.cursor/skills/` 或 `.claude/skills/`，把技能文件夹放进去即可生效，3 分钟跑起来。

### Skill 不是越多越好

同时挂载太多 Skill 会导致上下文膨胀、Token 消耗飙升、指令互相打架。按需启用：开发阶段只留 1–2 个工程类，写申报书时再切到写作/去 AI 味类。

### 竞赛必选 ★ 与进阶了解

- ★ 竞赛必选：ui-ux-pro-max-skill（解决前端一眼 AI 味）、anthropics/skills（处理文档和 PPT）、Humanizer-zh（润色申报书）
- 进阶了解：其余高星 Skill 按项目需要再装，TDD、生产级工程、虚拟工程团队评审（gstack）对几周周期的竞赛项目偏重

### 安全审查具体标准

打开 SKILL.md 和里面的脚本扫一眼：凡是要求读取 `.env`、执行陌生 `curl` 外传命令的，一律别用。

### 学生友好：免费与国内直连平替

- GitHub Student Developer Pack：校园邮箱认证，免费 Copilot、JetBrains 全家桶、域名和云额度
- Trae / 通义灵码（替代 Cursor）、Kimi（替代 Perplexity）、即时设计（替代 Figma）

### 容易反噬的两个工具

- Overleaf / LaTeX：仅在允许提交 PDF 时用；强制官方 Word 模板时老实用 Word 样式表，LaTeX 转 Word 公式排版会崩
- remove.bg：免费版只能导出低分辨率小图，大图抠图用本地开源工具或 PS

### 部署与演示

- 零成本上线：Vercel / Cloudflare Pages / EdgeOne Pages（前端静态托管）、Zeabur / 阿里云高校学生机（后端）
- 临时演示：内网穿透 Cloudflare Tunnel / cpolar，把本地服务映射成公网链接给评委
- 录屏备份：OBS Studio（开源无水印）

### AI 编程救命习惯（补充 3 条）

1. 防越聊越傻：一个模块做完、测试通过、git commit 后立刻开新对话（/clear），靠 PRD 和 DEVLOG 传上下文，不靠聊天记录
2. 防乱改崩代码：Plan Mode 先列出改哪几个文件、每处怎么改，确认范围后再写代码
3. 防一眼 AI 味：喂 1–2 张风格参考图，或约束「低饱和配色、无渐变、少用图标」，配合 ui-ux-pro-max-skill

### 最小启动线：必选 vs 进阶

- 大一首战保底 5 件套：飞书文档（写 PRD）+ 任意一个 AI IDE + Git 基础提交 + Kimi / AI 搜索 + OBS 录屏
- 冲刺省赛/国赛进阶组合：GitHub Projects 看板 + Docker 统一环境 + 定制 Skill 沉淀 + LaTeX / Zotero 规范排版
