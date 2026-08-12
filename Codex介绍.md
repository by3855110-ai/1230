# Codex 介绍

> 整理时间：2026-08-12
> 本文基于 OpenAI 官方资料整理，帮助你快速了解 Codex 是什么、能做什么，以及如何上手。

## 一、Codex 是什么

**Codex 是 OpenAI 推出的 AI 编程智能体（Coding Agent）**。它不是普通的代码补全或聊天工具，而是一个能够**端到端完成软件开发任务**的智能体：

- 理解代码库结构，定位关键文件
- 制定计划并逐步执行多步骤任务
- 读写文件、运行命令、执行测试、调试修复
- 在版本控制下迭代，可以直接提交代码、创建 Pull Request

Codex 由 OpenAI 前沿编程模型驱动（如针对智能体编码优化的 GPT-5-Codex 等），可以承担从常规 Pull Request 到复杂重构、迁移等各类工程任务，被官方定位为「最擅长在项目上做智能体式软件工程」的工具。

> 小提示：2021 年 OpenAI 曾推出过一个也叫 Codex 的代码生成模型，该模型已于 2023 年 3 月弃用，与现在的 Codex 编程智能体是两回事。

## 二、产品形态

「同一个 Codex，随处可用」。Codex 覆盖了开发者工作的主要场景：

| 形态 | 说明 |
| --- | --- |
| **Codex 桌面应用 / Codex in ChatGPT** | 专注的桌面体验，可并行管理多个 Codex 线程，内置工作树（Worktree）、自动化（Automation）与 Git 功能，适合规划与审查 |
| **IDE 扩展** | 在 VS Code、Cursor 等编辑器中交互式使用，自动携带当前打开文件与选中代码作为上下文 |
| **Codex CLI（命令行）** | 开源、轻量级的终端编码智能体，在本地执行代码、修改文件、迭代开发，也支持 `codex exec` 用于脚本化/流水线场景 |
| **Web / Cloud（云端环境）** | 在云端隔离环境运行任务，可配置环境变量、安装依赖与工具（如 linter、formatter） |
| **GitHub / Slack 集成** | 在 GitHub 上进行 PR 审查、自动修复，在 Slack 中 @Codex 派发任务 |

## 三、核心能力

### 1. 智能体式开发
用自然语言描述需求，得到真实可运行的工程结果：自动写代码、跑测试、修 bug、审查变更，在复杂长任务中保持一致性，并通过更完善的设计、更全面的测试和高信号代码审查提升整体质量。

### 2. 并行工作区（Worktrees）
内置 Git 工作树支持，多个智能体可以在同一个代码库的不同分支/工作区中**并行工作而互不冲突**，把原本数周的工作压缩到数天完成。

### 3. 云端环境（Cloud Environments）
无需本地环境即可在云端沙箱中运行任务；可以自定义依赖与工具（如 linter、formatter）、设置环境变量，适合需要独立、可复现环境的场景。

### 4. 技能（Skills）
通过 Skills 教会 Codex 你团队的规范、工作流和做事方式，让它在不同任务中保持一致地应用，减少人工监督。

### 5. 自动化（Automations）
让 Codex 按照设定好的时间表**在后台自动运行**，例如定期处理 issue 分类、监控告警、CI/CD 等重复性工作。

### 6. 上下文与长任务能力
Codex 会自动收集文件内容、工具输出和任务记录作为上下文；当超出模型上下文窗口时，会自动**压缩（Compaction）**并继续推进复杂任务。还支持 **Goal 模式**（用 `/goal` 设定长期目标，自动判断完成与否）和 **Fast 模式**（加速模型响应、消耗更多配额）。

### 7. 可扩展与集成
支持 **AGENTS.md**（项目级约定）、**MCP**（连接外部数据与工具）、自定义配置 `config.toml`、Hooks 等，灵活接入团队的既有工作流。

### 8. 安全与可控
- **沙箱（Sandbox）**：任务在受控环境中运行，限制对文件系统和网络的访问
- **审批（Approval）**：需要授权时才执行敏感操作，也可选择只读模式
- 团队管理员可配置策略，确保合规使用

## 四、快速上手

1. **安装**：下载 Codex 桌面应用，或通过包管理器安装 Codex CLI（如 `npm i -g @openai/codex`）。
2. **登录**：使用 ChatGPT 账号或 OpenAI 平台账号登录。
3. **打开项目**：在桌面应用或 CLI 中打开你的项目目录（Git 仓库）。
4. **下任务**：用自然语言描述需求，例如「修复这个登录页的 bug 并补上测试」「给这个模块写一份使用文档」。
5. **审查与迭代**：Codex 会展示改动与理由，你可以继续追加消息调整方向，确认后让它提交代码或创建 PR。

## 五、官方资源

- Codex 产品页：https://openai.com/codex/
- 官方文档入口：https://developers.openai.com/codex/
- Codex 手册（Markdown）：https://developers.openai.com/codex/codex-manual.md
- Codex 桌面应用文档：https://developers.openai.com/codex/app
- 云端环境文档：https://developers.openai.com/codex/cloud/environments
- Codex 学习中心：https://learn.chatgpt.com/learn/codex

---

*提示：Codex 的能力与模型迭代很快，本文仅为入门介绍，最新细节请以官方文档为准。*