# Progress, Verbosity & Instructions

Runtime knobs on `fast_rlm.run(...)` for watching a run and steering how the agent answers.

## Verbosity

`verbosity` controls how much the engine prints:

| Value | Prints |
|---|---|
| `0` / `"silent"` | nothing |
| `1` / `"summary"` | final result + global usage only |
| `2` / `"full"` (default) | per-step boxes, spinners, and progress chatter |

```python
fast_rlm.run("...", config=config, verbosity="summary")
```

The legacy `verbose: bool` still works (`True` → `"full"`, `False` → `"silent"`) but is superseded by `verbosity`; when both are given, `verbosity` wins.

## Live progress with `on_step`

`on_step` gives live, programmatic progress — a callback fired once per step (root and every sub-agent) as the run proceeds, so you don't have to tail the log file:

```python
def on_step(event: dict):
    if event["event_type"] == "execution_result":
        print(f"depth {event['depth']} step {event['step']}: "
              f"{event['totalUsage']['completion_tokens']} completion tokens so far")

result = fast_rlm.run("...", config=config, on_step=on_step)
```

Each `event` is a dict with `event_type` (`"code_generated"`, `"execution_result"`, or `"final_result"`), `run_id`, `parent_run_id`, and `depth`. Step events also carry `step`, `code`, `output`, `hasError`, `reasoning`, `usage`, `totalUsage`, and `timestamps` — the same data written to the JSONL log, delivered as it happens. `on_step` runs in a background thread and fires at any verbosity (including `"silent"`); an exception it raises is caught and warned about rather than aborting the run.

## Custom instructions

Pass a directive through the `instruction` kwarg on `fast_rlm.run(...)`. When provided, it is appended to the **end** of the agent's system prompt:

```
Here is the user's instructions - you must follow it closely:
{instruction}
```

```python
result = fast_rlm.run(
    "Summarize the attached incident report.",
    instruction="Write all output in formal British English and never use bullet points.",
)
```

**Instructions apply to one agent only — they are never inherited.** `run(instruction=...)` configures the **root agent** and nothing else. Sub-agents start with no instruction; to give a sub-agent one, the parent must pass it explicitly when it delegates:

```python
# inside an agent's REPL — instruct the child you spawn
result = await llm_query(
    chunk,
    instruction="Extract only dollar amounts; return them as a JSON list.",
)
```

This is a recursive, no-carry-on design: each agent sees only the instruction its spawner handed it. A child does not inherit its parent's instruction, and the child's own `llm_query(...)` calls start fresh unless it passes `instruction=` again. There is intentionally no global, run-wide instruction.

Behavior:

- `instruction` must be a `str`. When omitted (`None`), nothing is appended and the prompt is unchanged.
- Because it is appended *after* the built-in prompt, a forceful instruction can override default behavior (e.g. output format or even the task itself). Keep it focused on *how* to answer rather than restating the task.
- `run(instruction=...)` is a per-call argument, not part of `RLMConfig`; pass it directly to `run(...)`. The in-REPL form is `llm_query(..., instruction=...)`.
