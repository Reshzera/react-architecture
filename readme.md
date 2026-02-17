# React Architecture Overview — Internal Design and Execution Model

This document explains the internal architecture of React from a systems perspective, focusing on the rendering model, Fiber architecture, scheduling, reconciliation, and hooks implementation principles.

It is intended for engineers who want to understand how React works internally, beyond the public API.

---

# 1. Core Principle: UI as a Function of State

React is built on a declarative paradigm:

```js
UI = f(state);
```

Instead of imperatively manipulating the DOM, React computes a new UI description whenever state changes.

Example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

When `setCount` is called:

1. React schedules an update
2. React re-executes the component function
3. React compares the new output with the previous output
4. React applies only the necessary changes to the DOM

---

# 2. React Architecture Layers

React can be divided into three major architectural layers:

```
React Core
 ├── Reconciliation (diff engine)
 ├── Scheduler (priority and timing)
 └── Renderer (DOM, Native, Custom)
```

Detailed:

```
Component Update
      ↓
Scheduler decides priority
      ↓
Reconciliation builds new Fiber tree
      ↓
Commit phase applies changes via Renderer
      ↓
Host environment updated (DOM / Native)
```

---

# 3. Virtual DOM and Element Trees

React represents UI using plain JavaScript objects called React Elements.

Example:

```jsx
<div>Hello</div>
```

Becomes:

```js
{
  type: "div",
  props: {
    children: "Hello"
  }
}
```

These elements form a tree structure:

```
App
 └── div
      └── text
```

React keeps two versions:

- Current Tree (what is rendered)
- Work-In-Progress Tree (what is being computed)

---

# 4. Fiber Architecture (Core of Modern React)

Fiber is React’s internal data structure introduced in React 16.

Each component instance corresponds to a Fiber node.

Simplified structure:

```js
const fiber = {
  type,
  props,
  state,
  child,
  sibling,
  return,
  alternate,
  flags
}
```

Key properties:

- `child`: first child node
- `sibling`: next sibling node
- `return`: parent node
- `alternate`: previous version of this fiber
- `flags`: side effects (update, placement, deletion)

Fiber enables:

- Incremental rendering
- Pausing and resuming work
- Prioritization
- Interruptible rendering

---

# 5. The Two Phases of React Rendering

React rendering is split into two phases:

## Phase 1: Render Phase (Reconciliation)

Goal:
Build the next Fiber tree.

Characteristics:

- Pure computation
- Interruptible
- No DOM mutations

Steps:

```
State update
  ↓
Component function executes
  ↓
New element tree generated
  ↓
Fiber tree constructed
  ↓
Differences recorded
```

This phase can be paused and resumed.

---

## Phase 2: Commit Phase

Goal:
Apply changes to the DOM.

Characteristics:

- Synchronous
- Cannot be interrupted
- Fast execution

Operations:

- DOM insertion
- DOM updates
- DOM removal
- Running layout effects

---

# 6. Reconciliation Algorithm

Reconciliation determines what changed between two trees.

Simplified algorithm:

Case 1: Same type

```
<div> → <div>
Reuse node, update props
```

Case 2: Different type

```
<div> → <span>
Destroy old, create new
```

Case 3: Lists with keys

Keys allow React to match elements correctly:

```jsx
items.map((item) => <Row key={item.id} />);
```

Without keys, React falls back to index-based matching.

---

# 7. Scheduling and Priorities

React uses a cooperative scheduler.

Not all updates have equal priority.

Examples:

High priority:

- User input
- Typing

Low priority:

- Data fetching results
- Background rendering

React assigns updates to priority lanes internally.

This enables features like:

- Concurrent rendering
- useTransition
- Suspense

---

# 8. Update Flow Internally

Full update lifecycle:

```
setState called
   ↓
Update object created
   ↓
Update added to Fiber queue
   ↓
Scheduler assigns priority
   ↓
Render phase builds new tree
   ↓
Commit phase applies changes
```

---

# 9. Hooks Architecture Internals

Hooks are stored in a linked list attached to the Fiber.

Example conceptual structure:

```js
fiber.memoizedState = {
  state: 0,
  next: {
    state: false,
    next: null,
  },
};
```

Hooks depend on call order.

This explains the rule:

"Do not call hooks conditionally"

Because React identifies hooks by position, not by name.

---

# 10. Double Buffering (Current vs Work-In-Progress)

React maintains two Fiber trees:

```
current tree
work-in-progress tree
```

During render:

```
current → cloned → work-in-progress
```

After commit:

```
work-in-progress becomes current
```

This ensures consistency and enables interruption.

---

# 11. Batching

React batches updates to reduce unnecessary renders.

Example:

```js
setCount(1);
setFlag(true);
```

Results in:

```
One render, not two
```

React 18 introduced automatic batching across async boundaries.

---

# 12. Renderer Abstraction

React core is platform-agnostic.

Renderers implement platform-specific behavior.

Examples:

- react-dom
- react-native
- react-three-fiber

Renderer responsibilities:

- Creating host nodes
- Updating host nodes
- Deleting host nodes

---

# 13. Why Fiber Exists

Before Fiber, React used synchronous recursion.

Problems:

- No interruption
- UI blocking
- Poor responsiveness

Fiber enables:

- Interruptible rendering
- Time slicing
- Prioritization
- Concurrency

---

# 14. Summary Diagram

```
setState()
   ↓
Scheduler
   ↓
Render Phase (build Fiber tree)
   ↓
Reconciliation
   ↓
Commit Phase
   ↓
Renderer updates DOM
```

---

# 15. Key Concepts Summary

Core concepts:

- Declarative UI
- Virtual DOM
- Fiber architecture
- Reconciliation
- Scheduler
- Render phase vs Commit phase
- Hooks linked to Fiber
- Double buffering
- Concurrent rendering

---

# 16. Mental Model

React is not a DOM library.

React is a scheduling and reconciliation engine that computes UI state transitions efficiently.

DOM rendering is just one renderer implementation.
