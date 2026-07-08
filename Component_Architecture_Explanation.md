# Todo List App — Component Architecture Explanation

**Ammara Majeed | Reg No: MAY26-FE30-55 | Appverse Technologies**
**Task:** Reusable React Components — Todo List App

---

## Component Hierarchy

```
App                          ← Parent — owns ALL shared state
├── AddTodo                  ← Controlled form — owns its own input state
├── FilterTabs               ← Built inline in App (3 filter buttons)
├── TodoList                 ← Receives todos array + handlers as props
│   ├── TodoItem             ← Displays one todo — pure presentational
│   ├── TodoItem
│   └── TodoItem
└── ClearCompleted button    ← Conditionally rendered in App
```

---

## Component Breakdown

### 1. `TodoItem` — Leaf Component (Presentational)
**Props received:** `todo` (object), `onToggle` (function), `onDelete` (function)

The smallest unit. Displays one todo: a checkbox, the text, and a delete button.
This component owns NO state — it only reads props and calls handler functions.
The same component renders every single row in the list, just with different data.

### 2. `TodoList` — Middle Layer (List Renderer)
**Props received:** `todos` (array), `onToggle` (function), `onDelete` (function)

Maps over the `todos` array and renders a `TodoItem` for each one. Passes the
handler functions straight through (prop drilling). Shows an empty-state message
when the filtered list is empty.

### 3. `AddTodo` — Controlled Form Component
**Props received:** `onAdd` (function)
**Own state:** `inputText` (string)

Manages its own `inputText` state — this is the right call because nothing else
in the app needs to know what the user is currently typing. On submit, it calls
`onAdd(text)` to send the new todo text up to App, then clears itself.

### 4. `App` — Parent (Source of Truth)
**State:** `todos` (array of objects), `filter` (string)

Owns all data that is shared between components. All handlers live here:
- `handleAdd` — adds a new todo to the array
- `handleToggle` — flips a todo's completed status (immutably, via `.map()`)
- `handleDelete` — removes a todo (immutably, via `.filter()`)
- `handleClearCompleted` — removes all completed todos at once

Passes everything down as props to child components.

---

## Key Props & State Decisions

| Decision | Reason |
|---|---|
| `todos` state lives in App | Both TodoList and the stats bar need it — lift to shared parent |
| `filter` state lives in App | Filters what TodoList renders — must live where it controls |
| `inputText` state lives in AddTodo | Only AddTodo needs it — keep state as local as possible |
| Handlers defined in App | State lives in App, so only App can update it |
| Each TodoItem gets `key={todo.id}` | React needs unique keys to track list items efficiently |
| State updated immutably | `.map()` and `.filter()` return new arrays — never mutate directly |

---

## How Props Flow

```
App owns: todos, filter, handlers
    ↓ props
TodoList receives: todos (filtered), onToggle, onDelete
    ↓ props
TodoItem receives: todo (one object), onToggle, onDelete

App owns: handleAdd
    ↓ props
AddTodo receives: onAdd
    (AddTodo calls onAdd when form submits → App updates todos state)
```

---

## Installation & Usage

1. Download and unzip the project
2. Open `index.html` in Chrome, Edge, or Firefox
3. Requires internet connection (React loads from CDN)

**Features:**
- Add tasks by typing and clicking "+ Add" or pressing Enter
- Click the circle to mark a task complete/incomplete
- Click ✕ to delete a task
- Filter by All / Active / Done tabs
- "Clear completed" removes all done tasks at once
- Stats bar shows total, active, and done counts in real time

---

*Ammara Majeed | MAY26-FE30-55 | Appverse Technologies*
