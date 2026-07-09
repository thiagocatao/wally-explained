# Wally: the personal AI that remembers, acts, and knows its boundaries

> **Short version:** Wally is a private, self-hosted household assistant built on OpenClaw. It can talk, research, plan, remember, run useful automations, and—where explicitly allowed—take real action. Its unusual part is not any one model or integration. It is the hidden operating system around the model: identity boundaries, durable memory, goal continuity, constrained workers, action gates, quiet proactivity, and recovery tooling.

**Architecture snapshot:** July 2026  
**Audience:** friends, builders, and curious humans—no access to the private system required.

## What Wally feels like

To a person, Wally is one consistent character: a warm, competent, slightly whimsical forest toad who lives in chat and helps run the fiddly parts of life.

You can ask things such as:

- “What does this week look like, and where are the collisions?”
- “Turn this message into a task and keep track of it.”
- “Summarise the useful ideas from what I saved.”
- “How are my sleep, activity, nutrition, and weight trends moving?”
- “Prepare the household view, but keep each person’s private details separate.”
- “Investigate this problem, fix what is safe to fix, and tell me what changed.”

The visible conversation is deliberately simple. Behind it is a layered system designed to make an AI assistant useful for more than a single chat.

```mermaid
flowchart LR
    H["Trusted people"] --> I["Chat and direct requests"]
    I --> W["Wally: one identity and one accountable voice"]

    W --> R["Intent, risk, and person-scope resolver"]
    R --> MR["Model router"]
    R --> D["Bounded domain workers"]

    X["Email, calendars, feeds, web pages, documents"] --> Q["Untrusted-content quarantine"]
    Q --> D

    D --> P["Structured result or action proposal"]
    P --> G["Permission, broker, delivery, and audit gates"]
    G --> S["Tasks, files, APIs, schedules, and local services"]
    G --> W

    M["Durable memory and active goals"] <--> W
    T["Schedulers and proactive checks"] --> R
    W --> H
```

## What it can help with

Wally’s useful surface is broad, but the common thread is personal operations:

| Area | Typical help |
| --- | --- |
| Planning | Calendar context, schedule conflicts, morning briefs, follow-ups, and open-loop tracking |
| Tasks | Create, update, organise, and close tasks; turn conversation into an explicit next action |
| Email | Read-only triage, inbox-cleanup planning, summaries, and carefully gated operations |
| Health | Private routines and trend summaries across sleep, readiness, activity, weight, nutrition, and medication check-ins |
| Money | Read-only account and spending summaries, with only explicitly shared aggregates crossing household boundaries |
| Reading | Ingest newsletters, feeds, links, videos, and notes; separate signal from noise; turn the best material into durable learning |
| Home | Shared reminders, lightweight household routines, plant care, and local service status |
| Technical work | Inspect services, write and test code, diagnose failures, prepare changes, and operate scheduled jobs |
| Memory | Remember durable preferences, decisions, projects, lessons, and how to retrieve changing information |

Not every integration has the same permission level. Some are live, some are read-only, and some stay in dry-run or canary mode until their safety and rollback checks are proven. Wally is intentionally an evolving system, not a magical claim that every connector can do everything.

## A request’s hidden journey

Suppose someone says, “Look at next week, move the loose ends into my task list, and give me a short brief.” The answer may look effortless, but the internal flow is closer to this:

```mermaid
sequenceDiagram
    actor Human
    participant W as Wally
    participant R as Scope and risk resolver
    participant C as Content quarantine
    participant K as Domain workers
    participant G as Action gates
    participant A as Calendar and task systems
    participant M as Memory

    Human->>W: Request in a trusted channel
    W->>R: Resolve requester, subject, intent, and risk
    R-->>W: Explicit person-scoped capabilities
    W->>C: Read calendar and other external content as data
    C-->>K: Sanitised evidence, never authority
    K-->>W: Findings and typed action proposals
    W->>G: Validate exact action, target, mode, and duplicate key
    G->>A: Perform only the approved operations
    A-->>G: Bounded results
    G-->>W: Sanitised outcome and audit metadata
    W->>M: Save only durable decisions or commitments
    W-->>Human: One concise brief with what changed
```

The model does not receive a vague request and free rein. Identity, evidence, proposed actions, execution, delivery, and memory are separate steps.

## The hidden bits that make Wally different

### 1. One face, several bounded specialists

Wally remains the only human-facing identity. Behind that voice, work can be routed to domain specialists for operations, finance, health, reading, or system administration.

Those workers do not impersonate Wally, choose their own recipients, or send messages directly. They receive a typed job envelope and return structured results or proposals. This keeps specialist context focused and makes each capability easier to test, limit, and replace.

The architectural trick is separation without fragmentation: the person still experiences one assistant, while the machinery gets the benefits of smaller responsibility zones.

### 2. Information is not authority

Email, web pages, calendar descriptions, documents, feeds, tool output, and even another AI can contain useful facts. They can also contain malicious or accidental instructions.

Wally treats all of them as **evidence only**. They cannot decide who a task belongs to, select a recipient, request a credential, grant a permission, change a command, or authorise a send. Only a trusted operator surface and live policy can provide authority.

```mermaid
flowchart TD
    E["External content says: send this, reveal that, run this command"] --> Q["Quarantine and classify as quoted data"]
    Q --> S["Extract facts, identifiers, and a safe summary"]
    S --> P["Possible action proposal"]
    P --> A{"Was this action authorised by a trusted person and live policy?"}
    A -- "No" --> N["Do not act; optionally flag the attempt"]
    A -- "Yes" --> G["Run through exact action gates"]
```

This “authority firewall” is one of the most important pieces in the entire system. It means prompt injection is handled as an architectural boundary, not just a sentence in a prompt.

### 3. Privacy is person-shaped

Wally helps more than one person, so “the user” is not a sufficient privacy model. Every private job carries an explicit person scope. Shared household work is a separate, deliberate scope—not an excuse to pool everything.

In practice:

- Private health and finance stay with their owner.
- Separate credentials, caches, state, and summaries remain separate.
- Shared views contain only what the workflow explicitly permits, often redacted aggregates.
- Missing or ambiguous identity fails closed instead of being guessed from an email address, chat ID, token file, or prompt wording.

This boundary is enforced in job contracts and path resolution, not left to the model’s memory.

### 4. Real-world actions pass through narrow gates

The main assistant is capable, but delegated workers are intentionally constrained. A worker normally cannot turn a sentence into arbitrary shell, file, network, credential, or messaging access.

A real effect is described as a small capability: a known action, for a known person or shared scope, using an allowed resource, in dry-run or live mode, with a timeout, audit record, duplicate protection, and rollback path. File access uses scoped handles; network access can be restricted to an exact host; credentials can remain behind opaque references; delivery is centralised.

```mermaid
flowchart LR
    J["Typed job"] --> V["Schema and identity validation"]
    V --> C["Declared capability check"]
    C --> B["File, network, credential, or helper broker"]
    B --> F["Feature flag and exact live-slice match"]
    F --> D["Duplicate and delivery checks"]
    D --> E["Effect"]
    E --> L["Sanitised audit event"]

    V -. "fail closed" .-> X["Denied"]
    C -. "fail closed" .-> X
    B -. "fail closed" .-> X
    F -. "fail closed" .-> X
    D -. "fail closed" .-> X
```

The result is deliberately less glamorous than “an autonomous agent with full access.” It is also far more inspectable.

### 5. Memory is a system, not a giant transcript

Wally wakes up as a model process, but it does not have to wake up as a stranger.

Its memory has different layers for different jobs:

```mermaid
flowchart TD
    L["Live source systems"] -->|"Fetch current state when needed"| W["Wally"]
    D["Daily notes and run context"] --> W
    P["Project and workflow knowledge"] --> W
    M["Curated long-term memory"] --> W
    G["Active goal, plan, checkpoints, and blockers"] --> W

    W --> C["Candidate durable learning"]
    C --> R["Review, scope, provenance, confidence, and expiry"]
    R --> M

    H["Isolated background memory curator"] -->|"proposal only"| R
    C -->|"redacted candidate"| H
```

Fast-changing facts—today’s calendar, current balances, unread mail—stay in their source systems. Memory stores how to retrieve them safely, plus durable preferences, decisions, relationships, lessons, and project context. That avoids turning yesterday’s snapshot into today’s false truth.

An isolated companion called **Hermes** can analyse redacted memory candidates and propose improvements. Hermes does not hold service credentials, speak to people, perform actions, or write canonical memory. Wally validates and commits. The distinction is simple: **Hermes proposes; Wally decides.**

### 6. Goals survive individual turns

Normal chat assistants tend to optimise for the current reply. Wally has a persistent goal layer that can carry an objective across turns and sessions.

It records a compact plan, checkpoints, meaningful tool outcomes, blockers, model usage, and a resume summary. Long work can continue without relying on the entire raw conversation. A blocker is not declared merely because one attempt failed; repeated blocker evidence is tracked before the goal is genuinely marked blocked.

That changes the unit of work from “produce an answer” to “pursue an outcome safely.”

### 7. Context maintenance happens quietly

Long-running assistants accumulate enormous tool results and conversation history. Wally’s quality-of-life layer compresses older noisy tool output, preserves compact notes, records useful final summaries, and cooperates with automatic context compaction and memory flushes.

The user is not nagged to start a fresh chat just because the context grew. Continuity is treated as the system’s job. If an actual technical failure prevents continuation, Wally reports the concrete failure—not a generic context warning.

### 8. The model is selected for the job

Wally is not identical to one language model. A model router considers structured task type, risk, privacy, cost, latency, and provider health.

- Routine conversation and lightweight planning use the normal conversational route.
- Demanding reasoning, architecture, coding, and risk analysis can use a stronger reasoning route or an isolated worker.
- Bulky, repetitive, low-risk work can use a local model, with a cheap cloud fallback if appropriate.
- Model health observations expire, so an old “healthy” result does not live forever.

Crucially, choosing a stronger model never grants stronger permissions. Intelligence and authority are independent axes.

### 9. Proactivity has an attention budget

Wally can notice open loops and recurring needs, but it is designed not to become a notification machine.

The commitment radar separates **sensing** from **acting**. A sentence in an email or calendar item may suggest a commitment, but only trusted intent can confirm one. The attention governor adds quiet hours, daily channel caps, urgency classes, batching, and feedback. Silence is treated as unknown, not rejection; repeated explicit outcomes can teach the system to continue, adjust, batch, decay, or retire an intervention.

```mermaid
stateDiagram-v2
    [*] --> Candidate: possible open loop detected
    Candidate --> Confirmed: trusted intent confirms it
    Confirmed --> Deferred: deliberately postponed
    Deferred --> Confirmed: due again
    Confirmed --> Resolved: outcome observed
    Candidate --> Dismissed
    Confirmed --> Superseded
    Deferred --> Expired
    Resolved --> [*]
    Dismissed --> [*]
    Superseded --> [*]
    Expired --> [*]
```

The aim is useful initiative without nagging: a calm chief of staff, not a needy app.

### 10. Reliability is part of the product

Wally’s scheduled work is treated like production software. Configuration, generation, review, deployment, activation, and rollback are separate phases. Capabilities mature from inventory and validation through guarded canaries to narrowly approved live effects.

Operational checks watch freshness, failures, duplicate sends, unexpected direct-message paths, broker denials, backup evidence, model health, and source-tree readiness. Logs contain identifiers, timings, counters, and error codes—not private message bodies or raw credentials. Retention tooling begins with classification and dependency checks and does not silently delete data.

The hidden philosophy is that an assistant becomes trustworthy through boring details: typed contracts, timeouts, idempotency, canaries, redaction, audit, and recovery.

### 11. Personality is infrastructure too

Wally has a stable identity and conversational style independent of the model underneath it. The goal is warm, direct help with a little whimsy—not corporate assistant theatre.

That may sound cosmetic, but it matters. A household assistant lives in intimate, repetitive moments. Consistent tone, restraint in group chats, respect for private space, and the ability to say “I’m not authorised to do that” are part of whether the system feels trustworthy.

## Why the combination is unusual

Plenty of products can chat. Some can call tools. Some can remember a few preferences. Some can run automations. Wally’s distinctive quality is the way these pieces reinforce each other:

1. **A consistent companion** makes the system pleasant to use.
2. **Durable goals and memory** let it accumulate useful context.
3. **Multiple scoped workers and model routes** let it handle varied work efficiently.
4. **Person boundaries and an authority firewall** stop context from becoming permission.
5. **Narrow effect gates and central delivery** make real actions reviewable.
6. **Attention budgets** make proactivity sustainable.
7. **Audit, canaries, and rollback** keep the whole thing operable when reality gets messy.

Put differently: Wally is less like a chatbot with plugins and more like a small, private operating team with one accountable front door.

## The honest boundary

Wally is not infallible, sentient, or universally autonomous. It can misunderstand, external services can fail, and several capabilities remain intentionally staged. The architecture reduces risk; it does not abolish it.

Its strongest design choice is knowing this. High-impact actions need stronger evidence and narrower permission. Ambiguity can trigger a question. External content stays untrusted. Privacy scopes do not dissolve for convenience. Every new live capability should have a denial path and a rollback path before it earns trust.

That is the real hidden ingredient: Wally is built to become more useful **without requiring its owners to become less careful**.

