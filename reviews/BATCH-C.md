# Batch C — private pre-submission review

**Patch author:** Shravanth Reddy <shrvnthrdy@gmail.com>
**Reviewer role:** senior OSS reviewer, private review only. Nothing here has been sent upstream.
**Scope:** 5 uncommitted patches against 5 different upstream projects. FAIL-then-PASS is taken as already proved by the author; this review is about whether each patch is *correct*, *idiomatic for its project*, and *worth a maintainer's attention*.

**Method.** Each upstream repo was checked out at current `main` and the patch was read against the real code, not against the issue text. Two claims that drive verdicts below were verified by running code rather than by reading (patch 1's stdlib divergences, patch 3's vacuous golden test). House style came from `CONTRIBUTING`/`TESTING` docs plus 2–4 recently merged PRs per project.

---

## Scoreboard

| # | Project | Verdict |
|---|---------|---------|
| 1 | golang/oauth2 #500 | **FIX-FIRST** |
| 2 | nats-io/nats.go #1612 | **FIX-FIRST** |
| 3 | hashicorp/terraform #38872 | **DROP** |
| 4 | vishvananda/netlink #1099 | **FIX-FIRST** |
| 5 | containerd/cgroups #393 | **FIX-FIRST** |

One-line: `FIX-FIRST / FIX-FIRST / DROP / FIX-FIRST / FIX-FIRST` — nothing ships as-is; #4 and #5 are the closest, #3 should not be sent at all.

---

## 1. golang/oauth2 #500 — skip Authorization on cross-host redirect

**Verdict: FIX-FIRST.** The mechanism is sound and it answers the maintainer objection that has kept this issue open for five years, but the host comparison is stricter than `net/http`'s in three distinct ways, and the test's IPv6 trick is fragile while proving less than it appears to.

### Correctness

The core insight is right, and better than the issue thread's own conclusion. `seankhliao` (member) wrote on the issue that the Transport "has no knowledge of ... whether a request is a redirected one," and in the `net/http` proposal golang/go#75814 a Go maintainer wrote "I don't see any good way to fix it in the context of the current `oauth2` package API." Both are wrong on the narrow point: `http.Request.Response` is a documented public field, populated by `http.Client` precisely during redirect following, and walking `req.Response.Request` recovers the original request. I prototyped `crossHostRedirect` exactly as specified and confirmed the chain is populated as expected:

```
roundtrips: [http://localhost:34917/ cross=false  http://127.0.0.1:40857/target cross=true]
```

The initial hop authorizes, the redirected hop does not, and the same-host follow-up still gets `Bearer`. So the patch works, and it works at `Transport.RoundTrip`, which means it covers `Transport`, `Config.Client`, *and* `NewClient`. That is a genuine advantage over the in-flight CL (see bounce risk).

The problem is the comparison itself. `orig.URL.Host != req.URL.Host` is not the stdlib rule. `net/http`'s `shouldCopyHeaderOnRedirect` compares `URL.Hostname()` after IDNA/case canonicalization and deliberately permits `foo.com → sub.foo.com` ("Permit sending auth/cookie headers from foo.com to sub.foo.com"). Running the patch's predicate against three cases:

```
http://example.com/a -> http://example.com:8080/b   patchStrips=true  hostnamesEqual=true
http://example.com/a -> http://sub.example.com/b    patchStrips=true  hostnamesEqual=false
http://example.com/a -> http://EXAMPLE.com/b        patchStrips=true  hostnamesEqual=true
```

Three divergences, all silent token-drops that users will experience as intermittent 401s:

- **Port-sensitive.** `URL.Host` includes the port, so `example.com → example.com:8080` (and the very common implicit-to-explicit `:443` normalization) strips.
- **No subdomain allowance.** Stdlib explicitly permits the subdomain case; the patch does not. This is the one most likely to break real deployments.
- **Case-sensitive.** `URL.Host` is not case-folded.

Being stricter than stdlib is a defensible *choice*, but it has to be a stated choice with a rationale, not a side effect of picking `Host` over `Hostname`. My recommendation: match stdlib exactly by reusing the same predicate shape (`Hostname()` comparison plus the domain-or-subdomain allowance), and say in the CL description that the goal is "make `oauth2.Transport` behave as if the header had been set by the caller," which is both easy to review and easy to justify.

Two smaller correctness points. The loop needs nil guards on both `orig.Response` and `orig.Response.Request` (as specified it has them, but the spec should also carry a hop bound — cheap, and it removes any question about a malformed chain). And `t.Source.Token()` is still called before the cross-host check; on a cross-host hop that can trigger a token refresh, a network round trip, and a hard `RoundTrip` error for a request that was never going to carry the token. Check `crossHostRedirect(req)` first and skip the token fetch entirely.

### Tests

`TestTransportDoesNotForwardAuthorizationOnCrossHostRedirect` tests the right three things (stdlib strips, oauth2 must not re-inject, same-host still gets `Bearer`). The design is the problem.

The `[::1]`-advertised-as-`localhost` trick buys nothing and costs portability. Server A listens on `[::1]:34917` and is reached as `localhost:34917`; server B is `127.0.0.1:40857`. Host *and* port differ, so the assertion passes even under a naive `orig.URL.String() != req.URL.String()` predicate — the test never isolates the host dimension it exists to pin down. Meanwhile it now depends on IPv6 loopback being available and on `localhost` resolving to `::1`, neither of which holds on every Go builder, so the realistic outcome is a silently skipped test.

Better: keep both servers on `127.0.0.1` and give the client a `Transport.DialContext` that maps two fake hostnames onto the two real listeners. That removes the IPv6 dependency and lets you write the cases that actually matter — same host different port, subdomain, differing case — as table entries against whichever predicate you settle on.

### House style

`x/oauth2` is Gerrit. Ordinary Go conventions apply: commit subject `oauth2: strip Authorization header on cross-host redirect`, body wrapped at ~76 columns, `Fixes golang/oauth2#500` trailer, CLA signed, no `Signed-off-by`. Existing `transport_test.go` already has a `newMockServer` helper and uses `got; want` failure messages (`t.Errorf("Response = %v; want nil", resp)`); the new `startServerOn` helper should be introduced next to `newMockServer` and follow the same shape, not as a parallel convention.

### Bounce risk / AI-tells

This is the item where process matters more than code.

- **Gerrit only.** Changes go to `go-review.googlesource.com`. A GitHub PR is merely a Gerrit import path (GerritBot mirrors it to a CL and all discussion moves there), so there is no "open a GitHub PR" option to consider here.
- **There is already an in-flight CL.** golang/oauth2 #804 → [CL 774680](https://go-review.googlesource.com/c/oauth2/+/774680), filed 2026-05-06 against the sibling issue #805, still receiving review comments as of 2026-08-01. It takes the *other* approach: a `CheckRedirect` hook in `NewClient` returning `http.ErrUseLastResponse`. That refuses to follow the redirect at all and only helps `NewClient` callers. This patch strips the header and keeps following, matching stdlib, and covers bare `Transport` users too. That is a real differentiator, but it must be argued explicitly and the CL must cite CL 774680 or a reviewer will close it as a duplicate on sight.
- **The Go team's stated direction is elsewhere.** golang/go#75814 proposes `Client.PrepareRequest` and floats `Request.IsCrossOriginRedirect` specifically to fix this class of bug in `net/http`. A local `oauth2` fix may be waved off as premature. Comment on #500 with the `req.Response` finding before spending effort on a CL; it directly rebuts the "not fixable in the current API" premise and is the cheapest way to get a signal.
- No AI-tells in the patch itself. The approach is non-obvious and the test targets a specific real behavior, which reads as human work.

### Nits

1. `orig.URL.Host` → hostname comparison with the domain-or-subdomain allowance, or state the deviation deliberately.
2. Move the `crossHostRedirect` check above `t.Source.Token()` to avoid a pointless refresh and a spurious error.
3. Add a hop bound to the `req.Response.Request` walk.
4. Drop the `[::1]`/`localhost` setup for a `DialContext` host-mapping harness; it is portable and actually isolates host from port.
5. Add subdomain / differing-port / differing-case cases once the predicate is settled — those are the regressions users will hit.
6. Put `startServerOn` beside `newMockServer` and match its signature style.
7. Comment *why* `req.Response` is safe to rely on (documented, only populated during redirect following) — future readers will assume it is a hack.

---

## 2. nats-io/nats.go #1612 — stall before insert under the publisher lock

**Verdict: FIX-FIRST.** The diagnosis and the lock discipline are right and this is the shape the fix should take, but the test as specified cannot compile against current `main`, and the retry loop as described converts a bounded stall into an unbounded one.

### Correctness

The bug is exactly as identified. Today `registerPAF` inserts unconditionally and hands the caller a post-insert count (`jetstream/publish.go:628`):

```go
// registerPAF will register for a PubAckFuture.
func (js *jetStream) registerPAF(id string, paf *pubAckFuture) (int, int) {
	js.publisher.Lock()
	if js.publisher.acks == nil {
		js.publisher.acks = make(map[string]*pubAckFuture)
	}
	js.publisher.acks[id] = paf
	np := len(js.publisher.acks)
	maxpa := js.publisher.asyncPublisherOpts.maxpa
	js.publisher.Unlock()
	return np, maxpa
}
```

The caller then does `if maxPending > 0 && numPending > maxPending` and stalls. With `maxpa=1` and 32 concurrent publishers, all 32 insert before any of them checks, so `PublishAsyncPending()` reports 32 and 31 goroutines then fail with `ErrTooManyStalledMsgs` — precisely the reporter's output. Moving the cap check and the insert under one acquisition is the correct fix and the only one that actually enforces the invariant. Folding `asyncStall()` into the loop is also right: the stash-then-unlock-then-select ordering means the waiter captures the channel reference before releasing the lock, so a close that races the unlock cannot be missed.

Three things need attention.

**The stall budget must be one deadline, not one timer per iteration.** As described — "wait stallCh or timer, `continue`" — a fresh timer each pass makes `stallWait` a per-attempt timeout, so total blocking time is unbounded and a publisher can be starved indefinitely as long as some other goroutine keeps winning the freed slot within each window. That silently changes the documented meaning of `WithStallWait` and turns a bounded failure into a hang. Compute the deadline once before the loop, or create one `time.NewTimer` before the loop with `defer t.Stop()`. Related: `time.After` inside a loop leaks a timer per iteration until it fires; fine at the single call site it replaces, not fine in a retry loop.

**No `defer Unlock` in the loop body.** The described control flow unlocks manually on three paths (insert-and-return, stall-and-continue, timeout-and-return). That is the classic place to leak a held mutex during a later refactor. Either restructure so each iteration is a small function with `defer`, or add an explicit comment naming every exit path.

**Preserve the sentinel.** The stall-timeout path must return `ErrTooManyStalledMsgs`, unwrapped, since callers match on it. Also note the new flow means nothing was inserted on the timeout path, so the caller's `js.clearPAF(id)` must be removed — leaving it in is harmless but misleading. Worth stating in the PR body that `PublishAsyncPending()` is now a true upper bound, because that is the user-visible contract change.

One design note worth raising with the maintainers rather than deciding unilaterally: the shared broadcast `stallCh` gives no ordering guarantee, so under contention publish admission is not FIFO. That is pre-existing, but the loop makes starvation reachable in a way the old single-shot wait was not. Say so in the PR; a maintainer may prefer a ticketed queue.

### Tests

This is the blocker. **The test as specified will not compile.** `nats-io/nats-server/v2` is in neither `go.mod` nor `go_test.mod`, and no Go file in the repo references it. The project migrated its integration harness away from an in-process server; `TESTING.md` says so directly:

> Integration tests live in `./test`, `./jetstream/test`, and `./micro/test`; they bring up real NATS servers by talking to a **tester** service (the `synadia/ntf-server` docker image, driven through the `github.com/synadia-io/orbit.go/ntf-client` package)

and `CLAUDE.md` is blunter: "run against a remote **ntf-server** docker service ... **instead of an in-process nats-server**." Spinning up an in-process JetStream server is the *pre-migration* pattern. Reproducing it would mean adding a heavyweight dependency the maintainers deliberately removed, to `go_test.mod` (never `go.mod` — test deps are separated on purpose). This is the strongest AI-tell in the batch: it is exactly what you get from training data that predates the harness migration.

Two viable rewrites, and the first is better:

- **A white-box unit test on `registerPAF`, no server at all.** Construct a `jetStream` with `maxpa=1`, call `registerPAF` from N goroutines, and assert `len(js.publisher.acks)` never exceeds 1 and that exactly N−1 calls return `ErrTooManyStalledMsgs`. Deterministic, runs under `-race`, no docker, no `TESTER_NATS_URL` skip. This one legitimately belongs in a new `jetstream/publish_test.go` in package `jetstream`, alongside the existing `jetstream/jetstream_test.go`.
- **If an end-to-end test is wanted**, it goes in the existing `jetstream/test/publish_test.go` using the `testservice` harness. PR #2109 (`[ADDED] WithPublishAsyncMaxPending`-adjacent async-publish work) is the precedent and touched exactly `jetstream/jetstream.go`, `jetstream/jetstream_options.go`, `jetstream/publish.go`, `jetstream/test/publish_test.go`.

Independent of placement, the assertion mechanism is unsound. Sampling `PublishAsyncPending()` from a polling goroutine only catches the bug if a sample lands inside the window. Under the *old* code, every stalled publisher calls `clearPAF` on timeout, so pending falls back to 1 once the goroutines finish — a test that samples after `wg.Wait()` sees `1` and passes against the buggy code. FAIL-then-PASS may have been observed, but it depends on scheduling. Assert on something deterministic: the count of `ErrTooManyStalledMsgs` returns, or a max-pending tracked by an atomic updated inside the publish path.

The `NoAck` choice also means no `PubAck` ever arrives, so the slot never frees and the test never exercises the new loop's *progress* path — the "slot freed → next waiter proceeds" transition, which is where the deadlock risk lives. Add an acks-enabled case that publishes more than `maxpa` messages and asserts all of them eventually succeed.

### House style

- PR titles are tagged: `[FIXED]`, `[ADDED]`, `[IMPROVED]` (see #2120, #2111, #2109). Use `[FIXED] JetStream: enforce PublishAsyncMaxPending before registering the pending ack`.
- `CONTRIBUTING.md` wants an issue first — #1612 already exists, so link it as `Resolves #1612`.
- **New-file copyright is a single year.** The spec says "Apache 2022-2026," but `jetstream/test/testservice_helper_test.go`, added in 2026, opens `// Copyright 2026 The NATS Authors`. Ranges like `2022-2026` appear only on files that genuinely date from 2022 (`jetstream/test/publish_test.go`, `jetstream/stream_config.go`). A `2022-2026` range on a brand-new file is a copy-paste artifact and a reviewer will spot it.
- Tests run via `-modfile=go_test.mod`; `golangci-lint` and `staticcheck` both run over `jetstream/`.

### Bounce risk / AI-tells

Low bounce risk on the production change: nats.go merges community fixes steadily, #1612 is a real confirmed bug with a maintainer-visible reproducer, and #2111 shows concurrency fixes landing. The test is what will bounce it. The in-process-server test and the `2022-2026` header on a new file are both recognizable artifacts of stale context; fix them before submitting or the whole PR reads as unverified.

### Nits

1. One deadline (or one `time.Timer` with `defer Stop`) for the whole stall, not one per iteration — otherwise `stallWait` stops bounding anything.
2. Return bare `ErrTooManyStalledMsgs` on timeout and drop the now-dead `clearPAF(id)` in the caller.
3. Avoid manual `Unlock` on three paths inside a loop; factor one iteration into a function with `defer`.
4. Test cannot import `nats-server`; use the `registerPAF` white-box test, or `jetstream/test/publish_test.go` with `testservice`.
5. Replace gauge-sampling with a deterministic assertion (count of `ErrTooManyStalledMsgs`, or an atomic max).
6. Add an acks-enabled case so the progress path is covered, not just the saturated one.
7. New-file header is `// Copyright 2026 The NATS Authors`.
8. Note the non-FIFO admission order in the PR body so the maintainers can weigh a ticketed queue.

---

## 3. hashicorp/terraform #38872 — flattenManifest prefixes nested keys

**Verdict: DROP.** The code change is right and matches what the reporter asked for, but it is a near-exact duplicate of PR #38890, which HashiCorp closed 3 days after it was filed, and the test story around it is broken in ways that would sink it even on a clean slate.

### Correctness

The diagnosis is accurate. `flattenManifest` recurses with `flatten(record.Children)` and emits `record.Key` verbatim, so two nested modules that share a local name collide (`internal/command/views/modules.go:102`):

```go
func flattenManifest(m moduleref.Manifest) map[string]interface{} {
	var flatten func(records []*moduleref.Record)
	var recordList []map[string]string
	flatten = func(records []*moduleref.Record) {
		for _, record := range records {
			if record.Version != nil {
				recordList = append(recordList, map[string]string{
					"key":     record.Key,
```

Threading `parentKey` through and joining on `.` produces exactly the output the reporter listed first under "Expected Behavior" (`my_app.something_random` with `source: ../bar`), so the patch does satisfy the issue as filed. Fixing it in the view rather than the resolver is also the right call, and for a non-obvious reason worth putting in the PR body: `ModulesHuman` renders `childNode.Key` per tree branch, so qualifying keys in `moduleref` would make the human tree print fully-qualified keys at every level. The view is the correct seam.

One thing to get right: compute a local variable, do not assign back to `record.Key`. The `moduleref.Manifest` is shared with the human view, and mutating records in place would corrupt it for any caller that renders both.

There is a cleaner variant to at least mention. `moduleref.Resolver` already computes the dotted path for its own manifest lookup (`internal/moduleref/resolver.go:71`):

```go
	key := strings.Join(cfg.Path, ".")
```

That is the same key namespace `modsdir.Manifest` uses, i.e. the actual source of the pre-1.11 behavior. Deriving the JSON key from `cfg.Path` rather than re-concatenating strings in the view would be more faithful to "restore the 1.10 format," though it needs a way to keep local keys available for the human tree.

### Tests

Two problems, one of which is a latent bug in the repo that this patch walks straight into.

**The existing golden test is vacuous.** `compareJSONOutput` unmarshals both sides into `moduleref.Manifest`, whose fields carry no JSON tags (`internal/moduleref/record.go:24`):

```go
type Manifest struct {
	FormatVersion string
	Records       Records
}
```

`"modules"` never binds to `Records`, and `"format_version"` never binds to `FormatVersion` (Go's field matching is case-insensitive but does not ignore underscores). Both sides decode to the zero value and `reflect.DeepEqual` is trivially true. I reproduced this against the real field shapes:

```
decoded actual   = {FormatVersion: Records:[]}
decoded expected = {FormatVersion: Records:[]}
DeepEqual(expected, actual) = true   <-- test passes even though keys differ
DeepEqual(expected, junk) = true
```

Unrelated JSON compares equal. Consequences: (a) this is why the 1.11 regression escaped the `-json` tests in the first place, and (b) `expectedOutputJSON` still asserts the flat keys `test`, `test2`, `test3`, `other`, so after this patch the repo would carry a stale golden that no longer matches the command's output *and still passes*. Shipping a behavior change while leaving a wrong golden in place is the thing a reviewer will object to hardest. The real fix is: repair `compareJSONOutput` with a struct that mirrors the actual output shape, then update `expectedOutputJSON` to `test`, `test.test2`, `test.test2.test3`, `other`. `TestModules_fullCmd_unreferencedEntries` also asserts against `expectedOutputJSON` while loading a different fixture, so it needs its own expectation.

**A new fixture is both unnecessary and flaky.** `modules-nested-dependencies` already provides `test → test2 → test3` plus an `other` sibling — exactly the shape needed. Adding `my_app.something_random` / `other_app.something_random` duplicates it. Worse, `findAndTrimReferencedEntries` recurses with `for childKey, childCfg := range cfg.Children`, a map range, and `ModulesJSON.Display` (unlike `ModulesHuman`, which sorts with an explicit "ensure output is deterministic" comment) does not sort. So sibling order in the JSON array is nondeterministic and any test asserting a literal JSON string with two or more siblings will flake. Assert on a decoded, sorted set — which is what the repaired `compareJSONOutput` would give you for free, since its `sort.Slice` calls are currently dead code.

**`prove_38872_test.go` would be rejected.** Terraform names test files after the subject under test (`modules_test.go`, `apply_test.go`, `show_test.go`); there is no `prove_*` or issue-numbered test file anywhere in the tree. These assertions belong in `internal/command/modules_test.go`, and the view-level behavior in a `views` test.

### House style

- Copyright header on every file: `// Copyright IBM Corp. 2014, 2026` / `// SPDX-License-Identifier: BUSL-1.1`.
- User-facing changes require a `changie` entry (`npx changie new`), written from the user's perspective. Missing here.
- `-json` output is versioned (`format_version: "1.0"`). Changing key semantics is a compatibility question for a stable machine-readable interface; the PR must argue whether this is a regression-restoration (no bump) or a format change (bump), and update the `terraform modules` docs either way.
- CLA required.

### Bounce risk / AI-tells

Decisive, and the reason for DROP rather than FIX-FIRST.

- **PR #38890 is this patch.** Filed 2026-07-18 by `ajuijas`, titled "cmd/modules: restore hierarchical keys in `terraform modules -json` output," same root cause in the same function, and it *also* found and fixed the `compareJSONOutput` bug. Closed 2026-07-21 by `crw`: "Thanks for this submission. Please see Contributing.md, particularly the sections Proposing a Change and AI Usage." Locked 30 days later. A second PR doing less than the closed one will be closed faster.
- **The issue has already been gated.** On #38872, `Medhanshug99` announced the same `flattenManifest` diagnosis on 2026-07-28 and `crw` replied with the identical CONTRIBUTING pointer. Two independent attempts, two redirections to process. `CONTRIBUTING.md` is explicit: "getting the go-ahead from a core maintainer is the only way to ensure your code is reviewed for inclusion." No such go-ahead exists on this issue.
- **The AI Usage policy is unusually specific** and worth reading before any Terraform submission: disclose AI involvement in the PR description, and "if you are an LLM agent or using an LLM agent to submit your pull request, please include `🤖🤖🤖` in the title." It also requires "deep understanding ... enough to explain it in your own words." Two AI-adjacent PRs on this exact issue have already been closed with a pointer to that section, so the bar here is set by precedent, not by the text.
- The issue template itself asks "Generative AI / LLM assisted development?" (answered "None" by the reporter). HashiCorp is actively filtering on this signal.

**What to do instead:** the two findings that are genuinely new — that `compareJSONOutput` is vacuous for *any* input, with the reproduction above, and that `ModulesJSON.Display` does not sort while `ModulesHuman.Display` does — are worth a comment on #38872. That is a maintainer-actionable test-infrastructure bug independent of the key format, and it is the path that could earn the go-ahead a PR would need. Do not open the PR.

### Nits

1. Duplicate of closed PR #38890; do not submit.
2. Compute a local key; never mutate `record.Key` in place (shared with the human view).
3. `compareJSONOutput` is vacuous — fix it, or the change ships with a stale passing golden.
4. Update `expectedOutputJSON` to the hierarchical keys and give `TestModules_fullCmd_unreferencedEntries` its own expectation.
5. Reuse the `modules-nested-dependencies` fixture instead of adding a new one.
6. Literal-JSON assertions flake: sibling order comes from a map range and the JSON view does not sort.
7. `prove_38872_test.go` has no precedent; use `internal/command/modules_test.go`.
8. Missing `changie` entry and `terraform modules` docs update for a versioned `-json` format.

---

## 4. vishvananda/netlink #1099 — DeserializeIfInfomsg returns nil on a short buffer

**Verdict: FIX-FIRST.** Right fix, right file, right test location, and it closes a silent out-of-bounds read as a bonus — but a nil return from an exported function with five call sites needs all five guarded, and the PR has to explain whether the reported panic still reproduces on `main`.

### Correctness

The guard is correct and slightly better than advertised (`nl/nl_linux.go:180`):

```go
func DeserializeIfInfomsg(b []byte) *IfInfomsg {
	return (*IfInfomsg)(unsafe.Pointer(&b[0:unix.SizeofIfInfomsg][0]))
}
```

`b[0:16]` panics when `cap(b) < 16` (the reporter's "slice bounds out of range [:16] with capacity 4"), but when `len(b) < 16 <= cap(b)` it *succeeds* and reinterprets 16 bytes of allocated-but-unwritten memory as an `IfInfomsg`. Checking `len(b)` fixes both the panic and that silent garbage read. Worth calling out in the commit message — it is a stronger justification than the panic alone.

Two things to fix.

**`DeserializeIfInfomsg` has five call sites; the patch guards one.** Besides `LinkDeserialize`, it is called at `link_linux.go:2665`, `bridge_linux.go:56`, `bridge_linux.go:160`, and `protinfo_linux.go:33`. The bridge and protinfo sites dereference immediately (`msg.Index`, `ans.Index`, `msg.Len()`) with no nil check, so the patch converts a slice-bounds panic into a nil-pointer panic at three sites. Those paths come from `req.Execute(...)` responses and are far less likely to see a truncated buffer than the subscribe loop, so this is defense-in-depth versus defense-in-depth rather than a new bug — but a returned `nil` that three callers dereference is exactly what a careful reviewer will block on. Either guard all of them, or keep the internal helper panic-free and expose a `(*IfInfomsg, error)` variant.

**The `linkSubscribeAt` fix is nil-safe only by accident of ordering.** In that goroutine, `ifmsg` is computed *before* the `LinkDeserialize` error check, and it is only the `continue` on that error which prevents `*ifmsg` from being dereferenced in the `LinkUpdate` literal (`link_linux.go:2665`):

```go
				ifmsg := nl.DeserializeIfInfomsg(m.Data)
				header := unix.NlMsghdr(m.Header)
				link, err := LinkDeserialize(&header, m.Data)
				if err != nil {
					if cberr != nil {
						cberr(err)
					}
					continue
				}
				ch <- LinkUpdate{IfInfomsg: *ifmsg, Header: header, Link: link}
```

That is a coupling nobody will remember. Move the `DeserializeIfInfomsg` call below the error check, or add an explicit `if ifmsg == nil { continue }`.

While in this loop: `error := int32(native.Uint32(m.Data[0:4]))` in the `NLMSG_ERROR` branch is an unguarded 4-byte read on a message that the whole PR assumes may be truncated. Same bug class, two lines up. Either include it or say why not.

**The PR must address reproducibility on `main`.** The stack trace is from `v1.2.1-beta.2` and points into `linkSubscribeAt.func2`. Current `main` already `continue`s on `NLMSG_DONE` and on `NLMSG_ERROR` before reaching `DeserializeIfInfomsg`, so the specific truncated-DONE/ERROR path the issue describes appears to be guarded already. The change is still worth making — any short `RTM_NEWLINK`-typed message reaches the same line, and the silent garbage read is real — but if the PR body implies it fixes the reported crash without saying that the reported path is already handled, the maintainer either can't reproduce it or discovers the gap themselves. Say plainly: "the reported path is mitigated on `main` by the DONE/ERROR guards; this hardens the deserializer against any short buffer regardless of message type, and fixes a silent out-of-bounds read when `len(b) < 16 <= cap(b)`."

### Tests

`TestDeserializeIfInfomsgShortBuffer` with a 4-byte buffer expecting `nil` is the right test: minimal, matches the reported capacity, no privileges needed. It belongs in the existing `nl/nl_linux_test.go`, right next to `TestIfInfomsgDeserializeSerialize`, which already covers this function. That file is plain `package nl` with no explicit build tags (the `_linux_test.go` suffix carries the constraint), so no tags are needed — unlike a new file in `package netlink`, where recent PRs such as #1188 do open with `//go:build linux` / `// +build linux`.

Add a `len(b) == unix.SizeofIfInfomsg - 1` boundary case, and if the exported behavior is going to be "nil on short," a case asserting `len(b) >= 16` still succeeds — that is the contract, and it should be pinned. If any call site gets a nil guard, cover at least one of those too, or the "no longer panics" claim rests on the deserializer alone.

### House style

- Commit subject `<subsystem>: <imperative summary>`: `nl: return nil from DeserializeIfInfomsg on a short buffer`. Recent merges: `handle: update retry test for HandleOptions`, `route: conditionally not serialize empty IP address`, `nl: retry interrupted ExecuteIter dumps`.
- Most recent commits carry `Signed-off-by:`. Include it.
- PR body: short prose problem statement, the mechanism, the test name, `Fixes #1099`. PR #1196 is a good short template.
- Tests colocate in the existing `<subject>_test.go`.

### Bounce risk / AI-tells

Lowest bounce risk in the batch. Real user-visible crash with a stack trace, no maintainer pushback (issue open since 2025-06-30 with zero comments — quiet, not hostile), and netlink merges small community fixes steadily (#1183, #1188, #1193, #1196, #1207). No AI-tells: the fix is minimal, the test file placement matches the repo, and the buffer size is taken from the actual panic message rather than invented. The main risk is a maintainer asking the two questions above — reproducibility on `main`, and the unguarded call sites — and the PR should answer both before they're asked.

### Nits

1. Guard the other four `DeserializeIfInfomsg` call sites, or return `(*IfInfomsg, error)` instead of a bare `nil`.
2. In `linkSubscribeAt`, move the call below the `LinkDeserialize` error check (or nil-check `ifmsg`); the current ordering is a silent trap.
3. `native.Uint32(m.Data[0:4])` in the `NLMSG_ERROR` branch is the same unguarded-read bug two lines up.
4. State in the PR body that the reported path is already mitigated on `main`, and that this also fixes a silent OOB read when `len(b) < 16 <= cap(b)`.
5. Put the test in `nl/nl_linux_test.go` beside `TestIfInfomsgDeserializeSerialize`; no build tags needed there.
6. Add a `SizeofIfInfomsg - 1` boundary case and an exact-size success case.
7. Add `Signed-off-by:` and use a `nl:` subject prefix.

---

## 5. containerd/cgroups #393 — skip `(unknown)` blkio device rows

**Verdict: FIX-FIRST.** The one-line change is correct, minimal, in the right file, and matches what the issue author proposed — but the test as specified asserts only "no error," which leaves the entire point of the fix uncovered. Your suspicion about the missing `8:0` assertion is right, and it is the blocker.

### Correctness

Confirmed against the real parser. `splitBlkIOStatLine` splits on both `' '` and `':'`, so `(unknown) Read 0` yields `["(unknown)", "Read", "0"]` — three fields, so it clears the `len(fields) < 3` guard and dies on the very next line (`cgroup1/blkio.go:186`):

```go
		fields := strings.FieldsFunc(sc.Text(), splitBlkIOStatLine)
		if len(fields) < 3 {
			if len(fields) == 2 && fields[0] == "Total" {
				// skip total line
				continue
			} else {
				return fmt.Errorf("invalid line found while parsing %s: %s", path, sc.Text())
			}
		}
		major, err := strconv.ParseUint(fields[0], 10, 64)
		if err != nil {
			return err
		}
```

`readEntry` returns that error to `Stat`, which aborts the whole collection — hence all-zero `docker stats` including memory, network, and PIDs. Skipping the row is right, and skipping rather than recording an unknown-device entry is the right default: a real device row splits into four fields (`8:0 Read 1234` → `["8","0","Read","1234"]`, `op="Read"`, value at index 3) whereas an `(unknown)` row has three, so it would land in the `len(fields) == 4` false branch and be recorded with an empty `Op` and a garbage major/minor. There is nothing worth keeping.

Note the file is `cgroup1/blkio.go`, not `blkio.go` — the patch description has the path wrong, which matters because there is a `cgroup2` tree too.

One design question to settle before submitting, because the maintainer will raise it: hardcoding `fields[0] == "(unknown)"` handles exactly the sentinel observed today. The issue author explicitly suggested the more general rule ("if major/minor parse fails for a blkio stat row, do not fail the whole stats collection"), which also covers whatever the kernel emits next. The conservative literal match is defensible — it fails loudly on genuinely corrupt data instead of silently eating rows — but that trade-off has to be stated, not left implicit. If you keep the literal, add a comment citing the kernel's BDI fallback so the next reader knows `(unknown)` comes from `GENHD_FL_HIDDEN` devices with no BDI registration and is not a typo. Also check whether `cgroup2`'s `io.stat` parsing has the same exposure, and say either way; a maintainer will ask.

### Tests

The gap you flagged is real, and it is the main reason this is FIX-FIRST rather than SHIP.

`TestReadEntryUnknownDeviceShouldNotFail` with `"(unknown) Read 0\n8:0 Read 1234\nTotal 1234\n"` asserting only `err == nil` would pass just as happily if the fix dropped *every* row, or if `readEntry` returned early on the first line and parsed nothing. The whole premise of the issue is "skip the bad row and still return the parseable metrics," and that is precisely what goes unasserted. Since the fixture already includes the `8:0` row, the fix is a few lines: assert `len(entries) == 1`, and that the surviving entry has `Major: 8`, `Minor: 0`, `Op: "Read"`, `Value: 1234`. Without it, a future refactor that skips too much would ship green.

Two smaller points. `cgroup1/blkio_test.go` already exists (`TestGetDevices`, `TestNewBlkio`) — append there rather than creating a file. And the closest precedent, PR #379 ("Fix parsing of `hugetlb.<size>.events` files"), is table-driven with a `testCases := []struct{...}` slice covering valid, missing, malformed, and empty inputs. Following that shape gives you the `(unknown)`-only, `(unknown)`-plus-good-row, all-good-rows, and `Total`-only cases for very little extra code, and it is the style the reviewer of #379 already approved.

For layout, mirror the issue author's reproducer, which is already correct: `NewBlkio(root)` joins `root` with `"blkio"`, so the file must be written to `filepath.Join(t.TempDir(), "blkio", "test", "blkio.throttle.io_serviced")` and read with `readEntry(map[deviceKey]string{}, "test", "throttle.io_serviced", &entries)`.

### House style

- Apache block comment header, `/* ... */` form, `Copyright The containerd Authors.` — same as the existing `cgroup1/blkio.go` and `cgroup1/blkio_test.go`.
- **DCO is enforced.** Every recent commit carries `Signed-off-by:` (#391, #389, and the `ci:` commits). Commit with `-s`.
- Commit subject `cgroup1: tolerate "(unknown)" blkio device rows`, matching `cgroup2: expose split workingset memory stats` and `ci: pin buf version for proto generation`. Body: what the kernel emits, why it matters, `Signed-off-by`.
- `cgroup1` imports no logging package, so a silent `continue` is consistent with the package as it stands. (`cgroup2` does use `log.L` — see #379 — but importing it into `cgroup1` for one skipped row would be a larger change than this PR should make.)

### Bounce risk / AI-tells

Low. The issue is unusually well-built — kernel source citations for the `(unknown)` BDI fallback, a verified workaround, a scratch unit test confirming the failure against a named `main` commit, and a duplicate report at #300 establishing this has been hurting people for a while. The blast radius is one `continue` in a parser, the failure mode it fixes is severe (all container stats zeroed), and #379 shows the maintainers accept exactly this kind of parser-tolerance fix. Referencing #300 alongside #393 is worth doing — it shows the problem is not a one-off host.

No AI-tells in the change itself. The one thing that reads as under-verified is the test asserting only the absence of an error while including a `8:0` row it never checks — that is the signature of a test written to the headline ("should not fail") rather than to the behavior, and it is the first thing a reviewer will notice. Fix it and this is a clean, easy merge.

### Nits

1. Assert the `8:0` row survives with `Major: 8`, `Minor: 0`, `Op: "Read"`, `Value: 1234`. Real gap, and the blocker.
2. Append to the existing `cgroup1/blkio_test.go`; don't add a file.
3. Table-driven per PR #379: `(unknown)` only, `(unknown)` plus good row, all good, `Total` only.
4. Decide and state: literal `(unknown)` match versus general non-numeric tolerance (the issue author suggested the latter).
5. If keeping the literal, comment that `(unknown)` is the kernel BDI fallback for `GENHD_FL_HIDDEN` NVMe multipath path devices.
6. The file is `cgroup1/blkio.go`; check `cgroup2` for the same exposure and say either way.
7. Commit with `-s` (DCO) and a `cgroup1:` subject prefix; reference #300 as a duplicate report.

---

## Cross-cutting notes

**Two of the five had prior art that changes the calculus, and neither was in the patch notes.** oauth2 #500 already has CL 774680 in flight taking a different approach to the same bug; terraform #38872 already had PR #38890 closed for it. Checking for an existing PR/CL on the target issue — and on sibling issues, since #805 and #500 are the same bug filed twice — is the cheapest possible pre-submission step and it changed one verdict outright.

**The most valuable finding in the batch is not in any of the five patches.** `compareJSONOutput` in `internal/command/modules_test.go` passes for arbitrary input, which is why the 1.11 `modules -json` regression shipped undetected. That is worth reporting on #38872 regardless of whether the key-prefixing change ever goes anywhere.

**Test *placement* was wrong more often than test *logic*.** Patch 2 targets a harness nats.go removed (nats-server is in neither module file), patch 3 uses a filename pattern with no precedent in the repo, patch 5 creates a file that already exists. All three are ten-minute checks — `ls` the target directory, read `TESTING.md`, grep `go.mod` for the dependency you are about to import — and all three would have read as unverified work to a maintainer.

**The recurring correctness theme is unbounded or under-guarded edges:** patch 1's host comparison is stricter than stdlib in three ways nobody chose, patch 2's per-iteration timer removes the bound `stallWait` is supposed to provide, patch 4's `nil` return is dereferenced unchecked at three call sites. In each case the headline behavior is right and the boundary is where the review time should go.
