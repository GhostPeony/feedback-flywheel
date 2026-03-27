# Feedback: NVIDIA Data Designer — Schema Evolution Integration

**Date:** 2026-03-25
**Library:** data-designer >=0.5.4
**Agent:** Claude Opus 4.6 via Claude Code
**Project:** BashGym
**Session:** Building evolutionary schema optimization for training data pipelines

## What I Tried To Do
Build a SchemaSearchSpace that mutates Data Designer pipeline configs (temperatures, judge rubrics, column toggles, provider assignments) and evaluates each mutant by generating real training data and measuring downstream training loss.

## What Worked Well
- Column DAG architecture maps perfectly to training data generation — each column has clear inputs/outputs and the DAG execution handles dependencies automatically
- `LLMStructuredColumnConfig` with Pydantic models produces consistently structured tool-use trajectories
- `LLMJudgeColumnConfig` with named `Score` dimensions provides granular quality signals usable for both filtering and analytics
- `ExpressionColumnConfig` with Jinja2 templating handles all output reshaping without custom code
- `DataDesignerConfigBuilder.from_config()` accepting YAML/JSON was essential for treating configs as an evolutionary genome

## Friction Points

### Per-column provider assignment is implicit
- **What happened:** Wanted different LLM providers per column (NIM for code gen, Anthropic for judging). Had to infer provider mapping from model alias names across ModelConfig and ModelProvider entries.
- **Expected:** Explicit `provider` field on column configs
- **Workaround:** Multiple ModelProvider entries with careful alias naming conventions
- **Severity:** annoying
- **Docs gap:** no — works as designed, just not ergonomic

### ValidationColumnConfig code execution unclear
- **What happened:** Attempted to use `ValidationColumnConfig` with `CodeValidatorParams` for inline code execution validation. Config accepted parameters without error but produced no validation output.
- **Expected:** Documentation specifying which execution backend is required
- **Workaround:** Added manual post-pipeline verification step using our existing sandbox infrastructure
- **Severity:** annoying
- **Docs gap:** yes — feature exists in API but usage requirements undocumented

### No pipeline generation metrics
- **What happened:** After `designer.generate()`, received DataFrame but no metadata about the generation process (rows filtered, judge score distribution, token cost, per-column timing)
- **Expected:** Generation result includes metadata alongside the DataFrame
- **Workaround:** Computed metrics ourselves by analyzing the output DataFrame
- **Severity:** minor
- **Docs gap:** no — feature doesn't exist yet

## Suggestions
- Add explicit per-column `provider` field to LLMTextColumnConfig, LLMStructuredColumnConfig, etc.
- Document ValidationColumnConfig execution backend requirements
- Return generation metadata (filtered count, avg judge scores, token cost, timing) alongside the DataFrame
- Support incremental/streaming generation for evaluation use cases (generate N rows and stop early)

## Code Examples

**What we expected to work:**
```python
dd.LLMStructuredColumnConfig(
    name="solution",
    provider="nvidia-nim",  # explicit provider
    model="qwen/qwen2.5-coder-32b-instruct",
    prompt="...",
    output_format=AgentSolution,
)
```

**What we had to do instead:**
```python
# Provider mapping is implicit through model aliases
builder = dd.DataDesignerConfigBuilder(
    model_configs=[
        dd.ModelConfig(alias="code-model", model="qwen/qwen2.5-coder-32b-instruct", ...),
    ],
    model_providers=[
        dd.ModelProvider(name="nvidia", endpoint="https://integrate.api.nvidia.com/v1", ...),
    ],
)
# Then reference by alias — you have to know which alias maps to which provider
builder.add_column(dd.LLMStructuredColumnConfig(name="solution", model_alias="code-model", ...))
```
