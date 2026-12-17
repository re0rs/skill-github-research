# 变更记录：整合 Repo Radar MCP 实现一键部署

**日期**：2026-12-16  
**分支**：main  
**提交范围**：4d795ff → 9cf95e1（7 个 commits）

---

## 变更概要

将 Repo Radar MCP 完整整合到 Skill 中，实现一键部署，并添加多平台支持和强制性执行规范。

## 主要改动

### 1. 整合 Repo Radar MCP（核心）

**新增文件**：
- `mcp/` 目录 - 内置 MCP Server
  - `mcp/repo_radar_mcp/` - 核心代码（server.py, github_client.py, models.py, scoring.py, formatters.py）
  - `mcp/setup.ps1` - Windows 安装脚本
  - `mcp/setup.sh` - macOS/Linux 安装脚本
  - `mcp/mcp.json.example` - Kiro/Cursor MCP 配置模板（Windows）
  - `mcp/mcp-unix.json.example` - MCP 配置模板（Unix）
  - `mcp/.env.example` - 环境变量模板
  - `mcp/pyproject.toml` - Python 项目配置
  - `mcp/requirements.txt` - 依赖列表

**相关 commits**：
- `4d795ff` feat: integrate Repo Radar MCP for one-click deployment
- `037b5fe` fix: simplify MCP config - token is read from .env automatically

### 2. 多平台支持

**新增文件**：
- `AGENT_GUIDE.md` - 给 Cursor/Claude Desktop/Codex 用的 Agent 执行指南

**更新文件**：
- `README.md` - 添加四个平台的配置说明
  - Kiro：`.kiro/settings/mcp.json`
  - Cursor：`.cursor/mcp.json`
  - Claude Desktop：`claude_desktop_config.json`
  - Codex CLI：`codex mcp add` 命令
- `SKILL.md` - 引用 AGENT_GUIDE.md

**相关 commits**：
- `824fa6e` feat: add AGENT_GUIDE.md and multi-platform config
- `9b14dee` docs: add OpenAI Codex CLI MCP configuration
- `2b9cd88` docs: add AGENT_GUIDE.md reference in SKILL.md
- `9cf95e1` docs: add other agents to AGENT_GUIDE reference

### 3. 重写 Steering 为强制规范

**问题背景**：公司内部 Agent 使用 Skill 时不遵守规范，自行判断省略步骤。

**原因分析**：
- 原 steering 使用"建议"、"应该"等软性语言
- 没有检查点和最低输出标准
- Agent 把规范当作可灵活处理的指南

**解决方案**：重写 steering，增加硬性约束：

| 新增内容 | 说明 |
|---------|------|
| ⛔ 强制性要求（MUST） | 5 条必须遵守的规则 |
| ✅ 交付前检查清单 | 7 项逐项核对 |
| 🚫 禁止行为 | 6 条明确禁止的操作 |
| 最低输出标准 | 项目介绍 2-3 段、场景 3-5 个 |

**相关 commits**：
- `d567a32` refactor: rewrite steering from guideline to mandatory spec

---

## 踩坑记录

### 1. MCP 配置中的 Token 传递问题

**问题**：最初 MCP 配置使用 `${env:GITHUB_TOKEN}`，但这要求用户在系统环境变量设置 token，而我们让用户配在 `mcp/.env` 里。

**解决**：Python 代码里已经用 `python-dotenv` 自动读取 `.env`，所以 MCP 配置里不需要传 token。简化配置，移除 env 字段。

### 2. pyproject.toml 跨目录引用

**问题**：`readme = "../README.md"` 在 setuptools 中不允许跨目录引用。

**解决**：移除 readme 字段。

### 3. MCP 2.x API 变更

**问题**：`mcp[cli]>=1.2.0` 安装了 2.x 版本，`FastMCP` 被重命名为 `MCPServer`。

**解决**：锁定版本 `mcp[cli]>=1.2.0,<2.0.0`。

### 4. Agent 不遵守规范

**问题**：公司内部 Agent 自行判断省略搜索、对比、排序步骤，只输出简单清单。

**原因**：steering 语气太软，没有硬性约束。

**解决**：重写 steering，把"指南"变成"强制规范"，明确 MUST/禁止行为/检查清单。

---

## 文件变更清单

### 新增文件（17 个）
```
AGENT_GUIDE.md
mcp/.env.example
mcp/mcp.json.example
mcp/mcp-unix.json.example
mcp/pyproject.toml
mcp/requirements.txt
mcp/server.py
mcp/setup.ps1
mcp/setup.sh
mcp/repo_radar_mcp/__init__.py
mcp/repo_radar_mcp/formatters.py
mcp/repo_radar_mcp/github_client.py
mcp/repo_radar_mcp/models.py
mcp/repo_radar_mcp/scoring.py
mcp/repo_radar_mcp/server.py
```

### 修改文件（4 个）
```
.gitignore          - 添加 mcp/.env, mcp/.venv/, mcp/*.egg-info/
README.md           - 添加一键部署指南和多平台配置说明
SKILL.md            - 添加 AGENT_GUIDE.md 引用
.kiro/steering/github-research.md - 重写为强制规范
```

---

## 部署说明

现在用户只需：

```bash
git clone https://github.com/re0rs/skill-github-research.git
cd skill-github-research/mcp
./setup.ps1  # 或 ./setup.sh
# 编辑 mcp/.env 配置 GITHUB_TOKEN
# 复制 MCP 配置到 IDE
```

支持 Kiro、Cursor、Claude Desktop、Codex CLI 四个平台。

---

## 后续建议

1. 在公司内部 Agent 上测试新的强制规范是否生效
2. 如果仍有问题，考虑添加 hook 进行输出校验
3. 考虑添加示例报告供 Agent 参考
