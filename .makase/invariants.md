# Invariants

## 002 — Show how many are left

The "N left" line must stay server-rendered from the live `done` flags every time the page is rendered — `left()` in `app/main.py` counts `not todo.done` and returns `Nothing left` at zero and `1 left` at one — rather than coming from a stored counter, a cached value, or client-side script, because routes and tests flip `todo.done` directly and a cached count would drift from the list, while server rendering keeps every reload correct with no JavaScript; the line must remain its own line under the heading, must not count done to-dos, and adding a to-do through `POST /todos` must raise it by one, since those are the observable promises of the card. No alternative was tried and failed: the first implementation passed the whole suite, and the two new tests failed before it only because the line did not exist yet. Detail lives in `.makase/specs/002-show-how-many-are-left/spec.html` and its `tasks.html`.
