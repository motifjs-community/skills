# Conditionals, lists, frames and slots

## `x-wait` — the primary way to show/hide (prefer this)

```tsx
<p x-wait={() => !state.loggedIn}>Welcome back</p>     // waits WHILE the fn returns true
<p x-display={() => state.loggedIn}>Welcome back</p>   // exact inverse, same machinery
```
Compiled to `bindings.wait` / `bindings.display`. Works on plain DOM tags, class components (elementless
ones included), function components and Options components alike.

Measured behaviour (`packages/tests/src/components/x-wait-semantics.test.ts`):

- **Lazy build.** If the condition is `true` on first evaluation the element is never `build()`ed —
  neither it nor its subtree enters the DOM, a placeholder is left instead. The component object still
  exists: a class runs its constructor and `onInitializing`/`onInitialized`/`onConfig`/`onConfigured`, a
  function component runs its body; `view()`, `onBuilding`/`onBuilt`/`onMounted` and the subtree's setup
  wait until it first becomes visible. A panel that starts closed builds no view until then.
- **Instance preserved.** After the first build, toggling only hides/shows. The component is **not**
  disposed, so scroll position, form input and third-party plugin state survive. `onDisposing`/
  `onDisposed` do not fire.
- **Both are synchronous on first render.** The first content navigated into an empty `Frame`
  lands during `build()`, so `&&`, ternary and a JSX-returning `{this.part()}` are in the DOM when
  `build()` returns — same as the directive. Later branch *changes* are async (the outgoing content
  is awaited-disposed first; latest navigation wins).

A hidden element leaves the DOM with either strategy: the default puts a `<!--h-->` trace in its place,
`options={{ hideStrategy: 'detach' }}` leaves none and re-inserts by position in the parent. Hiding fires
`onDeactivated` on the component and its visible subtree (`onActivated` when it is shown again); bindings
keep running while hidden, so the element comes back with current values.

## `&&` — only when you actually want construct/dispose

```tsx
{state.loggedIn && <p>Welcome back</p>}
```
Compiled to `bindings.when`. A **new instance is created** every time the condition becomes truthy
and **disposed** every time it becomes falsy. The branch is rebuilt only when the condition **value**
changes (`Object.is`; two falsy values count as the same): `{state.n > 0 && <X/>}` keeps the same `X`
while `n` goes 1 → 2 → 3, and `{state.user && <X/>}` rebuilds when `state.user` is replaced by
another object. A number condition renders nothing for `0` (no `0` text), but
`{state.items.length && <X/>}` rebuilds `X` on every count change; write `> 0` to keep it.

Choose it only when that churn is the point: a third-party plugin that must really be destroyed, or
content too heavy to keep in memory while hidden. Otherwise `x-wait` is cheaper and more predictable.

| Situation | Use |
|---|---|
| Show/hide, state must survive | `x-wait` / `x-display` |
| Starts hidden, heavy content | `x-wait` (never built) |
| Must genuinely dispose on hide | `{cond && <X/>}` |
| One of two branches | ternary |
| Only text changes | getter |

## Ternary

```tsx
{state.loading ? <Spinner /> : <Content data={state.data} />}
{state.level > 2 ? <Gold/> : state.level > 1 ? <Silver/> : <Bronze/>}   // nested OK
```
Compiled to `bindings.ternary`; each branch receives a `Frame` and `navigate()`s into it. The old
branch's running animations are cancelled, then it is disposed and **plays its leave transition** if it
has one; the new branch is placed at once and the order follows the nearest element ancestor's
transition `mode` (`concurrent` default, `out-in`, `in-out` — `<div transition={{ mode: 'out-in' }}>`
around the expression works). The same holds for `&&`, `{this.method()}`, `switch` swaps and every
`frame.navigate`. Without a leave transition the new branch is placed after the old one has finished
disposing. A branch is rebuilt only when its condition value changes (`Object.is`); in a nested ternary
the inner branch is kept while the outer value stays the same.

A branch does not have to be JSX: an expression in a branch behaves as if it were written alone in child
position. `{note.pinned ? this.badge(note) : null}` places what the call returns (a component, or live
text) and evaluates the call again when a value it read changes; `.map` in a branch builds a live list;
`&&`, `??`, `||`, an array and `new` follow the same rule. A branch disposes its content when it is left,
so an instance built outside it (kept in a variable or in `this.childs`) shows only the first time:
`{open ? this.childs : null}` does not bring the children back. Show and hide the same instance with
`x-display` / `x-wait`. In development mode `MJX131` warns when a disposed instance is about to be placed
again.

**Props inside a branch are snapshots.** The branch is built once and kept while the condition value
stays the same, so a component prop written as a plain expression (`<Content data={state.data} />`,
`<Badge count={state.n} />`) holds the value from when the branch was built, exactly as outside a
conditional. Pass a getter and read it with the `Bind<T>` contract to keep it live:

```tsx
<Badge count={() => state.n} />
// Badge: interface Props { count: Bind<number> }  …  <span>{() => read(this.props.count)}</span>
```

For plain text use a getter instead: `<span>{() => state.done ? '✓' : '✗'}</span>`. It compiles to
`bindings.ternary` with a text node per branch; the hand-written single binding is `bindings.text(fn)`,
which sets the element's `textContent` and so removes any other children.

### Compiler restriction (important)

Inside a JSX child position, **do not** write a block-bodied arrow that declares locals and then
returns a conditional:

```tsx
{() => { const label = compute(state.x); return state.ok ? <A t={label}/> : <B/>; }}  // ✗ ReferenceError: label
```
The compiler lifts the conditional out of the closure. Use an expression-bodied arrow, move the
logic into a named method, or compute inside the branch:

```tsx
{() => state.ok ? <A t={compute(state.x)}/> : <B/>}                                   // ✓
{this.renderStatus()}   // where renderStatus() returns bindings-free JSX or a component  // ✓
```

## Lists with `.map`

```tsx
const state = reactive({ todos: [{ id: 1, title: 'Buy milk', done: false }] });

<ul>
  {state.todos.map(todo => (
    <li key={todo.id} class={() => todo.done ? 'done' : ''}>
      <input type="checkbox" checked={() => todo.done} onchange={(e) => todo.done = e.target.checked} />
      {todo.title}
      <button onclick={() => state.todos.splice(state.todos.indexOf(todo), 1)}>×</button>
    </li>
  ))}
</ul>
```

- Compiled to `bindings.list(() => state.todos, (todo) => ...)`. Add/remove/reorder patch the
  DOM minimally (identity diff with longest-increasing-subsequence moves).
- **Row identity is the item object** (the raw object behind the proxy), not `key`: an object present
  in the old and new array keeps its row (moved if needed); a removed object's row is disposed; fresh
  objects (a refetched list) get new rows even with the same `id`. The same object may appear more
  than once (`push(items[0])`, `splice(i, 0, items[j])`): each occurrence gets its own row, all
  showing that object. Array methods never copy items; write `{ ...item }` for an independent copy.
  Primitive items (`string[]`) keep
  their row when the same value stays at the same index, or anywhere when the render function takes
  no `index` parameter. An object item's row is reused when it moves, so the `index` a render function
  receives is the position when the row was built; a sort does not update it.
- **`key`**: optional; it identifies items. It does not take part in matching and does not change DOM
  reuse. If you write one, keep it stable and unique: a duplicate key raises the `MJX202` dev warning.
- Items are reactive: mutating `todo.done` updates only that row.
- `{state.todos.filter(t => !t.done).map(...)}` is reactive when the filter reads reactive fields.
- `items.map(function (item) { … }, ctx)`: the second `map` argument is honoured as `this`.
- The render function must return a component (instance, class or factory); anything else throws
  `MJX201` (reported through the list effect as `MJX208`) and that update places no rows at all. To
  skip items, filter first (`.filter(...).map(...)`) instead of returning `null`.
- **Thousands of rows in one update block the page while they build.** Put `x-chunk` on the
  element that holds the rows: the first 100 build at once, the rest are created in order over the
  next frames, each with the index it has when its turn comes; an item removed before its turn never
  gets a row. Each frame builds as many as keep the frame (building plus the browser's layout) near
  50 ms. `x-chunk={50}` builds exactly 50 at once and at least 50 per frame. Rows are created lazily
  only for a bare `{items.map(...)}`; inside a getter `{() => items.map(...)}` every row component
  is created up front and only their builds are sliced. The browser relays out the whole container
  every frame, a table most of all, so past roughly 10–30 thousand table rows (a few tens of thousands
  of plain rows) frames grow long. The DOM still ends up holding every row — when it should not, use
  `Virtualization` (`references/virtualization.md`).

## `switch`-like rendering

```ts
this.bindings.switchCase(
  () => state.status,
  {
    loading: (frame) => frame.navigate(<Spinner />),
    ready:   (frame) => frame.navigate(<Content />),
    error:   (frame) => frame.navigate(<ErrorView />),
  },
  (frame) => frame.navigate(<Empty />)   // default, optional
);
```

In JSX write a `switch` inside a block-bodied getter; the compiler turns the `case` branches into
`switchCase`:

```tsx
<div>
  {() => {
    switch (state.status) {
      case 'loading': return <Spinner />;
      case 'ready':   return <Content />;
      default:        return <Empty />;
    }
  }}
</div>
```
`case` labels must be string, number or boolean **literals**. Statements before the `switch` run in
the discriminant getter on every evaluation and the branches see those locals (read when the branch is
built, so they do not update it while the discriminant stays the same); statements before a
`return` inside a case run when the branch is built; fall-through (`case 'a': case 'b': return <X/>;`)
shows `X` for `'a'` too; a branch leaving with `break` and the statements after the `switch` run on the
default path. A branch returning `null` or `undefined` (`default: return null`, `return ok ? <X/> : null`)
empties the slot. Moving from one unmatched value to another keeps the default branch. In a
hand-written `switchCase`, `frame.navigate(null)` places nothing and leaves the previous content; empty
the slot with `frame.flush()`. A shape the compiler cannot lower (a non-literal or repeated `case`
label, a second `default` or `switch`, a `return`, JSX-creating statement or class declaration before
the `switch`, a `break`/`continue` that is labeled or not the last statement of its case) runs as
written through `bindings.method` and the compiler warns `MJX016`: no branch is kept, the content is
rebuilt on every change. The same holds for `{() => { const x = …; return c ? <A/> : <B/>; }}`:
the locals are kept and the condition getter runs them.

## `Frame` — a slot you navigate programmatically

```tsx
import { Frame } from '@motifx/core';

class Shell extends Component<HTMLDivElement> {
  frame = new Frame();
  view() { return <><nav/>{this.frame}</>; }
  async showSettings() { await this.frame.navigate(<Settings />); }   // disposes previous content
  async showLazy() { await this.frame.navigateLazy(() => import('./Reports'), { Loaderview: new Spinner() }); }
}
```

`frame.navigate(component | component[], keepOldControl = false)`, `frame.flush()`, `frame.motif.clear()`,
`frame.current`, `frame.isBusy`. Navigation is serialised and "latest wins".

- Navigating to the component that is already `frame.current` (or to `null`) does nothing.
- A `Promise` (e.g. `import('./Reports')`) is also accepted at runtime and wrapped in `Lazy`; the
  parameter is typed as a component, so cast it. `navigateLazy` is the typed form.
- `keepOldControl = true` keeps the previous content instead of disposing it.
- `frame.flush()` disposes the current content (playing its leave transition) without navigating;
  `frame.current` still references the disposed content.

## `Lazy` — dynamic import as a component

```tsx
import { Lazy } from '@motifx/core';

<Lazy caller={() => import('./HeavyChart')}
      options={{ Loaderview: new Spinner(), Fallbackview: new ErrorBox(), minDelayMs: 200, timeoutMs: 10000 }} />
```
`LazyOptions`: `Loaderview`, `Placeholderview`, `Fallbackview`, `minDelayMs`, `timeoutMs`, `signal`,
`onError`, `mapResult` (default: `module.default` when it is a function, otherwise the whole resolved
value), `retry` (count or `{ count, delayMs?, whenOnline? }`),
`onRetry(attempt, error)`. On failure `onError(err)` runs first; then `Fallbackview` is shown if set,
otherwise the host is cleared and the failure is reported as `MJX126` (`errorHandler.report`, original
error in `cause`). An aborted load is never reported.

## `Transport` / `TransportTo` — portal-style slots

```tsx
// somewhere in the layout
<Transport name="toolbar" mode="replace" />      // or mode="merge"

// in any page
<TransportTo name="toolbar"><button>Save</button></TransportTo>
```
Children of `TransportTo` are moved into the `Transport` slot with the same name and removed (and
disposed) when the `TransportTo` is disposed; their bindings keep working against the sender's state.
When the sender is a route page that is left, they leave the slot at once, before the page is disposed.
Order does not matter: a `TransportTo` built before its slot delivers when the slot registers.
`TransportTo` itself leaves an empty `<div>` in place. Children added later to the `TransportTo`'s
`controls` go straight to the slot, stay alive there and are disposed with the sender like the initial
children. When the slot is disposed its transported content is disposed too.
Several senders on one slot: `mode="replace"` (default) keeps only the most recently built sender's
content (the previous content is disposed and does not come back), `mode="merge"` appends every
sender's content in build order and removes each sender's own content when it closes. Needs a
running `Application` (the pair talks over application events).

`transport.clearSlot()` removes and disposes everything currently in a `Transport` slot.

`ContentBody name="x"` / `ContentBlock target="x"` is a simpler slot pair without modes; prefer
`Transport`.

## Showing/hiding without recreating

```tsx
<div x-display={() => state.open} options={{ hideStrategy: 'detach' }}>Heavy panel</div>
```
`x-display` toggles visibility (with transitions) instead of disposing; use `&&` when you want
the subtree destroyed. `hideStrategy` is given through the `options` prop (or set on `motif.options` in code): `'placeholder'`
(a `<!--h-->` comment trace stays in place), `'detach'` (node removed without a trace), `'auto'` (default,
same as `'placeholder'`). Every hidden or waiting component keeps a trace, list rows and components that wait from
the start included; `controls.move` and list reordering carry the trace with the component. On a plain DOM tag `options` writes no attribute.
