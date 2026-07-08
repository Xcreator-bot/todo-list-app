# React Todo List App

> A reusable React component-based todo list app demonstrating component hierarchy, props passing, and CSS styling.

🔗 **Live Demo:** https://xcreator-bot.github.io/todo-list-app/

![Todo App Preview](./assets/preview.png)

---

## Features

- Add, complete, and delete tasks
- Filter by All / Active / Done tabs
- Real-time stats (total, active, done counts)
- Clear all completed tasks at once
- Responsive CSS styling with hover effects

---

## Component Architecture

```
App                     ← Parent — owns all shared state
├── AddTodo             ← Controlled form (own input state)
├── Filter tabs         ← Inline in App
├── TodoList            ← Receives todos array + handlers as props
│   └── TodoItem × n   ← Leaf component — pure presentational
└── Stats bar           ← Derived from state, no extra state needed
```

| Component | Type | State | Props Received |
|---|---|---|---|
| `App` | Container | `todos`, `filter` | — |
| `AddTodo` | Form | `inputText` | `onAdd` |
| `TodoList` | Renderer | none | `todos`, `onToggle`, `onDelete` |
| `TodoItem` | Presentational | none | `todo`, `onToggle`, `onDelete` |

---

## Concepts Demonstrated

- **Props** — data flows one way: parent → child
- **State** — `useState` manages todos list and filter in `App`
- **Immutable updates** — `.map()` for toggle, `.filter()` for delete
- **Lifting state up** — all shared data lives in the parent `App`
- **Controlled inputs** — `AddTodo` form uses `value` + `onChange`
- **Conditional rendering** — "Clear completed" only shows when needed
- **List rendering** — `.map()` with unique `key` prop on each `TodoItem`

---

## Installation & Usage

No installation needed — open `index.html` directly in any browser.

```bash
git clone https://github.com/xcreator-bot/todo-list-app.git
cd todo-list-app
# open index.html in Chrome, Edge, or Firefox
```

> Requires internet connection — React loads from CDN.

---

## Project Structure

```
todo-list-app/
├── index.html                           ← complete runnable app
├── Component_Architecture_Explanation.md ← architecture breakdown
├── assets/
│   └── preview.png                      ← app screenshot
└── README.md                            ← this file
```

---

## Author

**Ammara Majeed**
Reg No: MAY26-FE30-55
Appverse Technologies — Remote Frontend Dev Internship
React Component Architecture Task
