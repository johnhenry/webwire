# Agent playbook

`@johnhenry/webwire` — converts between Node.js's raw `http`/`https`
objects and the standard Web Fetch API (`Request`/`Response`). Single
package, Node >= 26 (family policy; run tests with Node 26 -- on 24.9 `node --test test/` fails to start), `node --test test/` (`npm test`), ships source
directly — no build step. Four small, dependency-free conversion functions,
`toNodeListener()` (which composes the server-side pair) and the
`setTrailers()`/`getTrailers()` pair; see README.md's table for which is which.

`CLAUDE.md` in this directory is a symlink to this file.

## The verification loop (before every push)

1. `npm test` — no test here should SKIP. (Two tests skip *loudly*, with a warning, only if the machine lacks IPv6 on `::1` or `openssl`; a skip anywhere else is a bug. The https test generates a throwaway self-signed cert with `openssl` at test time.) Most tests spin up a real
   `http.createServer()`/`http.request()` pair rather than mocking Node's
   HTTP objects — real header/status/streaming semantics are exactly the
   thing this package exists to get right, and a mock that's wrong in the
   same way the code under test is wrong won't catch it.
2. `npm pack --dry-run` — read the file list, not just the exit code.
3. A genuinely fresh clone: `git clone . /tmp/webwire-verifyN && cd $_ && npm ci && npm test`.
4. Commit, push, close the issue with a comment naming the commit SHA.

## Repo-specific gotchas

- **Node lower-cases incoming header names.** Anything that looks up
  `req.headers[name]` must lower-case `name` first (`hostHeaders` does).
  `X-Forwarded-Proto` is deliberately not consulted for the URL scheme;
  `toWebRequest()` uses `req.socket.encrypted`.
- **Null-body statuses (204/205/304) must get `null`, not `""` or an empty
  Buffer,** or the `Response` constructor throws.
- **`toNodeRequestOptions()` returns `port` as a number, strips IPv6
  brackets from `hostname`, and emits `set-cookie` as an array.** Keep
  `index.d.ts` in step with the runtime; the 0.0.0 types lied about `port`.
- **Don't claim webwire consumers beyond what's published.** leserve
  (`0.1.0`) and dialback (`0.1.0`) depend on it, both as `^0.0.0`, which
  resolves to exactly `0.0.0`; servant only transitively; a private app's
  use doesn't count. Re-check with `npm view`
  before editing the README Family section.

- **A real `Response` cannot hold status 101.** The Fetch spec's
  constructor throws for any status outside `[200, 599]` — `new
  Response(null, { status: 101 })` throws immediately, it does not
  silently produce a weird Response. `writeWebResponse()`'s WebSocket-
  upgrade case expects a plain `Object.freeze({ status: 101 })` duck-typed
  object instead (matching `@johnhenry/leserve`'s own
  `WEBSOCKET_UPGRADE_RESPONSE` precedent) — don't "fix" a test or caller
  that does this by trying to construct a real `Response`; it can't be
  done.
- **When testing `toWebRequest()` against a real server, read the request
  body before responding, not after.** Responding first can race the
  client still sending its body over the same connection, especially over
  keep-alive — a test that reads `request.text()` after the client's
  response promise already resolved can flakily see an empty body. Read
  the body inside the request handler, store the result, assert on it
  after.
- **`toNodeRequestOptions()` returns plain data, not a live request.**
  Deliberate — callers (like a private app's socket-timing `fetch` wrapper) need
  to attach their own socket-event hooks, pick `http` vs `https`, and write
  the body themselves. Don't fold request-issuing into this function; that
  would make it unusable for exactly the caller that motivated it.

## Definition of done

- `npm test` passes clean.
- A new function follows the existing four's shape: pure, no dependency on
  the others, real end-to-end test against a genuine `http.createServer`/
  `http.request` where the behavior being tested is about real Node HTTP
  object semantics (not just a unit test against a hand-built fake).
- README.md's API table and Family section updated for anything
  user-visible or that adds/changes a consumer relationship.

## Non-goals

- This package converts objects; it does not run a server or make
  requests on your behalf (`toNodeRequestOptions()` stops at "here are the
  options," it doesn't call `http.request()` itself) or provide routing,
  middleware, or a fetch-polyfill. That's `@johnhenry/leserve`
  (server) and whatever HTTP client abstraction a consumer wants to build
  on top of `toNodeRequestOptions()`.

## Releases

`main` is the release branch. Bump `version` in `package.json` and add the
dated `CHANGELOG.md` entry (`## <version> (<YYYY-MM-DD>)`, each fix citing its
commit sha, no Unreleased section) in a PR; merging it releases.
`.github/workflows/publish.yml` runs on every push to `main` (and manually via
`workflow_dispatch`): it gates on `npm test`, then publishes if that version is
not on npm yet, and does nothing otherwise. After publishing, the workflow
creates the `v<version>` tag and the GitHub Release itself; do not push a tag
or run `gh release create` by hand -- nothing listens for either.
