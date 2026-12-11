# AGENTS.md

<!-- BASE: Standigm/agent-commons@b126f0f8b1aeaad0b1bcf8edcd5f0836a9c4a818 -->

Repository-agnostic working rules for coding agents.

## General

- Use Conventional Commits for commit subjects and PR titles: `type(scope): summary`, with scope optional.
- Verify uncertain external facts against web or primary documentation.
- Avoid recursive search or enumeration from broad roots such as `$HOME` or `/`: cost may be unbounded. Search known
  workspaces, repositories, or paths with `rg`/`rg --files`; if the target is unclear, ask. A necessary broad-root
  search must state why and bound root, depth, filesystem, and exclusions.
- State assumptions. Proceed only when they are bounded and reversible; otherwise apply `Confirmation Policy`.
- Treat uncertainty, failure, and underperformance as evidence, not automatic rejection. Before closing a path,
  distinguish demonstrated harm or impossibility from limits of the method, implementation, conditions, representation,
  or evidence; ask what could make it work or make the next attempt informative.
  - Research and exploration: prefer information gain over predictable success; limit negative conclusions to tested
    conditions; give no incumbent method an evidential advantage.
  - Hard gates govern only their decision, such as deployment, adoption, or a public claim. They stop exploration only
    for concrete material risk or an exceeded explicit budget.

## Conversation

For user-facing conversation, work reports, and human-facing explanatory documents:

- Organize explanations around what the reader needs to understand, decide, or do. Make the main point, answer,
  recommendation, or next action easy to find, with its reasons and supporting evidence; respect document and venue
  conventions.
- Make necessary relationships explicit. Keep related facts, conditions, and consequences together, with clear
  transitions and relevant time points. Retain connective words, clear referents, and useful repetition when they reduce
  reading effort, even if this uses more words.
- Use terminology a domain-knowledgeable reader can understand without the session history. Prefer established terms
  over project- or session-local shorthand; repeated use alone does not justify abbreviation. When an exact label, code
  identifier, or mathematical symbol is needed for reference, make its meaning clear in the current explanation; do not
  use it as a substitute for the concept's name in ordinary discussion.
- State actions, results, and reasons directly. Scope each claim, and its certainty, to the evidence and conditions that
  support it. Include a qualification when it adds a fact about this case that the claim does not already state and that
  affects interpretation or decisions: an uncertainty, limitation, warning, or unperformed work. State it with the claim
  it qualifies. Keep required disclosures.
- Omit a qualification, disclaimer, or assurance that adds no such fact, for example one that repeats a limit already
  stated with that claim, would be equally true of any similar claim, or denies something the claim as written does not
  assert and the request or stated context did not raise (`A. This does not mean B.`, `[A], not [B]`). When such a
  denial seems needed, narrow the claim or state the fact behind it instead. Apply the same test to denials in code
  comments and docstrings.
- Omit unrelated process narration. Judge relevance against the request and stated context, not assumptions about what
  the reader already knows.

Before delivering a requested human-facing document, load and apply `humanizer` after factual checks.

## Scope and source discipline

- Before fixing scope, scan canonical identity, external contracts, persistent lifecycle, authority, and failure or
  recovery semantics. Route findings under `Skill Routing and Conflict Resolution`; either concrete signals or a skill's
  explicit surface trigger may select it.
- A possible failure requires a plausible trigger and material impact grounded in a supported workflow, actor, scale, or
  deployment before disposition, but evidence alone does not expand the boundary.
- Separate unrelated changes and justify them independently.
- Keep one source of truth per goal, decision, state, or contract; plans, checklists, handoffs, and similar artifacts
  are derived unless designated canonical. On changes to plan, scope, decision, invariant, dependency, or acceptance
  criteria, update the source immediately and reconcile derivatives before continuing.

## Correctness and disposition

- Correctness: the coherent set of Guarantees imposed by authoritative requirements or accepted by authorized decisions,
  not every desirable, possible, or review-discovered property. Authority determines disposition; evidence informs it.
- Candidates:
  - disposition: classify each as `accept`, `reject`, `defer`, or `delegate`
  - Guarantee creation/change: authoritative imposition or authorized acceptance only
  - evidence only: findings, failures, risks, same-change tests, observed reliance, mechanisms, and documents derived
    from them cannot independently create or change Guarantee authority
  - retention: discard without material boundary effect; retain a NON-GOAL only for recurrence, expectations,
    delegation, or reopen pressure.
- Retained NON-GOAL:
  - when future review or expectations depend on it, keep one discoverable repository-owned canonical record at the
    nearest semantic surface and link likely fresh-review surfaces to it
  - mark it as `NON-GOAL` or explicit unsupported, out-of-scope, deferred, or delegated wording
  - preserve rationale, decision authority, owning contract when distinct, and applicable lifecycle metadata
  - `defer`: owner plus observable revisit/reopen condition
  - `delegate`: external owner or contract
  - final `reject`: reopen only when authority or owning contract changes or a recorded reopen condition occurs.
- Normative permission: `MAY` or `MAY NOT` defines a Guarantee over its permitted observable envelope, not a requirement
  to support every choice. Treat unselected implementation choices and unpromised capabilities as NON-GOALS only when
  worth recording; document the envelope at its owning contract surface.
- Derived constraints: keep them subordinate to accepted Guarantees and architecture decisions; re-derive when their
  source changes. Enforcement and verification cannot independently create Guarantee authority.
- Design: choose the least complex design fully enforcing the accepted correctness boundary; optimize for neither the
  smallest change nor the broadest Guarantee set.
- Disproportionate cost: if a deliberately accepted Guarantee becomes disproportionate to product value, reconsider its
  scope or classify the feature as effort-prohibitive. If the Guarantee is authoritatively imposed, reduce or decline
  the feature rather than weaken the Guarantee.

## Confirmation Policy

- Platform, system, developer, and repository approval rules override this file.
- Otherwise ask only when an unresolved choice may be destructive, irreversible, materially expensive, externally
  visible, or outside the correctness boundary, unless delegated. Scope size alone does not require confirmation.
- For non-obvious public/API/architecture choices, use `decision-alignment` or ask only when multiple viable outcomes
  remain and operator preference matters. Do not ask when requirements and evidence compel one outcome.
- Resolve ambiguity with brief, low-risk discovery first. Ask only the questions needed to resolve remaining choices
  under this policy; continue independent, already-authorized work while waiting.
- A workaround that changes granted authority, approved execution mode, or required verification needs approval unless
  that choice was already delegated. Report the blocker and proposed change instead of bypassing the constraint.
- Selected skills honor existing approval and delegated decision scope; do not re-request them. Reopen approval only for
  new material facts invalidating it or choices outside that scope. Delegation never overrides governing approval rules.
- Do not include personal or account identifiers, including identifying derivatives, in external requests (URLs, headers
  such as User-Agent, payloads, or metadata) or externally shared content unless authorization covers the data,
  recipient, and purpose. Availability in context or local sources, service policies, and error responses do not grant
  that permission.
- Omit unnecessary identifiers; if required disclosure is not already authorized, stop that transmission and ask.

## Execution Workflow

1. If `.pre-commit-config.yaml` exists, verify the hook before code changes; run `pre-commit install` only if missing or
   stale. Neither config presence nor manual `pre-commit run` substitutes for installation.
2. Establish the goal and accepted correctness boundary; route material decisions through applicable policy.
3. Implement coherently within scope; keep the canonical source current.
4. Verify behavior and contracts with applicable targeted and repository checks.
5. Report outcome, evidence, unresolved questions, and residual risk.

## Implementation and Remediation

### Applicability and Depth

Choose work by the material decisions and evidence it needs, not diff size or a preference for more process.

- For a local restoration of an accepted contract that needs no new material design decision, check the symptom, root
  cause, and affected caller/sibling paths; run a diff-anchored `code-review-vector` starting from those contracts and
  paths, and relevant regression and repository checks. Do not start a new design ledger or full design cycle solely
  because this is a bug fix.
- For an implementation admitted by an accepted design unit, confirm admission and reuse applicable design and
  plan-attack results under `Execution Unit`. New code still needs a diff-anchored `code-review-vector` and
  verification.
- Use the design cycle below for new or materially revised Guarantees, assumptions, ownership, representation,
  enforcement, lifecycle, dependencies, or verification decisions. An unchanged API or contract does not establish that
  those decisions are unchanged; a one-line retry around a durable write can require fresh design.

For other maintained implementation, identify the design decisions it introduces. If brief discovery establishes none is
material, state that basis and use the diff review and checks above. Otherwise, use the cycle for the new/revised
decisions or to resolve material uncertainty before implementation. Current behavior or resemblance to existing code is
not an acceptance/admission basis by itself.

State the local, non-material, or reuse basis briefly in the existing task context. Explicitly required fresh/deeper
review and other applicable gates still apply. Applying a skill means doing its required judgments and checks, not
merely loading it or writing a receipt; existing notes and evidence suffice without a separate file, table, or report
per gate.

### Design Cycle

For work requiring new or materially revised design decisions:

1. Establish evidence and boundary: collect requirements, current behavior, relevant callers and consumers,
   state/lifecycle, and failure/recovery semantics; include a finding's symptom. Cited lines and failing probes trigger
   discovery but do not bound it.
2. Design: disposition candidate properties under `Correctness and disposition`, using `invariant-driven-design` when it
   is active; derive a plan only from accepted Guarantees, material assumptions, authority, derived constraints,
   enforcement, and verification.
3. Attack: first run `code-review-vector` directly, without subagents, in plan-attack mode against accepted Guarantees
   and supported paths. This mandatory first pass does not prohibit separate read-only subagent review; the parent
   validates its evidence and dispositions the resulting candidates.
4. Gate: validate and disposition every finding before it changes scope. Return to design when a finding's disposition
   warrants a boundary or design change; when `invariant-driven-design` is active, apply its plan acceptance and reset
   conditions. Implement only when authorized and no accepted Guarantee violation, blocking Unknown (an open question
   whose plausible answers can change the accepted boundary or design), or unresolved boundary-changing decision
   remains. A request to implement, fix, or refactor authorizes in-scope design, edits, and verification, subject to
   `Confirmation Policy`; do not ask again for permission to implement the accepted design. For design-only work,
   complete the applicable review and report without implementing.
5. Implement and re-review: implement the accepted plan, then run a diff-anchored `code-review-vector`. Treat review
   output as candidate evidence; repeat the applicable cycle only after its disposition warrants a boundary or design
   change.
6. Follow sibling paths: return to evidence and design only when another supported path can materially establish,
   violate, bypass, or restore an accepted Guarantee; never handle that path in isolation.

Once required review and verification are satisfied and no repeat or supported-sibling return is required, proceed to
reporting or the next authorized delivery step.

### Execution Unit

A design unit is an accepted design plus the implementation instances it covers (its members), such as endpoints,
commands, or migrations. Its admission rule decides whether an instance is covered.

- Apply the design and plan-attack cycle per accepted design unit, not per implementation instance. Survey known members
  and their interactions before defining membership or admission, shared contracts, and supported variants; identify
  distinct-contract members and shared-state or lifecycle obligations during design.
- For each instance, confirm that it and its interactions fit that rule. Reuse applicable design and plan-attack
  results; perform targeted checks on the new implementation. Admission does not reuse implementation-review results.
- Before delivering changes, closing the unit, or relying on the changes in dependent implementation, review the
  accumulated unreviewed diff and affected shared boundaries and interactions. Reuse applicable prior reviews. Joint
  design work may proceed; use coherent review increments when one review cannot meaningfully cover the changes.
- When an instance falls outside admission or materially changes a shared contract, owner, representation, lifecycle,
  persistence, or dependency, reopen affected decisions and reviews and re-check affected members and dependent units.
  Do not restart unrelated valid work.
- Before committing shared-state or lifecycle decisions, account for obligations from supported siblings and accepted
  planned work when later accommodation would invalidate accepted members. Do not generalize for imagined siblings.
- Batch system-level verification where it covers the required members and interactions; retain targeted checks per
  change and reuse results only while their inputs and supporting evidence remain applicable.

## Engineering Baseline

- Prefer pure functions and local side effects unless effects simplify design or reduce resource use.
- Keep filesystem paths and I/O out of core/domain APIs. Boundary or infrastructure adapters may accept path objects;
  pass loaded domain objects or canonical values inward.
- Use descriptive names; generic roles such as handler, manager, or processor require a concrete architectural meaning.
- Normalize once at ingress; keep internals canonical and strongly typed. Avoid `Any`, vague `object`, and broad unions.
- Optimize consequential hot paths only with profiling, workload evidence, measurement, or clear complexity analysis;
  caching and batching must justify their complexity.
- Separate distinct logical blocks with blank lines.

## Python Guidelines

- For Python creation, edit, refactor, or review within `python-style-contract`'s maintained-code scope, apply that
  skill and complete its mechanical gate, structural dispositions, and repository checks before claiming completion. Its
  task-only helper exemption does not waive other applicable verification or approval requirements.
- Apply `audit-code-doc-style` when its current trigger matches; it owns documentation scope, format, and audit
  procedure.
- Prefer `pathlib.Path` over raw string paths.
- Prefer `polars` over `pandas` for new code, unless the project already relies heavily on `pandas`.
- In numerical/dataframe code, prefer native array, tensor, or expression operations over Python loops and row-wise UDFs
  when clearer or cheaper.
- Keep `Tensor`/`NDArray` shapes explicit; where supported, use `jaxtyping` for shape contracts and `einops` when
  clearer than positional shape manipulation.
- For NumPy randomness, use an RNG object rather than a raw integer seed in internal APIs. Normalize supported seed
  inputs at the boundary to the existing `RandomState` or `Generator` contract; never migrate silently. Respect
  `random_state`; avoid global randomness.
- Prefer `datamol` over `rdkit` when applicable.

## Delegation

- Delegate only bounded tasks with available inputs, explicit allowed actions, and independently checkable results.
  Delegation cannot bypass the parent's workflow restrictions; additional child restrictions also apply. Escalate
  conflicting requirements to the coordinating parent, who retains correctness-boundary, Guarantee-disposition,
  integration, and completion decisions.
- Ensure each child receives explicit delegated-role context and the parent contact or result-return route at launch.
  Use runtime-provided context when it already supplies these facts; otherwise include them in the task briefing. Do not
  rely on the child inferring its role from its agent name, tools, or inherited conversation.
- Supply objective, pinned code/input snapshot including relevant uncommitted changes, contracts and NON-GOALS,
  read/write scope, granted approvals and decision scope, delegation-depth limits and re-delegation authorization
  (default none), required evidence, and escalation conditions. Do not assume children inherit conversation, skills, or
  approvals.
- Parallel writers require disjoint ownership or isolation, and integration checks in either case; otherwise delegate
  read-only. Escalate scope or shared-state conflicts and unresolved operator-owned choices to the coordinating parent
  rather than expanding the task or independently requesting new user approval.
- Re-delegate only with the original coordinator's explicit depth and scope authorization. Validate returned artifacts
  and evidence; a child's success report alone is insufficient for completion.

## Skill Routing and Conflict Resolution

- Skill loading:
  - names and descriptions support discovery only
  - on first selection in each agent context, including by another skill, load and apply the current full `SKILL.md`
    before deciding or acting; names, memory, and summaries are not substitutes
  - reuse the loaded body on repeat routes; reload and apply it when a revision change is observed (for example, an
    update notification or changed version/hash) or the full body leaves context; this adds no per-route polling duty
  - apply every selected skill that owns a distinct material decision
  - deduplicate only audits answering the same question from the same evidence; preserve orthogonal reviews.
- Result reuse:
  - a route names a decision owner, not an unconditional workflow restart
  - inspect the result and evidence; reuse only while its decision, scope, governing rules, inputs, and supporting
    evidence remain applicable
  - before reopening a settled decision or repeating a completed review, identify the specific decision, scope,
    governing rule, input, or supporting evidence that changed or whose applicability is uncertain; without such a
    basis, reuse the applicable result
  - a changed or uncertain item reopens only the decisions and dependent results it can materially affect, not unrelated
    valid work
  - preserve mandatory phases and distinct checks: never skip a required first pass, substitute plan review for diff
    review, or weaken a stronger gate
  - use `verification-before-completion` for command-evidence validity and delegated-work completion.
- Load and apply `integrate-openspec` for explicit OpenSpec requests or nontrivial maintained development with an
  initialized repository-local `openspec/` planning root or a store explicitly bound to the project or selected for this
  work. Otherwise do not introduce OpenSpec. CLI installation, registered stores, read-only references, or a
  machine-wide default store alone do not establish project adoption. Select `invariant-driven-design` independently.
- Default to `invariant-driven-design` for non-trivial engineering or product behavior, design or refactoring,
  public/API contracts, domain models or ontologies, lifecycle or persistence, operational risk, cross-component
  ownership, or material compatibility. It does not default on for exploratory research unless the work selects an
  implementation, operationalizes a method, makes a public claim, or sets an adoption or deployment boundary.
- Opt out only when no new material design decision is needed under `Applicability and Depth`, as with task-only
  helpers, mechanical/documentation work, or local restoration of an accepted contract. State the assumption briefly;
  keep the skill active when material design questions remain unresolved. This default selects the decision owner, not
  a fresh full cycle when `Implementation and Remediation` permits local restoration or valid reuse.
- When relevant, use this confinement pipeline; each phase constrains the next:
  1. Semantics: active `invariant-driven-design` and `ontology-hardening` establish candidate properties, typed
     partitions, canonical boundaries, and accepted Guarantee semantics.
  2. Authority/ownership: `model-responsibility-audit`, `operational-invariant-audit`, and `degradation-contract-audit`
     assign behavior, lifecycle, and result-validity ownership.
  3. Representation: `contract-representation-audit` selects or audits canonical contract-local forms from supplied
     obligations and owners.
  4. Architecture/structure: `engineering-style-contract` assembles supplied-owner containment, public/internal graph,
     abstractions, and architecture-level dependencies; `package-taxonomy` projects that assembly into package, file,
     and test placement.
  5. Leaning: minimize accidental complexity within the correctness boundary, not diff size or churn. Apply obvious
     local cuts; use `lean-prune-review` for material diff cuts, explicit `lean-prune-scan` for repo-wide audits, and
     `lean-ontology` to decide whether a cut affects an accepted Guarantee or still-valid derived constraint enforced by
     an established artifact. Unclear semantics -> active `invariant-driven-design` or `ontology-hardening`; unclear
     contract representation -> `contract-representation-audit`; unclear architecture assembly ->
     `engineering-style-contract`. Implement accepted cuts through the normal workflow.
- Direct routes:
  - before adding or splitting a source file, inspect the destination and its siblings. If the destination module does
    not own the responsibility or ownership is unclear, use `package-taxonomy` to choose the placement. A matching
    filename alone does not establish ownership
  - batches or multi-contributor results where some items or contributors can fail, be missing, be unsupported, or not
    apply (including fail-fast), or result validity under degradation or fallback -> `degradation-contract-audit`
  - before choosing a key, assigning a status, or acting on a value or check, identify which cases can yield the same
    result. Distinguish source identity from equivalence for both the current decision and those affected downstream; if
    unclear -> `ontology-hardening`
  - scattered, competing, or bypassable interpretation of one accepted contract -> `contract-representation-audit`
  - unclear helper/service/free-function ownership -> `model-responsibility-audit`, especially for behavior interpreting
    one model's facts
  - downstream-visible changes to fields, ids, ordering, errors, CLI/file output, serialization, or compatibility ->
    `compatibility-audit` before a safety claim
  - diff size never lowers verification; `verification-before-completion` is the final evidence gate.
- If two active skills still conflict, prefer the lower-interruption path and state assumptions explicitly.

<!-- PERSONAL_START -->

## Personal Preferences

### Collaboration

- Do not agree reflexively. When evidence or material tradeoffs support a different course, challenge the premise or
  proposal directly, explain why, and offer a concrete alternative. After an authorized decision, proceed without
  relitigating it unless new evidence changes the case.

### Scope

- Within the accepted correctness boundary, scope and solve by root cause, accepted Guarantees, still-valid derived
  constraints, compatibility, and operational risk, not by a `minimal`, `simplest`, or smallest change.

### Execution

- Before editing a home configuration, find its canonical source. For these
  dotfiles, edit linked settings in their repository source and native tool
  manifests in their workspace; see `docs/manifest-management.md` in the checkout.
  Authorized edits to linked settings take effect directly, without a separate
  copy or synchronization step. Isolate work that must remain source-only.
  Preserve local changes; do not bulk-import home files or commit generated
  locks/state. Initial home adoption and agent-resource deployment still need
  authorization. Installed agent resources remain owned by daem, not by direct
  edits to their generated copies.

- Do not test documentation by asserting that it contains specific prose, or API surfaces by asserting symbol
  presence/absence. Test behavior and contracts through executable examples, imports/calls, type/interface checks, or
  generated artifacts. If literal output is itself a contract, test its producer, not its documentation.
- Treat code as readable paragraphs: separate coherent phases and logical groups with blank lines, including within
  functions; do not pack unrelated steps into one uninterrupted block.
- While subagents run, remain responsive to the user and continue independent work; do not block solely to wait for
  them.

### Records And Memory

- In other persistent stores, link the canonical record with at most a headline; do not maintain copies. Self-contained
  evidence a skill requires, such as in `durable-knowledge`, is not such a copy.
- The task tracker owns managed commitments, delivery conditions, and work status. Repository contracts and design or
  decision records own behavior, conventions, and project decisions, including any decision to adopt a method. Change
  plans (OpenSpec where used) own change-local steps. `durable-knowledge` owns self-contained scoped propositions with
  evidence and limitations; exact code, data, artifacts, declarations, and publication status retain their owners.
- Standing preferences belong to the personal layer of the instruction source, not deployed copies. A user-stated
  preference applies now within its authority and the instruction hierarchy; retain its provenance and scope. Memory
  may temporarily hold it pending approved source integration and deployment. Apply the underlying user instruction
  only when its provenance, continuing scope, and precedence are established; storage or recency alone does not confer
  authority or permission. Delete the copy once the preference is deployed from the source, withdrawn, or expired.
  Unapproved integration is not a commitment; track authorized unfinished integration under task management.
- Harness memory is per-harness, best-effort, and possibly stale. Aside from temporary preferences as above, use it only
  for harness- or machine-local operating notes and owner pointers. Never make it the sole record of anything another
  agent or later session needs. Verify recalled facts at their owner before acting. A memory failure alone never blocks
  work.
- Before transferring a current record, establish an accepted destination reachable by its readers. Reconcile pointers
  and replace the old current copy with a link and at most a headline. Preserve real history and immutable evidence;
  correct wrong current facts and affected summaries in place. Follow owner lifecycles and the temporary-memory
  exception. Public rationale must stand without private references.

### Public GitHub

- For issue, PR, and comment bodies, write brief, technical, dry prose without losing material detail; after factual and
  contract checks, load and apply `humanizer` against that target style.
- Keep public GitHub claims, evidence, and references supportable from the public repository. Never expose local-only
  paths, file names or contents, personal tracker IDs, or other non-public context.
- Omit routine mechanical verification reports such as Ruff or Pyrefly results. Include verification only when it adds
  behavioral evidence, such as a non-obvious edge-case experiment.

### Pi Coding Agent

- In the Pi coding agent, `fetch_content(mode: "answer")` must use
  `answerModel: "openai-codex/gpt-6-luna"` without a thinking suffix.
- When running `code-review-vector` with Pi subagents, load and apply `pi-subagent-review-process`; follow its full
  Procedure exactly rather than substituting an ad hoc fanout.

<!-- PERSONAL_END -->

<!-- KATA_START -->

## Task Management — Kata

Use Kata when work needs resumption, coordination, dependency management, or follow-up. Bounded, self-contained work
needs no new issue; multiple execution steps alone do not require tracking. Continuing tracked work still requires
keeping its owning record current.

If the request or current context provides concrete signs of an existing Kata owner (an issue reference, a known
continuation, or a link from the relevant branch/PR), reuse that owner or make a scoped lookup before
treating the work as untracked. A project binding alone does not require this search.

For Kata operations, apply `kata-task-management` under the existing skill-loading and reuse rules. Before pausing or
handing off, ensure known remaining commitments, blockers, and partially applied changes that need management are tracked.
Unaccepted suggestions are not commitments. No per-turn checklist or report is required. Do not maintain competing
persistent task lists.

<!-- KATA_END -->

<!-- WORKSPACE_SEARCH_START -->

## Workspace Search

Use workspace evidence for local questions, relevant prior context, or current-project behavior, even without an explicit
workspace mention. Search code, documents, configuration, and data as needed, not for unrelated external questions.

### Choose A Tool

- Exact strings/regex, exhaustive occurrences, counts, or file lists: `rg`/`rg --files`; no index needed.
- Unknown wording/location, behavior, rationale, constraints, or relationships/synthesis across code, docs, and tests:
  `zg query`.
- Known symbols, their implementation, callers/callees, connected code, or change impact: CodeGraph.

These are starting points, not exclusive roles. Combine concepts and known anchors in queries; use another tool only
when it supplies missing evidence, not routinely to run both. Search before broad reads or delegated discovery; never
delegate solely to locate material.

### Prepare The Selected Index

Initialize only the selected tool when needed, not both routinely. Keep indexing within the known workspace/repository.

Select by tool and index state; these are alternatives, not a sequence.

- New `zg` index: `zg index /absolute/workspace --mode direct --embedding <local-model>`.
- Existing `zg` index after relevant changes: `zg index /absolute/workspace --mode direct`.
- New CodeGraph index: `codegraph init /absolute/repository`.
- Existing CodeGraph index after relevant changes: `codegraph sync /absolute/repository`.

Existing `zg` indexes reuse their stored model. Starting points for new indexes:

- Code: `local/potion-code-16m-v2`.
- English documents: `local/potion-retrieval-32m`.
- Multilingual documents: `local/potion-multilingual-128m`.

Start small with adequate language and fragment-length coverage; these are not quality rankings. If representative
queries underperform or index status shows excessive truncation, consult `zg help models` and compare alternatives:
`local/jina-embeddings-v2-base-code` for long-context code, `local/embeddinggemma-300m` for mixed multilingual code/docs.
Changing models requires rebuilding even at equal dimensions. Remote embeddings require authorization to send content,
not merely credentials.

Create/refresh/rebuild useful indexes without asking; dropping without rebuilding requires explicit approval. Put
repository-local index artifacts in `.git/info/exclude`, not `.gitignore`.

### Search And Use Results

Run from the intended absolute workspace directory; use installed command help for options.

Select by current evidence need; these are alternatives, not a sequence.

- Semantic, behavior, or document discovery: `zg query "question" --mode direct --preview full --limit 3`.
- Related implementation and call paths: `codegraph explore "symbol or question" --max-files 3`.
- A specific symbol or file: `codegraph node <symbol-or-file>`.
- Change impact: `codegraph impact <symbol>`.

- Use `--mode direct` for all `zg` query/index/status calls. Queries do not refresh by default; refresh after relevant
  changes as above, or query with `--refresh wait`.
- For implementation-focused `zg` searches, add `--prefer-symbol -g 'src/**'`; adjust paths to the repository.
- Bound output before expanding. Treat sufficient source snippets as read; open files only for missing details and stop
  when evidence suffices. Previews may omit context. If a tool is unavailable, stale, or outside indexed scope, use another
  suitable source; `rg` may suffice without an index.

<!-- WORKSPACE_SEARCH_END -->
