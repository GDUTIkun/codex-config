# GSD Workflow Bootstrap

这个目录用于把 `CodeWorkspace` 中定制的 GSD 工作流安装到另一台系统上的新 workspace。

它只包含工作流骨架，不包含当前项目的 `PROJECT.md`、`ROADMAP.md`、`STATE.md`、阶段 PLAN、运行时状态、实验结果或 API 密钥。

## 目录

```text
payload/
  .planning/
    config.json                     当前工作流配置参考；安装时应合并，不要盲目覆盖
    gsd-claude-executor.ps1         Cross-AI Claude 执行器
    cc-providers.psd1.example       Provider 注册表示例，不含真实密钥
    scripts/
      gsd-event.ps1                 生命周期事件发送器
      gsd-watchdog.ps1              非 LLM watchdog
      tests/                         跨系统兼容测试
  planning_input/
    design/FRAMEWORK.md             技术设计模板
    grounding/PROMPT.md             Grounding 模板/提示词

reference/
  AGENTS.CodeWorkspace.reference.md 当前项目规则参考，含项目专用内容，不应原样复制

templates/
  AGENTS.workflow-template.md       可移植的工作流规则模板
  gitignore.gsd-snippet             GSD 本地状态与密钥忽略规则
  cc-provider.local.example         本地 provider 选择示例
  cc-tier.local.example             Cross-AI tier 选择示例

INSTALL_PROMPT.md                   交给目标系统 Codex 的完整安装提示词
```

## 使用

1. 把整个 `gsd-workflow-bootstrap` 目录传到目标系统。
2. 在 `INSTALL_PROMPT.md` 中替换 `<BOOTSTRAP_DIR>` 和 `<TARGET_WORKSPACE>`。
3. 将完整提示词交给目标系统 Codex 执行。
4. API 密钥由用户在目标系统安全提供，不要写入 Git、聊天记录或迁移包。

## 操作系统说明

- Windows 可以继续使用 `powershell.exe`。
- Linux/macOS 应安装 PowerShell 7，并把 Cross-AI 命令改为 `pwsh -NoProfile -File "./.planning/gsd-claude-executor.ps1"`。
- 如果目标系统不允许 PowerShell，需要把 executor、event 和 watchdog 重新实现为目标系统可执行的等价程序，并完整保留文件锁、稀疏事件和终止状态协议。

