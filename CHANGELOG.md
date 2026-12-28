# Changelog

## 0.9.1 - 2026-12-28

- `tropical:reopen` again fires for a dropped action and nothing else. A channel whose session was gone, as after a
  restart, dispatched it too, so an app's notice said that something didn't go through when nothing was dropped. So
  did a browser observation (`cookie/observe`, `storage/observe`), whose value the rebuilt tab sends anyway. Both now
  dispatch `tropical:reopen-stream`, which only reopens the stream. An app that shows the notice as the Actions guide
  does needs no change.

## 0.9.0 - 2026-10-30

- Island-owned bidirectional channels (`co.multiply.tropical.channel/use-channel`) with opaque text and binary
  messages. Queues, peer handlers and ordered delivery survive socket interruptions; acknowledgements, replay,
  duplicate suppression and flow control are internal. JVM endpoints implement core.async ReadPort, WritePort
  and Channel. Put completion establishes local admission; `flush!` waits for peer receipt. Traffic and status
  never trigger rendering.
- An initializer runs once per logical generation, with `:initial` or `:continuity-lost`. Reset drains accepted input
  and waits for the application task, including cleanup, before providing a fresh endpoint. Accepted input remains
  readable through EOF on unmount or revocation. Retired outgoing queues are discarded and pending puts released.
- Established channels retain a session through temporary disconnection, with configurable retention. The demo
  includes a shared room and uses Ring's Jetty adapter for binary support.
- Add core.async 1.9.865 and Ring's WebSocket protocols as library dependencies. Channels require an adapter
  implementing Ring's `Socket` and `AsyncSocket` protocols; the integration tests use `ring/ring-jetty-adapter` 1.15.5.

## 0.8.1 - 2026-10-25

- Update the bundled Brotli encoder to 1.2.1. The decoder affected by CVE-2026-111497 is not part of Tropical's
  native libraries; its Brotli compression was not affected.

## 0.8.0 - 2026-10-16

- `cookie/observe` reads the page's value of a cookie state, for an island that renders from it: the session's value
  in the first frame, then the page's, sent as it changes, while the island reads it. A panel, group or tab can place
  its content only while it is open, where `ui/shown` hides content that the server goes on rendering, and whose
  islands go on reading.
- Both stores' `observe` send through one program in the page, and declare `_watch.<token>` where `storage/observe`
  declared `_storageWatch.<token>`. The page doesn't send a value the server already holds, and after a send that
  fails, it sends the next change whatever it is.
- A cookie value that isn't a boolean, a number or a string reads as the default, for a state without `:valid?` too.
- Browser observations keep the latest sent value when requests arrive out of order; a late failure response no
  longer invalidates a newer send.
- `resource/use-summary` gives the open resources, live, for a panel of them: every one on the server, or with
  `:session`, those the tab's islands read, counting only them. `resource/describe` says what opened a resource, as
  data: an `observe`'s namespace, position and arguments, or a shared state's instance, where a view had to parse the
  key's call site.
- A session's resource summary includes holds acquired by the island reading it, even in its first render.
- An `observe` that a macro of the app's expands into has the position of the macro's caller, which
  `resource/describe` gives, where it had none unless the macro passed its form's metadata on.
- The README says how to install the `tropical` skill in Codex, Cursor and other agents that read Agent Skills, as
  well as in Claude Code.

## 0.7.0 - 2026-10-15

- A `use-watch` whose selector throws keeps its subscription, retries when the source changes, and releases the
  subscription when the island unmounts. Failed selections could leave watches behind and never recover.
- `storage/observe` preserves a valid `false` instead of replacing it with the state's default.
- Closing a session after a render fails past its error views, as running out of memory does, releases the holds
  its islands currently own, without leaking new holds or releasing already-dropped holds a second time.
- Island updates do less work for unchanged siblings and allocate fewer temporary collections. Adding or removing
  items in a long list also uses less server CPU and allocates less memory.
- Repeated island renders reuse instance bookkeeping and read records, reducing CPU time and allocation when many
  islands update together.
- An island can call itself to place keyed child islands, as in a tree view. Self-calls previously rendered inline,
  sharing the parent's reads, state and holds instead of creating child islands.
- An island failing again the same way, the same exception class thrown from the same place, keeps its failure's
  reference until it renders successfully or unmounts, where each render made a new one: the user reads out one
  reference, and its log lines share it. Repeats are logged without the stack trace, at doubling counts, and the end
  of the run with its count. Recent stack traces are shared across instances of the same definition, each new run's
  line naming the reference that has the trace. Error-view failures are tracked independently under the same reference.
- A resource's failure can no longer be overwritten by a concurrent emission, leaving readers on a stale value.
- A failing hold release or stream close no longer interrupts the rest of session cleanup. Failed stream attachments
  close both connections, and a page that throws releases its session without waiting for the reconnect grace period.
- Uploads become failed when starting the browser's request or an arrival or settlement callback throws, including
  assertions. Repeated reports do not retry failed callbacks, and failures in both callbacks preserve the original
  exception.

## 0.6.0 - 2026-10-15

- A page reloads when its stream connects to a server on which what it loaded outside its islands has changed, where
  the tab was rebuilt in place on the page it had: tropical's code in the page, the scripts, whose changed components
  `customElements.define` wouldn't take up, and the head, as the app names it with the new `:revision`,
  `(fn [request] revision)`, such as a digest of the URLs its head loads. A page carries a revision, which its stream
  sends each time it connects, and one of another reloads before a session is built for it. A deploy that changes
  none of these still rebuilds open tabs in place. In development, a tab whose page loaded an edited script reloads
  after `session/close-all!`. Pages from before this release carry none, and reload once.
- A page of another revision again just after it reloaded, as when servers disagree on it, is rebuilt in place, with
  a warning.

## 0.5.0 - 2026-10-14

- `observe` given `pending` among its args returns `pending` and opens nothing, so a read given another's value starts
  once that one has loaded. It opened a resource for `pending`, shared by every reader, and called its fn with it.
- Add `hooks/if-loaded`, a `let` whose bindings wait for the ones they refer to. A read given a value taken from
  another, such as `(:id user)`, starts once that one has loaded, where it opened with nil, which after the first
  frame showed as the error view or as data that isn't. Reads that refer to none start in the same render. Without an
  else it returns `pending`. The clj-kondo config reads it as `let`.
- Add `hooks/pending?` and `storage/pending?`.

## 0.4.1 - 2026-10-13

- The docs say when `:stream-max-ms` keeps stickiness from lapsing: when each request extends the cookie's life. A
  balancer can count that life from when it first set the cookie, even while setting it again on every response, and
  then it lapses under a tab in use too, which only a long life helps.

## 0.4.0 - 2026-10-13

- An action that reaches a server that doesn't hold its tab's session, as when a balancer's stickiness lapsed while
  the tab sat open, or after a restart, makes its page reopen its stream. The balancer sends the stream where it sent
  the action, and that server rebuilds the tab from its route: the page updates in place, keeping what the browser
  holds, such as typed text bound to a signal, and the action is dropped. It got a 404 before, which left the page
  without working actions until it was reloaded. A token now names its tab, so a token revoked on a server that holds
  the tab still gets the 404. A script's request with a `use-token` token gets a 409 with a `Tropical-Reopen` header,
  on which it dispatches `tropical:reopen`; the upload module and the browser-storage script do.
- The page's `tropical:reopen` event, on `window`, fires for a dropped action and nothing else, so an app can say that
  it didn't go through. The demo shows a notice. The Serving guide says what a rebuild keeps: the browser's state, not
  the first server's memory.
- A stream that reconnects to its session gets only what changed while it was away, where it got the whole page. Each
  send ends with an event carrying an SSE id, which Datastar sends back as `Last-Event-ID` when it reconnects, so the
  session knows whether the page has everything it was sent. A page that may lack some of it, as when the server
  wrote into a connection already gone, gets the whole page, as before.
- Add the app's `:stream-max-ms`, off by default, which ends each stream after that long. Datastar reconnects it at
  once to the same session, through the balancer, so stickiness that lasts a fixed time, renewed on each response,
  doesn't lapse under an open tab. The reconnect gets only what changed meanwhile.

## 0.3.0 - 2026-10-13

- Breaking: an error view is `(fn [failure] hiccup)`, where it was `(fn [id e] hiccup)`. `failure` is a map: the
  failure's reference (`:ref`), the exception (`:error`), the island's qualified name (`:island`), its id (`:path`)
  and its element's (`:element-id`), its `:args`, and the session's `{:tab :uid :request}` (`:session`). The test
  harness's `failures` lists these maps, so the island's id is under `:path`, where it was under `:island`.
- Each failed render gets a reference, as `4KF7-Q2XM`, logged with the exception. The default error view shows it, for
  the user to report.
- An island can have an error view of its own, in `defisland`'s options (`{:error-view f}`), which replaces the app's
  for that island. A view that throws gives way to the app's, and the app's to the default.
- What an island's render throws is the island's failure, an `AssertionError` from `assert` or a `:pre` included,
  where only an `Exception` was: any other error closed the session. What leaves the JVM in no state to go on, such as
  running out of memory, still does.

## 0.2.0 - 2026-10-13

- Add `session/close-user!`, which closes a user's sessions, as when they sign out or are removed: their islands
  unmount, their actions are revoked, and their tabs reconnect through the route's middleware, which refuses a user no
  longer signed in, so each page reloads into the app's own answer. It reaches the sessions of its own JVM. The
  Security guide covers signing out, on one server and on several, where a root island following the user's standing
  covers every server.
- Add a guide to web components made with Datastar's Rocket, which the demo's `<star-rating>` follows, and the skill's
  points on them. No change to the library.

## 0.1.0 - 2026-10-10

- Islands as functions (`defisland`), rendered per browser tab on the server and patched into the page by Datastar:
  hooks keyed by name (`use-watch`, `use-state`, `use-hold`, and `use-session`, with the request that created the
  session), ids scoped by parent, and frames that
  send only the topmost islands that changed. A list that gains or loses children sends only those, inserted next to
  a kept sibling or removed by id, and a child whose key changed, starting over, goes in the old one's place without
  its parent.
- Tab sessions that outlive their SSE connection, each run by one pump, with a grace period, coalescing backpressure
  and heartbeats. A session whose pump fails closes its stream, so its client reconnects. A session's first frame can
  wait briefly for reads still pending (`:first-frame-ms`), so a cold page arrives with what lands in time.
- One Ring handler per page, serving the page, its stream and its actions at the page's URL, so all three pass the
  route's middleware, and a tab the server no longer knows is rebuilt from its route. `request-kind` tells its requests
  apart for middleware that runs before routing, and an action's body is capped. The page mounts the app with
  `ring/mount`, an element of its choosing that holds the first frame, or a placeholder the stream fills, and opens
  the stream, and its head takes the islands' scripts with `ring/scripts`. A page that opens no stream throws, and
  one without `ui/page-attrs` is logged.
- The stream compressed, opted into with `:compression`, such as `[:zstd :br :gzip]`: with the first encoding the
  request accepts, one encoder for the stream's life, and each frame flushed through it at once
  (`co.multiply.tropical.compression`). gzip is the JDK's. zstd and brotli are tropical's: libzstd and libbrotlienc,
  built from their release source for macOS and Linux and shipped in the jar, called through the JDK's foreign function
  API (`co.multiply.tropical.sse.ZstdEncoder`, `BrotliEncoder`), or the libraries the system properties
  `co.multiply.tropical.zstd.library` and `co.multiply.tropical.brotli.library` name.
- A frame's events go out in one flush (`sse/together`).
- `:open-when-hidden` in the app, keeping the stream open while the page is hidden, for browser automation in
  development. A page left behind still lets go of its stream, and one restored from the back/forward cache opens it
  again.
- `session/close-all!` as the last step of a reload in development: every open tab reconnects into a session of the
  new code, and is updated in place.
- A refused stream reloads its page, so the page request gets the app's own answer: `wrap-refused-streams` for refusals
  by the app's middleware, and the handler's own. A page whose stream is refused again is left as it is.
- Shared, reference-counted resources with a linger, read through `observe`: keyed by call site and arguments, and
  opened by a fn of `emit!`, as Missionary's `observe` is. The same read made again in one render, as by two hooks of
  an app's own over one call site, returns the same value from the one resource (`use-hold`'s `:idempotent`).
- State the server shares across sessions (`co.multiply.tropical.shared`): declared with `defshared`, read by key with
  `use-shared`, created by its first reader and held while read, lingering after so a page load keeps it, and changed
  from anywhere with `shared/swap!`. The key decides how shared it is: a user's, a document's, everyone's.
- State the browser owns, in two stores, each a namespace, kept in Datastar signals and never undone by a patch or a
  remount, with `ui/page-attrs` on the element the app mounts in keeping both:
  - In a cookie (`co.multiply.tropical.cookie`), such as whether a section is open: declared with `defcookie`, taken
    up by any island with `use-cookie`, and right in the first frame. An action sets one with `cookie/patch`.
  - In the browser's storage (`co.multiply.tropical.storage`), such as a draft the user is writing: JSON of any size,
    declared with `defstorage` with its encoding, taken up with `use-storage`, which a reload and a server restart
    leave, and which the server stores none of. An action takes one as its value, sets it with `storage/patch` and
    drops it with `storage/forget`; `storage/observe` reads it, for what only the server can render from it. Entries
    are the user's, kept only while they differ from their default, and dropped by age and version.

  `ui/attr`, under `ui/shown` and `ui/aria-expanded`, has any attribute follow any expression from the first paint,
  with `aria-*` states as the words `true` and `false`, `ui/path` names a signal for `data-bind`, and `ui/json` writes
  a value of the server's into an expression.
- Scripts the page needs, such as a web component (`co.multiply.tropical.script`): declared with `defscript` and taken
  up with `use` by the islands that need them, served by `ring/wrap-scripts` at URLs named by their content, and loaded
  once per page: in its head when the first frame needs them, or over the stream when an island needing one is patched
  in.
- Actions as capabilities: tokens bound to the user, revoked when their island stops rendering them. A handler opens
  another page on the page's origin by returning `(action/navigate path)`, and with `:signals`, the signals it would
  otherwise return are taken first, so what they write to the cookie or the browser's storage, such as a new item's
  state or the draft the action used up, is written before that page loads. An island whose page belongs elsewhere
  now, such as one showing an item that moved, renders `(action/navigate-element path)`, which takes every tab
  showing it there. An action can take a value only the browser knows when it is invoked (`use-action`'s `:value`),
  such as the clicked element's or a custom event's, passed to its handler beside the signals, in its own body.
  `use-token` gives a script that posts to the page itself an action's token. A handler reads the request it came on
  with `action/request`, and opens a page on another origin, such as a sign-in provider's, with `navigate`'s
  `:external`. Work that outlives its action patches the page's signals when it lands, through the island's
  `use-patch-signals`.
- Files the browser sends straight to the app's storage, such as a bucket taking presigned PUTs
  (`co.multiply.tropical.upload`): `use-uploads` asks the app where each file goes, keeps the list for the island to
  render, with each file's progress in a signal, and takes a report on an upload only for one of the island's own, named
  by the id it gave. `:settled` takes a pick in whole, once nothing is on its way. `drop-area` makes any element a drop
  area, the innermost under the pointer taking a drag, with `dropping` for the app's own overlay, and `ui/page-attrs`
  refuses files dropped outside every area.
- The page sees opaque, deterministic digests of the app's names: an island's element id, a cookie or storage state's
  signal, a script's URL (`co.multiply.tropical.names`). The JVM property `co.multiply.tropical.readable-names` shows
  them as written, for debugging. The default error view no longer names the island.
- Islands in an app's tests (`co.multiply.tropical.test`), rendered as a session renders them, without a server or a
  browser: `render!` waits briefly for pending reads, `action` invokes an action an island renders, found by its
  island's path and its key, and `failures` lists the renders that threw.
- A Claude Code plugin in the repository, whose `tropical` skill gives Claude what it can't infer from the API when it
  writes islands.
- A clj-kondo config in the jar, for apps to import, that lints `defisland` as `defn`, and `defcookie`, `defstorage`,
  `defscript` and `defshared` as `def`.
- An app-defined error view for islands that fail, which by default shows no exception message, and logging through
  `clojure.tools.logging`.
- Signals in Java: `Cell` and `RefSignal` mark a session's subscription at most once until it catches up, without
  allocating.
