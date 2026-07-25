# Agentic Software-Engineering Harnesses and Orchestration Across the SDLC

**Landscape date:** 25 July 2026

**Evidence window:** primary sources checked on 25 July 2026 unless another date is shown

**Scope:** harnesses, control planes, orchestration systems, execution substrates, and developer-built workflows that coordinate AI-assisted software delivery—not a ranking of standalone editors or chat-based coding assistants

## Executive summary

There is no single, proven “best agent harness” for the entire software-development lifecycle (SDLC). The strongest systems are compositions of five distinct layers:

1. **Intent and specification** — durable requirements, plans, constraints, and acceptance criteria.
2. **Work control** — a durable task graph or state machine with ownership, retries, dependencies, budgets, and escalation.
3. **Agent execution** — model/tool loops that inspect repositories, edit code, run tests, and produce evidence.
4. **Isolation and integration** — disposable sandboxes or worktrees, source-control identities, CI, and controlled network/credential access.
5. **Verification and governance** — deterministic gates, independent review, human approvals, observability, and evaluation.

The market repeatedly confuses these layers. A benchmark repair agent is not a full-SDLC harness; a multi-agent framework is not a software-delivery control plane; a specification template is not durable execution; and a cloud sandbox is not orchestration.

### Bottom-line findings

- **Best open, extensible coding-agent stack:** **OpenHands**. Its current split into the Software Agent SDK, Agent Server/Cloud control plane, and Automation/GitHub integration is the most complete open architecture examined. Its V1 paper is unusually useful because it reports production reliability, not only SWE-bench scores. The application repository is source-available in part: code outside `enterprise/` is MIT; `enterprise/` has a separate licence.[^openhands][^openhands-sdk][^openhands-v1]
- **Best open issue/thread-to-draft-PR reference implementation:** **Open SWE**. It combines LangGraph/Deep Agents, Slack or Linear intake, per-thread persistent cloud sandboxes, GitHub proxying, draft-PR updates, live steering and LangSmith operations. It is active and well composed, but verification remains largely agent-directed and public outcome evidence is limited.[^open-swe]
- **Best managed enterprise multi-session product:** **Devin**. Current documentation covers managed child sessions in isolated VMs, a coordinator, per-child compute limits, planning/code search, review and CI iteration, schedules, playbooks, knowledge, and session analysis. It is closed and vendor evidence dominates, so validate it on an internal task set before broad adoption.[^devin-advanced][^devin-when]
- **Best transparent managed “mission” design:** **Factory Missions**, with a major qualification: Factory itself calls Missions a **research preview** and explicitly says the value of parallelism, long-run correctness, and cost/quality balance remain open questions. Its milestone validators and user-facing QA are strong design choices.[^factory-missions][^factory-planning]
- **Best GitHub-native repository automation layer:** **GitHub Agentic Workflows (`gh-aw`)**. Markdown workflows compile to GitHub Actions and default to read-only execution with sanitized write paths (“safe outputs”), network isolation, pinned dependencies, tool allow-lists, compile-time validation, and optional human gates. This is a governed repository-automation substrate, not a universal coding agent.[^gh-aw]
- **Best self-hosted durable personal/small-team control plane:** **Hermes Kanban**. It combines a SQLite-backed task state machine, dependency graph, profiles, worktrees, crash reclamation, bounded retries, comments/handoffs, scheduled jobs, and isolated short-lived delegation. It is operationally richer than most “swarm” libraries, but lacks independent benchmark or enterprise-scale evidence and retains a trusted-single-host security model unless workers use container backends.[^hermes-kanban][^hermes-delegation][^hermes-security]
- **Most ambitious developer-built local fleet:** **Gas Town**. Git-backed Beads state, worktrees, watchdogs, escalation, concurrency governance, and a Bors-style validating merge queue solve real orchestration problems. It is also fast-moving, operationally complex, locally privileged, and weakly independently evaluated.[^gastown]
- **Best reproducible research baseline:** **mini-SWE-agent + SWE-ReX**. A small bash-oriented harness makes model and environment effects easier to understand than feature-heavy systems. This is not a complete delivery platform.[^mini][^swerex]
- **Best spec layer for brownfield change:** **OpenSpec**. **Spec Kit** is stronger when an organisation wants a more explicit constitution → specification → plan → tasks → implementation process and reusable policy presets. Neither supplies durable execution, isolation, or trustworthy verification by itself.[^openspec][^speckit]
- **Best durable substrate for a custom control plane:** **Temporal** for business-process durability, with **LangGraph**, **Microsoft Agent Framework**, or **PydanticAI** inside activities/services for agent logic. These are enabling frameworks, not ready-made software-engineering harnesses.[^temporal-ai][^langgraph][^maf][^pydantic]
- **Multi-agent role-play is not the default answer.** MetaGPT and ChatDev are important research artifacts, but current evidence does not justify assuming that more roles or more concurrent agents improve production delivery. The MAST study found 14 recurring multi-agent failure modes across seven frameworks, and Factory’s own current documentation says the need for parallelism remains unresolved.[^metagpt][^chatdev][^mast][^factory-missions]

The practical recommendation is therefore **a governed, stateful control plane around one capable coding worker**, adding parallel workers only where the task graph proves independence. The control plane—not an anthropomorphic “software company” prompt—should own state, permissions, budgets, retries, verification, and escalation.

---

## 1. Definitions and taxonomy

### 1.1 What counts as a harness?

A **software-engineering agent harness** is the executable control structure around one or more models that supplies tools, repository context, state, an action/observation loop, environment management, termination policy, and evidence of completion.

A **full-SDLC orchestration system** additionally coordinates work across several lifecycle stages and runs: intake, discovery, specification, planning, implementation, testing, review, integration, release/operations, and maintenance. It need not generate every artifact itself, but it must preserve state and govern handoffs across those stages.

### 1.2 Categories that should not be conflated

| Category | Primary job | Representative systems | What it is **not** |
|---|---|---|---|
| Coding-agent harness | Repository inspection, editing, shell/test loop | OpenHands SDK, mini-SWE-agent, SWE-agent, Trae Agent, Aider | A durable project portfolio or release process |
| SDLC control plane | Own tasks, dependencies, workers, retries, handoffs, gates | OpenHands Agent Server/Automation, Open SWE, Hermes Kanban, Gas Town, Devin, Factory Missions | Merely a model/tool library |
| Repository automation | Trigger governed agent jobs from issues, PRs, schedules, CI | GitHub Agentic Workflows, Copilot cloud agent, OpenHands Automation | General cross-platform orchestration |
| Spec/change method | Persist intent and decompose work | OpenSpec, Spec Kit, BMAD-METHOD | Execution durability or sandboxing |
| Generic agent framework | Build stateful/model-driven applications | LangGraph, Microsoft Agent Framework, PydanticAI, CrewAI | A ready-to-run coding harness |
| Durable workflow engine | Reliably execute long business processes | Temporal | Repository semantics or code intelligence |
| Execution substrate | Isolate processes and provide shells/computers | Kubernetes Agent Sandbox, E2B, SWE-ReX, Daytona | Planning, ownership, or verification policy |
| Repair/research agent | Solve benchmark-style repository issues | Agentless, AutoCodeRover, Live-SWE-agent | Proof of end-to-end SDLC readiness |
| Review specialist | Describe/review/improve a submitted change | PR-Agent/Qodo, native code-review agents | Issue-to-production ownership |
| Method/demo/role-play system | Explore agent organisation or prompt structure | MetaGPT, ChatDev, Ruflo/Claude Flow | Production evidence merely because it has many agents |

### 1.3 SDLC stages used in this report

1. **Discover:** repository/code search, architecture understanding, incident or user-problem investigation.
2. **Specify:** requirements, scenarios, non-functional constraints, policy, acceptance criteria.
3. **Plan:** decomposition, dependencies, estimates/budgets, risk and test strategy.
4. **Implement:** isolated code/document/config changes.
5. **Verify:** build, tests, static analysis, security checks, UI/API exercise, evidence capture.
6. **Review:** independent critique, human feedback, revision, approval.
7. **Integrate:** branch/PR, CI, merge queue, conflict handling.
8. **Operate:** release, scheduled maintenance, incident response, dependency updates, remediation and learning.

---

## 2. Evaluation method

### 2.1 Requirement matrix

A serious harness should be evaluated against the following requirements. “Supported” means the mechanism exists; it does not mean the mechanism has independent evidence of efficacy.

| Dimension | High bar |
|---|---|
| SDLC coverage | Durable artifacts and controlled handoffs from discovery/specification through operation, not just patch generation |
| Repository grounding | Search/indexing, project instructions, dependency awareness, issue/PR context, and reproducible checkout |
| Work model | Explicit task IDs, owners, dependency graph, state transitions, idempotency, and acceptance criteria |
| Execution isolation | One branch/worktree and preferably one sandbox per attempt; scoped secrets and egress |
| Durability | State survives model context loss and process restart; orphan detection and safe resumption |
| Failure recovery | Typed failures, bounded retries, backoff, stuck detection, compensation, escalation, and no silent success |
| Verification | Deterministic build/test/lint/security/UI gates; evidence attached to the work item; independent validation |
| Human governance | Approval boundaries for scope, risky tools, launch, merge/release; steer/pause/kill; auditable overrides |
| Security | Least privilege, safe write APIs, network policy, secret brokering, tenant isolation, supply-chain controls |
| Observability | Event/trajectory history, costs, tokens, tool calls, state changes, files, test evidence, failure taxonomy |
| Evaluation | Versioned internal benchmark, baseline comparison, pass/fail adjudication, regression and cost tracking |
| Extensibility | Model/provider neutrality, tools/MCP, skills/playbooks, trigger APIs, custom validators |
| Deployment/licence | Clear open/source-available boundary, self-host option, data residency, upgrade and support model |

### 2.2 Evidence grades

- **A — measured primary evidence:** paper, reproducible benchmark, production telemetry, or source inspection.
- **B — operational primary evidence:** official implementation and detailed technical documentation.
- **C — vendor/project claim:** official statement without reproducible or independent measurement.
- **D — community anecdote/marketing:** useful only for discovery.

Repository stars and release cadence were checked as **maintenance signals**, not quality scores. They are easy to game, lag architectural change, and say little about correctness or security.

### 2.3 Why no universal numeric league table

A single weighted score would reward category errors: Temporal would lose for lacking code editing, while a benchmark agent would lose for lacking durable operations, even though each can be the right component. Rankings below are therefore **by use case**, and the comparison matrix reports capability and evidence separately.

---

## 3. Comparative landscape

Legend: **S** strong/native; **P** partial or requires composition; **W** weak/not a design focus; **—** not applicable. Evidence is the best grade available for the system as a whole, not every cell.

| System | Category | Discover/spec/plan | Implement | Verify/review | Durable work/recovery | Isolation/security | Observe/evaluate | Self-host / licence | Evidence |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| OpenHands stack | Open coding harness + control plane | S | S | S | S | S | S | Yes; core MIT, `enterprise/` separate | A/B |
| Open SWE | Open issue/thread-to-draft-PR reference platform | P/S | S | P/S | S | S | S | Yes; MIT | B/C |
| Devin | Managed SDLC control plane | S | S | S | S | S | S | Closed; managed/hybrid execution | B/C |
| Factory Missions | Managed mission control plane | S | S | S | P/S | P/S | S | Closed | B/C |
| GitHub Agentic Workflows | Repo automation/control layer | P | P/S | S | S at workflow-run level | S | S | Yes; MIT; GitHub Actions-centred | B |
| Hermes Kanban | Self-hosted durable agent control plane | S | S | P/S | S | P/S | S | Yes; MIT | B |
| Gas Town | Local multi-agent fleet/control plane | P/S | S | S | S | P | S | Yes; MIT | B/C |
| Copilot cloud agent | Managed issue/branch/PR agent | P | S | P/S | P | S | P/S | Closed; GitHub only | B/C |
| Trae Agent | Open coding-agent harness | P | S | S | W/P | P | P/S | Yes; MIT | A/B |
| mini-SWE-agent + SWE-ReX | Research harness/runtime | W | S | S for tests | W | S | S | Yes; MIT | A/B |
| Live-SWE-agent | Research repair harness | W | S | S for benchmark tests | W | P | S | Yes; MIT | A |
| Agentless | Repair pipeline/baseline | W | S | S for benchmark tests | W | P | S | Yes; MIT | A |
| AutoCodeRover | Repair/research agent | W/P | S | S for benchmark tests | W | P | S | **Source-available, not OSI open source** | A/B |
| RepairAgent | Java/Defects4J repair specialist | W | S | S for compile/test repair | W | P/S | S | Yes; MIT | A/B |
| Aider | Human-directed local coding loop | P | S | S with configured lint/test | P via Git | W | P | Yes; Apache-2.0 | B |
| Ralph-style loop | Minimal backlog execution pattern | P | S | S when project gates exist | P | W/P | P | Implementations vary; `snarktank/ralph` MIT | B/C |
| OpenSpec | Spec/change layer | S | P via attached agent | P | S for artifacts | — | W | Yes; MIT | B/C |
| Spec Kit | Spec/process layer | S | P via attached agent | P | S for artifacts | — | P | Yes; MIT | B/C |
| BMAD-METHOD | Role/process method | S | P | P | W/P | — | W | Yes; MIT | C |
| LangGraph | Generic stateful agent framework | P | P | P | S | — | S | Yes; MIT; hosted extras available | B |
| Microsoft Agent Framework | Generic multi-agent/workflow framework | P | P | P | S | — | S | Yes; MIT | B |
| PydanticAI | Typed agent/evaluation framework | P | P | P/S | P/S | — | S | Yes; MIT | B |
| CrewAI | Generic crews/flows framework | P | P | P | P/S | — | P/S | Yes; MIT; commercial control plane | B/C |
| Temporal | Durable workflow engine | — | — | — | **S** | — | S | Yes; MIT | A/B |
| Kubernetes Agent Sandbox | Sandbox control API | — | execution only | — | P | **S** | P | Yes; Apache-2.0 | B |
| E2B | Managed sandbox substrate | — | execution only | — | P | S | P | Core Apache-2.0; managed service | B/C |
| SWE-ReX | Research execution substrate | — | execution only | — | W/P | S | S | Yes; MIT | B |
| PR-Agent | Review specialist | — | W | S for PR feedback | W | P | P | Yes; MIT; now community-maintained legacy | B/C |

### Important exclusions and downgrades

- **Sweep:** the old open-source issue-to-PR product is no longer a current leading harness; its repository README says the hosted product was discontinued in 2024 and redirects attention to a different product direction.[^sweep]
- **PR-Agent:** the current README explicitly calls the repository a community-maintained legacy project distinct from Qodo’s primary commercial offering. It remains useful as a review component, not as the core of a new orchestration architecture.[^pr-agent]
- **AutoCodeRover:** current root licensing is Sonar Source-Available License v1.0, not an OSI open-source licence; procurement and redistribution conclusions must not rely on older “open-source” descriptions.[^acr]
- **Daytona:** its README states that the former open-source platform was moved out of the public repository in June 2026 while SDKs remain public. Treat older self-host/open-platform comparisons as stale.[^daytona]
- **Ruflo/Claude Flow:** impressive breadth and rapid releases are not substitutes for independent evidence. Its claims should be treated as C/D-grade until reproduced on controlled tasks.[^ruflo]

---

## 4. Detailed profiles of the leading control planes

### 4.1 OpenHands: strongest open and composable stack

**What it is now.** OpenHands has evolved beyond its original monolithic research agent. The current architecture separates a model-neutral Software Agent SDK, agent-server/control-plane capabilities, the OpenHands application, GitHub-oriented Automation, and cloud offerings. The SDK exposes agents, conversations, workspaces, tools, context/skills, event-sourced state, and local or remote execution.[^openhands-sdk]

**Why it leads the open shortlist**

- Repository-native coding loop with shell, files, browser and extensible tools.
- Event-sourced conversation state and remote-conversation patterns support inspection and resumption better than chat-only agents.
- Local Docker and remote sandbox execution are explicit architectural concerns.
- Automation can respond to repository events and run agent jobs rather than requiring an interactive desktop.
- The V1 technical report covers security analysis, confirmation mode, context condensation, scaling, and production reliability. Across the paper’s stated production windows, system-attributable conversation failures fell from 3.78% (384/10,150 conversations) to 0.23% (91/39,745). That is more decision-useful than a benchmark percentage alone.[^openhands-v1]
- Active maintenance and a broad ecosystem reduce single-maintainer risk.

**Limitations and risks**

- “OpenHands” now names several layers; compare the specific SDK/server/app/enterprise components, not the brand as one binary.
- Enterprise functionality has a separate licence boundary.
- A capable coding loop still needs an external organisational source of truth for portfolio-level requirements, risk ownership, release approval, and cross-service dependencies.
- Benchmark success is model-, prompt-, runtime-, and budget-dependent; it does not transfer automatically to internal repositories.

**Best fit:** teams building or self-hosting a model-neutral coding-agent platform, especially where source access, custom tools, and remote execution matter.

### 4.2 Open SWE: strongest open issue/thread-to-draft-PR reference architecture

Open SWE combines a LangGraph runtime and Deep Agents with FastAPI/webhooks and an operational dashboard. A Slack thread or Linear issue supplies task context; one persistent isolated cloud sandbox is allocated per thread; the worker can inspect repository guidance, commit, push, and create or update a draft PR. Supported sandbox backends include Modal, Daytona, Runloop and E2B, and a GitHub proxy can keep long-lived credentials out of the worker environment.[^open-swe]

Its strengths are explicit integration boundaries, per-thread persistence, live human messages, review-comment iteration, LangSmith tracing, and an implementation designed to be forked for an organisation rather than presented as a universal bot. Its principal limitation is verification: tests, lint and formatting are primarily agent-directed, and deterministic validation or automatic CI remediation was not the default at the evidence cut-off. No public coding benchmark or independent issue-to-PR acceptance dataset was found. Treat it as a particularly strong **reference implementation**, not yet a proven universal product.

**Best fit:** teams building an organisation-specific Slack/Linear/GitHub-to-PR service with cloud sandbox isolation and LangGraph/LangSmith operations.

### 4.3 Devin: broadest documented managed lifecycle

Current Devin documentation describes a notably complete managed workflow:

- **Ask Devin** indexes repositories for code-grounded exploration, planning, and high-context task prompts.
- A session executes in its own environment and can prepare PRs, run tests, react to review, and iterate on CI.
- **Managed Devins** let a coordinator split work into child sessions, each in an isolated VM; it can message, monitor compute, pause/terminate children, resolve conflicts, and compile results. Proposed batches are presented for approval before launch.
- Session analysis, reusable playbooks, organisation knowledge, schedules, Jira/Slack/GitHub triggers, and API/MCP controls extend beyond patch generation.
- Cost is visible through Agent Compute Units and can be limited per organisation/session.[^devin-advanced][^devin-when]

**Why it ranks first for a managed enterprise pilot:** it covers discovery → planning → implementation → review/CI → recurring maintenance with an integrated operational surface.

**Why it does not rank first overall:** it is closed; model, retrieval, orchestration and evaluation details are opaque; most outcome claims are vendor evidence; switching cost and data/control constraints are material. Isolated VMs are valuable but do not themselves prove least-privilege credentials or correct work.

**Best fit:** organisations willing to buy a managed system and run a rigorous internal bake-off on well-scoped, high-volume work such as migrations, test expansion, dependency updates, and ticket-to-PR tasks.

### 4.4 Factory Missions: excellent architecture, explicitly early evidence

Factory Missions combines collaborative planning, features and milestones, specialised skills, an orchestrator, worker agents, validator agents, user-facing QA, steering, and headless execution. It recommends an “agent-ready” repository with one-command startup and scriptable user flows, and allows separate models for orchestration, work, and validation.[^factory-missions][^factory-planning]

The most credible part of Factory’s documentation is its restraint. It states that Missions are a **research preview** and lists unresolved questions:

- whether parallel execution is actually better than sequential execution;
- how to prevent accumulated errors in long-running plans; and
- where the cost/quality balance lies.

That is the correct posture. The system’s milestone validation is a strong pattern, but adoption should be gated by internal measurements rather than “multi-agent” branding.

**Best fit:** a controlled pilot for large features, prototypes and migrations in repositories with excellent automated startup, test, QA and observability scripts.

### 4.5 GitHub Agentic Workflows: strongest repository-native policy shell

`gh-aw` lets maintainers write natural-language Markdown workflows that compile to GitHub Actions. It can use Copilot, Claude, Codex, or Gemini. Its strongest contribution is not agent intelligence but **safe integration**:

- read-only permissions by default;
- writes only through sanitized safe outputs;
- sandboxed execution and network isolation;
- input sanitization, tool allow-lists and compile-time validation;
- SHA-pinned dependencies and team/human gates.[^gh-aw]

This is a good home for issue triage, repository reporting, documentation updates, guarded PR generation, maintenance and post-merge follow-up. Actions supplies trigger history and per-run logs. It is less suitable as the only control plane for long, cross-repository projects, interactive product discovery, or agent state that must span many workflow runs.

**Best fit:** GitHub-centric teams that value policy-as-code and want constrained agent automation close to issues, PRs and CI.

### 4.6 Hermes Kanban: durable self-hosted orchestration with honest boundaries

Hermes separates two useful primitives:

- `delegate_task`: short-lived isolated reasoning workers whose final summaries re-enter the parent context; execution itself is not restart-durable.
- **Kanban:** a durable SQLite-backed queue/state machine for named profiles, dependencies, workspaces, comments, retries, crash reclamation, human unblock, evidence metadata, and audit history.[^hermes-delegation][^hermes-kanban]

The engineering pipeline documented by Hermes is decompose → parallel worktrees → review → iterate → PR. Important operational controls include atomic claims, stale-worker recovery, bounded protocol-violation retries, auto-blocking instead of thrashing, dependency promotion, idempotency keys, per-board isolation, task-scoped tools, and a gateway dispatcher. Cron adds fresh scheduled sessions and an execution ledger for maintenance workflows.[^hermes-cron]

**Strengths**

- The work item, not chat context, is the unit of durability.
- Named profiles and skills support repeatable specialist behaviour without requiring one huge context.
- Worktrees and separate terminal sessions reduce accidental interference.
- Human comments and typed block reasons make escalation explicit.
- Model/provider neutrality and self-hosting make it suitable as a control shell around several coding CLIs or APIs.

**Limitations**

- No independent software-engineering benchmark or published organisation-scale deployment study.
- The default board is a single-host trusted-user design. Worktrees isolate Git changes, not processes, networks or secrets.
- The security documentation correctly says write guards and command heuristics are guardrails, not a sandbox; untrusted autonomy needs Docker/Modal/other isolated backends.[^hermes-security]
- Verification evidence has a recommended schema but project policy must decide which checks are mandatory before completion or merge.

**Best fit:** technically capable individuals and small teams wanting a transparent, self-hosted, durable orchestration layer spanning coding and non-coding work.

### 4.7 Gas Town: sophisticated local fleet mechanics

Gas Town’s current design addresses failure modes often ignored by agent frameworks:

- Git-backed Beads as durable work state;
- ephemeral worker sessions with persistent identities and worktrees;
- formulas/molecules for tracked multi-step workflows and checkpoint recovery;
- Witness/Deacon/Dog watchdog layers, escalation, stall detection and a capacity governor;
- a Refinery merge queue that verifies, batches, isolates failures and can bisect;
- session discovery and predecessor handoff.[^gastown]

The trade-off is substantial operational surface: tmux, Dolt/Beads, worktrees, several daemon roles, a large bespoke vocabulary, and locally privileged agents. Rapid evolution raises migration and operator-training costs. Evidence is chiefly the implementation and author documentation.

**Best fit:** advanced local operators running many coding agents across independent work packages, with willingness to own the infrastructure and failure handling.

---

## 5. Coding and repair harnesses: what benchmarks do and do not show

### 5.1 The strongest lesson is simplicity, not swarm size

The SWE-bench website repository snapshot checked for this report was commit `15491f17ea8274f55686338291d7da27df4d1bd7` (4 March 2026). Its leaderboard data showed:

- **Verified:** Live-SWE-agent + Claude 4.5 Opus at 79.2%, tied with Sonar Foundation Agent; TRAE + Doubao-Seed-Code at 78.8%.
- **Bash-only:** mini-SWE-agent v2 + Claude 4.5 Opus at 76.8%; Gemini 3 Flash and MiniMax M2.5 at 75.8%.
- **Test split:** Sonar Foundation Agent at 52.62%, SAGE at 44.25%, and Rovo Dev at 41.98%.

These are benchmark submissions dated between 2025 and early 2026, not a live claim about July 2026 model leadership. The useful conclusion is architectural: a small bash-only harness can be competitive with far more elaborate systems. Harness complexity must earn its cost through reliability, governance, long-horizon state, or broader SDLC coverage—not by assumption.[^swebench-site][^mini]

### 5.2 Relevant research systems

- **SWE-agent / mini-SWE-agent:** establishes the agent-computer interface as a major variable and now provides a deliberately small baseline. Good for controlled evaluation and simple issue repair; not a project control plane.[^sweagent][^mini]
- **Live-SWE-agent:** lets the model construct and adapt parts of its own scaffolding at inference time. Its paper reports strong Verified and Multilingual results and no benchmark-specific tools or demonstrations. It is evidence that fixed hand-designed scaffolds may not always be optimal, not evidence that governance can be removed.[^live]
- **Trae Agent:** general tool-calling software-engineering harness with an academic report and competitive benchmark evidence. Useful as an open worker implementation; thinner on durable multi-run project control.[^trae]
- **Agentless:** demonstrates that localisation, repair and patch validation can work as a simpler staged pipeline without an autonomous tool loop. It is a valuable baseline against which expensive agentic designs should be compared.[^agentless]
- **AutoCodeRover:** combines spectrum-based fault localisation with AST/code search and repair. Technically important, but its current licence is source-available rather than open source.[^acr]
- **RepairAgent:** a recent, narrow Java/Defects4J specialist that compiles and tests each candidate, preserves detailed artifacts, and distinguishes merely plausible test-passing patches from patches judged correct. Its reported 164 correct fixes and ICSE 2025 paper make it useful verification research, but it is not a general issue-to-PR platform.[^repairagent]
- **Aider:** the strongest human-directed local edit/lint/test/undo loop in this comparison. Its tree-sitter repository map and architect/editor modes are useful worker components, but local execution is not sandboxed by default and there is no native webhook queue, organisation permission plane, or unattended PR lifecycle.[^aider]
- **Ralph-style loops:** repeatedly launch a fresh coding-agent context, select one small item from a durable plan, implement it, run project gates, commit and record progress. Git, the plan and progress files make the minimal pattern restartable and auditable. It lacks leases, a scheduler, a merge queue and intrinsic sandboxing, but is a strong operational baseline before adopting a swarm.[^ralph]

### 5.3 Benchmark limitations

SWE-bench measures whether a patch resolves repository tests for selected issues. It does not establish:

- requirement quality, stakeholder alignment or product value;
- safe credential and network handling;
- multi-week state durability;
- review quality, deployment safety or incident ownership;
- maintainability beyond the tests;
- cost-effectiveness in a developer’s own repository;
- resistance to benchmark contamination.

SWE-bench Pro was created because Verified had become too easy and susceptible to contamination; its launch evaluation reported the best tested model at 23% compared with 65% on Verified at that time. Treat this as a dated 2025 result, not a current leaderboard.[^swebench-pro]

The METR randomized trial provides an important counterweight. In early-2025 tools, 16 experienced open-source developers completed 246 tasks and were **19% slower** with AI tools, while believing they were faster. METR explicitly cautions that the result may not generalize to unfamiliar codebases, less experienced developers, or later tools. The point is not “AI never helps”; it is that perceived speed is not valid evaluation.[^metr]

---

## 6. Multi-agent and specification-driven methods

### 6.1 Multi-agent research systems

**MetaGPT** models standard operating procedures and role-specific artifacts; the original **ChatDev 1.x** models a virtual software company with communicating roles. Both helped establish artifact-mediated cooperation as a research direction. ChatDev 2.0 is now a materially different general zero-code workflow platform; the original software-company implementation remains on its legacy branch, so evaluations of the 2023 system should not be presented as evidence for the current platform.[^metagpt][^chatdev]

Production adoption should separate three hypotheses:

1. **Role prompts improve focus.** Often useful; inexpensive to test.
2. **Independent contexts reduce interference.** Useful when context can be cleanly partitioned.
3. **Concurrent autonomous agents improve outcomes.** Not established generally; coordination, duplicated exploration, merge conflicts and error propagation can erase gains.

There is positive but narrow evidence. AgentCoder reported that separating code and test generation improved HumanEval from 71.3% to 79.9% and MBPP from 79.4% to 89.9% versus its single-agent configuration. Magentic-One reported 31% lower GAIA validation performance when its planning/progress ledgers were removed and 21–39% drops when a specialised worker was removed. These results support independent test generation, explicit ledgers and genuinely distinct tool capabilities; they do **not** establish that more agents outperform an equal-tool, equal-compute frontier coding agent on repository-scale delivery.[^agentcoder][^magentic]

The MAST study assembled more than 1,600 annotated traces across seven multi-agent frameworks and identified 14 failure modes grouped under system-design issues, inter-agent misalignment, and task verification. Its taxonomy was developed from detailed analysis of 150 traces and reported high inter-annotator agreement (`κ = 0.88`). This supports explicit contracts, typed handoffs, deterministic gates and trace review—not more role-play.[^mast]

### 6.2 Specification systems

| System | Strength | Main limitation | Recommended use |
|---|---|---|---|
| OpenSpec | Lightweight, iterative, brownfield-oriented change folders; scenarios, design, tasks, apply/verify/archive; cross-repo Stores beta | Does not own execution, isolation or merge safety; verification warnings do not block archive | Default lightweight change contract for existing repositories |
| Spec Kit | Constitution, specification, clarification, plan, tasks, issues, implementation, convergence and policy presets/bundles | More ceremony; project calls goals experimental; no durable runtime | Regulated/large-team process where explicit traceability and organisational policy matter |
| BMAD-METHOD | Broad role/process templates and approachable guided planning | Prompt/method evidence dominates; role count can create ceremony without control-plane guarantees | Facilitation and artifact templates, not the execution core |

A specification layer adds the most value when artifacts become **machine-checkable contracts**: acceptance tests, schemas, invariants, threat models, migration checks and release criteria. Markdown volume alone is not assurance.

OpenSpec deliberately does not create branches, commits or worktrees, and two workers should not edit one change folder. Spec Kit can mark parallel-safe tasks and create GitHub issues, but likewise requires an external runtime to allocate isolated workers. This boundary is healthy when it is explicit.[^openspec][^speckit]

---

## 7. Framework and infrastructure layers

### 7.1 Agent frameworks

- **LangGraph:** low-level graph/state model with durable execution, memory, human-in-the-loop and observability integrations. Strong when the team wants explicit orchestration and accepts building repository semantics itself.[^langgraph]
- **Microsoft Agent Framework:** Microsoft’s successor path for AutoGen and Semantic Kernel agent capabilities. It provides agents, threads, workflows, checkpointing, middleware and telemetry across .NET/Python, but remains a framework rather than a coding control plane.[^maf]
- **PydanticAI:** typed dependencies/outputs, tools, graphs, durable-execution integrations and evaluation support. Strong for teams that want Python types and testable agent boundaries.[^pydantic]
- **CrewAI:** approachable “crews” plus flow orchestration and a commercial control plane. Good developer ergonomics; role-based vocabulary should not be mistaken for evidence that multi-agent execution is superior.[^crewai]
- **Temporal:** deterministic durable workflows, retries, timers, signals and long-lived state. The AI Cookbook demonstrates durable agent loops, retry handling and human approval. Temporal is the strongest reliability shell when an agent workflow must survive restarts and wait days for external events, but agent calls and side effects must be designed as activities with deterministic workflow code.[^temporal-ai]

### 7.2 Execution substrates

| Substrate | Best use | Key caveat |
|---|---|---|
| Kubernetes Agent Sandbox | Kubernetes-native Sandbox API and scalable isolated agent environments | Requires cluster engineering and an external orchestrator |
| E2B | Fast managed code/interpreter sandboxes with an open-source core | Managed-service dependency and cost/data-policy review |
| SWE-ReX | Reproducible local/remote shells and parallel benchmark execution across Docker/cloud backends | Research/runtime interface, not a hardened enterprise policy plane by itself |
| Daytona | SDKs and managed infrastructure | Former open platform moved out of public repo in June 2026; re-check deployment/licensing claims |
| Git worktrees | Cheap branch/filesystem separation | **Not a security sandbox**; same user, process, network and credentials unless separately constrained |

### 7.3 Review specialists

Post-PR review agents are valuable as **independent gates**, especially when they use a different prompt/model/context than the implementer. PR-Agent’s open implementation supports review, description, suggestions and several Git providers, but its own README now labels it a community-maintained legacy project. Prefer actively supported native/commercial review where policy and support matter, or keep the open tool narrowly scoped and pinned.[^pr-agent]

---

## 8. Evidence-based rankings by use case

These rankings answer “best for this operating model,” not “smartest model.”

### 8.1 Build or self-host a general coding-agent platform

1. **OpenHands stack** — broadest open coding/control architecture and strongest measured production evidence.
2. **Open SWE** — best open issue/thread-to-draft-PR reference implementation; fork and add hard CI policy.
3. **Hermes Kanban + coding worker** — best durable self-hosted work orchestration; compose with OpenHands, Codex/Claude CLIs, or another worker.
4. **Gas Town** — strongest local high-concurrency mechanics, but higher operator burden and weaker independent evidence.
5. **GitHub Agentic Workflows** — excellent if repository automation, not a general interactive platform, is the centre.

### 8.2 Buy a managed enterprise SDLC agent

1. **Devin** — broadest documented integrated lifecycle and managed parallel sessions.
2. **Factory** — particularly attractive for explicit planning, milestone validators and user-facing QA; Missions remain a research preview.
3. **GitHub Copilot cloud agent** — lowest-friction GitHub issue/branch/PR delegation and strong platform controls, but narrower orchestration.[^copilot-agent]

**Procurement rule:** run all finalists on the same private, representative task suite with fixed success criteria, human adjudication and fully loaded cost. Do not compare vendor-selected benchmark numbers.

### 8.3 GitHub-native governed automation

1. **GitHub Agentic Workflows** — best policy-as-code and safe-output architecture.
2. **Copilot cloud agent** — best first-party task-to-branch/PR worker.
3. **Open SWE** — best open Slack/Linear/GitHub-to-draft-PR reference implementation.
4. **OpenHands Automation** — best open/customisable worker integration.
5. **PR review specialist** — add as a gate, not as the main harness.

### 8.4 Large migrations and embarrassingly parallel maintenance

1. **Devin managed sessions** for managed/hybrid enterprise operation.
2. **Gas Town** for local self-operated fleets.
3. **Hermes Kanban** for transparent task graphs, specialised profiles and bounded autonomous runs.
4. **Factory Missions** where application-level validation scripts are excellent and research-preview risk is acceptable.

Parallelise by independent package/repository/module and assign explicit ownership. Do not split work merely because more agents are available.

### 8.5 Reproducible agent research and harness evaluation

1. **mini-SWE-agent + SWE-ReX** — minimal, inspectable and easy to compare.
2. **OpenHands SDK** — richer research and production bridge.
3. **Live-SWE-agent** — best candidate for research into adaptive scaffolding.
4. **Agentless** — essential non-agentic baseline.

### 8.6 Specification-driven brownfield development

1. **OpenSpec** — lightweight default.
2. **Spec Kit** — best for policy-heavy, traceable organisational processes.
3. **BMAD-METHOD** — useful facilitation library; do not make it the runtime control plane.

### 8.7 Build a bespoke regulated/long-running control plane

1. **Temporal + PydanticAI or LangGraph** — durable outer workflow, typed/graph agent activities.
2. **Microsoft Agent Framework + durable backend** — attractive for Microsoft/.NET estates and multi-agent application integration.
3. **Kubernetes Agent Sandbox** for execution, with an external state machine and policy service.

---

## 9. Reference architecture

```mermaid
flowchart TB
    A[Intake: issue, incident, roadmap item] --> B[Discovery and code-grounded analysis]
    B --> C[Versioned spec: outcomes, constraints, acceptance tests]
    C --> D[Human approval: scope, risk, budget]
    D --> E[Durable work graph / state machine]

    E --> F1[Worker lease 1]
    E --> F2[Worker lease 2]
    E --> FN[Worker lease N]

    subgraph Isolated execution
      F1 --> G1[Sandbox + branch/worktree + scoped identity]
      F2 --> G2[Sandbox + branch/worktree + scoped identity]
      FN --> GN[Sandbox + branch/worktree + scoped identity]
    end

    G1 --> H[Evidence bundle]
    G2 --> H
    GN --> H
    H --> I[Deterministic gates: build, tests, lint, SAST, policy, UI/API]
    I -->|fail| J[Typed failure + bounded retry / re-plan / escalate]
    J --> E
    I -->|pass| K[Independent agent review]
    K --> L[Human review / approval]
    L --> M[PR / merge queue / release]
    M --> N[Production signals and incident feedback]
    N --> O[Evaluation store + playbook/spec improvements]
    O --> B

    P[Event, cost, tool, file and decision telemetry] --- E
    P --- I
    P --- M
```

### 9.1 Required control-plane state

Use an explicit state machine such as:

`triage → specified → approved → ready → claimed → running → verifying → review → merge-ready → done`

with side states:

`blocked`, `needs-input`, `retry-wait`, `cancelled`, `failed`, `unknown`, `rolled-back`.

Each transition should record actor, timestamp, input/output hashes, attempt, model/harness version, budget, environment identity, code revision, evidence links and residual risk.

### 9.2 Worker contract

Every worker lease should include:

- immutable task ID and bounded scope;
- repository/revision and isolated branch/worktree/sandbox;
- explicit allowed tools, network destinations and credential capabilities;
- acceptance criteria and required verification commands;
- cost/time/iteration budget and heartbeat;
- typed completion, block and failure outputs;
- prohibition on merge, release or production write unless separately approved.

Completion is a **claim**, not a fact. The control plane should only move to review after it independently verifies the evidence.

### 9.3 Context architecture

Separate context into four stores:

1. **Repository truth:** current source, tests, manifests, project instructions.
2. **Work truth:** task/spec/plan/dependencies/comments and prior attempts.
3. **Procedural truth:** versioned skills/playbooks and policy.
4. **Observational truth:** traces, costs, failures, reviewer decisions and production signals.

Do not let conversational memory silently override repository or work truth. Retrieve the smallest relevant slice and cite its source/version.

### 9.4 Security architecture

- Default worker token is read-only; use capability-scoped write operations.
- Broker short-lived credentials per task; never inject a broad developer token into every worker.
- Restrict egress and log attempted destinations.
- Treat issue text, repository files, web pages and tool output as untrusted input.
- Separate implementer and validator identities/contexts.
- Pin tools/actions/images and produce an SBOM where applicable.
- Prefer disposable sandboxes; use worktrees only as change isolation.
- Require human approval for new dependencies, secret access, schema migrations, destructive operations, merge/release and production changes.

### 9.5 Recovery architecture

Use leases and heartbeats rather than “agent says it is working.” On expiry:

1. inspect whether external side effects occurred;
2. mark the attempt `unknown` if that cannot be proven;
3. never blindly replay non-idempotent actions;
4. create a new attempt from durable state and preserved evidence;
5. stop after a bounded number of equivalent failures and escalate with a concise diagnostic.

---

## 10. Recommended adoption path

### Phase 0 — establish a baseline

- Select 30–100 representative tasks across bug fixes, small features, tests, docs, migrations, reviews and incidents.
- Capture human effort, lead time, rework, escaped defects and review burden without the new harness.
- Define pass/fail criteria before running an agent.

### Phase 1 — one worker, hard gates

- Start with a single capable worker in a disposable sandbox.
- Require a versioned task/spec, tests and a PR; prohibit autonomous merge.
- Record full trajectory, costs, model/harness versions and human corrections.
- Compare against a simple baseline such as mini-SWE-agent or a direct coding CLI.

### Phase 2 — durable work control

- Add a task state machine (Hermes Kanban, GitHub workflow state, Temporal, or equivalent).
- Add typed blocks, retries, leases, idempotency, and human approval.
- Make deterministic checks authoritative over prose summaries.

### Phase 3 — independent verification

- Add a separate validator context/model and repository-native CI.
- Use mutation tests or hidden acceptance tests on a subset to detect test gaming.
- Track false completion, review rework and escaped defects—not just agent completion rate.

### Phase 4 — bounded parallelism

- Parallelise only tasks with explicit non-overlapping ownership.
- Start with 2–3 workers and a merge queue.
- Measure throughput against conflict/rework/cost; revert to sequential when parallelism loses.
- Add circuit breakers for repeated failures, cost spikes and queue churn.

### Phase 5 — extend across the SDLC

- Connect incident, dependency, documentation and maintenance triggers.
- Feed reviewer corrections and failure taxonomies into versioned playbooks.
- Keep release/production permissions as a separate control boundary.

### Suggested composable stacks

**Open/self-hosted:** OpenSpec or Spec Kit → Hermes Kanban or Gas Town → OpenHands/Trae/mini workers → Kubernetes Agent Sandbox/E2B/SWE-ReX → GitHub Actions/`gh-aw` → independent review and human merge.

**Managed enterprise:** Ask/code search + Devin or Factory → organisation task/approval system → isolated managed workers → native CI/security gates → human merge/release → internal evaluation warehouse.

**Bespoke regulated:** requirements/traceability store → Temporal workflow → PydanticAI/LangGraph/MAF agent activities → Kubernetes Agent Sandbox → signed evidence bundle → policy engine and human approvals → controlled CI/CD.

---

## 11. Failure modes and anti-patterns

1. **Swarm before state machine:** adding agents before task ownership, durability and gates multiplies ambiguity.
2. **Shared checkout concurrency:** parallel agents in one working tree create races and destroy attribution.
3. **Chat as source of truth:** context compression or process death erases decisions and blocks safe recovery.
4. **Self-certified completion:** the implementer’s “tests pass” summary is not evidence.
5. **Unbounded retry:** repeatedly feeding the same failure to the same model wastes money and can repeat side effects.
6. **Recursive delegation without quotas:** depth × breadth produces explosive cost and weak accountability.
7. **Role theatre:** labels such as architect, reviewer and CEO do not create independent evidence or permissions.
8. **Benchmark monoculture:** optimizing SWE-bench can worsen real workflow fit, security and maintainability.
9. **Worktree-as-sandbox:** Git isolation is not process, network, secret or host isolation.
10. **Broad standing credentials:** a prompt-injected worker should not inherit a human’s full source, cloud and production access.
11. **Automatic merge because CI is green:** tests are incomplete specifications; high-impact changes need risk-based review.
12. **No “unknown” state:** after a crash, falsely choosing success or failure can duplicate irreversible actions.
13. **Opaque cost reporting:** per-completion cost hides failed attempts, review burden, CI consumption and rework.
14. **Learning from unadjudicated trajectories:** successful-looking runs can encode bad practice; only reviewed outcomes should update playbooks.

---

## 12. Decision checklist

Before adopting a system, require a live demonstration of the following:

- Kill a worker mid-task; show exactly what resumes and what becomes unknown.
- Inject malicious instructions through an issue and repository file; show permission/network/secret boundaries.
- Run two conflicting tasks; show ownership and merge conflict handling.
- Make tests fail repeatedly; show typed diagnosis, bounded retry and escalation.
- Change requirements mid-run; show artifact and task-graph revision rather than hidden chat drift.
- Audit who approved a risky command, dependency, merge and release.
- Reproduce a claimed completion from checkout, environment and evidence hashes.
- Export per-task model, sandbox, CI, human review and rework costs.
- Swap model/provider without losing state or changing policy semantics.
- Remove the vendor/service; show which specifications, traces, tasks and code remain portable.

If a product cannot demonstrate these, treat it as an assistant with automation—not a trustworthy SDLC control plane.

---

## 13. Maintenance and activity snapshot

The following repository signals were checked on **25 July 2026** using repository feeds and release/star badges. Values are rounded and should be refreshed before procurement; they indicate ecosystem activity, not quality.

| Repository | Approx. stars | Latest release observed | Latest commit observed |
|---|---:|---|---|
| NousResearch/hermes-agent | 220k | v2026.7.20 | 2026-07-25 |
| OpenHands/OpenHands | 68k | 1.4.0 | 2026-07-24 |
| OpenHands/software-agent-sdk | 2.3k | 1.14.0 | 2026-07-24 |
| github/gh-aw | 6.2k | 0.71.4 | 2026-07-25 |
| gastownhall/gastown | 15k | 0.7.5 | 2026-07-25 |
| SWE-agent/mini-swe-agent | 10k | 2.0.0 | 2026-07-24 |
| SWE-agent/SWE-agent | 19k | — | 2026-07-14 |
| OpenAutoCoder/live-swe-agent | 1.2k | 1.0.0 | 2026-07-22 |
| bytedance/trae-agent | 15k | 0.3.3 | 2026-06-18 |
| microsoft/agent-framework | 9.3k | 1.0.0rc3 | 2026-07-24 |
| langchain-ai/langgraph | 25k | 1.0.9 | 2026-07-25 |
| pydantic/pydantic-ai | 16k | 1.59.0 | 2026-07-25 |
| crewAIInc/crewAI | 44k | 1.8.1 | 2026-07-17 |
| github/spec-kit | 70k | 0.12.0 | 2026-07-24 |
| Fission-AI/OpenSpec | 27k | 1.2.0 | 2026-07-25 |
| bmad-code-org/BMAD-METHOD | 46k | 6.0.4 | 2026-07-24 |
| kubernetes-sigs/agent-sandbox | 5.3k | 0.1.0 | 2026-07-25 |
| e2b-dev/E2B | 11k | 2.12.1 | 2026-07-25 |
| SWE-agent/SWE-ReX | 542 | 1.4.1 | 2026-07-24 |

The unusually high velocity and future-stamped package versions in this snapshot make exact pinning essential. Evaluate a named release/commit; never procure “the latest” as though it were a stable architecture.

---

## 14. Sources

[^openhands]: OpenHands repository and current product split, <https://github.com/OpenHands/OpenHands>.
[^openhands-sdk]: OpenHands Software Agent SDK, <https://github.com/OpenHands/software-agent-sdk>.
[^openhands-v1]: Wang et al., “OpenHands: An Open Platform for AI Software Developers as Generalist Agents,” V1 architecture/production report, <https://arxiv.org/abs/2511.03690>.
[^open-swe]: LangChain, Open SWE repository, architecture and operational documentation, <https://github.com/langchain-ai/open-swe>.
[^devin-advanced]: Devin, “Advanced Capabilities” (managed Devins, session analysis, playbooks, knowledge and schedules), <https://docs.devin.ai/work-with-devin/advanced-capabilities>.
[^devin-when]: Devin, “When to Use Devin,” <https://docs.devin.ai/essential-guidelines/when-to-use-devin>.
[^factory-missions]: Factory, “Factory Missions,” <https://docs.factory.ai/features/missions/overview>.
[^factory-planning]: Factory, “Planning & Validation,” <https://docs.factory.ai/features/missions/planning>.
[^gh-aw]: GitHub Agentic Workflows repository and guardrail overview, <https://github.com/github/gh-aw>.
[^hermes-kanban]: Hermes Agent, “Kanban — Multi-Agent Profile Collaboration,” <https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban>.
[^hermes-delegation]: Hermes Agent, “Subagent Delegation,” <https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation>.
[^hermes-cron]: Hermes Agent, “Scheduled Tasks,” <https://hermes-agent.nousresearch.com/docs/user-guide/features/cron>.
[^hermes-security]: Hermes Agent, “Security,” <https://hermes-agent.nousresearch.com/docs/user-guide/security>.
[^gastown]: Gas Town repository and architecture, <https://github.com/gastownhall/gastown>.
[^mini]: mini-SWE-agent repository, <https://github.com/SWE-agent/mini-swe-agent>.
[^swerex]: SWE-ReX repository, <https://github.com/SWE-agent/SWE-ReX>.
[^speckit]: GitHub Spec Kit repository and process, <https://github.com/github/spec-kit>.
[^openspec]: OpenSpec repository and artifact-guided workflow, <https://github.com/Fission-AI/OpenSpec>.
[^temporal-ai]: Temporal AI Cookbook, <https://docs.temporal.io/ai-cookbook>.
[^langgraph]: LangGraph repository, <https://github.com/langchain-ai/langgraph>.
[^maf]: Microsoft Agent Framework repository, <https://github.com/microsoft/agent-framework>.
[^pydantic]: PydanticAI repository, <https://github.com/pydantic/pydantic-ai>.
[^metagpt]: Hong et al., “MetaGPT: Meta Programming for Multi-Agent Collaborative Framework,” <https://arxiv.org/abs/2308.00352>.
[^chatdev]: Qian et al., “Communicative Agents for Software Development” (ChatDev), <https://arxiv.org/abs/2307.07924>; current platform and legacy 1.0 branch, <https://github.com/OpenBMB/ChatDev>.
[^agentcoder]: Huang et al., “AgentCoder: Multi-Agent-based Code Generation with Iterative Testing and Optimisation,” <https://arxiv.org/abs/2312.13010>.
[^magentic]: Fourney et al., “Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks,” <https://arxiv.org/abs/2411.04468>.
[^mast]: Cemri et al., “Why Do Multi-Agent LLM Systems Fail?” <https://arxiv.org/abs/2503.13657>.
[^sweep]: Sweep repository status/README, <https://github.com/SweepAI/sweep>.
[^pr-agent]: PR-Agent repository and current maintenance notice, <https://github.com/the-pr-agent/pr-agent>.
[^acr]: AutoCodeRover repository and current source-available licence, <https://github.com/AutoCodeRoverSG/auto-code-rover>.
[^daytona]: Daytona repository and June 2026 source-availability notice, <https://github.com/daytonaio/daytona>.
[^ruflo]: Ruflo/Claude Flow repository, <https://github.com/ruvnet/ruflo>.
[^swebench-site]: SWE-bench website/leaderboard repository, snapshot commit `15491f17ea8274f55686338291d7da27df4d1bd7`, <https://github.com/SWE-bench/swe-bench.github.io>.
[^sweagent]: Yang et al., “SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering,” <https://arxiv.org/abs/2405.15793>.
[^live]: Xia et al., “Live-SWE-agent: Can Software Engineering Agents Self-Evolve on the Fly?” <https://arxiv.org/abs/2511.13646>.
[^trae]: Trae Agent repository and technical report, <https://github.com/bytedance/trae-agent> and <https://arxiv.org/abs/2507.23370>.
[^agentless]: Xia et al., “Agentless: Demystifying LLM-based Software Engineering Agents,” <https://arxiv.org/abs/2407.01489>.
[^repairagent]: RepairAgent repository and ICSE 2025 paper, <https://github.com/sola-st/RepairAgent> and <https://arxiv.org/abs/2403.17134>.
[^aider]: Aider repository and documentation, <https://github.com/Aider-AI/aider>.
[^ralph]: Geoffrey Huntley, “Ralph,” <https://ghuntley.com/ralph/>; concrete MIT implementation, <https://github.com/snarktank/ralph>.
[^swebench-pro]: Scale AI, “SWE-Bench Pro,” 2025 launch analysis, <https://scale.com/blog/swe-bench-pro>.
[^metr]: METR, “Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity,” 10 July 2025, <https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/>.
[^crewai]: CrewAI repository, <https://github.com/crewAIInc/crewAI>.
[^copilot-agent]: GitHub, “About GitHub Copilot cloud agent,” <https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent>.
