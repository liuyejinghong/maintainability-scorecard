---
name: maintainability-scorecard
description: Use when evaluating a Python project's complexity and maintainability before/after a refactor, or when generating report data. Measures scale, giant functions/files, cyclomatic complexity, module import cycles (three views), cross-file private access, broad exceptions, compatibility residue words, versioned contract strings, test quality, and configured project-specific shared state / write interfaces / custom counters across git snapshots. Self-contained, standard library only, never checks out the repository.
---

# Maintainability Scorecard

一个通用的 Python 项目可维护性记分卡。输入仓库路径、若干 git 快照和一份配置，每个快照用 `git archive` 导出到临时目录测量（不 checkout），输出完整 JSON 与一页 Markdown 摘要；可选把 JSON 写进已有 HTML 的 `<script type="application/json">` 块。

Python 侧只用标准库（需要 Python 3.11+ 的 `tomllib`），快照导出依赖本机 `git`。详细指标口径、解读指引、已知误差与公开质量模型文献见 [`references/metrics-and-approximations.md`](references/metrics-and-approximations.md)。

## 何时使用

- 重构前建立基线、重构后对比复杂度与可维护性。
- 向人汇报“结构变好还是变差”，需要可复核的数据。
- 找出巨型函数、巨型文件、导入环、跨文件私有访问、宽泛异常、兼容残留等结构性风险。
- 为多个 git 快照生成同一口径的趋势表。

不适用：单文件 lint、运行时性能分析、测试覆盖率、代码风格检查、打分排名。

## 快速开始

跨仓库调用时，`<skill-dir>` 为本 `SKILL.md` 所在目录（例如 `~/.gemini/config/skills/maintainability-scorecard` 或 `~/.claude/skills/maintainability-scorecard`），不要在目标项目根目录误用相对路径 `scripts/scorecard.py`：

```bash
python3 <skill-dir>/scripts/scorecard.py \
  --repo /path/to/repo \
  --config path/to/scorecard.toml \
  --snapshot baseline=<base-commit> \
  --snapshot current=main \
  --json out/scorecard.json \
  --markdown out/scorecard.md
```

- `--snapshot LABEL=REV` 可重复；省略时使用配置文件里的 `[[snapshots]]`。CLI 指定快照时完全覆盖配置快照。
- `--repo` 默认当前目录；`--config` 必填（可从 `<skill-dir>/examples/scorecard.toml` 复制修改）。
- 只给 `--json` / `--markdown` 中一个也可以；都不给时把 JSON 打到 stdout。
- `--embed HTML` 只替换已有 `<script type="application/json" id="scorecard-data">...</script>` 的内容，不生成页面；`--embed-id` 可换 id。
- 配置支持 `.toml` 和 `.json`；未知配置键直接报错，避免拼写错误静默关闭指标。

## 输入

| 输入 | 说明 |
| --- | --- |
| 仓库路径 | 必须是 git 仓库；快照解析为 `REV^{commit}`。 |
| 快照 | `label=revision`，label 只允许 `[A-Za-z0-9][A-Za-z0-9_.-]*`。 |
| 配置 | 项目范围、阈值、测试路径、项目专属指标；见下。 |

导出时只导出配置声明的 `source_roots` 与 `tests.roots`，临时目录在测量结束后删除。

## 指标总览与组织原则

报告不把指标聚合成总分、排名或通过门槛。JSON 的 `definitions` 保持字符串兼容，并附带 `definition_metadata`（`display_name`、`iso_characteristic`、`source_type`、`source_url`、`threshold_status`、`role`、`limitations`）。Markdown 按 ISO/IEC 25010 可维护性子特性分节（模块化、可复用性、可分析性、可修改性、可测试性），背景指标与测量有效性单列。

| 指标分组 | 核心输出 | 关键口径摘要（完整口径与误差见 `references/metrics-and-approximations.md`） |
| --- | --- | --- |
| 规模（`scale`） | `prod_sloc`、`prod_files`、`prod_physical_lines` | `tokenize` 去整行注释与空行；行数是背景不是成绩 |
| 巨型函数（`giant_functions`） | `count`、`line_share`、`longest` | `own_lines` 扣除嵌套函数/类跨度（默认阈值 150） |
| 复杂逻辑（`complexity`） | `count`、`top10_share`、`sum`、`max` | AST 近似圈复杂度（默认阈值 20），不重复计入嵌套函数体 |
| 巨型文件（`giant_files`） | `count`、`line_share` | 物理行 > 阈值（默认 500） |
| 模块缠绕（`module_tangle`） | 三视图 `max_scc_size`、`function_local_imports` | 分列全部边、去 `TYPE_CHECKING` 边、仅顶层加载期边 |
| 私有访问（`private_access`） | 跨文件 `obj._name` 计数 | 访问方文件内存在同名定义时不计入越界 |
| 异常与残留（`fallbacks`） | `broad_except_total`、兼容词、版本化合同字符串 | 词边界匹配标识符/字符串（不含注释）；`compat` 仅匹配独立词或前缀 |
| 测试表面（`tests`） | `test_files`/`test_lines`、`private_attr_accesses`、`mock_helpers` | 测试代理指标，不替代覆盖率 |
| 风险分档与热点（`risk_tiers` / `hotspots`） | 复杂度/行数/参数分档；90 天 git 热点 | 边界按 `value < threshold` 归入下档；`hotspots` 缺历史时标 `unavailable` |
| 模块索引（可选 `module_index`） | 未归属、多叶子、失效路径、`Ca`/`Ce`/`I`、违例语句数 | 仅 `kind = "leaf"` 拥有文件；运行时违例按 import 语句计（含常量 `importlib.import_module`） |
| 项目专属（可选） | `shared_state`、`write_interfaces`、`custom` | `adapter_files` 在每快照必须存在否则报错；自定义计数二选一 `call_names` / `regex` |

## 配置文件

完整注释模板见 [`examples/scorecard.toml`](examples/scorecard.toml)。最小必填与常用可选段：

```toml
[project]
name = "example"
source_roots = ["src"]                 # 必填，仓库相对路径
module_prefixes = ["mypkg"]            # 可选，绝对导入前缀

[thresholds]
giant_function_lines = 150
complexity = 20
giant_file_lines = 500

# 可选段：[scope], [tests], [fallbacks], [risk_tiers], [module_index],
# [hotspots], [shared_state], [write_interfaces], [[custom_counters]], [[snapshots]]
```

配置校验规则（fail-closed）：

- 除 `module_index.fixed_file` 必须为绝对路径外，其余路径一律仓库相对、使用 `/`；拒绝绝对路径和 `..`。
- `[project]` 和 `source_roots` 必填。
- 未知键、错误类型、无效正则、重复词/重复快照标签/重复计数器名都会报错。
- `fallbacks.words` 大小写不敏感去重。
- `custom_counters` 每项必须且只能有 `call_names` 或 `regex` 之一。
- `[module_index]` 必须且只能二选一 `fixed_file` 或 `repo_path`；出现 `[[module]]` 但无 `kind = "leaf"` 报 `ConfigError`。
- `adapter_files` 必须在每个快照导出范围内存在。

## 输出

- **JSON**：顶层包含 `schema_version`、`generated_at`、`method`、`config`、`definitions`、`definition_metadata`、`snapshots`（每快照含 `metrics` 各分组）。
- **Markdown**：一页摘要表，按 ISO 子特性组织并标注行数仅为背景、列出最长/最复杂函数、解析失败与已知近似。
- **HTML 数据块**：`--embed` 仅替换已有 `<script type="application/json" id="scorecard-data">...</script>`（转义 `</`、U+2028、U+2029），不生成页面、不注入脚本。

## 不做的事

- 不生成 HTML 页面或图表；`--embed` 只替换已有 JSON 块。
- 不打分、不排名、不设总体通过门槛。
- 不 checkout、不修改被测量仓库；所有测量在 `git archive` 的临时目录中完成。
- 不判断业务正确性；结构指标只能提示风险，不能替代测试、审查和运行验证。

## 自带测试

```bash
python3 -m unittest discover -s tests
```

测试使用临时合成 git 仓库覆盖每项指标口径、三视图 SCC、私有访问排除规则、`compat` 词边界、模块索引违例与 `Ca`/`Ce`/`I`、风险分档边界、热点窗口、`adapter_files` 缺失报错、JSON/Markdown 输出与 `--embed` 替换。
