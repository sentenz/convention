# ADR-019: Web-Native Frontend Framework for Agentic Engineering

This Architecture Decision Record (ADR) proposes Lit and a versioned application specification for browser interfaces that software agents can inspect, modify, and verify.

- [1. State](#1-state)
- [2. Context](#2-context)
- [3. Decision](#3-decision)
  - [3.1. Lit](#31-lit)
- [4. Considered](#4-considered)
  - [4.1. Lit](#41-lit)
  - [4.2. Native Custom Elements](#42-native-custom-elements)
  - [4.3. React](#43-react)
- [5. Consequences](#5-consequences)
- [6. Implementation](#6-implementation)
- [7. References](#7-references)

## 1. State

- Author(s): sentenz
- Date: 2026-12-27
- Status: Proposed

## 2. Context

An engineering agent adding a retry control must discover which component owns the request, when retry is legal, and how to verify the result. A rendered button reveals little about those relationships. Reading every event handler to reconstruct them makes even a local change difficult to review.

This decision covers new browser applications where agents work on source code and verify changes in a test environment. It leaves existing applications and the documentation site unchanged.

1. Decision Drivers

    - Declarative
      > An agent can determine the intended structure, bindings, and permitted actions from a machine-readable specification without executing application code.

    - Composable
      > Each component owns a defined responsibility and composes through explicit inputs, slots, and events that can be checked independently.

    - Deterministic
      > Equivalent initial state, configuration, and ordered inputs produce the same state transitions and effect requests.

    - Introspectable
      > Tools can correlate component types, instances, hierarchy, contracts, dependencies, and observable runtime state through stable identifiers.

## 3. Decision

### 3.1. Lit

Use [Lit](https://lit.dev/docs/components/overview/) to implement Web Components. Use semantic HTML for standard controls. A versioned JSON document defines application composition and behavior through references to registered components, transitions, and effects. Lit templates render the resulting state. The application owns the specification, replay rules, and inspection interface.

1. Rationale

    - Declarative
      > Validate the document against JSON Schema before mounting. Each node declares an instance ID, element name, input bindings, and event mappings. Parent and slot references define the hierarchy. Resolve names against a registry at build time. Keep executable expressions out of the document.

    - Composable
      > Parents supply properties and assign children to named slots. Children emit events with validated payloads. Each state field has one owner, and only that owner's transition function can update it.

    - Deterministic
      > Process one event at a time through a pure function `(state, event) → (nextState, effects)`. Adapters execute effects and enqueue results, including clock readings and generated IDs, as ordered events. Replay substitutes recorded results and disables live effects.

    - Introspectable
      > Publish component APIs in a Custom Elements Manifest. Join those definitions to the application's instance graph by element name. A read-only test interface returns the specification version, event sequence number, instance IDs, and allowlisted state after each committed transition.

For example, the following node binds a retry control to the request owner. The identifiers refer to entries in the application registry.

```json
{
  "id": "retry",
  "element": "request-retry",
  "parent": "request",
  "slot": "actions",
  "inputs": { "enabled": "request.canRetry" },
  "events": { "retry-requested": "request.retry" }
}
```

The registry declares `request.retry` as a transition that can request the `fetch` effect. The request owner derives `canRetry` from the `failed` state. On the first retry it enters `loading` and emits one fetch effect. A second retry while loading leaves state unchanged and emits no effect, even if the button has yet to render its disabled state. An agent can verify this invariant from the transition trace and then check the rendered button.

## 4. Considered

### 4.1. Lit

[Lit](https://lit.dev/docs/components/overview/) adds reactive properties and declarative HTML templates to custom elements.

- Pros

  - Public interfaces
    > Element names, properties, slots, and DOM events provide a common vocabulary for the specification and the browser.

  - Rendering
    > Reactive templates reduce the code needed to keep native controls synchronized with state.

- Cons

  - Scheduling
    > Lit can batch updates, so a rendered view may omit intermediate states. Verification requires a separate transition trace.

  - Additional contracts
    > Templates can contain arbitrary JavaScript. Static discovery requires an explicit specification and registry.

### 4.2. Native Custom Elements

[Native Custom Elements](https://html.spec.whatwg.org/multipage/custom-elements.html) expose browser-defined registration and lifecycle APIs.

- Pros

  - Interoperability
    > The same component contracts and inspection model work without a rendering dependency.

- Cons

  - Rendering consistency
    > Teams must define shared rules for updating DOM nodes and signaling render completion across independently maintained elements.

### 4.3. React

[React](https://react.dev/learn/passing-props-to-a-component) composes views from components that receive inputs through props.

- Pros

  - State modeling
    > Declarative views and pure reducers support the same event replay model.

- Cons

  - Browser integration
    > A React component can render several DOM nodes or none. Exposing each reusable unit as a registered custom element requires an adapter and a mapping between component and element identities.

## 5. Consequences

- Positive

  - Local review
    > A reviewer can trace an event from its source to the state owner and identify affected consumers before running the application.

  - Reproducible failures
    > A failing trace becomes a regression fixture with explicit inputs and expected effects.

- Negative

  - Maintenance
    > Registry entries, schema migrations, and inspection fixtures add work whenever a public contract changes.

  - Scope of replay
    > Replay covers logical state and ordered effect requests. Browser layout, animation timing, and network latency require separate checks.

- Risks

  - Contract drift
    > Compare the generated manifest with the registry in continuous integration and exercise declared bindings in a browser.

  - Sensitive data exposure
    > Use synthetic fixtures, exclude credentials and raw payloads from snapshots, and omit the inspection interface from production builds.

## 6. Implementation

1. Define the specification and component catalog.

    Pilot the retry flow in one application. Version its schema, component registry, and initial state together. Validate document shape with JSON Schema and use a separate graph check to reject duplicate IDs, parent cycles, unresolved bindings, invalid slots, and incompatible event payloads.

2. Implement the transition runner and effect adapters.

    Record the initial state, configuration, specification and build versions, and ordered events. Start with a failed request and replay `retry → retry → success`. Assert the resulting states are `loading`, `loading`, and `succeeded`, with exactly one fetch request and no live network access during replay.

3. Verify discovery and rendering in continuous integration.

    Require a test client to locate the retry control, its owner, and its effect dependency using only the catalog, graph, and snapshots. Compare two replays step by step. In a browser, hold the response pending, await the control's Lit update, and verify that the native button is disabled. Fail the build if a broken binding passes validation or the production bundle exposes the test interface.

## 7. References

- [ADR 008 on Tech Stack](008-adr-tech-stack.md)
- [Lit components overview](https://lit.dev/docs/components/overview/)
- [Lit reactive update cycle](https://lit.dev/docs/components/lifecycle/#reactive-update-cycle)
- [HTML Standard for custom elements](https://html.spec.whatwg.org/multipage/custom-elements.html)
- [Custom Elements Manifest](https://github.com/webcomponents/custom-elements-manifest)
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12)
- [React component props](https://react.dev/learn/passing-props-to-a-component)
