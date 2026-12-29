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
      > Tools can read the intended structure, bindings, validation rules, and permitted actions from explicit declarations without executing the application.

    - Composable
      > Screens, controls, and adapters have explicit responsibilities, input and output contracts, and dependency boundaries that permit independent changes.

    - Deterministic
      > Equivalent initial state, configuration, and ordered inputs produce the same logical transitions, effect requests, and observable view state after rendering settles.

    - Introspectable
      > Tools can trace a route through its component hierarchy, contracts, and dependencies to the corresponding runtime state.

    - Verifiable
      > Static checks and repeatable tests can detect broken contracts, illegal transitions, and deviations from expected user behavior.

    - Web-Native
      > The application preserves URL navigation, browser history, semantic HTML, keyboard interaction, and assistive technology support through standard web APIs.

## 3. Decision

### 3.1. Angular

Use Angular Router for navigation, Angular components with semantic HTML templates for screens, and Reactive Forms for structured input. Keep transaction state in a feature-level transition function and [inject service adapters](https://angular.dev/guide/di) at the feature boundary.

All six drivers apply to the pilot. For recurring client-side forms, prefer the stack that makes a field's validation, ownership, and service dependencies easiest to trace and check. Angular brings together an explicit form tree, strict template checks, and tools for exploring route and injector hierarchies. Vue and SolidJS leave more of the form model to the application. React Router and SvelteKit organize mutations around routes, which is especially useful when the server owns validation.

This recommendation rests on documented capabilities. The pilot in [Implementation](#6-implementation) tests whether an agent can use them to change a field safely. Revisit the selection if server-handled forms cover the primary workflows or the pilot requires maintaining a second copy of the form model.

1. Rationale

    - Declarative
      > Route definitions bind paths to screens, and templates bind named controls to the form model. Generate a versioned description of these relationships at build time.

    - Composable
      > The screen owns the draft. Child controls report edits through defined interfaces. The feature owns submission and delegates network access to an injected adapter.

    - Deterministic
      > Apply a pure function `(state, event) → (nextState, effects)` before executing effects. Record responses and other external inputs as ordered events so tests can replay them without network access.

    - Introspectable
      > Use Angular DevTools for interactive diagnosis. Provide agents with a generated application graph and a read-only test interface that returns the active route, component IDs, validation status, and transaction state after each event.

    - Verifiable
      > Enable strict template checking for component bindings. Test transaction rules independently and exercise the complete workflow in a browser.

    - Web-Native
      > Use real links, labeled form controls, and submit buttons. Manage focus after navigation and announce save results through a status region.

## 4. Considered

The comparison separates capabilities of the UI technology from those of its router, compiler, and tools. Web Components provide a baseline for reusable controls. The application remains responsible for the six acceptance checks in [Implementation](#6-implementation).

**Framework and platform primitives**

| Candidate | Declarative | Composable | Web-Native |
| --- | --- | --- | --- |
| Angular | Templates and form groups | Inputs, outputs, injected services | [Native controls and attribute bindings](https://angular.dev/best-practices/a11y) |
| Vue with Vue Router | Templates and field bindings | Props, events, slots | [Semantic forms and labels](https://vuejs.org/guide/best-practices/accessibility.html) |
| React with React Router | JSX and route forms | Props, nested routes, actions | [Links render as anchors](https://reactrouter.com/how-to/accessibility) |
| SvelteKit | File routes and form actions | Layouts, pages, components | HTML form submission without JavaScript and [route announcements](https://svelte.dev/docs/kit/accessibility) |
| SolidJS with Solid Router | JSX and route definitions | Components, signals, resources | [Anchor-based navigation](https://github.com/solidjs/solid-router) |
| Web Components | HTML and element attributes | Properties, slots, DOM events | [Form-associated custom elements](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals) |

**Execution and verification**

The deterministic column identifies inputs the application must control during replay. The other columns identify inspection surfaces and checks available through the stack or its documented testing tools. Interactive developer tools alone cannot supply a stable machine-readable contract.

| Candidate | Deterministic | Introspectable | Verifiable |
| --- | --- | --- | --- |
| Angular | Record async validation and service results | Form tree, router and injector views | [Strict template binding checks](https://angular.dev/tools/cli/template-typecheck) |
| Vue with Vue Router | Record asynchronous results from composables | Route records, component state | [Component tests for props, events, and slots](https://vuejs.org/guide/scaling-up/testing.html) |
| React with React Router | Capture action results and loader revalidation | Route matches, props, action data | [Route stubs for isolated components](https://reactrouter.com/start/framework/testing) |
| SvelteKit | Replay server action responses | Route files and returned action data | [Component tests in a browser](https://svelte.dev/docs/svelte/testing) |
| SolidJS with Solid Router | Control resource resolution order | Route configuration and exposed signal values | [DOM tests with Solid Testing Library](https://docs.solidjs.com/guides/testing) |
| Web Components | Control lifecycle effects and async updates | DOM, public properties, element metadata | Test browser form validity and event payloads |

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

    Generate a versioned graph from route definitions, form declarations, and explicit feature metadata. Derive field constraints from the form model so the graph cannot become a second source of validation rules. The following excerpt describes one screen. Resolve every referenced component, field, event, and adapter during the build.

    ```json
    {
      "version": 1,
      "route": "/account/address",
      "screen": "AddressPage",
      "children": ["AddressForm"],
      "fields": [{ "id": "city", "required": true }],
      "owner": "AddressPage",
      "actions": { "save": "address.submit", "retry": "address.submit" },
      "transitions": {
        "address.submit": {
          "from": ["editing", "failed"],
          "requires": "valid",
          "to": "saving",
          "effect": "AddressService.save"
        }
      },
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

3. Run the pilot against all six drivers.

    Ask an engineering agent to add a required postal code field to the existing address form. Supply the repository, generated graph, and test fixtures. Review the change against the following criteria before extending the convention to other screens.

    | Driver | Acceptance criterion |
    | --- | --- |
    | Declarative | The generated graph includes the new field and its required constraint from source. An unresolved action or effect fails the build. |
    | Composable | A test mounts the form with a substitute parent, observes its submission event, and makes zero service calls. Only the screen invokes the save adapter. |
    | Deterministic | Both replays match all five rows, with exactly two save requests in total. Compare the settled view after each event with live networking disabled. |
    | Introspectable | Starting from the URL, the agent identifies the form, field, owner, and effect through the graph. Snapshot IDs and state match the graph and trace at every step. |
    | Verifiable | An incompatible component input fails compilation. An empty postal code blocks submission. Removing the duplicate-submit guard causes the replay test to fail. |
    | Web-Native | Direct navigation and Back/Forward restore the expected screen. Keyboard users can submit and retry. Focus moves to the error summary on failure. A screen reader conveys the field error and save result. |

    Automate build, replay, and browser assertions in continuous integration. Reject production builds that expose the test interface. Record the browser and screen reader used for the manual accessibility check and any failures observed.

## 7. References

- [ADR 008 on Tech Stack](008-adr-tech-stack.md)
- [Angular template bindings](https://angular.dev/guide/templates/binding)
- [Angular component outputs](https://angular.dev/guide/components/outputs)
- [Angular DevTools](https://angular.dev/tools/devtools)
- [W3C Web Accessibility Initiative forms tutorial](https://www.w3.org/WAI/tutorials/forms/)
