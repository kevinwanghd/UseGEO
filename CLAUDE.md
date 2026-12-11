# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UseGEO is a WordPress-first MVP site for GEO / AI visibility education, assessment, and lead capture. The live runtime is a custom theme, not the prototype-oriented source directories.

## AI Context Entry Point

**Read `DeliverHQ/docs/CONTEXT.md` before making any code changes.** It contains the full organizational memory index, knowledge loading strategy, and reverse-retrieval anchors.

Key context files（治理文档已迁入 `DeliverHQ/`，路径以 `DeliverHQ/docs/` 为准，2026-12-10 修正断链）:

| File | What it constrains |
|------|--------------------|
| `DeliverHQ/docs/CONTEXT.md` | Three-level quality funnel + context loading strategy |
| `DeliverHQ/docs/architecture.md` | System layers, dependencies, high-risk modules |
| `DeliverHQ/docs/interfaces.md` | Form routes, hooks, parameter contracts, security constraints |
| `DeliverHQ/docs/data-model.md` | Post types, meta fields, ER diagram, integrity constraints |
| `DeliverHQ/docs/decisions.md` | Design decisions WHY, implicit knowledge, change log, mistake books |
| `DeliverHQ/docs/rules.md` | Executable constraints + gate levels + maturity + detection methods |
| `DeliverHQ/docs/verification.md` | Verification workflow + SpecGate gate + quality-report output |
| `DeliverHQ/change-requests/CR-TEMPLATE/acceptance-spec.md` | Acceptance spec template (Spec Agent output) |
| `DeliverHQ/change-requests/CR-TEMPLATE/quality-report.md` | Quality report template (Quality Agent output) |

## Source of Truth

- Runtime code: `wordpress/theme/usegeo/`
- `src/` is upstream/prototype space — **not** the runtime source of truth.
- `dist/` contains packaging artifacts — not editable source.

## Development Commands

No repo-local build, lint, or test commands. Useful commands:

- `git status --short` — inspect local changes
- `ls wordpress/theme/usegeo` — inspect the active theme

Validation is manual in a local or staging WordPress site:

- Homepage funnel: Homepage → Scanner → Lead form
- Content funnel: Article page → Sidebar CTA → Homepage scanner → Lead form
- Backend: confirm records in WP admin under UseGEO Leads / Case Submissions

## gstack

Use /browse from gstack for all web browsing. Never use mcp__claude-in-chrome__* tools.

---
<!-- agentgate-governance-begin -->
# Agent 开发规范（GitHub / AgentGate 口径）

> 2026-12-10 重写：原块是 deliverhq GitLab MR 版拷贝，引用的 `governance/scripts/*.py` 在本仓不存在（该目录不存在）。已替换为本仓实际生效的 GitHub + AgentGate 流程。

## 提交前自检（每次必做）

1. **AI 证据**：每次 Edit/Write 一个源码文件后，向 `.governance/ai-evidence.jsonl` **追加**一行 JSON（`ts/tool/model/file/added/removed`），该文件已 gitignore、不入库
2. **风险扫描**：对照 `governance/risk-types.md` 扫自己的 diff；命中模式在代码上方 5 行内加 `risk:*` 注解（type / reason / owner / reviewed 四字段缺一不可，reason ≥ 10 字、禁黑名单词）
3. **测试**：改了运行时主题代码（`wordpress/theme/usegeo/`）须有对应验证（本地/staging WP 手工漏斗验证或可自动化测试），报告写明验证方式
4. **提交**：`AI-Usage` / `Tested` trailer 由 hook 自动写入，不手填

## 合流（GitHub PR）

- remote 为 GitHub：**走 PR，不走 GitLab MR**；不直接推 main，每次变更开分支
- PR 由 `.github/workflows/agentgate.yml`（gate-decision）判定，分支保护要求 gate 通过
- 声明 PR 就绪前必须等 gate 证据齐，**不能仅凭测试通过就声明完成**（AgentGate 元数据门禁）
- PR 描述用中文，含 `## 背景` / `## 变更内容` / `## 自测确认` / `## 风险与回滚`（结构详见 `governance/mr-spec.md`）
- 不可逆改动（认证规则、公共 API、DB schema）先 `orca orchestration gate-create` 挡门，人工确认后 `gate-resolve` 放行

## Orca

派工、Task spec 五项与收工判据见全局记忆 `orca-orchestration-reference.md`；PR 合并后清 worktree：
`orca worktree rm --worktree path:<abs> --delete-branch --json`（默认不用 `--force`），`orca worktree list --json` 复核。

## 规范文件位置

| 文件 | 用途 |
|---|---|
| `governance/risk-types.md` | 风险模式 + 注解格式 |
| `governance/mr-spec.md` | PR/MR 描述规范 |
| `governance.config.yml` | AgentGate enforcement 参数 |
| `.github/workflows/agentgate.yml` | GitHub gate 工作流 |
| `.governance/ai-evidence.jsonl` | AI 证据（gitignore，会话产物） |
| `DeliverHQ/docs/CONTEXT.md` | 开工前必读的项目上下文 |
<!-- agentgate-governance-end -->
