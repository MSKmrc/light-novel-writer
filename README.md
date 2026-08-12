[README.md](https://github.com/user-attachments/files/30977273/README.md)
# Light Novel Writer v1.0 — 日系轻小说全流程创作技能

> 作者：MSK米人才 ｜ 适用于 OpenAI Codex / Claude Code 等支持 `SKILL.md` 标准的工具

一个面向日系轻小说的完整创作工作流技能：**建项目 → 扫榜选材 → 爆款拆文（拆文库）→ 大纲与黄金三章 → 正文写作 → 去 AI 味 → 多视角审稿 → 伏笔与时间线追踪**。同时内置日本与中文轻小说平台的数据借鉴通道（小説家になろう、カクヨム、菠萝包/SF轻小说、哔哩轻小说）。

## 功能特性

- **项目初始化**：一键生成长篇/短篇写作项目结构，内置「追踪」模板（上下文 / 伏笔 / 时间线 / 角色状态），保证连载一致性。
- **扫榜选材**：对接なろう官方 API（榜单/搜索/作品信息）、カクヨム页面抓取、菠萝包/SF轻小说目录页；哔哩轻小说走粘贴模式。内置「抓取通道决策」，根据环境自动选择网页工具 / 脚本 / 粘贴。
- **爆款拆文（拆文库）**：按「拆文报告 / 文风 / 章节 / 角色 / 剧情（节奏 + 情绪模块）/ 设定」结构化落盘，含黄金三章专拆，沉淀可复用模块卡。
- **大纲与写作**：大纲五步法、黄金三章设计、章末钩子 13 式、情绪模块卡；内置轻小说题材套路库（异世界转生、退队流、恶役千金、学园恋爱喜剧等）与文风指导。
- **去 AI 味**：`deslop_check.py` 检测高频抽象词、段落总结句、解释链、情绪直白命名等信号，配合改写策略清单。
- **多视角审稿**：从故事逻辑 / 人物 / 节奏 / 文风 / 商业性五个视角审查，输出 P0/P1/P2 问题报告。
- **协作角色**：内置架构师、人物设计、正文执笔、一致性检查、资料研究、项目检索、章节提取七个角色分工，无子代理环境自动降级为对话内角色扮演。

## 安装

### OpenAI Codex

将 `light-novel-writer` 文件夹复制到技能目录：

```text
~/.codex/skills/light-novel-writer/
```

### Claude Code

复制到：

```text
~/.claude/skills/light-novel-writer/
```

也可直接使用本仓库发布的 zip 包解压后安装。

## 使用示例

```text
Use $light-novel-writer 帮我开一本异世界轻小说，先初始化项目并扫なろう/カクヨム榜单找趋势。
Use $light-novel-writer 帮我拆解这本カクヨム作品，产出拆文库。
Use $light-novel-writer 帮我审一下第一章，并检测 AI 味。
```

## 项目结构

```text
light-novel-writer/
├── SKILL.md                  # 技能入口：路由表 + 工作流 + 通道决策
├── agents/openai.yaml        # Codex UI 元数据
├── references/               # 按需加载的知识库
│   ├── light-novel-craft.md  # 轻小说题材套路库与文风
│   ├── outline-method.md     # 大纲五步法 / 黄金三章 / 钩子 13 式
│   ├── benchmark-workflow.md # 扫榜 → 拆文库 → 应用
│   ├── project-structure.md  # 项目结构 / 追踪规范 / 协作角色
│   ├── deslop.md             # 去 AI 味信号与改写策略
│   ├── review.md             # 多视角审稿清单
│   ├── jp-sites.md           # なろう API 与カクヨム抓取
│   └── cn-sites.md           # 菠萝包 / 哔哩轻小说通道
└── scripts/
    ├── setup_project.py      # 项目初始化
    ├── narou_search.py       # なろう 榜单/搜索（可配代理）
    ├── kakuyomu_fetch.py     # カクヨム 抓取
    ├── analyze_chapter.py    # 章节量化质检
    └── deslop_check.py       # AI 味信号检测
```

## 版权与借鉴边界

本技能只借鉴题材趋势、叙事结构、文风与套路层面，不复制或翻译他人正文；拆文库中的原文备份仅供个人学习，不用于发布。引用标题、简介做分析时注明出处。

# 致谢

工作流方法论（扫榜 → 拆文 → 去 AI 味 → 多视角审稿，以及拆文库与追踪文件结构）受开源项目 oh-story-claudecode（MIT 协议）启发。本技能包的文字、脚本与参考文档均为原创实现。

## 许可

MIT License（见仓库根目录 LICENSE 文件）
