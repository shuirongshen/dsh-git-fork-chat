# Roadmap

GitChat treats conversation context as a Git-like object: any turn can be forked into a real
child session that inherits the exact context that led to it.

Today the tree is a **read model** derived from DeepSeek Harness session logs. v1.0 ships forks,
archive/restore, and JSON export. The plugin duplicates no conversation state; the DSH session
log remains the source of truth.

This document describes direction, not commitment. Scope may change and **no release dates are
promised**.

## Near term — v1.x

Smaller deliverables that stand on their own, independent of V2.0:

- [ ] Side-by-side transcript comparison — a read-only first step toward the Diff operation.
- [ ] Search across branches.
- [ ] Optional true delete, with explicit confirmation and a backup.
- [ ] More model and provider presets.

## V2.0 — Agent Exploration

> **Fork → Diff → Merge / Discard**

### Relationship to v1.0

V2.0 is additive. It extends this plugin; it does not replace it.

- **One plugin, one install, one tree.** Exploration branches appear in the same conversation
  tree, not in a second application.
- **The current view stays the default.** With no exploration open, GitChat behaves exactly as it
  does today: same tree, same fork, same archive, same export.
- **The tree model is extended, not rewritten.** New node attributes are optional and existing
  exports stay readable.
- **The plugin boundary is unchanged.** Still a native dual-face plugin, still loopback-only,
  still no model-facing surface by default.
- **Versioning is incremental.** `V2.0` is a milestone name, not a breaking release. Steps ship
  as `1.1`, `1.2`, and so on; `2.0` is reserved for a genuinely breaking change.
- **Bounded for later.** The exploration layer keeps its own module boundary, so it could be
  extracted later without a rewrite — but it is not separated today.

A separate project would only make sense if the host changed, if the runtime needed something a
DSH plugin cannot provide, or if the audience were different. None of those apply.

### Why

A coding agent explores in a straight line. It tries a fix, the fix fails, it tries again — and
every failed attempt stays in the transcript, charged against the context window of every later
request. When two approaches are worth comparing, the interface forces a choice: keep one, lose
the other.

The cost is not only tokens. It is attention: the winning path gets buried under dead ends, and
the reason an approach was rejected disappears with it.

V2.0 applies the part of Git that actually matters here — cheap branching, honest comparison,
explicit integration — to agent work that touches both conversation and code.

### The four operations

| Operation | Conversation | Workspace |
|---|---|---|
| **Fork** | Start a side exploration at any turn, inheriting the context it needs and nothing more. The main thread is untouched. | Give the exploration its own working tree so edits, builds, and previews cannot collide with the main line. |
| **Diff** | Compare branches as transcripts: same question, different answer, different cost. | Compare the code a branch produced, what it ran, and what the result looked like. |
| **Merge** | Bring back the conclusion and only the context the next phase still needs. | Apply the chosen code changes to the main line. |
| **Discard** | Archive the branch so its context stops influencing later turns. | Remove the scratch working tree after explicit confirmation. |

Fork and Discard should stay cheap. Diff is where the user decides. Merge is deliberate and
selective.

### Goals

1. **Side explorations that stay out of the main thread** — create a branch at any closed turn,
   inherit the required prefix, leave the main conversation unchanged.
2. **User-chosen breadth** — the user decides how many explorations to open. GitChat suggests a
   conservative default; it never fans out on its own.
3. **Independent, parallel agents** — explorations run concurrently without sharing mutable
   state, stepping on each other's files, or interleaving into a single transcript.
4. **Comparable proposals** — code changes, verification results, and UI previews are presented
   side by side on the same basis, so the comparison is controlled rather than anecdotal.
5. **Selective integration** — the user merges what proved useful: code, the conclusion, and the
   context the next phase actually needs. Not the whole branch by default.
6. **Workspace isolation** — evaluate Git worktrees as the isolation mechanism, with a fallback
   for repositories that are dirty, non-Git, or otherwise hostile to worktrees.
7. **Safe discard** — unselected explorations are cleaned up only after confirmation, and never
   silently destroy uncommitted work.
8. **Less wasted context** — failed attempts stop costing tokens on every subsequent turn of the
   main line.

### Phases

Outcome-based, in rough dependency order. No dates.

**Phase 1 — Isolation.** Fork a turn into an exploration that owns its own working directory and
context, and can be opened, inspected, and closed without affecting the main line.

**Phase 2 — Breadth.** Open several explorations from one decision point and let them run
independently. The user sets the count; the system enforces resource limits rather than
inventing work.

**Phase 3 — Comparison.** A diff surface that puts branches next to each other: what each one
changed, what it ran, what it produced, and what it cost.

**Phase 4 — Integration.** Merge selected code and conclusions back, with a review step that
shows exactly what will land.

**Phase 5 — Cleanup.** Discard with confirmation: archive the conversation, remove the scratch
workspace, and leave a short record of why the branch was dropped.

Phases are directional. A later phase may reshape an earlier one.

### Design constraints

- **Complexity belongs in the machinery.** The user should hold four verbs, not a scheduler. If a
  feature needs a control panel to be usable, it is the wrong feature.
- **One tree, not a dashboard.** Exploration is a branch on the conversation the user already
  has, not a separate project-management surface.
- **Nothing destructive without consent.** Merge and discard are explicit actions with a preview.
  Archiving remains the default way to retire a branch.
- **Derived, not duplicated.** Where possible the tree stays a read model over DSH sessions; new
  state is added only when it genuinely cannot be derived.
- **Reuse the platform.** DSH sessions, forks, presets, permissions, and theme tokens come first.
  New runtime machinery needs a reason.
- **Boundaries carry over.** Loopback-only routes, no model-facing surface by default, no
  credential handling, and the existing CSP and packaging model stay intact.

### Out of scope

GitChat is not becoming a multi-agent orchestration platform. V2.0 does not aim to provide:

- a general agent scheduler, queue, or workflow engine;
- a marketplace, registry, or preset gallery;
- an IDE, terminal multiplexer, or replacement chat client;
- a replacement for DSH's session, permission, or model layers;
- autonomous merge. Integration stays a user decision.

### Open questions

- **Worktree lifecycle.** What happens when the repository is dirty, is not a Git repository,
  uses submodules, or hits Windows path-length limits? Is a copy-on-write snapshot an acceptable
  fallback?
- **What merge means for context.** Code has hunks; conversation does not. Should a merge carry a
  summary turn, selected messages, or a fresh session seeded with a digest?
- **Diff granularity.** File-level, hunk-level, or claim-level? How are non-code artifacts such
  as screenshots and logs compared without turning the view into a media gallery?
- **Verification.** Which commands may a branch run on its own, how are they sandboxed, and who
  pays for the time and the tokens?
- **Concurrency.** How many explorations can run before the machine, the provider, or the user's
  attention becomes the bottleneck?
- **Cost visibility.** Should the tree show tokens and wall-clock time per branch, and at what
  granularity?
- **Platform drift.** DSH session and fork APIs are still evolving; V2.0 must degrade gracefully
  when an API is missing.

### Compatibility

- Existing v0.1 trees, archives, and JSON exports remain valid.
- V2.0 is additive: a session that never opens an exploration behaves exactly as it does today.
- The export format stays versioned; new fields are optional.

### Feedback

Ideas and objections are welcome as issues. Label them `roadmap` so they are easy to find.
