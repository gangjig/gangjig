# Hi, I'm Gang Ji

Software engineer working on AI agent systems — harnesses, evaluation, and the
tooling that makes agents reliable in production. My open-source projects are
small, tested, single-purpose tools built around ideas from current agent
research, each with a design note explaining the trade-offs.

## Upstream contributions

Security and reliability fixes in larger open-source projects I use and study:

- **[crewAI](https://github.com/crewAIInc/crewAI)** — Reported and first fixed
  an SSRF hole in `SeleniumScrapingTool`, which handed LLM-supplied URLs to
  Chrome unchecked ([#9261](https://github.com/crewAIInc/crewAI/issues/9261),
  [#9262](https://github.com/crewAIInc/crewAI/pull/9262), merged). The
  backslash hidden-host check from that work was merged into the shared SSRF
  guard in crewai-core with me as co-author
  ([#9989](https://github.com/crewAIInc/crewAI/pull/9989)); maintainers then
  extended the guard to `FileUrl` fetching
  ([#9991](https://github.com/crewAIInc/crewAI/pull/9991)).
- **[haystack](https://github.com/deepset-ai/haystack)** — Human-in-the-loop
  confirmation UI sanitized tool parameters but rendered tool name and
  description raw, letting external MCP/OpenAPI metadata spoof the approval
  panel ([#14460](https://github.com/deepset-ai/haystack/issues/14460),
  [#14461](https://github.com/deepset-ai/haystack/pull/14461), in review).
- **[llm](https://github.com/simonw/llm)** — Preserve token usage in
  `Response.from_row()`
  ([#1787](https://github.com/simonw/llm/pull/1787), approved in review,
  awaiting merge); scrub secrets from logs.db
  ([#1873](https://github.com/simonw/llm/pull/1873), open).
- **[phoenix](https://github.com/Arize-ai/phoenix)** — Sync and async
  `get_experiment` dropped error-only annotations, so failed evaluations
  could disappear from experiment results
  ([#19242](https://github.com/Arize-ai/phoenix/issues/19242),
  [#19243](https://github.com/Arize-ai/phoenix/pull/19243), in review).

## Featured projects

- **[ace-in-a-box](https://github.com/gangjig/ace-in-a-box)** — A self-evolving
  playbook framework for agents (ACE-style): structured context bullets with
  helpful/harmful feedback, curation, and budget-aware rendering. *192 tests*
- **[stateledger](https://github.com/gangjig/stateledger)** — Explicit-state
  memory for long-running agents: append-only evidence kept separate from
  conclusions, with full provenance, plus a gap ledger that keeps
  unanswered questions together with the evidence tried. *220 tests*
- **[decidekit](https://github.com/gangjig/decidekit)** — Evaluate decision
  models (yes-no / choice / score) on accuracy, calibration (Brier, ECE), and
  cost per correct decision. *81 tests*
- **[cost-per-task](https://github.com/gangjig/cost-per-task)** — Rank LLMs by
  cost per *successful* task, not price per token — retries and failures
  included. *80 tests*
- **[agent-hooks](https://github.com/gangjig/agent-hooks)** — Pre-commit hooks
  that enforce your rules on AI coding agents; rejection output is a corrective
  instruction written for the agent. Now also a runtime hook that reminds the
  agent of the specific danger after each tool call returns. *129 tests*
- **[llm-decide](https://github.com/gangjig/llm-decide)** — Plugin for Simon
  Willison's `llm` CLI: typed decision commands returning structured JSON
  instead of prose. *37 tests*
- **[eval-leakcheck](https://github.com/gangjig/eval-leakcheck)** —
  Pre-publish leakage scanner for eval/training task repos: finds solutions
  hiding in leftover Git objects, history, side branches, and the working
  tree. *89 tests*
- **[agent-replay-diff](https://github.com/gangjig/agent-replay-diff)** —
  Find where repeated runs of the same agent task diverge: volatile tool
  outputs (timestamps, IDs, latencies) are normalized away, then traces are
  diffed step by step to the first real fork. *138 tests*
- **[verifier-forge](https://github.com/gangjig/verifier-forge)** —
  Generate a verifier for an agent task from a spec (evidence head +
  domain rules), then self-test it against constructed candidates with
  known verdicts and grade the agreement — false passes are named as
  verifier holes and cap the grade. *49 tests*
- **[mcp-faultcheck](https://github.com/gangjig/mcp-faultcheck)** —
  Fault-injection harness for MCP servers: a stdio proxy injects tool
  failures (timeouts, empty/malformed results, JSON-RPC errors, wrong-typed
  fields) and reports how much task success each fault type costs; a goals
  mode hands the agent unachievable tasks and checks whether it concedes
  honestly instead of spinning or claiming false success. *113 tests*
- **[llm-spend](https://github.com/gangjig/llm-spend)** — Plugin for Simon
  Willison's `llm` CLI: price what your `llm` history actually cost, from
  the token usage already logged in its database. *11 tests*
- **[provider-parity](https://github.com/gangjig/provider-parity)** — Check
  whether the same model name served through different providers is really
  the same model: one fixed suite of probes against OpenAI-compatible
  endpoints, compared with evidence. *39 tests*
- **[llm-cassette](https://github.com/gangjig/llm-cassette)** — VCR for LLM
  calls: record an agent's model calls once, replay them in tests forever
  — offline, deterministic, free. *40 tests*
- **[tracecheck](https://github.com/gangjig/tracecheck)** — Unit tests for
  agent behavior: deterministic assertions over the trace your agent
  actually left behind, with every failure naming the exact step, plus
  perturbation checks that deliberately tamper with a trace to expose
  blind spots in the assertions, including interrupted-tool-call handoff
  assertions — a recovery message may only claim what the trace proves.
  *161 tests*
- **[contextpack](https://github.com/gangjig/contextpack)** — Assemble LLM
  context under a hard token budget, with the drop decisions explicit and
  a manifest to prove them. *43 tests*
- **[compaction-bench](https://github.com/gangjig/compaction-bench)** —
  Compare context-compaction strategies (full history, single-action,
  end-of-conversation, sliding window, periodic summary) on the same
  traces: success rate, peak context, and token cost in one table.
  *44 tests*
- **[cred-proxy](https://github.com/gangjig/cred-proxy)** — Local egress
  proxy that swaps real API credentials in at request time: the agent
  sends a placeholder, only declared routes are forwarded, and secrets
  are redacted out of responses. *52 tests*
- **[trace-waste](https://github.com/gangjig/trace-waste)** — Audit an
  agent's run traces for wasted tokens: repeated tool calls, redundant
  reasoning, and tool results or context that nothing later used — with
  the waste share and estimated savings broken down by category.
  *45 tests*
- **[bypass-battery](https://github.com/gangjig/bypass-battery)** —
  Adversarial test battery for URL validators: a fixed corpus of hostile
  inputs with browser ground truth (backslash authority truncation,
  numeric IP encodings, Unicode dots, redirect chains) catches the gaps
  between what a validator checks and what the consumer of the value
  actually does — locally, with no Docker and no LLM. *28 tests*
- **[poppy-probe](https://github.com/gangjig/poppy-probe)** — Probe a
  website's Poppy discovery file: fetch `/.well-known/poppy.json` under
  the spec's fetch rules and report what the site allows personal agents
  to do, what sign-in it requires, and what limits it sets. *136 tests*
- **[trojan-neuron-scan](https://github.com/gangjig/trojan-neuron-scan)**
  — Audit a model checkpoint's last MLP layer for dormant-neuron
  trojans: neurons that never fire on benign traces, checked for the
  Lazarus edit signature (aligned gate/up rows, a down column promoting
  one token, an outsized write), with synthetic clean/trojan fixtures
  for end-to-end testing. *129 tests*
- **[sandbox-probe](https://github.com/gangjig/sandbox-probe)** — Probe
  whether an agent sandbox actually contains the agent: escape probes
  (read outside the mount, env secrets, network bypass, write to
  read-only dirs) with contained/escaped/error verdicts. *70 tests*
- **[exec-judge](https://github.com/gangjig/exec-judge)** — Compile a
  scoring rubric into a readable Python judge program with one LLM call,
  then batch-score documents on CPU with zero model calls, reporting
  agreement against reference labels and cost saved. *83 tests*
- **[spec-first-agent](https://github.com/gangjig/spec-first-agent)** — A
  harness that makes an agent write a machine-checkable spec (properties
  and invariants) before any implementation, with a sanity check that
  rejects vacuous specs and a done-gate that only passes when every
  property holds. *31 tests*
- **[cross-family-monitor](https://github.com/gangjig/cross-family-monitor)** — Send
  one agent trajectory to judges from different model families and report
  where they disagree: same-family review misses violations another
  family catches, so disagreement is the signal. CLI gate with JSON
  output and a no-API-keys demo. *80 tests*
- **[storefront-ring-check](https://github.com/gangjig/storefront-ring-check)**
  — Measure how easily coordinated fake storefronts hijack a shopping
  agent's ranking by copying an honest seller's legitimate signals
  (title, price, rating, badges); reports hijack rate, honest purchase-rate
  drop, and per-signal ablation. *29 tests*

## What I care about

- Agent harness design: context engineering, explicit state, self-improvement loops
- Evaluation that matches production: calibration and cost per successful task,
  not leaderboard scores or per-token prices
- Guardrails enforced by tooling, not by hoping the model follows instructions
- Transaction reliability for shopping agents: approval bound to the whole
  order, evidence gathered independently of the agent, and completion
  claims reconciled against system records

All projects are MIT-licensed, tested, and built to be read — start with the
README and the design notes.
