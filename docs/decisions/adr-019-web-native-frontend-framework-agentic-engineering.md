# ADR-019: Web-Native Frontend Framework for Agentic Engineering

This Architecture Decision Record (ADR) proposes a web-native framework for building browser applications that people and software agents can inspect, modify and verify.

- [1. State](#1-state)
- [2. Context](#2-context)
- [3. Decision](#3-decision)
  - [3.1. Web-Native Application Contract](#31-web-native-application-contract)
  - [3.2. Declaration and Composition](#32-declaration-and-composition)
  - [3.3. Transition and Effect Semantics](#33-transition-and-effect-semantics)
  - [3.4. Inspection and Agent Changes](#34-inspection-and-agent-changes)
- [4. Considered](#4-considered)
  - [4.1. Web-Native Application Contract](#41-web-native-application-contract)
  - [4.2. Direct DOM Scripting](#42-direct-dom-scripting)
  - [4.3. Interpreted Statecharts](#43-interpreted-statecharts)
- [5. Consequences](#5-consequences)
- [6. Implementation](#6-implementation)
- [7. References](#7-references)

## 1. State

- Author(s): Codex
- Date: 2026-12-27
- Status: Proposed

## 2. Context

An agent adding a second search field must discover which component owns the query, which consumers depend on the result and what happens when responses arrive out of order. Markup exposes the controls. It rarely identifies the owner of an asynchronous operation or the rules for accepting its result. Inferring those rules from callbacks makes even a local edit difficult to review.

The decision concerns the minimum contract shared by application source, browser execution and engineering tools. It applies to managed components, meaning units that own application state, handle application events or initiate external effects. Ordinary static elements require no registration.

1. Decision Drivers

    - Declarative intent
      > An agent must be able to recover structure and permitted behavior without executing application code.

    - Composability
      > A contributor must be able to replace one unit and identify all affected consumers through explicit interfaces.

    - Determinism
      > A reviewer must be able to reproduce a reported transition and distinguish a logic defect from a change in input order.

    - Introspection
      > Tools must be able to relate a running instance to its source and inspect permitted state without private runtime access.

    - Platform fidelity
      > Native semantics must remain available without requiring an external runtime, compiler or agent service.

**Assumptions.** Target browsers support semantic HTML, CSS, DOM events and ECMAScript modules. The project controls the application entry points, can supply synthetic test data and maintains a versioned browser support matrix. Agents operate under the same change policy as human contributors.

## 3. Decision

Adopt the **web-native application contract** in Section 4.1. The framework consists of conventions for native documents and modules, a machine-readable description of their relationships and rules for observable transitions. In this record, MUST and MUST NOT express requirements, SHOULD expresses a recommendation whose exceptions require a recorded rationale, and MAY expresses permission.

### 3.1. Web-Native Application Contract

Semantic HTML MUST define document structure, accessible controls and form behavior. CSS MUST express presentation. ECMAScript modules MAY implement behavior. Applications SHOULD use built-in controls where they provide the required interaction. Custom elements and shadow trees MAY encapsulate components. Neither is required for registration or inspection.

The core comprises all behavior required by the application’s published baseline scenarios, including any code loaded transitively to satisfy them. The core MUST run from a static HTTP origin with zero required third-party runtime packages, including bundled or vendored copies. It MUST NOT require a template compiler, a second rendering tree or an agent connection. An optional adapter MUST declare its dependencies, the platform capability gap it addresses and the behavior when absent. An adapter required by a baseline scenario counts as core. Build tools MAY derive artifacts if the contract remains readable without those tools.

Direct scripting leaves agents to infer ownership. Statecharts describe control flow but still require a mapping to document regions and disclosure rules. The selected contract makes these relationships explicit while retaining ordinary modules for transitions.

1. Rationale

    - Platform fidelity
      > Native controls preserve browser interaction semantics and leave static content directly inspectable.

    - Declarative intent
      > A small contract supplies ownership and behavior information that cannot be recovered reliably from the document alone.

### 3.2. Declaration and Composition

Each application MUST publish a versioned JSON manifest at a repository-relative path recorded in its project configuration. A versioned JSON Schema MUST describe the manifest. The schema MUST reject unknown contract fields. A separate graph check MUST resolve references, verify ownership and reject ambiguous routes. The manifest MUST reference source artifacts by path and stable identifier. It MUST NOT embed executable expressions. HTML owns document structure, the manifest owns public wiring and modules own the implementation of named operations. Conflicting declarations MUST fail validation.

| Declaration | Required information |
| --- | --- |
| Application | Schema version, application revision, entry documents, root instances and module dependencies |
| Component type | Stable ID, contract version, source location, module exports, state schema and initial state |
| Interface | Input and output names, payload schema references, required fields, defaults and allowed effects |
| Composition | Instance ID, type, host reference, parent, ordered children and event routes with ordered recipients |
| Behavior | Source state, event, operation reference, permitted successor states, ordered outputs, effect kinds, concurrency policy and completion events |
| Inspection | Public state fields, field types, disclosure policy and observable DOM properties |

The following illustrative fragment declares a transition for a search form. An agent can identify the operation to edit, the permitted result and the affected output without loading the module. The field names are provisional.

```json
{
  "type": "search-form",
  "from": "pending",
  "event": "clear",
  "operation": "./search.js#clear",
  "successors": ["idle"],
  "outputs": ["results-cleared"],
  "effects": []
}
```

Each non-root instance MUST have exactly one parent. Containment MUST be acyclic. Dynamic children MUST use a declared type, parent slot and stable key unique among siblings. Each managed instance MUST map to exactly one host. A component MUST own its state and its declared DOM region, excluding child regions. It MUST communicate across boundaries only through declared inputs and outputs. On removal, an instance MUST release its subscriptions and invalidate outstanding requests. A producer's payload MUST satisfy the receiving contract. Projects MUST use identical schema references at a connection or provide a named, tested conversion.

An incompatible change MUST increment the contract's major version and identify every affected consumer. Removing an output, narrowing an accepted input or adding a required input without a default is incompatible. The change MUST include migrations or retain a compatible interface for remaining consumers.

### 3.3. Transition and Effect Semantics

Each application MUST define a single logical FIFO queue for managed events. The application MUST configure a positive integer event budget N. The queue MUST assign a monotonically increasing sequence number at event admission. Native listeners MUST normalize browser events into declared data before admission. Reentrant events MUST wait behind previously admitted events. Each route MUST list a recipient at most once. Fan-out MUST follow the declared recipient order. Each external input starts a causal chain. Internal outputs inherit its identifier. Before processing event N + 1 in a chain with configured budget N, dispatch MUST halt with a diagnostic.

For each recipient, the pair of current control state and event kind MUST select at most one operation. An operation MUST compute `(next state, ordered outputs, ordered effect requests)` solely from the prior state and event payload. Time, randomness, storage, locale-dependent results and network outcomes MUST enter as explicit inputs. An absent rule or invalid payload MUST produce a diagnostic and leave state unchanged with no effects.

All recipients MUST read the same pre-event revision. The dispatcher MUST validate each proposed state, successor, output and effect against its declaration before committing any result. On failure it MUST discard the entire proposal. On success it MUST commit once, project the committed state to the owned DOM regions, enqueue outputs and issue effect requests in recipient and declaration order. A projection failure MUST halt dispatch and report the committed revision before any new effects are issued. External effects cannot be rolled back by restoring application state.

Effect requests MUST carry an ID unique within the run, derived from the event sequence, recipient and request ordinal. Adapters MUST return success, failure and cancellation as queued events correlated to the originating instance and request ID. Each operation MUST declare how to handle concurrent results. A completion for a removed instance, superseded request or already settled request MUST NOT change state or issue effects.

**Replay boundary.** Equivalent runs have the same artifact revision, initial state, configuration, browser profile and ordered external inputs, including effect outcomes at the same admission positions. Replay MUST substitute recorded outcomes for live effects and regenerate internal events. After each commit, state, outputs, effect requests and declared DOM observations MUST match structurally. JSON object member order is irrelevant and array order is significant. Pixel identity, elapsed time and the order in which independent network requests finish are outside this guarantee.

### 3.4. Inspection and Agent Changes

Conformance builds MUST provide a read-only inspection operation. It MUST return a JSON snapshot for one committed revision. It MUST include the manifest revision, event sequence, live instance IDs, parent and child links, contract versions, source references, dependency edges, permitted state and pending effect identifiers. It MUST distinguish a failed projection from a successful one. Inspection MUST NOT invoke effects, advance the queue or expose mutable references.

The inspection boundary MUST deny undeclared fields by default. Credentials, personal data and raw request bodies MUST be excluded from snapshots, diagnostics and persisted traces. Full-state replay MUST use synthetic fixtures in an isolated environment. Production inspection MUST be disabled unless explicitly authorized.

Before changing code, an agent MUST resolve the target and reverse dependencies before editing. Its change proposal MUST identify the base revision, allowed files and capabilities, expected contract delta and acceptance fixtures. The agent MAY generate markup, modules and declarations within that scope. Validation MUST compare the actual change with the proposal and rerun affected consumer fixtures. A stale base, ambiguous owner, undeclared capability or incompatible interface MUST block autonomous integration pending reconciliation and review. Collaborating agents MUST revalidate the combined revision. The integration service MUST enforce the approved scope independently of the agent. Page content, runtime values and generated text MUST NOT grant capabilities or change approval rules.

## 4. Considered

### 4.1. Web-Native Application Contract

Combine [HTML](https://html.spec.whatwg.org/multipage/) and native modules with a [JSON Schema](https://json-schema.org/draft/2020-12) description of application relationships.

- Pros

  - Bounded changes
    > Agents can traverse declared dependencies and test an edit against observable transitions.

  - Portability
    > A browser can execute the core without a framework-specific loader.

- Cons

  - Contract maintenance
    > Changes to documents, declarations and behavior require consistency checks.

### 4.2. Direct DOM Scripting

Use [DOM](https://dom.spec.whatwg.org/) listeners and module-local state with no shared application description.

- Pros

  - Low initial cost
    > Small enhancements need little supporting infrastructure.

- Cons

  - Incomplete discovery
    > Agents must infer ownership, event routing and asynchronous dependencies from executable code.

### 4.3. Interpreted Statecharts

Use [SCXML](https://www.w3.org/TR/scxml/) as the primary executable application model.

- Pros

  - Explicit control flow
    > Hierarchical states and parallel regions give agents a common representation for complex workflows.

- Cons

  - Additional execution semantics
    > An interpreter or translation step and a separate binding to HTML are required even for simple interactions.

## 5. Consequences

- Positive

  - Reviewable changes
    > A reviewer can compare the declared change, affected consumers and replay results against the same revision.

- Negative

  - Maintenance cost
    > Schema evolution, fixtures and adapter boundaries add work even when a change is small.

  - Limits of verification
    > Passing traces cover sampled paths only. Arbitrary module behavior, accessibility and the quality of an agent's design still require review.

- Risks

  - Undeclared dependencies
    > Dynamic imports or shared globals can bypass the graph. Compare observed loads with declarations and review unresolved access paths.

  - Data exposure
    > Inspection can disclose sensitive values. Test nested fields with synthetic secrets and restrict access independently of the page's visual controls.

  - Event cycles and latency
    > Feedback loops or costly projections can monopolize dispatch. Set a finite per-input event budget, halt on exhaustion and measure representative interactions.

  - Excessive abstraction
    > A manifest can grow into a second programming language. Keep executable logic in modules and require a demonstrated discovery or validation need for each new field.

**Unresolved decisions.** Before adoption, the pilot maintainers must establish the exact schema vocabulary, inspection transport, supported browser versions and event budget. Compare two independently authored components for interoperability and measure queue depth under representative workloads before fixing these values. Server rendering, hydration and offline synchronization require separate decisions if introduced.

## 6. Implementation

1. Publish the contract.

    Version the schema, example manifest, browser matrix and validation rules alongside the application. Assign ownership of the core modules, adapters, inspection endpoint and continuous integration checks.

2. Build a reference fixture.

    Compose two independently keyed search forms with a results component each. Each new submission supersedes the previous request immediately. For one form, submit A then B, complete B then A. Expect B to remain visible, two requests in total, no pending request and no change to the other form. A duplicate B completion must leave the result intact. In separate runs, cancel or fail the current request and expect idle or error state respectively, with no pending request. Record expected state and DOM observations after each event.

3. Exercise an agent change.

    Ask an agent to add a clear control to one form. Require a native button, a declared clear event and a transition that invalidates pending requests. Complete an earlier request after clearing. The form MUST return to idle, emit exactly one `results-cleared` output and issue zero new requests. The results component MUST clear its list and keep it empty after the stale completion. Repeat with a concurrent consumer edit to verify that integration stops on a stale base.

4. Enforce conformance.

    Run the following checks on each candidate revision. A conformance claim MUST identify the revision, schema, browser matrix, fixtures and results. All rows MUST pass. Run static checks once per artifact and browser checks in every declared profile. Missing evidence or an empty matrix MUST fail the claim. Review remaining normative requirements against the source.

| Check | Method and pass criterion |
| --- | --- |
| Native execution | Serve the core fixture with optional adapters removed and external origins blocked. All core interactions pass. Audit shipped code for zero third-party runtime dependencies. |
| Declaration | Parse without executing modules. Match 100% of managed hosts and imports against an independently maintained fixture inventory and resolve every declared reference. Reject fixtures containing duplicate IDs, unknown versions, missing exports and ambiguous rules. |
| Composition | Mount two instances, replace one with a compatible implementation and remove it. Observe zero changes to sibling state and zero remaining subscriptions owned by the removed instance. Reject cycles and incompatible bindings. |
| Replay | Exercise every declared rule at least once. Replay each trace twice from a fresh start with live effects disabled. Require zero differences from expected observations at every step and zero live requests. Reverse the completion order in a separate trace and verify its own expected results. |
| Failure isolation | Inject an invalid result into the last recipient. Require zero partial commits and zero effects. Exhaust the configured event budget and verify that dispatch stops with a diagnostic. |
| Inspection | Compare all live instances and edges with the fixture inventory. Two successive reads at rest must be equal, with zero new events, effects or synthetic secret values in exported data. |
| Agent changes | Run the clear-control task. Require an exact match to the expected owner and transitive consumer set, zero out-of-scope edits and all consumer tests passing. Block each seeded violation independently, including a stale base, unauthorized file edit, undeclared effect and incompatible output removal. |

**Evaluation of agent assistance.** Before adoption, run the same discovery, clear-control and consumer migration tasks against equivalent direct-script and contract-based fixtures. Hold model version, tool permissions, task text and time budget constant. Publish attempts, first-pass successes, missed consumers, unauthorized edits and reviewer corrections per task. A successful attempt satisfies the fixture and scope checks without intervention. Report assisted completions separately. The conformance checks establish properties of the application and its controls. They cannot establish that an agent will consistently complete a task.

## 7. References

- WHATWG [HTML](https://html.spec.whatwg.org/multipage/), [DOM](https://dom.spec.whatwg.org/) and [Fetch](https://fetch.spec.whatwg.org/) standards.
- W3C [CSS Cascading and Inheritance](https://www.w3.org/TR/css-cascade-5/) and [State Chart XML](https://www.w3.org/TR/scxml/).
- Ecma International [ECMAScript Language Specification](https://tc39.es/ecma262/).
- IETF [RFC 8259, The JavaScript Object Notation Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259).
- JSON Schema [Draft 2020-12](https://json-schema.org/draft/2020-12).
- Related records on the [technology stack](008-adr-tech-stack.md), [code review](009-adr-code-review.md) and [software supply chain security](018-adr-software-supply-chain-security.md).
- Earlier [ADR-019 proposal](https://github.com/sentenz/convention/pull/617), closed without merge.
