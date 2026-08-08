# Agentic Engineering as a Team System
## Handover document

**Author:** Oleg Yunin — [oayunin@gmail.com](mailto:oayunin@gmail.com)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  

**Status:** working framework / design direction  
**Audience:** Engineering Managers, senior ICs, technical leaders, and people designing AI-native engineering workflows  
**Scope:** primarily the **agenticity of the interaction between EMs and ICs**, not individual IC agent usage

**Important:** this is a working synthesis, not an established industry standard. The glossary marks concepts whose meaning is specific to this framework.

---

## 1. Why this document exists

Most discussions about AI adoption in software engineering stop too early.

They ask questions such as:

- Does an engineer use AI autocomplete?
- Can an engineer ask an agent to implement a function?
- Can an engineer delegate an issue to a coding agent?
- Can an engineer orchestrate several coding agents?

Those are useful questions, but they describe **individual-contributor agenticity**: how much of an IC's own work can be delegated to AI.

That is only one layer.

There are at least three different problems:

1. **IC agenticity**  
   How an individual engineer delegates engineering work to agents.

2. **EM agenticity**  
   How an Engineering Manager delegates their own management and leadership work to agents.

3. **Agenticity of the EM–IC interaction**  
   How agentic EMs and agentic ICs work together as one engineering system.

The third problem is the main subject of this document.

The motivating belief is simple:

> A strong engineering team with a leader, where all participants can use agents, should be able to outperform the same number of isolated agentic individuals over the long term.

This is not guaranteed automatically.

In fact, naive AI adoption has a strong tendency to do the opposite: it makes each individual faster while leaving the coordination model unchanged. The result can be several very productive human-agent islands that produce more code, more local decisions, more hidden context, more divergence, and more coordination work.

The purpose of the framework below is to make sure that **individual agency compounds into team agency** rather than fragmenting it.

---

## 2. Glossary of working concepts

This document uses some familiar engineering words in a more specific way, and it also introduces several working terms that are not established industry vocabulary. The definitions below are part of the framework, not claims that the industry already uses these terms this way.

A good rule for reading the document is: **if a word determines who may act, why work exists, what humans must review, or what the system is allowed to infer, treat it as a precise term rather than casual prose.**

### Agenticity

**Agenticity** is a working term for the degree to which work can be delegated to agents while preserving intent, authority, feedback, and accountability.

It is not the same as "how much AI is used." A person who asks ChatGPT many questions may have high AI usage but low agenticity if they still execute and coordinate everything themselves.

### IC agenticity

How much of an individual contributor's own engineering work can be delegated to agents.

**Example:** an engineer moves from asking for code snippets to giving a coding agent a repository-level objective, letting it investigate, implement, test, and return evidence for review.

This is intentionally **not** the main subject of this document.

### EM agenticity

How much of an Engineering Manager's own management and leadership work can be delegated to agents.

**Example:** instead of manually reading twenty project updates before a weekly review, an EM asks an agent to collect evidence, detect changes and risks, and prepare a concise briefing that the EM validates.

This is also distinct from the main subject.

### EM–IC interaction agenticity

A working term invented in this discussion for the maturity of the **interface between agentic managers and agentic engineers**.

The question is not "does the EM use AI?" or "does the IC use AI?" It is:

> Can EMs, ICs, and agents operate as one team system without humans becoming manual message buses between private agent workflows?

**Example:** an EM defines a reliability objective with constraints. An IC uses a local coding agent. A research agent finds an architectural conflict. The conflict, evidence, and decision options appear in shared state, so the EM or Staff IC can make the decision without asking the IC to reconstruct the whole private agent session.

### Team agency

The team's ability to pursue difficult objectives as a coherent system of humans and agents.

This is the optimization target of the framework. It is deliberately different from the sum of individual productivity gains.

**Example:** three engineers each producing twice as many PRs is not necessarily higher team agency if their agents create incompatible designs and all integration knowledge remains private.

### Objective

The outcome the system is trying to achieve. An objective says **what should become true**, not merely what action to perform.

**Example:** `Customer exports work reliably again` is an objective. `Change ExportService.retry()` is a task.

### Intent

The reason the objective matters and the meaning that should survive decomposition.

**Example:** `Keep checkout available during partial inventory failures` is intent. It helps downstream humans and agents choose between otherwise plausible technical solutions.

### Context

Information needed to interpret an objective or decision correctly: architecture, history, product behavior, constraints, previous decisions, current telemetry, customer evidence, and so on.

Context is useful information. It is not automatically authoritative; a stale wiki page may be context but poor evidence.

### Shared state

The team-visible, authoritative representation of relevant work: objectives, work items, decisions, evidence, ownership, status, policies, and dependencies.

**Example:** the fact that a retry strategy was approved should not exist only in one Claude transcript. It should materialize in an ADR, decision record, issue, or other canonical artifact accessible to the team and its agents.

### Shared execution substrate

The common environment through which humans and agents contribute to team objectives: shared state, tools, policies, identity/permission boundaries, and reusable execution capabilities.

This does **not** require every agent to be shared. A local coding agent, a private EM preparation agent, and a reusable team research agent can all participate in the same substrate if team-relevant outcomes converge into shared state.

### Authority

The right to make a class of decisions or perform a class of actions.

Authority is not the same as capability. An agent may be technically capable of deleting a production database and still have zero authority to do so.

**Example:** a coding agent may have authority to choose an internal helper library from the approved stack, but must escalate a public API contract change to a human technical owner.

### Decision owner

The role or person who has authority and accountability for a particular decision.

**Example:** an IC can analyze whether a migration increases operational risk, but the service owner may be the decision owner for accepting that risk.

### Delegation contract

The semantic package that makes delegation safe and useful. It normally includes:

- objective and intent;
- success criteria;
- relevant context;
- constraints;
- authority boundaries;
- evidence expectations;
- escalation conditions.

**Example:** `Reduce export failures below 0.1%; do not change the public CSV format; you may refactor internal code; escalate any required schema migration; prove the result with production-like tests.`

### Evidence

Information used to support a claim, recommendation, or decision.

**Example:** `31% of failures in the last seven days are timeout-related` is a claim; the linked query, logs, and analysis are its evidence.

Evidence should be distinguishable from assumptions and opinions.

### Provenance

Where a piece of information, requirement, objective, or decision came from.

**Example:** `Preserve CSV column order` may have provenance `enterprise contract ACME-2024`, rather than "someone remembers that customers care about it."

Provenance answers **where this came from and why we should trust or respect it**.

### Decision lineage

The causal chain that connects an objective to assumptions, evidence, decisions, sub-objectives, and actions.

**Example:** `reduce checkout failures` → `timeouts are the dominant cause` → `choose availability over strict consistency` → `use asynchronous reservation reconciliation`.

### Backward provenance

The part of decision lineage that answers:

> Why did this work or decision appear?

**Example:** a migration exists because a previous reliability decision made the old storage model unacceptable.

### Consequence

A material effect that is expected to follow from a decision.

Consequences may be desirable, undesirable, certain, uncertain, reversible, or irreversible.

**Example:** choosing eventual consistency may improve availability but create a reconciliation process and allow temporary overselling.

### Forward consequence lineage / impact graph

The downstream chain of expected effects of a decision.

It answers:

> If we choose this, what does it make true, false, easier, harder, required, or impossible later?

**Example:** `choose synchronous write path` → `checkout depends on inventory latency` → `latency budget tightens` → `provider outage can block purchase`.

### Uncertainty

A relevant fact, model, assumption, or outcome that is not known well enough to treat as settled.

Uncertainty is not failure. Hiding it is failure.

**Example:** `We know option B improves availability, but we do not yet know the operational cost of reconciliation.`

A mature decision package shows this explicitly rather than presenting an overconfident recommendation.

### Reversibility

How difficult or costly it is to undo a decision and its consequences.

**Example:** choosing a UI label is highly reversible. Migrating customer identifiers into a new irreversible format is not.

Reversibility should influence how much authority can safely be delegated.

### Cost of delay

The cost of postponing a decision or piece of work.

**Example:** waiting two days to choose a naming convention may cost almost nothing; waiting two days to decide whether to roll back a failing migration may be expensive.

### Organizational decision observability

The ability to understand meaningful organizational decisions made by humans and agents: what was decided, why, by whom or what, under what authority, using what evidence, with what remaining uncertainty, and with what expected consequences.

**Example:** seeing `agent session succeeded` is execution observability. Seeing `retry policy changed because objective R-17 prioritizes availability; evidence Q42; reversible by config rollback` is organizational decision observability.

### Operational interpretability

The practical ability to understand and steer system behavior without needing access to a model's hidden reasoning.

The target is causality, state, evidence, authority, and impact—not token-by-token chain of thought.

### Controllability / meaningful intervention boundary

The ability of an authorized human to intervene at a level that matters: pause an objective, narrow authority, reject a decision, redirect a plan, roll back a reversible consequence, or take over work.

**Example:** a human does not need a stop button for every generated line of code. They do need a safe way to pause a database-migration subtree before it crosses an irreversible boundary.

### Human attention budget

The amount of human judgment an objective may reasonably consume.

It is a planning resource, not merely a notification limit.

**Example:** an initiative may allow roughly 30 minutes/week of EM decisions. If the proposed decomposition predicts three hours/week of EM questions, the system should reconsider the approach rather than simply queueing the questions.

### Escalation economics

Reasoning about whether asking a human is worth the cognitive cost and delay it consumes.

**Example:** asking an EM whether a timeout should be 10 or 15 seconds is low-value if a technical principle can resolve it locally. Asking the EM to choose between two product-level reliability strategies may have high value.

### Aggregation

Putting related questions together.

**Example:** ten timeout questions become one list of ten timeout questions.

This reduces interruption but does not necessarily reduce decision work.

### Decision compression

Replacing many low-level decisions with fewer decisions.

**Example:** ten timeout values are replaced by one rule: interactive operations in this class must fail within ten seconds.

### Reframing / abstraction

Changing the problem representation so many low-level uncertainties become consequences of a smaller number of high-level choices.

**Example:** instead of deciding Redis vs DB, retry counts, fallback behavior, and several timeout values independently, first decide whether the subsystem prioritizes availability or strong consistency under partial failure.

### Decision leverage

How much downstream uncertainty is removed by one unit of human judgment.

**Example:** approving a naming choice has low leverage. Approving a reliability principle that determines twenty implementation choices has high leverage.

### Decision package

A prepared unit of human judgment. It should normally contain:

- the parent objective;
- the decision to make;
- why the decision is needed now;
- relevant provenance and evidence;
- options;
- a recommendation;
- consequences of each option;
- uncertainty;
- reversibility;
- authority / decision owner;
- cost of delay.

**Example:** rather than `What should we do about inventory failures?`, present `A: strong consistency, B: eventual consistency; recommend B; here is why, what each choice causes, what we still do not know, and which downstream ambiguities each resolves.`

### Attention-aware planning

Planning that predicts demand for human judgment and changes decomposition or strategy when that demand is too expensive.

**Example:** a plan that creates 40 product questions is rejected before execution and sent back to reframing to find two higher-level product decisions.

### Human Decision Plane

A working concept for the layer that allocates scarce human judgment across objectives and uncertainties.

It manages attention budgets, decision queues, decision authority, reframing, decision packages, and decision leverage.

**Example:** execution agents may be ready to continue, but the Decision Plane notices that three branches all depend on the same product principle and asks for that one principle first.

### Intent provenance

Where an objective or requirement came from and how authoritative it is.

**Example:** `keep invoice generation above 99.9%` comes from an agreed SLO owned by Finance Platform, last reviewed in July.

### Intent integrity

The property that the system preserves real organizational intent and does not silently manufacture missing intent.

**Example:** if nobody knows why a legacy export format must be preserved, the system may investigate and propose hypotheses, but should keep `strategic justification: UNKNOWN` until a legitimate owner establishes it.

### Orphan work

Work that exists operationally but has weak, missing, stale, or unknown intent/ownership.

**Example:** a monthly manual data repair job that everyone performs because "we always have," but nobody can identify the process owner or requirement.

### Sense-making loop

The loop that turns signals, bugs, fragmented requests, and ambiguity into a better model of the problem before execution.

**Example:** 50 support tickets are clustered into one broken permissions workflow and two product decisions, instead of becoming 50 implementation tasks.

### Execution loop

The loop that performs work after intent is sufficiently clear: delegation → execution → verification.

### Canonical-state principle

Manual and agent paths modify the same organizational objects instead of creating parallel realities.

**Example:** whether a Jira issue is typed by an IC or drafted by an agent, downstream systems see the same work-item type and the same fields.

### Interaction-mode invariance

Where authority and risk allow it, the same organizational operation can be performed directly by a human or through an agent without changing the semantic contract.

**Example:** `collect evidence for incident X` can be done manually or by an agent; the output is still evidence attached to incident X.

### Proportional sophistication / sophistication on demand

Use only as much agentic machinery as the context needs, while keeping more powerful mechanisms available.

**Example:** `turn off an unused old server after verifying zero traffic` may be a tiny manually created task. A multi-region authorization redesign may justify RAG, MCP queries, several agents, a sense-making loop, and formal decision packages.

### Role fungibility

At the operation level, execution can move between humans and agents when capability, authority, risk, and policy allow it.

This does not mean humans and agents are equivalent people.

### Interaction substitutability

A workflow property: replacing a human executor with an agent—or an agent with a human—does not require redefining the downstream process because both obey the same contract and write to the same canonical state.

---

## 3. Core invariants / “constitution”

These invariants are the value system of the framework. The maturity ladder is only useful if every level preserves them.

### 1. Team capability is the optimization target

> Individual agent productivity is a means, not the goal.

A change that doubles one IC's output while damaging shared context or creating integration load may be a local productivity win and a team-system loss.

### 2. Individual agency should compound into shared agency

> Agentic work should strengthen shared objectives, shared context, collective judgment, and team learning.

Team-relevant knowledge should not terminate inside private agent sessions.

### 3. One architecture exists from the beginning

> Higher maturity formalizes, automates, scales, and closes feedback loops that already exist in simple form at lower levels.

An early team's informal attention limit and a mature system's computed attention budget are two implementations of the same concept.

### 4. Delegate objectives, not just tasks

> Preserve intent while allowing autonomy in how the outcome is achieved.

The smaller and more reversible the work, the lighter the objective description can be.

### 5. Team-relevant work belongs to the shared system; agents do not all need to be shared

> Personal, role-scoped, and shared agents are all legitimate. What must not become private is the organizational state required by the team.

An EM's 1:1 preparation agent may remain private. A decision to change on-call ownership that comes out of that work must become shared.

### 6. Humans and agents share one canonical state

> There is not a separate "human reality" and "agent reality."

The same objective, decision, evidence, and work-item types should survive regardless of who created them.

### 7. Autonomy must not outrun legibility

> We must be able to understand meaningful state, causality, authority, and evidence.

This is organizational observability, not access to hidden chain-of-thought.

### 8. Autonomy must not outrun controllability

> Authorized humans need meaningful intervention boundaries proportional to risk and reversibility.

A human does not need to approve every code edit. They do need a safe point to pause or redirect a risky migration before an irreversible step.

### 9. Autonomy must not outrun decision capacity

> Human judgment is scarce and should be budgeted and spent at high leverage.

If a decomposition produces more valid questions than humans can answer, redesign the decomposition instead of building a larger escalation queue.

### 10. Autonomy must not outrun intent quality

> Unknown intent remains unknown until repaired; the system must not manufacture certainty.

Agents may infer hypotheses, not silently promote them into organizational truth.

### 11. Escalate decisions, not confusion

> Human-facing escalations should be well-formed decision packages with options, recommendation, provenance, uncertainty, consequences, and authority.

### 12. Reframe before flooding humans

> When decomposition creates excessive decision demand, move up in abstraction and seek high-leverage principles.

Ten leaf questions may be evidence that one parent decision is missing.

### 13. Manual and agent interaction are both first-class

> People can contribute directly or through agents at every layer and maturity level.

Agents accelerate the organizational protocol; they are not a prerequisite for using it.

### 14. Complexity is optional

> High maturity means sophisticated mechanisms are available, not compulsory.

A mature system should be able to use RAG, MCP, multi-agent planning, and formal decision packages—and still allow a direct edit when that is the right interface.

### 15. Small work should remain small

> A six-word task is correct when six words are enough.

Maturity must not impose a complexity tax on trivial, low-risk, well-understood work.

---

## 4. The central design principle

The system should optimize for:

> **the capability of the team as a whole to achieve difficult objectives**

not for:

> the sum of local productivity gains of individual ICs and EMs.

In rough notation, the target is not:

`Σ productivity(person + personal agents)`

but:

`capability(team of humans + agents)`

These are not the same function.

A team can have extremely productive individuals and still be a weak system if:

- important context is private;
- each person has their own agent memory;
- decisions are made locally and are hard to reconstruct;
- different agents solve the same problem differently;
- product or architectural intent gets lost during decomposition;
- humans become message buses between their agents;
- the organization creates work faster than it can make decisions;
- nobody can explain why a particular change exists;
- the system is productive but no longer controllable.

This creates a permanent design pressure:

> **Any increase in individual agency should also increase, or at least preserve, shared team agency.**

If a new AI workflow makes one person faster but makes the team's shared state, decision quality, legibility, or coordination worse, it should not be considered a maturity improvement in this framework.

---

## 5. What the system should look like conceptually

The end-state architecture is not "every person has a better personal agent."

It is closer to this:

```mermaid
flowchart TD
    HI[Human intent] --> O[Objective]
    O --> C[Constraints]
    O --> A[Authority]
    O --> B[Human attention budget]
    C --> SM[Sense-making]
    A --> SM
    B --> SM
    SM --> CP[Conceptual plan]
    CP --> D[Delegation]
    D --> H[Humans]
    D --> AG[Agents]
    H --> SS[Shared state]
    AG --> SS
    SS --> DE[Decisions and evidence]
    DE --> OE[Outcome evaluation]
    OE --> CONT[Continue]
    OE --> RP[Replan]
    OE --> RF[Reframe]
    RP --> CP
    RF --> SM
```

Across all of this, the system must preserve:

- objective and intent;
- authority boundaries;
- shared context;
- decision provenance;
- decision consequences;
- observability;
- controllability;
- human attention economics.

This is the architecture from the beginning.

The maturity ladder should **not** introduce these ideas one by one as unrelated inventions. At early stages, many of them exist in simple, manual, informal forms. At later stages, the same concepts become more structured, machine-readable, automated, adaptive, and autonomous.

That distinction is crucial.

---

## 6. One architecture, progressively realized

The maturity model should behave more like a Taylor approximation or a Strangler Fig migration than like "draw the rest of the owl."

A bad maturity model looks like this:

- L0: people use Jira;
- L1: now we add shared context;
- L2: now we discover objectives;
- L3: now we add shared agents;
- L4: suddenly there is governance;
- L5: suddenly human attention matters.

That would train the organization into the wrong mental model at the lower levels and then require conceptual rewrites later.

A better model is:

> All important primitives exist from the beginning. Higher maturity means that the system implements them more explicitly, more consistently, more automatically, and at larger scale.

For example, a human-attention budget at an early stage may simply be:

> "This initiative should not consume more than about one hour of EM decision time per week. If it starts producing more questions than that, stop and revisit the approach."

At a later stage, the exact same idea may become:

```text
EM judgment budget: 60 min/week
forecast demand: 185 min/week

result:
- reject current decomposition
- enter reframing mode
- search for higher-leverage decisions
```

The concept did not change. Its implementation became more formal and more autonomous.

The same should be true for objectives, shared context, provenance, delegation, human control, and agent execution.

---

## 7. The first enemy: gravity toward IC agenticity

AI tools naturally optimize a local loop:

```mermaid
flowchart TD
    H[Human] --> A[Personal agent]
    A --> O[Local output]
```

This is useful, but it creates a strong gravitational pull toward an organization that looks like this:

```mermaid
flowchart LR
    I1[IC1 + agents] --> O1[Lots of local output]
    I2[IC2 + agents] --> O2[Lots of local output]
    I3[IC3 + agents] --> O3[Lots of local output]
    EM[EM + agents] --> O4[Lots of management output]
```

The system may become locally faster but globally worse.

Typical symptoms:

- "my Claude", "my context", "my conclusions";
- important reasoning remains inside private sessions;
- the same problem is rediscovered by several people;
- the same policy is interpreted differently;
- agents inherit different versions of the truth;
- the EM sees only what ICs manually summarize;
- ICs see only the piece of managerial context manually forwarded to them;
- coordination cost grows with execution capacity.

The desired direction is:

```text
our objective
our context
our decisions
our evidence
our execution capacity
```

This means the system should treat agents as part of a **shared team execution capability**, even before there is technically a shared agent pool.

A useful invariant is:

> **Person-launched does not imply person-owned.**

An IC may start a Claude Code session, but organizationally that session should be understood as working for an objective, consuming shared context, and producing artifacts and decisions that belong to the team.

---

## 8. Objectives, not tasks

One of the strongest design choices is to change the unit of delegation.

A naive workflow delegates tasks:

> "Implement endpoint X."

A stronger workflow delegates an objective:

> "Make customer export reliable again."

An even stronger delegation object carries enough information to preserve intent while allowing the delegatee to decide how:

```text
Objective
Why / intent
Success criteria
Constraints
Relevant context
Authority
Escalation conditions
Evidence required
```

This is useful regardless of whether the delegatee is:

- an IC;
- an EM;
- an agent;
- a group of agents;
- another team;
- a human-agent combination.

That is why the framework treats good delegation as **agent-agnostic**.

The same delegation principles should work for:

- human → human;
- human → agent;
- agent → human;
- agent → agent.

The system should not need a different management philosophy just because one link in the chain is an AI system.

---

### Why objectives matter

Tasks encode *what to do*.

Objectives encode *what outcome matters*.

If an agent receives only a task, it can optimize the task while violating the reason the task existed.

If a person receives only a task, the same problem exists, but humans are more likely to recover missing intent from background knowledge, conversations, and organizational history.

Agents are less forgiving of missing context.

The more autonomous the execution becomes, the more important it is that the system carries:

- why;
- desired outcome;
- constraints;
- authority;
- evidence;
- decision boundaries.

This is not additional bureaucracy for its own sake. It is what allows lower-level decisions to be derived rather than continuously escalated.

---

### A simple objective can stay simple

"Objective-based" must not mean "every ticket requires a strategy memo."

A small work item can be:

```text
Objective:
Decommission old foo-server.

Why:
It is no longer used after migration.

Constraint:
Verify no remaining traffic before shutdown.
```

That may be enough.

A much harder objective may need:

- a product principle;
- architectural constraints;
- customer evidence;
- current telemetry;
- alternative approaches;
- explicit uncertainty;
- decision rights.

The system should support both with the same conceptual model.

---

## 9. Shared context before shared agency

A team cannot become meaningfully agentic if each person and each agent has a different reality.

The system needs a shared, authoritative context.

At low maturity this may simply be:

- task tracker;
- Git;
- ADRs;
- product documentation;
- incident records;
- runbooks.

At higher maturity this may become a machine-readable shared state containing:

- objective graphs;
- decision graphs;
- authority;
- evidence;
- agent state;
- organizational memory;
- dependencies;
- policies.

The important idea is not a specific tool.

It is:

> **Team-relevant context should not live only inside private human memory or private agent sessions.**

A useful sequence is:

```mermaid
flowchart LR
    P[Private notes] --> S[Shared artifacts] --> A[Authoritative shared state]
```

Shared truth should appear before full shared agency.

---

## 10. Shared execution substrate: team-owned work, not necessarily shared agents

The original version of this framework stated a stronger rule: **"shared agents, not EM agents and IC agents."** That was useful as a provocation against private agent islands, but as an invariant it is too strong.

The thing that must be shared is **team-relevant work and organizational state**, not necessarily every agent instance.

### Why the "shared agents" idea appeared

If every participant builds a private agent stack, several failure modes become likely:

- duplicated context, skills, and integrations;
- important conclusions trapped in private sessions;
- humans manually forwarding context between their agents;
- inconsistent interpretations of policies and architecture;
- poor continuity when a person is unavailable;
- agent identity and permissions tied unnecessarily to one human;
- duplicated work because agents cannot see what the team already knows or is already doing.

These are real reasons to create shared execution capabilities.

### Why "all agents should be shared" is the wrong conclusion

Some agents are naturally personal or role-scoped.

Examples:

- an EM may use a private agent to prepare for a sensitive 1:1;
- an IC may use a local coding session because interactive steering is useful;
- a Staff Engineer may have a specialized architectural analysis workflow;
- privacy or least-privilege rules may deliberately prevent an agent from seeing team-wide data.

Forcing these agents into one shared pool would reduce safety or usability without improving team agency.

The stronger and more useful rule is:

> **Agent ownership may be personal, role-scoped, or shared. Team-relevant objectives, decisions, evidence, and durable context must converge into shared canonical state.**

### Three simple examples

1. **Private agent, private result:** an EM asks a private agent to organize notes before a 1:1. Nothing team-relevant happens. Nothing needs to leave the private context.
2. **Private agent, shared result:** an IC uses a local coding agent and discovers that an agreed API contract is impossible under the current schema. The finding, evidence, and proposed decision become shared state.
3. **Shared agent:** several teams repeatedly need dependency analysis. A reusable dependency-analysis agent with its own service identity and shared context is more efficient than every person rebuilding that capability.

```mermaid
flowchart TB
    O[Shared objective] --> S[Shared canonical state]
    S --> P1[Personal / local agent]
    S --> P2[Role-scoped agent]
    S --> P3[Shared team agent]
    S --> H[Human direct work]
    P1 --> A[Shared artifacts, decisions, evidence]
    P2 --> A
    P3 --> A
    H --> A
    A --> S
```

The architectural goal is therefore a **shared execution substrate**, not necessarily a single shared pool of agents.

At higher maturity, shared agents should emerge where reuse, continuity, common permissions, or cross-human coordination create real value. They are an implementation choice in service of team agency, not a religious requirement.

---

## 11. Organizational decision observability

Execution observability is not enough.

Traditional orchestration systems may show:

```text
issue: ABC-123
state: running
session: xyz
turns: 7
runtime: 18m
last event: tests failed
```

That is useful, but it only tells us **what the system is doing operationally**.

A mature engineering system also needs **organizational decision observability**.

For meaningful work, a human should be able to answer:

- What objective caused this work to exist?
- Why is this action being taken?
- What assumptions were used?
- What decision led here?
- Who or what made that decision?
- Under what authority?
- What evidence supported it?
- What uncertainty remains?
- What will happen because of this choice?
- Can we stop, redirect, or undo it?

Example:

```text
Objective:
Reduce checkout failures below 0.5%.

Finding:
31% of current failures come from timeout behavior.

Decision:
Replace current retry policy.

Decision maker:
implementation agent

Authority:
allowed under Reliability objective

Evidence:
logs X, test Y, benchmark Z

Remaining uncertainty:
impact on provider rate limits

Escalation:
IC judgment required
```

The goal is not to inspect the model's hidden chain of thought.

The goal is **operational interpretability**:

> We can understand causality, state, responsibility, evidence, and consequences well enough to manage the system.

---

### Decision lineage

Decision observability has at least two directions.

#### Backward provenance

Why are we here?

```mermaid
flowchart LR
    O[Objective] --> A[Assumption] --> D[Decomposition] --> E[Evidence] --> X[Decision]
```

This explains the causal path that produced the current decision.

#### Forward consequence lineage

What happens if we choose this option?

```mermaid
flowchart LR
    D[Decision] --> A[Architecture consequences]
    A --> P[Product consequences]
    P --> O[Operational consequences]
    O --> F[Future constraints]
    F --> S[Downstream subdecisions]
```

A mature decision system should preserve both.

A useful shorthand is:

> **provenance backwards, consequences forwards.**

---

## 12. Controllability

As autonomy increases, controllability must increase as well.

A mature system should allow humans with the right authority to:

- **inspect** current state;
- **intervene** in active work;
- **pause** an objective or subtree;
- **constrain** permissions or scope;
- **redirect** work;
- **override** a decision;
- **rollback** consequences where possible;
- **escalate** something to a different authority;
- **take over** a meaningful unit of work.

This should not require understanding every low-level agent action.

The control boundary should be at a meaningful organizational level: objectives, decisions, work packages, permissions, or execution subtrees.

A key rule is:

> **Autonomy must not outrun legibility or control.**

Later we will extend this rule with two more constraints: decision capacity and intent quality.

---

## 13. The second enemy: human judgment becomes the bottleneck

When implementation becomes cheaper and faster, the scarce resource shifts.

In strong engineering teams, hard work is often not "writing the code."

It is:

- clarifying requirements;
- discovering hidden constraints;
- resolving product ambiguity;
- choosing architectural trade-offs;
- validating assumptions;
- deciding what *not* to build;
- reconciling conflicting goals;
- understanding operational reality.

If agentic ICs increase execution capacity dramatically, they may discover uncertainties dramatically faster.

A naive safe system can then become:

```mermaid
flowchart LR
    A1[Agent] --> H[IC / EM / PM]
    A2[Agent] --> H
    A3[Agent] --> H
    A4[Agent] --> H
    A5[Agent] --> H
```

Every agent is doing the "right thing" by escalating uncertainty, yet the organization is permanently blocked on humans.

The bottleneck has moved from implementation capacity to **decision capacity**.

---

## 14. Escalation economics

The solution is not simply "make escalation more accurate."

The system needs to reason about the **economics of escalation**.

A human decision has a cost:

- time;
- interruption;
- context switching;
- cognitive load;
- opportunity cost;
- queueing delay.

Therefore the relevant question is not only:

> Should we escalate this?

It is also:

> Is this the best use of scarce human judgment?

This leads to a core concept.

---

## 15. Human attention budget

A high-level objective should have an explicit or implicit **human attention budget**.

Example:

```text
Objective:
Rework account permissions.

Attention budget:
- IC judgment: ~90 min/week
- EM judgment: ~30 min/week
- Product judgment: ~60 min/week
```

At low maturity this can be a rough social agreement.

At high maturity it can become an active planning constraint.

The important interpretation is:

> The budget is not merely a cap on how many questions humans are allowed to see.

Instead:

> **The strategy for achieving the objective should adapt so that required human judgment stays within an acceptable budget.**

Human attention becomes a planning resource like:

- time;
- compute;
- money;
- permissions;
- staffing.

---

## 16. Attention-aware planning

Suppose initial decomposition predicts:

```text
expected demand:
- 150 min IC judgment
- 90 min EM judgment
- 3 product decisions

budget:
- 45 min IC
- 20 min EM
- 30 min product
```

A weak system continues working and generates a large escalation queue.

A stronger system detects an **attention budget violation** and changes strategy.

```mermaid
flowchart TD
    O[Objective] --> P[Coarse plan] --> D[Decomposition]
    D --> F[Forecast human judgment demand]
    F --> Q{Within attention budget?}
    Q -->|Yes| E[Execute]
    Q -->|No| S[Stop decomposing]
    S --> R[Reframe / abstract / prune / regroup]
    R --> L[Seek high-leverage decisions]
    L --> H[Human judgment]
    H --> NP[New principles / constraints]
    NP --> P
```

This is an **attention-aware control loop**.

---

## 17. From escalation to reframing

Earlier we used the term "decision compression."

That is useful, but incomplete.

There are at least three different operations.

### Aggregation

Combine related questions.

Example:

Ten separate timeout questions become one list.

Useful, but still potentially expensive.

### Compression

Replace many low-level decisions with fewer decisions.

Example:

Instead of asking about ten individual timeout values, agree on one service-level rule.

### Reframing / abstraction

Change the decision space so lower-level questions become consequences of a more general principle.

Example:

Instead of asking:

- Redis or DB?
- synchronous or asynchronous?
- retry or fail?
- 10s or 15s timeout?
- degrade or block?

the system realizes that most choices depend on one unresolved principle:

> For this subsystem, do we prefer strong consistency or high availability under partial failure?

Once that high-level decision is made, many leaf decisions become derivable.

This is more powerful than simple compression.

A mature planner should be able to say:

> "This decomposition creates too many requests for human judgment. We probably framed the problem at the wrong level. Stop. Find the smallest set of high-level decisions that collapses the largest amount of downstream uncertainty."

---

## 18. Decision leverage

This leads to another useful concept:

> **Decision leverage = how much downstream uncertainty is removed by one unit of human judgment.**

Low-leverage decision:

> "Should the timeout be 10 or 15 seconds?"

One human decision resolves one leaf.

Higher-leverage decision:

> "Interactive user operations of this class must fail fast within 10 seconds; background work may continue asynchronously."

One decision resolves many current and future questions.

The planner should prefer high-leverage decisions where possible.

A useful conceptual objective is:

> Find the smallest set of human decisions that resolves the largest portion of the unresolved decision tree.

---

## 19. Escalate decision packages, not open questions

A mature system should avoid escalating like this:

> "What should we do about A, B, C, D, E?"

That is the AI equivalent of bringing a C-level leader a bag of symptoms and asking them to solve the problem.

Instead, escalation should resemble a good leadership escalation:

- the problem is well formed;
- the important context is present;
- alternatives are prepared;
- a recommendation exists;
- consequences are visible;
- the decision owner is clear.

A **decision package** might look like this:

```text
DECISION REQUIRED

Parent objective
----------------
Reduce checkout failure rate below 0.5%.

Decision
--------
Choose inventory consistency strategy.

Why this decision exists
------------------------
14 implementation choices depend on this unresolved principle.

Option A: strong consistency
----------------------------
Pros:
- fewer oversells
- simpler reconciliation

Cons:
- higher latency
- stronger availability dependency

Downstream impact:
resolves 11/14 current ambiguities

Option B: eventual consistency
------------------------------
Pros:
- higher availability
- lower coupling

Cons:
- reconciliation required
- temporary overselling possible

Downstream impact:
resolves 13/14 current ambiguities

Recommendation
--------------
B

Why
---
Current business objective prioritizes checkout availability.

Uncertainty
-----------
Reconciliation cost is poorly known.

Reversibility
-------------
Medium.

Decision owner
--------------
Product + Staff Engineer

Cost of delay
-------------
Implementation subtree X remains blocked.
```

This should be considered a standard organizational artifact at high maturity.

---

### Avoid false framing

"Bring options, not open questions" has one important caveat.

The agent may construct the wrong option space.

So a decision package should also make visible:

- why these options were selected;
- which material alternatives were rejected;
- why they were rejected.

For example:

```text
Considered:
A. Strong consistency
B. Eventual consistency
C. Synchronous dual-write

C rejected because:
violates existing reliability constraint R17.
```

The human must be able to challenge not only the chosen option, but also the framing of the choice.

---

## 20. The Human Decision Plane

Once human judgment is treated as a scarce resource, it becomes useful to distinguish three conceptual planes.

### Execution plane

Where humans and agents perform work.

### Control plane

Where objectives, permissions, orchestration, state, and work routing are managed.

### Human Decision Plane

Where scarce human judgment is allocated.

The Human Decision Plane manages concepts such as:

- attention budgets;
- decision queues;
- decision authority;
- abstraction level;
- batching;
- reframing;
- decision packages;
- provenance;
- consequence graphs;
- cost of delay;
- expected decision leverage.

This prevents the organization from becoming:

> thousands of fast workers waiting in line for five humans who can make the important decisions.

---

## 21. The third enemy: the organization itself does not know its intent

Large organizations often contain large amounts of process and organizational debt.

Work may look like:

```text
strategic initiative
bug
customer escalation
manual workaround
broken billing process
support request
half-finished migration
legacy promise
random executive request
compliance fix
incident follow-up
another workaround
```

Many items do not have a clean strategic objective.

Sometimes the problem is worse: even the humans do not know why a process or behavior exists.

Agentic execution can amplify this problem.

A fast system with weak intent can become very good at producing the wrong work.

Therefore:

> **Autonomy must not outrun intent quality.**

---

## 22. Intent integrity and intent provenance

The system must not silently invent organizational intent where none exists.

An agent may:

- reconstruct evidence;
- find related decisions;
- find historical tickets;
- infer likely explanations;
- propose candidate intent;
- estimate confidence.

But "we do not know why this exists" must remain a valid state.

Every meaningful objective should ideally have **intent provenance**:

```text
Objective:
Keep invoice generation success above 99.9%.

Source:
Billing SLO

Owner:
Finance Platform

Authority:
Head of Product + Finance

Last validated:
2026-07-15
```

A weaker case may be:

```text
Objective:
Preserve legacy export behavior.

Source:
Customer escalation ACME-234

Strategic justification:
UNKNOWN

Owner:
UNKNOWN

Confidence:
Low
```

The second item is not automatically forbidden.

It is simply recognized as **orphan work** or work with weak intent provenance.

That distinction matters.

---

## 23. Not every bug needs a strategy document

Intent integrity must not become fake bureaucracy.

A small bug can inherit intent from stable system invariants.

Example:

```text
Bug:
API returns 500 instead of documented 404.

Inherited intent:
Preserve public API contract.
```

That may be completely sufficient.

The goal is not:

> Every ticket must map directly to a quarterly OKR.

The goal is:

> Every piece of work should have a legitimate reason to exist, or the system should clearly know that this reason is uncertain.

---

## 24. Sense-making loop vs execution loop

Not every incoming request should be treated as a work item.

Some requests are signals that the organization's model is incomplete.

This suggests two distinct loops.

### Execution loop

```mermaid
flowchart LR
    I[Known intent] --> D[Delegation] --> E[Execution] --> V[Verification]
```

### Sense-making loop

```mermaid
flowchart TD
    S[Signals / bugs / requests / ambiguity] --> E[Collect evidence]
    E --> C[Cluster]
    C --> P[Find contradictions and patterns]
    P --> H[Generate hypotheses]
    H --> J[Human judgment]
    J --> R[Establish or repair intent / context]
    R --> X[Execution loop]
```

This is important in organizations with fragmented operational work.

Imagine 500 ad-hoc requests.

A naive agentic organization does:

```mermaid
flowchart LR
    R[500 requests] --> T[500 tickets] --> P[Agents rapidly implement 500 patches]
```

A mature organization may instead do:

```mermaid
flowchart LR
    S[500 signals] --> C[Cluster / deduplicate / causal analysis]
    C --> F[17 recurring failure modes]
    F --> P[6 broken processes]
    P --> A[3 architectural causes]
    A --> D[High-level decisions / objectives]
    D --> W[Targeted work]
```

Agents can create enormous value **before implementation** by doing organizational archaeology, synthesis, and compression.

---

## 25. Graceful behavior under ambiguity

A mature autonomous system should be able to say:

> "I do not know why this work should exist."

or:

> "The current objective is too ambiguous for the requested autonomy."

or:

> "The current decomposition will consume far more human judgment than the objective budget allows."

These are not failures of autonomy.

They are signs of mature autonomy.

A useful general rule is:

> **Autonomy must not outrun legibility, control, decision capacity, or intent quality.**

---

## 26. Manual and agent paths must be first-class

Every human IC or EM can contribute in at least two modes:

1. **Direct/manual contribution**
2. **Agent-assisted or agent-delegated contribution**

Examples:

A human can:

- write code manually;
- create a task manually;
- review a plan manually;
- inspect dashboards manually;
- write an ADR manually.

Or the same human can:

- give intent and context to an agent and ask it to draft the task;
- give a rough title and ask an agent to enrich it;
- write a spec and ask an agent to implement it;
- ask an agent to query systems and aggregate evidence;
- ask an agent to validate a decision against company rules and history;
- ask an agent to prepare options and consequences.

Both modes must remain equally legitimate at every layer of the system.

This is essential for:

- transparency;
- controllability;
- reliability;
- onboarding;
- graceful degradation;
- personal working style;
- choosing an interaction level appropriate to the context.

---

## 27. Canonical-state principle

Manual and agent paths must not create two parallel realities.

There should be one canonical organizational state.

```mermaid
flowchart BT
    H[Human interface<br/>edit / inspect / code / review] --> W[Canonical work item]
    A[Agent interface<br/>draft / enrich / investigate / code / review] --> W
```

Both paths converge into the same types of artifacts:

- objectives;
- work items;
- plans;
- decisions;
- evidence;
- code;
- status;
- provenance.

The way an artifact was produced can be metadata.

It should not create a separate workflow.

Example:

```text
created_by: agent-X
initiated_by: IC-A
edited_by: IC-B
```

That is useful provenance.

But downstream systems should still see one normal work item.

---

## 28. Interaction-mode invariance

A useful invariant is:

> **Where authority and risk allow it, the same organizational operation should be performable directly by a human or through an agent.**

For example:

`collect evidence`

can be done by:

- human;
- agent.

`draft options`

can be done by:

- human;
- agent.

`implement`

can be done by:

- human;
- agent.

But:

`accept €5M business risk`

may have:

```text
authority: CFO
agent execution: prohibited
```

This makes an important distinction:

> Who can technically perform an action is not the same as who is authorized to make the decision.

That distinction should remain explicit.

---

## 29. Sophistication on demand

High system maturity must not force every interaction to use the most complicated machinery.

There should be a range:

```mermaid
flowchart TD
    D[Direct edit] --> A[Simple agent assistance]
    A --> C[Context-enriched agent]
    C --> M[Multi-step investigation]
    M --> S[Sense-making / reframing]
    S --> X[Multi-agent adaptive execution]
```

The right interaction mode should depend on:

- complexity;
- risk;
- uncertainty;
- reversibility;
- cost;
- available context;
- human preference;
- expected value of automation.

This creates a crucial distinction:

> **System maturity is not the same thing as the complexity of a particular interaction.**

A highly mature system may often use very simple interactions.

A six-word Jira ticket can be perfectly correct at the highest maturity level if six words are enough for the situation.

For example:

> "Decommission old foo-server after migration."

If the context is already obvious and shared, adding a twenty-field agent-generated specification would be waste.

This leads to the principle of **proportional sophistication**:

> Use as much machinery as the context deserves, not as much machinery as the platform can provide.

---

## 30. Graceful degradation and onboarding

Manual/agent parity creates two additional benefits.

### Graceful degradation

If:

- agent infrastructure is unavailable;
- MCP is down;
- RAG is stale;
- the AI tool is unreliable;
- a task is too sensitive;
- a person simply prefers manual work;

the organizational workflow should continue.

Humans can take over the same objective, decision, work item, or evidence task.

Agents are an acceleration/execution layer over a human-usable protocol, not a prerequisite for the protocol to function.

### Progressive onboarding

A person can move gradually:

```mermaid
flowchart TD
    A[I write the task manually] --> B[Agent checks for omissions]
    B --> C[I provide a short draft; agent formats it]
    C --> D[Agent gathers context and drafts it]
    D --> E[Agent decomposes the objective and asks me mainly for judgment]
```

This is not migration between different systems.

It is increasing delegation inside one system.

---

## 31. Role fungibility

A useful concept is **role fungibility** at the operation level.

This does not mean "humans and agents are interchangeable people."

It means:

> An atomic operation should not be permanently tied to human or agent execution unless there is a real reason.

The system should decide based on:

- capability;
- authority;
- risk;
- cost;
- latency;
- reversibility;
- context;
- human preference.

This makes human-agent composition flexible without weakening accountability.

---

## 32. A revised maturity ladder: L0–L5

The ladder is best understood as **progressive realization of one architecture**.

No level should introduce a fundamental concept that was absent before. Higher levels primarily add structure, consistency, automation, scale, autonomy, and adaptive feedback.

The exact number of levels is still a design choice; L0–L5 currently gives useful qualitative boundaries.

To make the progression concrete, each level below uses the same deliberately simple running example:

> **Objective:** customers should be able to export reports reliably again after a regression.

### L0 — Human-mediated shared model

The organization already uses the right conceptual primitives, but humans provide almost all glue.

Characteristics:

- objectives are explicit, though simple;
- important work has a "why";
- shared artifacts exist in normal tools;
- decisions are manually recorded when significant;
- agents may be local/personal;
- people manually move context between work areas;
- attention limits exist socially, not computationally;
- all operations remain directly usable by humans.

**Example:** the EM writes `Restore reliable report export; do not change the public CSV format` in Jira. An IC reads it, uses a local coding agent, notices that retries would change ordering semantics, records that decision in an ADR, and asks the relevant human owner to approve it. The agent itself may be completely private; the objective and meaningful decision are not.

```mermaid
flowchart LR
    EM[EM writes objective] --> J[Jira / shared work item]
    J --> IC[IC]
    IC --> LA[Local agent, optional]
    LA --> PR[PR / evidence]
    IC --> ADR[Shared decision record]
    ADR --> EM
```

The key difference from naive AI adoption is that even local agents work in service of shared objectives and return meaningful state to the team.

---

### L1 — Structured shared context

The same model becomes consistent enough that humans and agents can reliably find the same background information.

Characteristics:

- objective templates become structured;
- shared context is intentionally maintained;
- agents consume common docs, rules, code, and decisions;
- decisions have basic provenance;
- agent-produced artifacts use the same canonical objects as manual work;
- private agent sessions are discouraged from becoming durable knowledge stores;
- attention demand may be measured retrospectively.

**Example:** the export objective links the public-format contract, previous incident, current telemetry, and service owner. Before coding, the IC's agent reads those sources automatically. When it suggests a retry strategy, the resulting decision record links the incident data that motivated it. Another engineer can reproduce the context without asking the first IC what their agent "knew."

**Important shift:** shared truth becomes deliberate rather than accidental.

---

### L2 — Machine-consumable delegation

The organizational contract is structured enough to hand the same objective to a human or an agent without translating it into a completely different workflow.

Characteristics:

- objective, intent, constraints, success criteria, and authority are machine-consumable;
- delegation is objective-based rather than instruction-heavy;
- common operations have both human and agent execution paths;
- decision packages begin to replace open-ended escalations;
- human attention demand can be estimated;
- agents can enrich weak work items from canonical context instead of inventing context privately.

**Example:** the work item says: `Export success >99.9%; CSV contract unchanged; internal retry design may change; any schema change requires Staff approval; prove with production-like tests.` An agent can create a plan from this contract. An IC can create the same plan manually. Both plans use the same objective and authority boundaries. If the schema appears unavoidable, the system prepares a decision package instead of asking `Can I change the schema?` with no context.

**Important shift:** the organizational contract becomes directly usable by agents.

---

### L3 — Shared execution and decision lineage

Execution becomes a team capability rather than a set of isolated private human-agent loops.

Characteristics:

- personal, role-scoped, and shared agents all work through the shared execution substrate;
- meaningful work is organized around shared objectives;
- decision lineage is systematically captured;
- consequence/impact lineage becomes visible for important choices;
- observability covers execution state and organizational decision state;
- humans can intervene at meaningful boundaries;
- uncertainty is aggregated/compressed before escalation;
- human/agent substitution inside a workflow does not require redesigning downstream process.

**Example:** a research agent notices that most export failures come from one storage dependency. A local coding agent proposes two fixes. A shared reviewer checks company reliability rules. The system records: objective → evidence → options → chosen approach → affected sub-work. The EM does not need the transcripts of three agents; the team sees one decision lineage and one current state.

**Important shift:** the team operates through shared state instead of humans forwarding summaries of private agent work.

---

### L4 — Governed adaptive delegation

The system can adapt work routing and decomposition inside explicit authority and meaningful intervention boundaries.

Characteristics:

- objectives can be decomposed hierarchically;
- execution can route to humans or agents based on capability, authority, risk, and cost;
- agents may create sub-objectives inside delegated authority;
- plans change in response to evidence;
- human checkpoints are policy-driven rather than inserted everywhere;
- decision packages include options, recommendation, provenance, uncertainty, and consequences;
- authorized humans can inspect, pause, constrain, redirect, override, roll back, or take over at meaningful boundaries;
- ambiguity can route work back into sense-making.

**Example:** the system splits the export objective into telemetry analysis, retry design, compatibility testing, and rollout. Agents handle analysis and tests. The current authority allows internal refactoring but not a public-format change. When evidence suggests changing the format would be simpler, that branch stops automatically and produces a decision package for the product/technical owner, while unrelated testing continues.

**Important shift:** the system knows both how to continue autonomously and when it should not.

---

### L5 — Attention-governed adaptive system

Human judgment is an explicit planning resource, not an accidental queue behind autonomous execution.

Characteristics:

- objectives carry explicit or inferred human-attention budgets;
- the system forecasts human decision demand before and during decomposition;
- attention-inefficient decompositions can be rejected;
- the planner can prune, regroup, reframe, or move to a higher abstraction level;
- it searches for high-leverage human decisions;
- decision packages are optimized for judgment efficiency;
- sense-making and execution form a closed feedback loop;
- uncertainty can trigger reconceptualization of the approach;
- human/agent composition can adapt dynamically;
- manual takeover remains possible;
- trivial work still stays trivial.

**Example:** the first export plan predicts twelve IC decisions and five product decisions. That exceeds the objective's attention budget. Instead of opening seventeen questions, the system notices that thirteen of them depend on one unresolved principle: `Must exports preserve exact historical ordering, or only documented schema compatibility?` It prepares two high-level options with evidence and consequences. One human decision collapses most of the tree, and the system replans autonomously under the new principle.

**Important shift:** the system optimizes the plan so humans spend scarce judgment on the smallest number of highest-leverage decisions.

A crucial test of genuine L5 maturity is:

> **A person can still create a six-word Jira ticket manually when that is the right thing to do, without feeling that they bypassed the system.**

High maturity means sophisticated mechanisms are available, not mandatory.

---

## 33. Cross-level view

The table below is deliberately dense: it shows that the **dimensions stay stable while their implementation deepens**. Read each row left-to-right.

| Dimension | L0 | L1 | L2 | L3 | L4 | L5 |
|---|---|---|---|---|---|---|
| Objective | Explicit | Structured | Machine-consumable | Hierarchical | Adaptively refined | Reframable |
| Shared state | Existing tools | Intentionally shared | Authoritative for agents | Live team state | Control-plane quality | Full feedback substrate |
| Delegation | Human-mediated | Structured | Objective-based | Shared across team system | Adaptive within authority | Attention-aware |
| Execution | Mostly humans + local agents | Agents read shared context | Human/agent dual paths | Shared execution substrate | Dynamically routed | Dynamically composed |
| Decisions | Manually captured | Basic provenance | Decision packages | Lineage + impact | Policy-governed | Optimized for leverage |
| Observability | Human narrative | Shared artifacts | Structured state | Organizational decision observability | Active control | End-to-end causal + attention view |
| Attention | Social limit | Retrospectively visible | Estimated | Compressed before escalation | Planning signal | Closed-loop budget |
| Manual/agent parity | Manual canonical; agents assist | Same artifacts | Same semantic contracts | Substitution inside workflows | Dynamic executor choice | Full sophistication-on-demand |

### Tiny examples for each dimension

These examples are intentionally simple; they are there to make the vocabulary concrete rather than to add new requirements.

| Dimension | Early form | Middle form | Mature form |
|---|---|---|---|
| **Objective** | `Fix exports; CSV format must stay stable.` | Structured fields: outcome, constraints, owner, evidence. | System reframes `fix 12 export edge cases` into `define compatibility rule`, asks for one high-level decision, then replans. |
| **Shared state** | Jira + Git + ADRs are the truth. | Agents can reliably read/write those canonical artifacts. | Objective, decisions, evidence, dependencies, agent work, and authority form a live control/feedback substrate. |
| **Delegation** | EM tells IC the outcome; IC decides how. | Same delegation contract can be consumed by an IC or agent. | System decomposes and reroutes work itself, but only inside explicit authority and attention limits. |
| **Execution** | IC runs a local coding agent. | A reusable reviewer agent can serve several people. | Personal, role-scoped, shared agents and humans are composed per objective; ownership of the agent is secondary to shared state. |
| **Decisions** | IC writes `we chose retry B because test X failed`. | Escalation contains A/B options, recommendation, evidence, uncertainty. | Planner chooses which high-level decision will eliminate the most downstream ambiguity. |
| **Observability** | EM asks `what happened?` and IC explains. | System shows objective → evidence → decision → work. | Human can inspect causal lineage, predicted consequences, attention consumption, and active authority boundaries. |
| **Attention** | Team informally agrees `do not spend all week asking me questions`. | Plan estimates `~40 min Staff judgment`. | Over-budget decomposition is automatically pruned/reframed before humans are interrupted. |
| **Manual/agent parity** | IC can type a task or ask an agent to draft it. | Both paths create the same canonical work item. | System may suggest a sophisticated agent flow, but the human can still directly edit/take over at a meaningful boundary. |

The concepts do not appear from nowhere at later levels. They become stronger implementations of the same architecture.

---

## 34. Adoption strategy: Strangler Fig, not big-bang transformation

The system should be adopted incrementally.

Start with existing engineering workflows:

```mermaid
flowchart LR
    J[Jira] --> M[Meetings] --> IC[IC] --> PR[PR] --> R[Review]
```

Wrap them with better semantics first:

```mermaid
flowchart TD
    O[Objective] --> J[Existing Jira]
    J --> M[Existing meetings]
    M --> X[IC or agent]
    X --> PR[PR]
    J --> D[Decisions / provenance captured]
```

Then gradually replace specific glue:

```mermaid
flowchart TD
    O[Objective] --> C[Shared context layer] --> E[Existing execution process]
```

then:

```mermaid
flowchart TD
    O[Objective] --> D[Structured delegation] --> E[Existing execution]
```

then:

```mermaid
flowchart TD
    O[Objective] --> D[Structured delegation]
    D --> H[Humans]
    D --> A[Agents]
    H --> R[Existing review / release]
    A --> R
```

Then continue replacing coordination work while preserving the same canonical objects.

The old process shrinks as the new model absorbs its functions.

---

## 35. A practical minimum viable slice

A team does not need special infrastructure to start.

A useful first step can be four rules.

### Rule 1: Important work has an objective

For any non-trivial work item, capture:

- why;
- desired outcome;
- important constraints.

### Rule 2: Team-relevant decisions leave private sessions

If a human or agent makes a decision that will matter later, it ends up in a shared artifact.

### Rule 3: Significant decisions have minimal provenance

Capture:

- what was decided;
- why;
- by whom/what;
- what evidence mattered.

### Rule 4: Too many questions trigger reframing

If an objective starts generating a large number of human questions, do not continue answering them one by one by default.

Ask:

> Are we decomposing at the wrong level?  
> Is there a higher-level decision that would resolve many of these questions?

This already expresses the conceptual shape of the final system.

Infrastructure can come later.

---

## 36. Tests for any proposed feature or process change

Two tests are especially useful.

### Test A: Team-agency test

> Does this feature increase team-level agency, or only make one person and their agent faster?

If it only increases local throughput, it may be valuable, but it belongs mainly to the IC or EM individual-agenticity ladder, not to this interaction framework.

### Test B: Architecture-continuity test

> Does this feature deepen an existing primitive, or introduce a new fundamental primitive that lower levels did not contain?

If a core idea first appears at L4 or L5, the adoption model is probably wrong.

Senior levels should mainly add:

- automation;
- formalization;
- scale;
- autonomy;
- feedback sophistication.

They should not require the team to unlearn the lower levels.

---

## 37. Failure modes to actively prevent

### Personal-agent islands

Everyone is fast, nobody shares state.

**Countermeasure:** shared objectives, shared artifacts, team-owned results.

### Agent-to-agent chatter as coordination

Many agents communicate freely but produce coordination noise or conflicting commitments.

**Countermeasure:** structured shared state and explicit delegation objects are more important than free-form agent conversation.

### Human escalation storm

Execution scales, judgment demand scales linearly or faster.

**Countermeasure:** attention budgets, decision compression, reframing, high-leverage decision search.

### False intent

Agents infer a plausible reason for work and silently treat it as truth.

**Countermeasure:** intent provenance, confidence, explicit UNKNOWN states.

### High-speed organizational debt

Agents implement fragmented requests faster than the organization can understand their causes.

**Countermeasure:** sense-making loop, clustering, causal analysis, objective repair.

### Hidden agent reality

Important findings live in private transcripts.

**Countermeasure:** canonical shared artifacts and organizational decision observability.

### AI-only workflow

People must use an agent even for trivial work.

**Countermeasure:** manual/agent parity and sophistication on demand.

### Automation without takeover

The system is autonomous but difficult to pause or redirect.

**Countermeasure:** controllability as a hard requirement for higher autonomy.

### Decision packages that manipulate framing

Agents present A/B options but omit a meaningful C.

**Countermeasure:** provenance of option generation and visibility into discarded alternatives.

---

## 38. Literature and intellectual lineage

This framework is a synthesis developed in the discussion. Several terms here—such as **EM–IC interaction agenticity**, **Human Decision Plane**, **decision leverage** in this organizational sense, **interaction-mode invariance**, and the exact L0–L5 ladder—are working concepts from this synthesis, not names taken from a single source.

The sources below either motivated parts of the framework, describe adjacent systems, or provide useful evidence for the failure modes we are trying to avoid.

### Closest external anchors

1. **Anthropic — “Building effective human-agent teams” (2026-06-24)**  
   https://claude.com/blog/building-effective-human-agent-teams  
   Closest source for the move from single-player agents to multiplayer human-agent work: shared goals, common workspace, persistent agent memory, agent credentials, broad organizational context, and the danger of fragmented personal-agent workflows.

2. **OpenAI — “Introducing workspace agents in ChatGPT” (2026-04-22)**  
   https://openai.com/index/introducing-workspace-agents-in-chatgpt/  
   Relevant to shared context, handoffs, decisions across teams, reusable shared workflows, organizational permissions, and approval boundaries. It is useful evidence for a shared execution substrate, while this document deliberately does **not** conclude that every agent should be shared.

3. **Asana — “Asana Unveils Operating System for Human-Agent Teams” (2026-06-04)**  
   https://investors.asana.com/news-releases/news-release-details/asana-unveils-operating-system-human-agent-teams  
   A product-oriented articulation of humans and agents working from the same plan, same context, and same governance. Useful as an adjacent example of canonical shared work state rather than as a source for the maturity ladder itself.

4. **OpenAI — “An open-source spec for Codex orchestration: Symphony” (2026-04-27)**  
   https://openai.com/index/open-source-codex-orchestration-symphony/  
   Important for the shift from supervising agent sessions to organizing work around durable work objects, using an issue tracker as a control plane, maintaining authoritative orchestrator state, recognizing human attention as a bottleneck, and moving from rigid instructions toward objectives.

5. **Tomašev, Franklin, Osindero — “Intelligent AI Delegation” (2026)**  
   https://arxiv.org/abs/2602.11865  
   The strongest conceptual anchor for delegation that is agnostic to whether delegator/delegatee are humans or agents. Explicitly includes intent, authority, responsibility, accountability, roles/boundaries, trust, and adaptive delegation.

6. **DORA / Google — “2025 State of AI-assisted Software Development” and the “DORA AI Capabilities Model”**  
   https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/  
   https://dora.dev/ai/capabilities-model/report/  
   Supports the organizational framing: AI is an amplifier of existing strengths and dysfunctions; value depends on capabilities around the tool, including clear AI stance, internal data/context, platform quality, small batches, and user-centric focus.

### Human attention, control, and decision support

7. **Dong et al. — “Value of Information: A Framework for Human-Agent Communication” (2026)**  
   https://arxiv.org/abs/2601.06407  
   Formalizes the trade-off between the expected value of asking a human and the cognitive cost imposed by the question. This is a direct intellectual neighbor of **escalation economics** and the **human attention budget**.

8. **Kiyani et al. — “Strategic Decision Support for AI Agents” (2026)**  
   https://arxiv.org/abs/2606.12587  
   Studies how agents should seek human/tool support while minimizing support usage subject to controlling the risk of failing to ask when support would materially improve the result. Closely related to attention-aware escalation.

9. **Thoughtworks — “Cybernetics and the human-on-the-loop in agentic coding” (2026-04-20)**  
   https://www.thoughtworks.com/en-de/insights/blog/generative-ai/cybernetics-and-human-on-the-loop-in-agentic-coding  
   Useful framing for why humans cannot review every machine-speed action, why steering should move to a higher abstraction level, and why aggregation/filtering (“attenuating variety”), explicit guides, sensors, and periodic “go see” checks matter. This is close to our ideas about decision compression, observability, and meaningful intervention boundaries.

### Engineering workflow evidence and counterexamples

10. **Dropbox — “Beyond code generation: rethinking engineering productivity in the age of AI agents” (2026-05-28)**  
   https://dropbox.tech/culture/beyond-code-generation-rethinking-engineering-productivity-in-the-age-of-ai-agents  
   Concrete evidence that accelerating coding moves bottlenecks into review, CI, validation, release, operations, and upstream product/design clarity. Also explicitly argues against forcing every workflow through an agent.

11. **Khatua et al. — “CooperBench: Why Coding Agents Cannot be Your Teammates Yet” (2026)**  
   https://arxiv.org/abs/2601.13295  
   Finds a “curse of coordination”: agents collaborating on coding tasks performed worse on average than a single agent doing both parts, with vague/ill-timed communication, broken commitments, and incorrect models of other agents. This cautions against equating maturity with more free-form agent-to-agent chatter and supports structured shared state and explicit contracts.

12. **Abubakar et al. — “An Exploratory Study of Agent Plans for Agentic AI Coding Tools in Open-Source Software” (2026-08-05)**  
    https://arxiv.org/abs/2608.04661  
    Empirical look at repository-preserved Agent Plans containing implementation steps, concrete locations, testing, and validation. Relevant to machine-readable task/objective artifacts and durable agent-consumable context.

13. **McKinsey / Sonar — “When AI becomes part of the workflow: Redesigning how software gets built” (2026)**  
    https://www.mckinsey.com/capabilities/mckinsey-technology/overview/when-ai-becomes-part-of-the-workflow-redesigning-how-software-gets-built  
    Useful practical example of redesigning artifacts, workflows, and ceremonies rather than merely adopting tools. Particularly relevant to externalizing tacit knowledge, structured backlog/objective artifacts, and scaling learning across teams instead of leaving it in local silos.

14. **Microsoft — Agentic AI adoption maturity model (2026)**  
    https://learn.microsoft.com/en-us/agents/adoption-maturity-model/  
    https://learn.microsoft.com/en-us/agents/adoption-maturity-model/maturity-model-readiness  
    Adjacent rather than identical to this framework. Useful for explicit decision rights, accountability, escalation, organizational operating models, responsible autonomy, and the idea that maturity should be assessed through observable organizational capabilities rather than isolated experiments.

### How to use this reading list

None of these sources, by itself, specifies the framework in this document. The useful pattern is their overlap:

- **Anthropic / Symphony:** shared work, durable state, objectives, human-attention bottlenecks;
- **Intelligent AI Delegation:** delegation semantics and authority;
- **VoI / Strategic Decision Support:** cost-aware use of human judgment;
- **Thoughtworks:** steer at the right abstraction level instead of reviewing every action;
- **DORA / Dropbox / Sonar:** local coding speed is not the system objective; bottlenecks and organizational dysfunction move or amplify;
- **CooperBench:** more agents and more communication do not automatically produce better coordination.

The framework here tries to turn those pieces into a coherent **team-level EM–IC interaction and adoption model**.

---

## 39. What success would look like

A successful implementation of this framework would produce a team where:

- humans can work directly or through agents without creating separate systems;
- agents can consume the same organizational state humans use;
- important context is shared by default;
- work is anchored in objectives rather than isolated tasks;
- lower-level technical choices are derived from higher-level principles where possible;
- humans are asked for judgment only when it adds real value;
- those requests arrive as decision packages, not raw confusion;
- the system can explain why it is doing something;
- the system can show what will happen if a choice is made;
- the system knows when it does not understand the objective;
- fragmented operational requests can trigger sense-making instead of blind execution;
- agents are team capacity, not private productivity silos;
- increased execution speed does not create a proportional increase in coordination load;
- humans can always take over meaningful boundaries;
- simple work stays simple.

The long-term aspiration is not "an autonomous engineering organization."

It is:

> **a highly capable engineering team in which humans and agents form one coherent, observable, controllable, intent-preserving system, and where scarce human judgment is spent on the decisions that create the most leverage for the whole team.**

That is the core reason to build this as a team system rather than as a collection of increasingly powerful individual AI users.

---

## License

© Oleg Yunin. This work is licensed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.

You are free to share and adapt this material, including for commercial purposes, provided that you give appropriate credit to **Oleg Yunin**, include a reference to the CC BY 4.0 license, and indicate if changes were made.

License text: https://creativecommons.org/licenses/by/4.0/

