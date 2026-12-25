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
