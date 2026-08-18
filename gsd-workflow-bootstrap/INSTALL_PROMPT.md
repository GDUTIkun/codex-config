# 交给目标系统 Codex 的安装 Prompt

请将下面整段内容交给目标系统上的 Codex，并先替换两个路径占位符：

- `<BOOTSTRAP_DIR>`：本迁移包在目标系统上的绝对路径。
- `<TARGET_WORKSPACE>`：要建立 GSD 工作流的项目根目录绝对路径。

---

你现在负责在一个新项目中安装并验证一套可跨系统运行的 GSD 工作流。

## 输入

```text
BOOTSTRAP_DIR=<BOOTSTRAP_DIR>
TARGET_WORKSPACE=<TARGET_WORKSPACE>
```

迁移包来自另一项目，但目标 workspace 是全新的项目。只迁移工作流骨架，不得复制来源项目的业务规划、阶段状态、实验结果或技术决策。

## 总目标

在 `TARGET_WORKSPACE` 中建立以下流水线并实际验证它能启动：

```text
Chat 技术设计
  -> planning_input/design/<Phase>--design.md
  -> Codex Grounding（CBM 当前代码结构，可选 Graphify 历史知识）
  -> planning_input/grounding/<Phase>--grounding.md
  -> GSD Planner
  -> .planning/phases/<Phase>/NN-PLAN.md
  -> Codex 或 Cross-AI Claude Executor
  -> MATLAB/测试/其他 evidence
  -> Codex Verifier
```

## 强制约束

1. 先检查目标目录和现有文件；不得覆盖已有用户配置或规划产物，配置冲突必须合并。
2. 不复制来源项目的 `.planning/PROJECT.md`、`REQUIREMENTS.md`、`ROADMAP.md`、`STATE.md`、`phases/`、`runtime/`、`codebase/`、`.gsd/` 或任何实验结果。
3. 不复制或输出任何真实 API token。Provider 密钥只能由用户通过安全方式提供。
4. 不复制其他机器的 `~/.codex/config.toml`、MCP 索引、npm 缓存或绝对路径。
5. 根据目标操作系统生成本机路径，清除 `C:\Users\...`、`D:\...` 等来源机器路径。
6. 不改变 executor 的语义：同一 PLAN 文件锁、同步 Cross-AI 调用、结构化完成结果、稀疏 watchdog 事件、watchdog 不杀进程。
7. 完成安装后必须运行静态检查和不调用真实模型的 dry-run/测试；不得为验证而消耗 provider API。

## 第一步：检查与安装全局依赖

检测目标操作系统、shell、Git、Node、Codex、GSD、Claude Code 和 codebase-memory-mcp。

要求：

- Node.js >= 22。
- 安装 Codex CLI 并完成用户授权。
- 安装 GSD 1.42.3，优先执行：

  ```text
  npx get-shit-done-cc@1.42.3 --codex --global --profile=full
  ```

- 验证 `gsd-sdk --version` 可用且版本匹配。
- 安装 Claude Code，并验证 `claude --version`。
- 安装并注册 codebase-memory-mcp；稍后对目标仓库重新索引，不使用来源机器索引。
- Windows 使用 Windows PowerShell 或 PowerShell 7。
- Linux/macOS 安装 PowerShell 7，并使用 `pwsh`；不要尝试调用 `powershell.exe`。

如果依赖安装需要联网，正常安装；若权限或认证阻塞，明确报告具体阻塞项，不要伪造成功。

## 第二步：初始化目标项目

1. 确认 `TARGET_WORKSPACE` 是目标项目根目录。
2. 如果还不是 Git 仓库，初始化 Git；如果已存在，不要改写历史。
3. 如果没有 GSD 项目状态，运行 `$gsd-new-project` 完成新项目初始化。
4. 如果用户尚未给出新项目需求，允许只建立基础 `.planning/`，不要从迁移包伪造 `PROJECT.md`、`ROADMAP.md` 或阶段内容。

## 第三步：安装项目级工作流文件

从迁移包复制或合并：

```text
payload/.planning/gsd-claude-executor.ps1
payload/.planning/scripts/gsd-event.ps1
payload/.planning/scripts/gsd-watchdog.ps1
payload/.planning/scripts/tests/*.ps1
payload/.planning/cc-providers.psd1.example
payload/planning_input/design/FRAMEWORK.md
payload/planning_input/grounding/PROMPT.md
```

目标位置保持相同的项目相对路径。

从 `payload/.planning/config.json` 只合并这些工作流配置，不盲目覆盖目标项目其他设置：

```text
workflow.cross_ai_execution
workflow.cross_ai_command
workflow.cross_ai_timeout
workflow.use_worktrees
workflow.verifier
model_overrides
plan_review.source_grounding
```

Cross-AI 命令按系统设置：

- Windows：

  ```text
  powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\.planning\gsd-claude-executor.ps1"
  ```

- Linux/macOS：

  ```text
  pwsh -NoProfile -File "./.planning/gsd-claude-executor.ps1"
  ```

## 第四步：建立目标项目 AGENTS.md

读取：

```text
templates/AGENTS.workflow-template.md
reference/AGENTS.CodeWorkspace.reference.md
```

以通用模板为基础，生成或合并目标项目的 `AGENTS.md`：

- 保留技术决策归 Codex、冻结实现可交给 executor 的分流。
- 保留 design -> grounding -> plan -> execute -> evidence -> verify 流水线。
- 保留 CBM/Graphify 工具分工。
- 保留长运行 executor 等待策略、事件协议和 watchdog 不干预原则。
- 根据目标项目真实目录重新写目录边界。
- 不复制控制/仿真项目专属的 `model/calibration/tools` 目录规则，除非目标项目确实采用相同结构。
- Graphify 仅在目标系统有真实知识图时启用；路径必须是目标系统路径。

## 第五步：创建本地配置并保护密钥

复制模板生成以下本地文件：

```text
templates/cc-provider.local.example
  -> TARGET_WORKSPACE/.planning/cc-provider.local

templates/cc-tier.local.example
  -> TARGET_WORKSPACE/.planning/cc-tier.local

payload/.planning/cc-providers.psd1.example
  -> TARGET_WORKSPACE/.planning/cc-providers.psd1
```

在用户没有安全提供 token 前，保留明显占位符并将 Cross-AI 标记为“配置未完成”，不要测试真实 API。

把 `templates/gitignore.gsd-snippet` 合并到目标仓库 `.gitignore`。验证以下文件不会被 Git 跟踪：

```text
.planning/runtime/
.planning/cc-provider.local
.planning/cc-tier.local
.planning/cc-providers.psd1
```

## 第六步：CBM 与可选知识层

1. 使用 codebase-memory-mcp 对 `TARGET_WORKSPACE` 执行新的 repository index。
2. 验证 graph search、path trace 和 code snippet 工具可调用。
3. 不复制 `.codebase-memory/`。
4. Graphify 是可选历史知识层：只有用户提供目标项目知识图时才配置；不得指向不存在的来源机器路径。

## 第七步：跨系统验证

至少完成以下验证：

1. `.planning/config.json` 是合法 JSON。
2. executor、event、watchdog 可被目标系统 PowerShell 解析。
3. 运行迁移包提供的脚本测试；针对目标 OS 修复路径、进程启动和锁文件兼容问题。
4. 使用 executor 已提供的离线 dry-run 钩子验证 provider/tier 解析，不调用真实模型。
5. 验证同一 PLAN 的并发执行会被文件锁拒绝。
6. 验证 event emitter 能创建项目级 runtime，并且 watchdog 只观察、写通知，不杀死或重启 executor。
7. 验证 GSD 命令可见、CBM 已索引目标仓库。
8. 运行 `git status`，确认没有 token、runtime、MCP 索引或来源项目状态被纳入提交。

不得仅以“文件复制成功”作为验证完成。

## 最终报告

完成后返回：

```text
- 目标操作系统与 shell
- GSD/Codex/Claude/CBM 安装版本
- 创建或合并的文件
- Cross-AI 命令
- 测试结果
- CBM 索引结果
- 尚待用户提供的密钥或认证
- 任何仍存在的跨系统限制
```

若所有离线验证通过但缺少 provider token，应报告“工作流安装完成，真实 Cross-AI 调用等待密钥”，不得报告端到端模型调用已通过。

---

