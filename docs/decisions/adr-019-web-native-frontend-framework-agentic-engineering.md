# ADR-019: Web-Native Frontend Framework for Agentic Engineering

This Architecture Decision Record (ADR) proposes Angular for new end-user web applications with multiple screens, structured forms, and recoverable transactions.

- [1. State](#1-state)
- [2. Context](#2-context)
- [3. Decision](#3-decision)
  - [3.1. Angular](#31-angular)
- [4. Considered](#4-considered)
  - [4.1. Angular](#41-angular)
  - [4.2. Vue with Vue Router](#42-vue-with-vue-router)
  - [4.3. React with React Router](#43-react-with-react-router)
  - [4.4. SvelteKit](#44-sveltekit)
  - [4.5. SolidJS with Solid Router](#45-solidjs-with-solid-router)
  - [4.6. Web Components](#46-web-components)
- [5. Consequences](#5-consequences)
- [6. Implementation](#6-implementation)
- [7. References](#7-references)

## 1. State

- Author(s): sentenz
- Date: 2026-12-27
- Status: Proposed

## 2. Context

An **end-user frontend framework** supplies the conventions and runtime that connect URLs, screens, user input, application state, and responses from services. A library combined with a router and a form strategy can fulfill the same role. The end user is the person completing a task. Engineering agents assist developers in changing and verifying that experience.

**Web-native** means that people can use browser history, open a direct link, operate semantic HTML controls by keyboard, and perceive validation and status messages through assistive technology. Custom elements are one way to implement controls. They are optional at the application boundary.

Consider a person editing an address in account settings. A failed save must preserve the draft, explain the failure, and allow another attempt. An agent changing the retry behavior needs to locate the route, form, state owner, and service call, then verify both the visible result and the sequence of requests.

This decision covers new interactive applications with that workflow. Static sites, standalone widgets, design systems, and migrations of existing applications are outside its scope.

1. Decision Drivers

    - Declarative
      > Routes, semantic views, field constraints, and permitted actions have explicit representations that tools can read without running the application.

    - Composable
      > Screens, controls, and service adapters have defined inputs, outputs, ownership, and rules for composition.

    - Deterministic
      > Given the same initial state, configuration, and ordered events, the application produces the same logical transitions and effect requests.

    - Introspectable
      > Tools can connect routes, component hierarchies, interface contracts, dependencies, and observable runtime state through stable identifiers.

## 3. Decision

### 3.1. Angular

Use Angular Router for navigation, Angular components with semantic HTML templates for screens, and Reactive Forms for structured input. Keep transaction state in a feature-level transition function and [inject service adapters](https://angular.dev/guide/di) at the feature boundary.

The deciding factor is the ability to trace a field from a URL through an explicit form model to a service dependency. Angular supplies conventions for all three and development tools for examining the running application. This reduces the number of project-specific conventions an agent must learn for each form. The selection assumes complex client-side forms recur across screens. Reconsider it if ordinary server-handled forms cover the primary workflows.

1. Rationale

    - Declarative
      > Route definitions bind paths to screens, and templates bind named controls to the form model. Generate a versioned description of these relationships at build time.

    - Composable
      > The screen owns the draft. Child controls report edits through defined interfaces. The feature owns submission and delegates network access to an injected adapter.

    - Deterministic
      > Apply a pure function `(state, event) → (nextState, effects)` before executing effects. Record responses and other external inputs as ordered events so tests can replay them without network access.

    - Introspectable
      > Use Angular DevTools for interactive diagnosis. Provide agents with a generated application graph and a read-only test interface keyed by the same identifiers.

Angular provides the router, form model, component interfaces, and dependency injection. The application supplies the graph, replay semantics, inspection interface, and accessible behavior. Every candidate requires equivalent application-level work.

## 4. Considered

The comparison uses the address workflow throughout. Each row identifies the artifacts available for analysis and where the application must supply additional behavior. The deterministic column identifies the boundary to control during replay. No candidate guarantees reproducible network responses or rendering times.

| Candidate | Declarative | Composable | Deterministic | Introspectable |
| --- | --- | --- | --- | --- |
| Angular | Routes, templates, form groups | Components, outputs, injected services | Isolate async validators and service results | Form tree, router and injector views |
| Vue with Vue Router | Route records, templates, field bindings | Props, events, composables | Capture async work in composables | Route records and component state, project-defined field graph |
| React with React Router | Route modules, JSX, forms | Props, nested routes, actions | Record action results and loader revalidation | Route matches and component props, project-defined form model |
| SvelteKit | File routes, HTML forms, actions | Layouts, pages, components | Replay server action results | Route files and returned action data, explicit client/server correlation |
| SolidJS with Solid Router | Route definitions, JSX | Components, signals, resources | Control resource resolution order | Route configuration and selected signal values |
| Web Components | HTML and element attributes | Properties, slots, DOM events | Control lifecycle effects and async updates | DOM and element metadata, application-defined route and state graph |

### 4.1. Angular

[Angular Router](https://angular.dev/guide/routing) and [Reactive Forms](https://angular.dev/guide/forms/reactive-forms) provide the navigation and input models for the selected application architecture.

- Pros

  - Explicit structure
    > A form group exposes controls and validation state independently of the rendered DOM.

- Cons

  - Coordination cost
    > Form state and transaction state can diverge unless the feature defines exactly when it captures a draft for submission.

### 4.2. Vue with Vue Router

[Vue](https://vuejs.org/guide/essentials/forms.html) binds form inputs to reactive state and [Vue Router](https://vuejs.org/guide/scaling-up/routing.html) maps URLs to views.

- Pros

  - Direct bindings
    > A small form can express the connection between fields and draft values in its template.

- Cons

  - Validation discovery
    > The project must standardize how tools find validation rules distributed across components and composables.

### 4.3. React with React Router

[React](https://react.dev/learn/passing-props-to-a-component) composes views through props. [React Router](https://reactrouter.com/start/framework/actions) associates mutations with route actions.

- Pros

  - Route ownership
    > A route can group its submission behavior with the data it displays.

- Cons

  - Trace reconstruction
    > The project must connect field state, action results, and subsequent data reloads in a single transaction trace.

### 4.4. SvelteKit

[SvelteKit](https://svelte.dev/docs/kit/routing) combines file-based routing with [server form actions](https://svelte.dev/docs/kit/form-actions).

- Pros

  - Progressive enhancement
    > An ordinary HTML form can submit before client JavaScript loads, making this a strong choice for server-led workflows.

- Cons

  - Cross-tier inspection
    > A trace of an enhanced form must correlate browser state with validation and effects on the server.

### 4.5. SolidJS with Solid Router

[SolidJS](https://github.com/solidjs/solid) provides fine-grained reactivity and [Solid Router](https://github.com/solidjs/solid-router) supplies navigation.

- Pros

  - Derived state
    > The feature can derive whether submission is available from validation and pending state.

- Cons

  - State discovery
    > The project must identify which reactive values constitute a complete, stable snapshot of the form.

### 4.6. Web Components

[Native custom elements](https://html.spec.whatwg.org/multipage/custom-elements.html) provide a browser component primitive. [Lit](https://lit.dev/docs/components/overview/) and [FAST Element](https://fast.design/docs/3.x/introduction/) support authoring components. [Stencil](https://stenciljs.com/docs/introduction) compiles them.

- Pros

  - Reuse
    > A shared address control can expose the same public interface across applications.

- Cons

  - Application scope
    > Choosing an element implementation leaves routing, form coordination, and transaction ownership open. These technologies remain candidates for shared controls.

## 5. Consequences

- Positive

  - Traceable changes
    > An agent can follow a field from its route to its validation rule and submission adapter before editing code.

  - Observable recovery
    > Paired browser and replay tests verify both the retained draft and the number of save attempts.

- Negative

  - Framework coupling
    > Screens depend on Angular routing and form APIs. Keeping transaction functions independent of Angular limits migration work.

  - Tooling cost
    > Build tooling must maintain the mapping between framework declarations and stable identifiers as the application evolves.

- Risks

  - Incomplete discovery
    > Require explicit metadata for dynamically constructed fields and compare the generated graph with mounted controls in tests.

  - Exposure of personal data
    > Use synthetic drafts and allowlist status fields in snapshots. Exclude the inspection interface from production builds.

## 6. Implementation

1. Publish the feature contract.

    Generate a versioned graph from route definitions, form declarations, and explicit feature metadata. The following excerpt describes one screen. Resolve every referenced component, field, event, and adapter during the build.

    ```json
    {
      "version": 1,
      "route": "/account/address",
      "screen": "AddressPage",
      "children": ["AddressForm"],
      "fields": [{ "id": "city", "required": true }],
      "owner": "AddressPage",
      "actions": { "save": "address.submit", "retry": "address.submit" },
      "dependencies": ["AddressService.save"]
    }
    ```

2. Verify transaction behavior.

    Start with a valid synthetic draft. Run the following sequence twice with recorded responses. Compare states and ordered effects after every event. Only a valid draft in the editing or failed state can trigger a save. Capture the draft when the request starts and ignore submissions while saving. Count client requests separately from server commits.

    | Event | Resulting state | Total save requests | User-visible result |
    | --- | --- | --- | --- |
    | Save | Saving | 1 | Pending status and disabled Save |
    | Failure | Failed | 1 | Draft retained, error announced, Retry available |
    | Retry | Saving | 2 | Pending status and disabled Retry |
    | Duplicate retry | Saving | 2 | No additional submission |
    | Success | Saved | 2 | Confirmation announced |

3. Verify the end-user experience.

    Open the address URL directly and navigate away and back through browser history. Complete the form by keyboard. Confirm that an empty city prevents submission and that its error is associated with the field. Confirm that focus moves to the error summary after a failed save, verify the draft survives retry, and confirm status announcements with a screen reader.

4. Verify agent discovery in continuous integration.

    Require a test client to discover the state owner and save dependency from the graph. Compare the active route, component IDs, validation status, and transaction state against read-only snapshots after each event. Reject unresolved references, replay mismatches, and production builds that expose the test interface.

## 7. References

- [ADR 008 on Tech Stack](008-adr-tech-stack.md)
- [Angular template bindings](https://angular.dev/guide/templates/binding)
- [Angular component outputs](https://angular.dev/guide/components/outputs)
- [Angular DevTools](https://angular.dev/tools/devtools)
- [W3C Web Accessibility Initiative forms tutorial](https://www.w3.org/WAI/tutorials/forms/)
