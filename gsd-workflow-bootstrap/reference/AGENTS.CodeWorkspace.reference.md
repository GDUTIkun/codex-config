# CodeWorkspace 项目级目录边界（所有 agent 必须遵守）

这是一个控制/仿真仓库。写**任何新文件**之前，先判定它属于哪一类，放到正确的边界内。核心划分：

```text
model          = 被测系统本体（模型、动力学、控制器代码、Simulink .slx）
calibration    = 实验、分析、标定平台（怎么跑、怎么记、怎么评价、怎么调参）
tools          = 第三方库（acados/casadi），禁止放项目代码
figures        = 顶层图床（模型示意图/原理图等归档图）
planning_input = 计划输入层（design → grounding）
.planning      = GSD 计划产物（自动生成，勿手改）
.gsd           = GSD 运行时状态
```

## 计划流水线

```text
Chat（强技术推理/建模/数学设计）
  → planning_input/design/<Phase>--design.md
  → Codex Grounding（Graphify 历史知识 + CBM 当前代码结构）
  → planning_input/grounding/<Phase>--grounding.md   (grounded spec)
  → GSD Planner
  → .planning/phases/<Phase>/NN-PLAN.md
  → 执行（CODEX_DECISION / CC flash-high / flash-max）→ MATLAB / Evidence
  → Codex Verifier → 新工程知识回图 Graphify
```

计划层内部分流：

| 内容                                                         | 位置                          |
| ------------------------------------------------------------ | ----------------------------- |
| 强技术设计（数学/建模，不涉及代码文件）                      | `planning_input/design/`    |
| 落地规格（文件/符号/改动面 grounded spec）                   | `planning_input/grounding/` |
| GSD 计划产物（PLAN/SUMMARY/CONTEXT/codebase/learning/STATE） | `.planning/`                |

## 第一判定：仿真 vs 分析

- **仿真类**（动力学/运动学/IK/状态方程、LQR/QP 控制器、Simulink 模型、模型侧 configure/startup 脚本）
  → `model/` 下。模型代码放 `model/code/`，Simulink 模型放 `model/simulate/<model>/`。
- **分析类**（批量工况运行、信号提取、指标计算、画图、参数扫描、贝叶斯优化、结果汇总、报告）
  → `calibration/` 下。

## calibration 内部分流

| 内容                                                            | 位置                                     |
| --------------------------------------------------------------- | ---------------------------------------- |
| 通用框架代码（贝叶斯优化、trial 保存、参数转换）                | `calibration/core/`                    |
| 与某模型强绑定的运行入口                                        | `calibration/experiments/<name>/`      |
| 具体分析课题（run_cases / plot_*.m / extract_*.m / notes.md） | `calibration/studies/<YYYY_MM_topic>/` |
| 原始仿真输出                                                    | `calibration/data/raw/`                |
| 提取后的指标表（csv）                                           | `calibration/data/processed/`          |
| 批量运行结果目录                                                | `calibration/results/<study>/`         |
| 值得保留的图                                                    | `calibration/figures/studies/<study>/` |
| 阶段性结论/报告                                                 | `calibration/reports/YYYY_MM_*.md`     |
| 被多个 study 复用的函数                                         | `calibration/tools/`                   |
| 临时探索                                                        | `calibration/notebooks/`               |

流转规则：只服务一个 study 的脚本先放 `studies/<study>/`；多个 study 复用再升到 `tools/`；强绑定模型的运行逻辑放 `experiments/`。完整约定见 `calibration/README.md`。

## 反面清单（常见放错）

- 把分析脚本/数据表/结果图放进 `model/` → 应移入 `calibration/`
- 把动力学/控制器源码放进 `calibration/`（`experiments/` 里的运行包装除外）→ 应移入 `model/`
- 在 `tools/` 放项目代码 → 禁止，`tools/` 只放第三方库
- 根目录散落源码（`source.slx`/`source.slxc` 除外）→ 应移入对应子目录

`slprj/`、`*.slxc`、`.tmp_*` 是 Simulink 构建产物，已 gitignore，不属于本项目边界管理范围。

## Knowledge and code tool routing

### Graphify — research knowledge layer (merged graph)

- papers, literature, notes, research concepts, and their relationships
- locating the documented implementation entry point for a concept
- cross-document knowledge discovery

Graphify graph (absolute path):
  D:\Workspace\graphify-out\merged-graph.json

How to query it:
  graphify query "..." --graph D:\Workspace\graphify-out\merged-graph.json
  graphify explain "<node label></node>" --graph D:\Workspace\graphify-out\merged-graph.json

Rules:

- Only query the existing merged graph. NEVER run `graphify extract` to build
  graphify-out/ in the current directory — it is not there and will not help.
- If CWD has no graphify-out/graph.json, do not invoke the graphify skill for
  code questions.
- Do not use Graphify for live code structure.

### codebase-memory-mcp — live code structure layer

Use for MATLAB, Python, C/C++ source structure, functions, classes, modules,
call relationships, implementation tracing, change-impact analysis.

Rules:

- Requires the repo indexed first (index_repository). The graph is only as
  fresh as the last index — re-index after big refactors.
- Treat this as authoritative for code structure.

### Connecting research to implementation

1. Query Graphify (merged graph) for the concept + documented location.
2. Query codebase-memory-mcp to verify current files, symbols, call paths.
3. If they disagree, codebase-memory-mcp wins (live code beats stale docs).

## GSD Long-Running Executor Wait Policy

For `/gsd:execute-phase` orchestration:

- The orchestrator coordinates; it must not actively supervise a healthy executor with frequent polling.
- After spawning a Codex executor subagent, stop all work related to that plan and wait for the subagent result.
  Do not read implementation files, run tests, modify the worktree, or repeatedly query process state while the executor is active.
- Cross-AI plans must use the configured `workflow.cross_ai_command` as a synchronous external execution.
  Feed the task prompt through stdin and wait for the command to return its structured completion result.
- Do NOT implement normal Cross-AI waiting as:
  `Start-Process` + repeated `Start-Sleep` + `Get-Process`.
- During normal execution, do not emit repeated "still running" status messages.
- Resume orchestration only when one of these occurs:

  1. executor returns normally;
  2. executor returns an explicit error;
  3. executor reports `max_turns`;
  4. a human checkpoint is returned;
  5. `cross_ai_timeout` is reached;
  6. stall surveillance detects no meaningful progress.
- Stall surveillance is fallback behavior only:

  - check at most once every 5 minutes;
  - consider intervention only after at least 10 minutes with no completion signal,
    no SUMMARY, and no expected-plan commit activity.
- A long runtime alone is not evidence of a stall.
- For Cross-AI completion, trust the wrapper's structured result fields such as
  exit code, terminal reason, turn count, error status, and elapsed time.
  Inspect SUMMARY and commits after completion, not continuously during execution.
- Heartbeat/log output from the wrapper is passive observability only.
  It must not trigger a new orchestrator reasoning turn.

## Executor Watchdog Event Protocol

GSD executor agents working in this repository must publish sparse lifecycle
events through `.planning/scripts/gsd-event.ps1`. This is a resilience side
channel only; native GSD spawn/wait/result remains the primary path.
The emitter automatically ensures one repository-scoped watchdog process is
running; callers must not create their own per-execution watchdog loops.

At execution start, generate one GUID `execution_id` and reuse that exact value
for the entire PLAN execution. Resolve the PLAN id from its filename, capture
the dispatch HEAD and current branch, and use the PLAN's exact SUMMARY path.
Publish `STARTED` before implementation work begins.

Publish `PROGRESS` only at natural boundaries: task start, verification start,
verified atomic commit, or a substantial stage transition. Before a bounded
long MATLAB, Simulink, or equivalent silent operation, publish
`LONG_OPERATION` with a realistic positive deadline; publish `PROGRESS` when
the operation returns. Do not publish periodic heartbeats.

On genuine success publish `COMPLETED` with the final commit and SUMMARY path.
On a terminal execution failure publish `FAILED` with a concise reason. A
retry must generate a new `execution_id`; never reuse or recover ownership from
an older execution. Event publication never authorizes an executor or watchdog
to kill, interrupt, restart, or otherwise control another executor.
The Cross-AI wrapper also holds a repository-runtime OS file lock per PLAN and
must reject a concurrent execution of that same PLAN with
`PLAN_ALREADY_RUNNING`; a retry starts only after the prior wrapper releases it.

## Terra Executor Completion Policy

Terra is the scheduler and recovery decision maker, not the executor monitor.
Do not poll a healthy executor. Never use token usage, UI activity, log volume,
or textual silence as executor health signals. Native Agent/wrapper completion
is the primary success path.

The non-LLM watchdog owns monitoring. `.planning/runtime/notifications/` is a
durable fallback mailbox, not a wake-up or control channel. Read the relevant
notification during an existing GSD completion-fallback or abnormal-recovery
path; do not add periodic Terra reasoning turns just to inspect it.

Only consider intervention after `PLAN_FAILED`, `SUSPECTED_STALL`, or a human
checkpoint. Before interrupting an executor, inspect its current watchdog
event and notification evidence. `PLAN_COMPLETED`, a terminal event, or fresh
progress forbids a stall-based interrupt. The watchdog never kills, restarts,
or automatically recovers an executor.
