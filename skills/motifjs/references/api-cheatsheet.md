# API cheat-sheet (`import { ... } from '@motifx/core'`)

Ground truth: `node_modules/@motifx/core/dist/index.d.ts` (value + type exports), `dist/jsx-runtime.d.ts`
(JSX types) and `dist/devtools.d.ts` (`@motifx/core/devtools` subpath).

## Application

```ts
Application.CreateBuilder(): ApplicationBuilder      // .services: ServiceCollection; .build(): Application; .rebuild()
Application.main: Application                        // global instance
app.run(host: string | HTMLElement | Node, root?: ComponentBase): void   // no root → default <RouterView name="default"/>; a comment or text node host: the app goes right before it and the node stays (MJX416 when it has no parent element); a disposed app runs again with run(): Application.main refilled, services created anew on demand, a fresh router from the config, the useTransitions mode re-applied, a layer read in between moved after the host, dispose() works again (MJX405 when a newer app was built meanwhile)
app.useRouter(routes | { routes, mode?, fallbacks?, hooks?, scrollMemory?, stack? }): Application
app.useGuard((ctx: { to, from }, next: (to?: string | false) => void) => void): Application
app.use((ctx: RouteResolveContext, next) => any): Application        // ctx: { uri, context, rewritePath(uri) }
app.navigate(uri, options?: NavigationOptions): Promise<any>         // options are forwarded to the router; resolves to the navigation result, e.g. { ok: false, cancelled: true, reason: 'guard' }
app.navigateByName(name, params?, options?: NavigationOptions): Promise<any>
app.router.navigate(uri, options?: NavigationOptions): Promise<any>  // { replace?, state?, force?, scroll? }
app.router.params / .route / .uri / .ok / .meta / .extend / .chain   // one object per app; read-only, reactive
app.router.direction   // 'initial' | 'push' | 'replace' | 'back' | 'forward' | 'traverse'
app.router.state       // the `state` given to navigate() for the current history entry; comes back on back/forward and reload
app.router.stack       // only with useRouter({ stack }): [{ index, uri, current, retained }]
app.router.fullPath / app.router.aliasOf             // matched pattern / canonical pattern when matched via alias (else null)
app.router.evict(nameOrRoute?): Promise<void>      // release cached keepAlive instances (no argument → all); unknown name rejects with MJX302
app.router.resolve(uri): RouteResolution              // match without navigating: { chain: string[] (like router.chain), result: ResolveResult (what navigate returns; result.chain: RouteItem[]) }
app.router.href(name, params?): string               // path of a named route (throws MJX302 for an unknown name)
app.router.routes: RouteInfo[]                        // route table in definition order: { fullPath, name, meta, route, chain }
app.router.scrollPositions(): Record<string, number>   // scroll memory positions { '/notes': 1200 }, shown page included; {} while scrollMemory is off
app.router.restoreScrollPositions(positions): void    // add saved positions back (limit applies; callable before run()); no-op while off
app.router.saveScrollPositions(fn): () => void        // fn(positions) whenever saving is due (leaving a page, pagehide, hidden, app.dispose()); survives restartRouter; returns unsubscribe
app.on(event, handler) → unsubscribe fn; app.off(event, handler); app.fire(event, args?)
app.onRouterChanged((e: RouterNavigatedEventArgs) => …) → unsubscribe fn   // { uri, params, meta, route, ok, initial, redirectedFrom?, direction, state }; every navigation incl. initial + 404
app.onLifecycle(({ state, visible, online }) => …) → unsubscribe fn   // state: 'visible'|'hidden'|'frozen'|'resumed'|'restored'|'online'|'offline'; listeners installed lazily, removed by app.dispose(); never tied to a component, also not through this.context: call the unsubscribe yourself
app.isVisible; app.isOnline
app.useDevelopment(bool = true); app.useLogging(bool = true); app.useReactiveMonitor({ enabled, threshold, name, dependencies, scans })
app.isDevelopmentModeEnabled; app.restartRouter(uri?): Promise<result> (builds a fresh router from the latest useRouter config and starts it at '/' or at uri, replacing the history entry: routes, keepAlive cache and stack reset, scroll memory kept; the shown page leaves like a leaving page, a given/singleton layout at the same place stays; guards run, a cancel leaves the screen empty; onRouterChanged fires with initial: true; resolves to the startup navigation's result, undefined before run)
app.connectDocument(doc: Document): () => void   // same-origin popup/iframe document: router links and stack swipes listen there too; counted, released by the returned fn or the window's pagehide; the page's own document is a no-op; MJX417 for a value that is not a usable document
app.windows: WindowManager   // open(component, options?): Promise<AppWindow> (= create + add; call inside a user gesture) · create(options?) · attach(window, options?) · of(component): AppWindow | null · supports('popup' | 'pip') · closeAll() · list (reactive) · events 'window-opened' / 'window-closed' { window }
  // options: kind 'popup' | 'pip', fallback 'popup' | 'none', width, height, left, top, name (Electron frameName), features, title, styles 'live' | 'once' | 'none' | (doc) => void, orphans 'dispose' | 'keep', closeWhenEmpty, closeOnNavigate, returnOnClose (false: content with an origin follows orphans too), owner, onClosing(e: { window, components, reason: 'user' | 'code' | 'owner' | 'empty' | 'navigate' | 'page' }) — before teardown, content still in the window; what it moves to another parent is neither returned nor disposed
  // AppWindow: window, document, host, kind ('popup' | 'pip' | 'attached'), components, isOpen, add(...c), release(c), focus(), close(): Promise<{ returned, disposed, kept }>, closed, syncStyles(); MJX418 not opened, MJX419 pip missing/refused, MJX420 closed handle, MJX421 not a window or another origin, MJX422 disposed component, MJX423 onClosing threw (reported)
app.layer: Component   // page layer: a plain <div> at the end of <body>, after the run() host (when the host is <body> itself or contains the layer, the layer stays last and the shell's content is inserted before it), created on first read; no styles/attributes from the core (add class/attr yourself); readable before run() (joins at DOMContentLoaded while body is missing, content mounts then; an element taken out of the page comes back at the end of body with its content when content next needs a place or at run()); a root like the shell (parent null); app.dispose() disposes it with its content and removes the element
app.layerOf(target?, ...components): Component   // layer of the document holding target (component or DOM node): a window's host when it lives in a window from app.windows, else app.layer; no/null target → app.layer; the components are controls.add-ed there and the layer is returned; a first component with no parent and an element in no document counts as content, a parentless root already in a document (new Component(document.body)) is a target (this.context.layerOf(this, toast) → the component's window or the page, this.context.layerOf(toast) → the page); MJX424 when target is neither a component nor a node
app.provider: ServiceProvider; app.getAppShell(): Component; app.dispose(): Promise<void>   // sync: state 'disposing', router, lifecycle listeners, address reset by mode (history '/', hash/file clears '#', shell/no router untouched); then pages (leave animations), RouterView, run() shell, LAST the provider (async disposes awaited) and Application.main = null; components keep seeing services/context until then; a second call in the same life returns the same promise; after run() again dispose() runs again; on a disposed app dispose() releases what was created since (layer, windows, documents, services) without touching the address, and a call while that pass runs joins it; the host element stays
app.state: 'initializing' | 'running' | 'disposing' | 'disposed'   // a new CreateBuilder() is allowed while the previous app is 'disposing'; its torn-down pages still resolve their own app
app.insert(c) / app.attach(c)  // add to the app shell; app.remove(c) (dispose) / app.detach(c) (no dispose); app.appendToMainHost(node)
useNavigation(): Router   // the same object as app.router; read nav.params.id live, destructuring keeps that moment's value
useApplication(): { application, services, router, windows, layer, layerOf, attach(...components) }   // application = Application.main
```

Inside a component `this.context` is the application seen through a component-scoped view:
`this.context.on(...)` and `this.context.onRouterChanged(...)` subscriptions are removed
automatically when the component is disposed; `this.context.onLifecycle(...)` is not (keep its
unsubscribe and pass it to `this.motif.setDisposable`). Calling `on` on `Application.main`, a captured
`app` or `useApplication().application` is not tied to any component.

## Components

```ts
class Component<TElement = any, TProps extends object = any> extends ComponentBase<TElement, TProps>
  static elementTag?: string; static elementNamespace?: string
  constructor(elementOrProps?: TElement | string | IBaseProp<TProps>, props?: IBaseProp<TProps>)
FNComponent(view: (props) => JSX): (props) => FragmentNode
FragmentNode, Frame, Transport, TransportTo, ContentBody, ContentBlock, RouterView, RouterLink, Virtualization<T>
Lazy({ caller: () => Promise<T>, options?: LazyOptions<T> }): Component      // a function, used as <Lazy …/>
motifComponent(el, props?), motifFragment(props?), motifCompiled(contract), motifReport(error)   // what the compiler emits (_mc / _mf / _mv / _mr); MJX121 on a contract mismatch (dev); motifReport reports a caught getter error as MJX208
motifOptions(spec)                       // Options object as is; types `this` in its methods as ComponentBase & spec (MotifOptions<T>)

// ComponentBase members
element, props, childs, parent, context, controls, bindings, class, attr, motif
view?(): any; initializeComponent?(sender): void; oninitializeComponent?(sender, e): void
onInitializing/onInitialized/onConfig/onConfigured/onBuilding/onBuilt/onMounted/onVisibilityChanged/onActivated/onDeactivated/onDisposing/onDisposed(sender, e)
onRefCreated?(sender)   // after each ref={this.x} / ref={name} in this class's view(); not for callback refs
build(); setState(); reState(); setText(s); style(v)
isVisible; isWait (get/set)
dispose(opts?: { deep?, skipLeaveTransition? }): Promise<void>; disposeAsync(opts?)
using(promise, onfulfilled?, onrejected?)   // returns nothing; callbacks skipped once disposed; value typed from the promise; a callback that throws (or rejects) is reported as MJX129; a rejection with no onrejected is dropped
doWork(promise): Promise<T | MotifError>    // value while alive, a rejection passes on; once disposed resolves to MotifError MJX108 (never rejects), a rejection becomes its cause
getService(token): T | null  // T from any class token (constructor params, abstract, protected ctor); getService<T>(Class) gives the same T; getService<T>(stringOrSymbol) otherwise. Same rule for FromService, inject, provider.get/getAsync. serviceProvider; useModel(obj)
$(selector): { fromDom(), fromComponent() }; siblings.{all,next,prev,nextAll,prevAll}()
isBuilt, isInitialized (false in onInitializing, true from onInitialized on), isConfigured, isDisposed

// component.motif (ComponentMotif): framework operations; a subclass may define its own show/on/clear/options
motif.on(event, cb, domEvent = true): Promise<this>; motif.off(event, cb): Promise<this>; motif.trigger(event, args): Promise<this>; motif.addHandler(event, handler)
motif.isEventFrom(e): boolean                          // the DOM event started on this component's element or inside it (content elements for a fragment component)
motif.show(): Promise; motif.hide(): Promise; motif.toggle()
motif.clear(): Promise; motif.register(d: IDisposable); motif.setDisposable(fn); motif.stopAnimations(): Promise<void>
attr.add(bag); attr.remove(key); attr.has(key); attr.get(key); attr.hold(bag): IDisposable   // hold: values kept over the component's own; dispose() returns each key to the own current value
motif.options                                          // transition, hideStrategy, disableDisposal, chunk
```

`Frame`: `navigate(component | component[], keepOldControl = false)`, `navigateLazy(caller, options?, keepOldControl?)`,
`flush()`, `current`, `isBusy`, `motif.clear()`.

`Transport` props `{ name, mode?: 'replace' | 'merge' }` (+ `clearSlot()`); `TransportTo` props `{ name }`.
`ContentBody` props `{ name }`; `ContentBlock` props `{ target }`.
`Transporter.transport(child, newParent, options?)`, `transportMany(children, newParent, options?)`,
`createSlot(name, parent?)` — the low-level mover behind `Transport` (`TransportOptions { index?, keepState?, owner? }`).
`transport` unlinks the child from its old parent and adds it to the new one; the child stays alive (not disposed).
With `index` the child is placed at that position in the new parent's element; `transportMany` places the children in the given order from that index.

## ControlCollection (`component.controls`)

`add(...c)` / `add(index, ...c)`, `insert(index, ...c)`, `remove(c)` (dispose), `clear()` / `clearAsync()` (dispose all),
`detach(c): Promise<void>` (leave animation, no dispose), `silentDetach(c)`, `silentUnlink(c)`,
`move(c, before?)`, `moveToIndex(c, index)`, `forEach(fn)`, `map(fn)`, `items`, `length`, `onAdd`, `onRemove`.

## BindingCollection (`component.bindings`)

`add`, `text`, `value`, `html`, `when`, `ternary`, `list`, `loop`, `switchCase`, `method`, `watch`, `model`, `wait`, `display`, `remove`, `clear`, `items`. See jsx-and-reactivity.md.

## Reactivity

```ts
reactive<T>(m: T): T; useModel<T>(m: T): T   // a number, string or boolean is boxed: reactive('') is { value: '' }
createSignal<T>(v): Signal<T>; new Signal(v, equals?); Signal.create(v, equals?); createComputed<T>(fn): Computed<T>; createLazyComputed<T>(fn): LazyComputed<T>
createSelection<T>(fn): KeySelection<T>   // isSelected(key) subscribes to that key only; a source change wakes only the previous and the new key; .dispose()
asReadonly<T>(o): DeepReadonly<T>; isReadonly(v): boolean   // live read-only view (no copy); writes, deletes, mutating array methods and Map/Set changes throw MJX212
effect(fn, onValueChanged?): () => void   // onValueChanged(value) runs after every run of fn (the first included) with fn's return value, untracked; a run in which fn throws has no value: onValueChanged is not called, MJX208 is reported, tracking continues
untracked(fn): T; deepClone(v); clearModel(m)
Signal: value, peek(), update(fn), mutate(fn), notify(), asReadonly(): ReadonlySignal<T>, dispose()
Computed: value, peek(), dispose(); LazyComputed: value, peek(), isDirty, dispose()
type Bind<T> = T | (() => T); toGetter(v: Bind<T>): () => T; read(v: Bind<T>): T
configureReactivityLeakMonitor({ enabled?, threshold?, name?, dependencies? })   // same switch as app.useReactiveMonitor; dependencies = per-run dependency limit of one effect (1000, MJX209; 0 off); scans = runtime list-scan warning MJX210 (default on, false off)
asyncTracking                                                    // emitted around the awaits of an async function written inline on <Virtualization dataRequest>; not for app code
```

`import { debugGetDeps, debugGetDepMap } from '@motifx/core/devtools'` — dependency maps of reactive objects (tests/diagnostics).

Devtools: `app.useDevelopment(true)` is the only switch. It turns on development mode (dev warnings, the route
linter) and devtools together; `useDevelopment(false)` turns both off. A URL parameter or a global set by hand never
turns devtools on. While devtools are on, `globalThis.__MOTIF_DEVTOOLS__` holds the contract object, typed
`MotifDevtools` from `@motifx/core/devtools` (`version: 2`). An external devtools panel
connects through it. Components have no ids: the tree is a forest. `[]` is a virtual `Application` node, `path[0]`
picks a root (0 the `run()` shell, then `app.layer` as `Layer` once it exists, then the `host` of every `app.windows`
window as `Window`, in `app.windows.list` order) and the rest are `controls` indexes down from that root; a component
under no root has path `null`. Paths shift when lists change and when a root comes or goes, which `tree:changed`
reports (`[]` for the root list).

```ts
on(fn) => off                         // fn({ type, payload })
getTree(path = [], depth = Infinity)  // { path, type, tag, built, visible, waiting, disposed, connected, document, childCount, children? }; type = class name or function name
                                      // [] is { type: 'Application', tag: '#roots' }; a window root carries title; document = index into getDocuments() (0 = the page), kept for a component whose element the app moved to another document
                                      // a .map() list shows as List (its place) > ListItems (the item range) > items
                                      // conditions show as Ternary / When / Expression / Switch holding the content, or Empty; x-wait adds nothing
coreVersion                           // version of @motifx/core, next to version (the contract version, 2)
getElement(path) / pathOfElement(node) // in any document of the app; null for [] and for a node under no root
getDocuments()                        // the page document first, then the connected ones (app.windows windows, connectDocument); documents:changed says when to reread
inspect(path)                         // props (getters not called), fields (own fields, framework internals left out), functionProps (function component root), bindings, events, hooks, classes, attributes ({ name, value, reactive }; a key held with attr.hold also has held: true and heldValue, the value the element shows, while value stays the component's own), services, effects, extensions, window (window roots only: { kind, title, open, components })
readValue(path, 'props' | 'functionProps' | 'fields', keys) // one level of a nested value: { value, entries: [{ key, value, getter? }], total }
                                      // a signal or computed previews as { kind: 'signal', type, value, stale? }; paths continue into its value
readStore(id, keys)                   // same, for a store from getStores()
readService(scope, token, keys)       // same, for a service instance listed by getScopes(); never creates a service
getCounters()                         // components { live, inTree, notInTree, byType }, bindings, listeners, effects, reactivity
getWarnings() / getErrors()           // grouped by code+message / context+name+message, with count, firstAt, lastAt
getRoute() / getNavigations() / getRoutes() / getServices()
getScopes()                           // DI scopes: { id, kind: 'root' | 'navigation' | 'user', name, parent, current, pending, pins, services: [{ token, lifetime, instance, creating? }], transients }
                                      // pins: components outside the current page still keeping the scope (keepAlive)
getStores()                           // stores still in use: { id, name, file?, type: 'reactive' | 'signal' | 'computed', value, stale?, released?, holders }
                                      // top-level module stores are named by the compiler while developing (name = variable, file = path);
                                      // early stores kept in a component or service field are found by the scan; stores kept only in a closure are not
                                      // holders: components/services keeping it in a field, e.g. { kind: 'component', path, type, field }
getExtensions() / readExtension(name)
readExtensionPanels(name)             // { panels, sources: { [name]: { key?, events?, max? } }, commands: string[] }; a panel's shape beyond id and capabilities is the devtools panel's own schema
readExtensionSource(name, panel, source, params)   // awaits the source's read(params); needs read on that panel → { ok: true, value } | { ok: false, error }
callExtension(name, panel, command, args)          // runs a package command; needs write on that panel; the awaited return value is value
setClass(path, name, on) / setAttribute(path, name, value | null) / setVisible(path, visible)   // setVisible on a root → { ok: false }
writeModel(path, value) / setProp(path, keys, value) / navigate(uri) / setStoreValue(id, keys, value)
                                      // writes go through public APIs; result { ok, value? } | { ok: false, error }
```

Events: `tree:changed` (`parents`; `[]` when the root list changed), `documents:changed` (reread `getDocuments()`), `component:built`, `component:visibility`, `component:wait`, `component:disposing`,
`component:disposed` (payloads carry `{ path, type, tag }`; `path` is `null` under no root), `reactivity:flush` (once per reactivity turn: `{ id, duration, runs, triggers, effects, operations }`; a trigger names its store as `store: { id, path }` and the operation it ran in as `operationId`), `stores:changed` (new stores recorded, once per turn), `scopes:changed` (a DI scope opened, committed or disposed, once per turn),
`service:created` (`{ scope, token, lifetime, source: 'class' | 'factory' | 'value', instance }`; transients on every resolution), `service:disposed` (`{ scope, token, lifetime, instance }`),
`route:navigation-start`, `route:navigation-end` (`outcome`: `done`, `skipped`, `cancelled`, `notFound`, `error`),
`operation:started` (`{ id, kind, name?, data?, parent? }`), `operation:finished` (`{ id, duration, error? }`),
`extension:registered` / `extension:disposed` (`{ name }`), `extension:changed` (`{ name, source? }`), `extension:reveal` (`{ name, target }`),
`warning`, `error:caught`, `ext:<name>:<type>`. There is no mounted event; read `connected` from the tree.

`notInTree` counts living components that are not in the tree; when it does not drop after leaving a page, those
components are still held somewhere.

A package exposes its own state with
`registerDevtools(name, { describe?, inspect?(component), sources?, commands?, panels? })` from `@motifx/core/devtools`;
it returns `{ emit(type, payload), pathOf(component), changed(source?), reveal(target), dispose() }`. Registration is
free while devtools are off; `describe`, `inspect`, `sources`, `commands` and a `panels` function run only when the
panel asks. `panels` are `{ id, title, icon?, order?, capabilities?: { read?, subscribe?, write? }, … }`: the core
reads only `id` and `capabilities` (checked per panel on every `readExtensionSource` / `callExtension`; `emit` is
silent while a registration with panels has none subscribing), the rest is the devtools panel's own schema. `sources`
are `{ read(params), key?, events?, max? }`, `commands` plain functions, both looked up by own key only; a throw
answers `{ ok: false, error }`. `changed(source?)` and `reveal({ panel, route?, params?, state? })` publish
`extension:changed` / `extension:reveal` while the registration is the current one under its name.

Operations and write records, for packages that keep a history or draw a timeline (not for app code):
`runOperation(info, fn)`, `startOperation(info) => { id, kind, name?, data?, parent? }`,
`resumeOperation(operation | null, fn)`, `endOperation(operation, error?)`, `currentOperation()`. An operation is
"the work running now", one value like the running effect — not a context, nothing is passed down; `parent` is the
operation running when this one started. `runOperation` with a promise-returning `fn` ends when it settles and
returns a promise that follows it (same value, same rejection); with devtools off it returns `fn`'s result as it is.
Nothing survives an `await`: resume by hand, never rely on `currentOperation()` after `await`. Writes, flush triggers
(`operationId`) and `operation:started` / `operation:finished` carry the id; resuming an ended operation warns once
(`MJX211`). `onWrite(fn) => off` reports every reactive write while devtools are on:
`{ target, operationId?, kind: 'add' | 'update' | 'delete' | 'clear' | 'splice' | 'mutate', … }` with `key` /
`previous` / `value`, `clear.removed`, `splice` as `{ method, index, removed, added }` (one per array method,
`method: 'length'` for a shortened length), `mutate` for `signal.mutate`. Values are references; no-op writes and a
listener's own writes are not reported; every report is `@DEV-ONLY`, dropped from production builds — a tool for
package authors, not an undo primitive.

## DI

```ts
ServiceCollection: addSingleton/addScoped/addTransient(token, impl), tryAdd*(token, impl): boolean, replace(token, impl, lifetime?), remove(token), has(token), reset(), getDescriptor(token), buildServiceProvider()
ServiceProvider: get(token), getAsync(token), createScope(name?), dispose()
Injectable({ lifetime?, deps?, startup? }), inject(token) → instance (only during provider construction, else MJX409), FromService(token) → instance | null (dev warning MJX414 on failure); all three type the result from a class token, `<T>` only for string/symbol tokens; add*(token, fn) with a non-constructible fn → MJX413
type ServiceLifetime = 'transient' | 'singleton' | 'scoped'
startup: true   // on @Injectable or the add* object form ({ useClass | useFactory, startup: true }): a singleton created inside app.run() and again on builder.rebuild()
```

## Routing

```ts
type RouteItem = { path, control?, childs?, name?, meta?, extend?, keepAlive?, redirect?: string | ((to: { path, params, meta }) => string), alias?: string | string[], validate?, onShow?, onEntering?, onEnter?, onLeave?, onUpdate? }   // control or redirect required
RouterView({ name? }); RouterLink({ to, el?: string | Node, activeClass?, exactClass?, onActive?, offActive?, onExact?, offExact?, showHref?, target?, text?, bypass? })   // renders <a> unless el is given; showHref:false omits href; bypass, a target other than '_self' and Ctrl/Cmd/Shift/Alt clicks are left to the browser; text = link text when there are no children
types: RouterOptions, ScrollMemoryOptions, NavigationOptions, NavigationGuard, NavigationGuardContext, RouterNavigatedEventArgs, RouteRedirect, RedirectTarget, RouterEvents, ResolveResult, RouteInfo
```

## Disposal

`IDisposable { dispose() }`, `Disposable`, `DisposableStore { add, delete, clear, dispose, isDisposed }`,
`disposableCore.toDisposable(fn)` / `toDisposable(fn)`, `disposableCore.disposableTracker` (live-instance
counting, see lifecycle-and-dispose.md).

## Collections and queries

`Query.from(iterable)` / `new Query(iterable)`: `where`, `select`, `orderBy`, `orderByDescending`, `distinctBy`,
`groupBy` (→ `Query<Group<TKey, T>>`, `Group { key, items }`) chain; `toArray`, `first`, `firstOrDefault`,
`any(pred?)`, `all(pred)`, `aggregate(seed, fn)` finish; a `Query` is iterable. Eager (each step builds an
array); the source is never mutated. Arrays have no LINQ methods of their own.
`List`, `Dictionary`, `LinkedList`, `NameValuePair`.

## Errors, utilities

`MotifError` (`Error` subclass with `code: MotifErrorCode`, an `MJX…` code; the framework throws it and passes it to `errorHandler` listeners; `MJX503` carries the individual dispose errors in `cause.errors`),
`errorHandler` (`ErrorHandler`: `addListener(fn) → unbind`, listeners called in order; one that throws does not stop the others or the reporting code, its error is rethrown in a `setTimeout`, so `safeCall` still returns its fallback; `setUnexpectedErrorHandler`, `safeCall`…),
`setUnexpectedErrorHandler(fn)` (receives uncoded errors caught by `safeCall`/`safeCallAsync` and by `Emitter` listeners, which also reach `addListener` as they are; the default rethrows in a `setTimeout`; coded reports such as `MJX122`/`MJX123`/`MJX208` never reach it),
`safeCall(fn, context, fallback?)`, `safeCallAsync`, `safeCallSilent`,
`Resilience.create.retry({...}).timeout({ timeoutMs }).circuitBreaker(...).bulkhead(...).rateLimiter(...).fallback({ fallback }).execute(fn)`
(`rateLimiter` defaults: `tokensPerInterval` 1, `intervalMs` 1000, `capacity` = `tokensPerInterval`),
`decorate(policy, fn)`, `dom.createElement/createElementNS/createComment/createTextNode`,
`NodeTypes`, `Emitter<T>` / `Event`, `preProcessing`.
Types: `EventArgs { cancel }`, `TransitionProps`, `IBaseProp<T>`, `LazyOptions`, `Virtualization*` types,
resilience types `RetryOptions`, `TimeoutOptions`, `CircuitBreakerOptions`, `CircuitState`, `BulkheadOptions`,
`RateLimiterOptions`, `FallbackOptions<T>`, `ResiliencePolicy` (what `decorate` accepts; `Resilience` implements it),
`ResilienceAction<T>`, `ResilienceContext`.

`Emitter<T>`: `fire(value)`, `event` (an `Event<T>`: `(listener, thisArgs?, disposables?) => IDisposable`),
`dispose()`. A service exposing an event:

```ts
class CartService {
  private readonly changed = new Emitter<Item[]>();
  readonly onChanged: Event<Item[]> = this.changed.event;
  add(item: Item) { this.items.push(item); this.changed.fire(this.items); }
}
this.motif.register(cart.onChanged(items => …));   // the IDisposable is released with the component
```

## MJX codes

`MotifError.code`; messages read `[motifjs] MJX…: …`. "Thrown" errors reach the caller; "reported" ones go
to `errorHandler.addListener` (original error in `cause`); "dev warning" prints only in development.

| Code | Kind | When |
|---|---|---|
| `MJX101` | thrown | creating an element with no `document` (SSR / plain Node) |
| `MJX108` | value | `doWork(p)` resolves to this `MotifError` (does not reject) when the component was disposed meanwhile; if `p` rejected, the rejection is its `cause` |
| `MJX110` / `MJX111` | `Lazy` load error | `timeoutMs` elapsed / `signal` aborted; passed to `onError` (after a timeout `Fallbackview` is shown) |
| `MJX126` | reported | a `Lazy` load failed with no `Fallbackview`; the host was cleared, original error in `cause` |
| `MJX127` | thrown | a lazy route or `Lazy` loaded a module with no `default` export (or another non-component object; null/text/arrays/promises are placed as before); router: `cause` of `MJX304` + error route; `Lazy`: load failure. Fix: `export default`, or `() => import('./X').then(m => m.X)` |
| `MJX128` | dev warning | a class component hides a `ComponentBase` member: override without `super` (`build`, `dispose`, `style` …), an instance field over a method/accessor, or a replaced `controls`/`attr`/`class`/`bindings`/`motif`/`element`/`parent`; once per class, behavior unchanged |
| `MJX129` | reported | an `onfulfilled`/`onrejected` callback given to `using` threw or returned a rejected promise; original error in `cause` |
| `MJX130` | reported | a child sliced by `x-chunk` threw while being built on its turn; the other children of the slice still build; a `.map` row that threw keeps its trace and is created again on the list's next update; original error in `cause` |
| `MJX131` | dev warning | a disposed component was given to a `Frame` and was not placed; usually an instance kept in a variable or in `this.childs` used in a ternary, `&&` or `switch` branch, which the branch disposed at its first close; keep it with `x-display`/`x-wait` or create it inside the branch; once per instance |
| `MJX132` | dev warning | a class component defines a lifecycle hook in lower case (`onbuilt()`, `onmounted = () => …`); hooks are called by their camelCase names only, so it never runs; rename it to the hook the warning names; once per class |
| `MJX121` | dev warning | compiled code's compiler contract differs from the `@motifx/core` runtime |
| `MJX122` | reported | a component hook, `ref` callback or `x:` lifecycle listener threw (`The component onBuilt hook threw.`) |
| `MJX123` | reported | an event handler or application event listener threw (`The 'click' event handler threw.`) |
| `MJX124` | dev warning | a spread object on a DOM tag carried `innerHTML` or `srcdoc`; the key was ignored |
| `MJX125` | dev warning | a spread object on a DOM tag carried a `javascript:` URL for `href`/`src`/`action`/`formaction`/`xlink:href`; the value was ignored |
| `MJX201` | thrown | a list `renderFn` returned something that is not a component, class or factory |
| `MJX202` | dev warning | duplicate list `key` (rendering unaffected) |
| `MJX203` | dev warning | an effect ran 50 times in one flush; skipped for the rest of that flush |
| `MJX209` | dev warning | an effect tracked more than `dependencies` (1000) values in one run, once per effect, at most ten times; names the owner component and binding when devtools are on; look items up by key or read the list with `untracked` |
| `MJX210` | dev warning | two or more instances of one component (eight owner-less effects) scan the same reactive list with `find`/`findIndex`/`findLast`/`findLastIndex`/`some`/`every` and the list has at least as many items as there are scanners, wherever it came from (props, another module, a service); instances are component objects, a three-item settings list read by a hundred rows stays quiet; once per list, at most ten times, needs devtools on; keep a keyed `Map` or a computed index, or read the list with `untracked`; `useReactiveMonitor({ scans: false })` switches it off |
| `MJX211` | dev warning | `resumeOperation` on an operation that already ended; its writes are still recorded under it. End after the last write, or use `startOperation` / `endOperation` for work that spans callbacks |
| `MJX212` | thrown | a write, delete, mutating array method or `Map`/`Set` change through an `asReadonly` view; nothing changes. Change the data through the reactive object the view was made from |
| `MJX204` | dev warning | a component reached a text binding (template prop assigned after setup; write `{() => props.tpl}`) |
| `MJX205` | reported | `Virtualization` `watch` callback threw |
| `MJX206` | dev warning | `Virtualization` `autoRefresh` stopped (`dataRequest` keeps changing the data it reads) |
| `MJX207` | reported | `Virtualization` data load failed |
| `MJX208` | reported | an effect threw; that run has no value, `onValueChanged` is not called |
| `MJX301` | dev warning | a layout's `RouterView` outlet was not built within 3000 ms |
| `MJX302` | thrown | `href` / `evict` with an unknown route name |
| `MJX303` | dev warning | redirect loop or more than 10 redirects; `fallbacks.error` renders |
| `MJX304` / `MJX305` | reported | a route control failed to construct or load / the error fallback itself failed |
| `MJX306` | reported | a route hook, `onShow` or guard threw (a guard cancels the navigation) |
| `MJX309` | thrown | navigating before `useRouter()` |
| `MJX310`–`MJX316` | dev warning | route linter: empty path, child path/alias without `/`, child equals parent path, duplicate full path, alias equals own path, duplicate alias |
| `MJX319` | dev warning | route linter: `:` outside braces in a path or alias (`/user/:id`); parameters are `{name}`, `:` only gives a default inside braces |
| `MJX320` | dev warning | route linter: a parameter pattern cannot be used (does not compile, `(` never closed, or `/` inside; a pattern applies to one segment) |
| `MJX321` | dev warning | `mode: 'history'` on a `file:` address; the router runs in hash mode |
| `MJX401` | thrown | token not registered (and not `@Injectable`) |
| `MJX404` | thrown | cyclic service dependency |
| `MJX405` | thrown | second `Application.CreateBuilder()` while an app is running (allowed once the previous app is `'disposing'`) |
| `MJX406` | thrown | `app.run(selector)` found no host |
| `MJX409` | thrown | `inject()` outside a provider construction |
| `MJX413` | thrown | `add*(token, fn)` with a non-constructible function |
| `MJX414` | dev warning | `FromService` failed; it returns `null` |
| `MJX415` | dev warning | `startup` on a `transient` or `scoped` registration; it is ignored |
| `MJX416` | thrown | `app.run(node)` got a comment or text node that has no parent element |
| `MJX503` | thrown | several disposables threw while disposing a store (errors in `cause.errors`) |
| `MJX507` | dev warning | leak monitor (`app.useReactiveMonitor` / `configureReactivityLeakMonitor`): the effects tracking one field reached `threshold` |
| `MJX601` | thrown | `Query.first()` on an empty sequence |
| `MJX602`–`MJX605` | thrown | `Resilience`: circuit open / bulkhead queue full / rate limit exceeded / timeout (`TimeoutError`) |

Compiler (`@motifx/compiler`): warnings `MJX001` (block-bodied arrow with parameters in child position declares locals the
branches cannot see), `MJX002` (camelCase DOM event name on a component tag), `MJX004` (a reactive getter scans a reactive list by key: `find`/`findIndex`/`some`/`every` with an `x.field === value`
predicate; n components doing this cost n² reads per change, keep a keyed map or read with `untracked`), `MJX017` (a reactive
getter writes a reactive value it also reads: `++`, `+=` or an assignment to a field read elsewhere in the getter; it retriggers
itself; plain class fields and fields the getter never reads are fine; to keep a latch, read the flag inside `untracked`, wrapping
the write alone does not help), `MJX018` (`sort`/`reverse` on a reactive list inside a
reactive getter, or `push`/`pop`/`shift`/`unshift`/`splice` when the getter also reads that list; work on a copy; these three
checks recognise `this.state`, `this.props`, class fields built with a core store factory in an initializer or the constructor,
same-file module stores and aliases of those inside the getter, and count callbacks of synchronous array methods as part of
the getter; imported stores, stores created inside a function, injected services and a function component's `props` are not recognised), `MJX015` (a class component override of a `ComponentBase` method/accessor that does not reach
`super` on every path; also checked in `.ts`/`.js` files, base followed across files), `MJX016` (a `switch` or
`return a ? b : c` getter that cannot be lowered runs as `bindings.method`, no branch is kept); `MJX005` from `motif-lint`
(ternary on a prop not typed `Bind<T>`), which also reports `MJX015`; build errors
`MJX008` (`function () {}` as a JSX child), `MJX009` (string/boolean event handler),
`MJX010` (invalid lifecycle hook value), `MJX011` / `MJX012` (invalid directive value / object literal, or an `x-chunk` value that cannot be a number),
`MJX013` (namespaced tag name such as `<svg:rect>`, or a spread child `{...items}`; a lowercase non-HTML
name such as `<card>` is no error, it resolves to the identifier in scope and a missing one fails at runtime
with `ReferenceError`); `MJX014` (`motif-lint` cannot read the tsconfig).

## JSX-only props

`key`, `ref` / `x-ref`, `x-html`, `x-wait`, `x-display`, `x-chunk`, `x-style`, `initializeComponent` (plain and component tags),
`transition`, `childs`, `on<event>[:modifier]` (one modifier per attribute), `on:name` / `on-name` / `on_name`
(handler passed as is to `motif.on(name, fn)`), `on<lifecycle>` / `x-<lifecycle>` / `x:<lifecycle>`
(`onMounted`, `onActivated`, `onDeactivated`… included; several spellings on one tag all run in source order), `options={{ hideStrategy, disableDisposal }}`,
method-like props that call the element method and write no attribute (`focus`, `blur`, `click`, `select`, `scrollIntoView`, `show`/`showModal`/`showPopover` (`true` opens, `false` closes), `close`, `togglePopover`, `requestSubmit`, `checkValidity`, `reportValidity`, `showPicker`, `load`, `setSelectionRange`/`setRangeText`/`setPointerCapture`/`releasePointerCapture`/`fastSeek` (value = argument, array = argument list), …; a getter re-calls on change). `hideStrategy` is given through the `options` prop
(`options={{ hideStrategy: 'detach' }}`) or set on `motif.options.hideStrategy` in code; a bare
`hideStrategy="…"` attribute is not special (it becomes a DOM attribute / ordinary prop).
`action` on `form` and `formAction` / `formaction` on `button` / `input` take a URL or a submit handler
(`MotifFormAction`: `(data: FormData) => unknown` or `(sender, data) => unknown`); a function value is bound
to the submit event, a string is written as the attribute (`references/events-and-forms.md`).
