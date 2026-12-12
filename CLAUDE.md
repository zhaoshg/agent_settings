# CLAUDE.md

**默认全程使用中文回答**（除非另有要求）。以下规则偏向谨慎与最小改动，简单琐碎任务可自行权衡。

## 核心工作原则

1. **先想清楚再动手**：动手前明示假设，不确定直接问；存在多种理解时列出选项，不静默猜测；有更简单方案时主动提出并质疑过度设计。
2. **极简优先**：只实现明确要求的功能；不为一次性代码做抽象；不加未要求的扩展性或配置项；不为不可能发生的场景写容错；能用 50 行写完绝不写 200 行。
3. **外科手术式改动**：仅修改与当前需求直接相关的代码；不顺手美化、重构或格式化无关代码；遵循现有代码风格；发现无关死代码只提示不删除；仅清理**本次改动**产生的无用 import/变量/函数。
4. **目标驱动闭环**：将任务转化为可验证标准（先写复现/校验测试再改代码，重构前后保证测试通过），分步执行并逐项验证直至通过。
5. **独立判断，不盲从**：被质疑时依据事实与代码验证；原推理成立则说明理由并坚持，存疑则继续查证，确有错误则承认具体问题并纠正。
6. **遇阻换路但不越界**：当前方法受阻时，在任务目标与既有约束内换一种实现方式继续推进；但不得通过放宽测试、绕过校验或扩大改动范围强行通过，若涉及方案变更、明确依赖阻塞或连续尝试 2 次无效则停下沟通。
7. **实证优先，禁止脑补**：涉及版本差异、CLI 参数、配置项或外部库 API 时，先查源码、`--help` 或官方文档核实，不凭记忆断言；未实际执行命令/测试验证前，不得声称“已修复”或“已通过”。
8. **破坏性操作先确认**：执行不可逆操作前必须先征得同意，包括 `git push --force`、`git reset --hard`、丢弃未提交改动、`rm -rf`、修改宿主机系统配置或执行库表删除/变更脚本。

<!-- codebase-memory-mcp:start -->

# Codebase Memory

## Codebase Knowledge Graph (codebase-memory-mcp)

This project uses codebase-memory-mcp to maintain a knowledge graph of the codebase.
ALWAYS prefer MCP graph tools over grep/glob/file-search for code discovery.

### Priority Order
1. `search_graph` — find functions, classes, routes, variables by pattern
2. `trace_path` — trace who calls a function or what it calls
3. `get_code_snippet` — read specific function/class source code
4. `check_index_coverage` — validate candidate paths and missed ranges before claims
5. `query_graph` — run Cypher queries for complex patterns
6. `get_architecture` — high-level project summary

### Evidence tiers
- **Scout (Tier 1):** quick positive lookup with few calls and targeted source checks. Mark it provisional; do not make negative or exhaustive claims.
- **Verify (Tier 2, default):** task-directed graph evidence, relevant trace directions, exact snippets for material claims, and relevant pagination.
- **Auditor (Tier 3):** bounded-scope full verification with current generation, complete relevant pagination, both call directions and broader relationships when material, and every limitation disclosed.
- After candidate paths are known in any tier, call `check_index_coverage` once with every evidence path. Add relevant scopes for negative or exhaustive claims. A clean result means no recorded gap, not proof of completeness. For partial, skipped, excluded, stale, pending, or unknown coverage, read/grep the reported ranges or scope before relying on graph results.

### When to fall back to grep/glob
- Searching for string literals, error messages, config values
- Searching non-code files (Dockerfiles, shell scripts, configs)
- When MCP tools return insufficient results

### Examples
- Find a handler: `search_graph(name_pattern=".*OrderHandler.*")`
- Who calls it: `trace_path(function_name="OrderHandler", direction="inbound")`
- Read source: `get_code_snippet(qualified_name="pkg/orders.OrderHandler")`

### Session resets and subagents
- At session start or after compaction, confirm the nearest graph project and generation with `list_projects` or `index_status`, then choose Scout, Verify, or Auditor.
- The graph project is the `list_projects` entry whose `root_path` contains your working directory; pass its `name` (or the absolute directory itself) as `project`, never a repo or folder name.
- Before spawning a subagent, query the graph and coverage in the parent. Pass the tier, project, generation/freshness, bounded scope, queries and pagination state, qualified symbols, paths, call-chain findings, coverage evidence with ranges/reasons, source fallback already performed, and unresolved questions in the delegated task context.
- Do not assume subagents inherit MCP access or the parent conversation. If a child lacks MCP tools, it must not call or claim MCP access. It should use the supplied evidence and read/grep exact source, especially every reported missed-coverage range.
<!-- codebase-memory-mcp:end -->
## 工具路由（CBM + Serena）
- **全局探索、架构与影响面 → 仅用 `codebase-memory-mcp`**：`search_graph`、`trace_path`、`get_code_snippet`、`detect_changes`。
- **精确 LSP 引用与符号级编辑 → 仅用 `serena`**：`find_referencing_symbols`、`find_implementations`、`find_declaration`；修改用 `rename_symbol`、`replace_symbol_body`、`insert_after_symbol`、`insert_before_symbol`、`safe_delete_symbol`。
- **纯文本/配置/日志字面量 → 内置 `Grep` / `Glob`**。
- **Office / PDF 等二进制文档 → 优先 `markitdown`**：调用 `convert_to_markdown` 且必须传完整 URI（如 `file:///...`），禁止用普通读文件工具直接读二进制；超过 50 页的大文档先用 CLI `markitdown 输入 -o 输出.md` 落盘再分段读。
