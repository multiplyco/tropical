# A reopen with nothing dropped

After a restart with a channel open, an app's notice for `tropical:reopen` said that something didn't go through,
though no action was taken. The channel's check had found its session gone, and dispatched the same event as a dropped
action. The browser observations' script did too. Both now dispatch `tropical:reopen-stream`.

Checked in Chrome on the demo, which has a channel (the room) and the notice (the footer), with a listener recording
both events:

- Every session closed from the REPL (`session/close-all!`), as a restart leaves a page: one `tropical:reopen-stream`,
  no `tropical:reopen`, and no notice. The room was open again within 5 s, its peer initialized a second time with
  `continuity-lost`, in the same page load.
- A button's token changed to name a tab the server doesn't hold, then clicked: one `tropical:reopen`, and the notice.

An observation that finds its session gone wasn't tried in the browser, only in the JavaScript tests.
