# BATCH-B review

Reviewer: Shravanth Reddy <shrvnthrdy@gmail.com>
Scope: private pre-submission review of 5 candidate patches. Nothing here has been pushed upstream.
Method: read each linked issue plus its comment thread, checked out each upstream repo at `main`, read the
code the patch touches, and sampled 2-3 recently merged PRs per repo for house style. FAIL-then-PASS was
already proved separately and is not re-litigated below.

Two of the five have a *closed prior attempt at the same fix* upstream. That dominates the verdicts.

---

## 1. hashicorp/hcl #687 — hclwrite: emit multi-line blocks when a nested block is present (be06bfd)

**Verdict: FIX-FIRST**

**Why:** the output fix is real and the reproducer is exactly the issue's, but the `format` signature change
silently no-ops 12 existing call sites, and inserting tokens inside a pass documented as whitespace-only is
the thing a maintainer will argue about.

### Correctness

The bug reproduces as filed and the chosen mechanic (return `Tokens` so the pass can insert) is the only way
to do it from inside `format`. Four things need resolving first.

`format` is called from `hclwrite/ast.go:41` (`File.WriteTo`) and `hclwrite/public.go:43` (`Format`), so
`f.Bytes()` and `hclwrite.Format(src)` get the fix. `Body.BuildTokens` and `Block.BuildTokens` do not — the
inserted newline tokens live only in the flat slice `format` returns, never in the AST. So
`string(f.Body().BuildTokens(nil).Bytes())` still emits the unparseable `atlas { cloud {`. Same bug, one
entry point down. Decide whether that's acceptable and say so, because it's the first question a reviewer
asks.

Two doc comments become false and neither is updated. `format`'s own comment says "Formatting must change
only whitespace. Specifically, that means changing the SpacesBefore attribute on a token while leaving the
other token attributes unchanged." `File.WriteTo`'s says "a simple formatting pass applied that adjusts only
the spaces between them."

Pass ordering matters and isn't stated: expansion has to run before `linesForFormat`/`formatIndent`, or the
newly created lines never get indented. The `atlas { cloud {\n}\n}` expectation only passes if it does.

`isBlockOpenBrace` ("preceded by ident or closing quote") is a heuristic running over token streams that
`Format` is explicitly documented to accept in partial and invalid form. Three cases worth pinning: a comment
between the parent brace and the nested type (`atlas { # x\n cloud {} }`), a labelled nested block
(`atlas { cloud "prod" {} }`), and — the one that must *not* expand — an object constructor whose key is an
identifier, `atlas { a = { b = 1 } }`.

Worth raising in the PR description before someone raises it for you: the AST-level fix (insert the newline in
`Body.appendItem`/`AppendNewBlock` when the parent body is single-line) would fix `BuildTokens` too and keep
`format` pure. Open PR #824 (`Body.RemoveNewlineBeforeBlock`, bbasata) is already working that same seam.

### Tests

The three `format_test` cases plus `TestBodyAppendNewBlockToSingleLineParent` are the right shape and match
the repo's table style.

The blocker is coverage, not shape. `format(...)` is called at 12 more sites — 10 in `hclwrite/ast_body_test.go`,
2 in `hclwrite/ast_block_test.go` — all of the form:

```go
got := f.BuildTokens(nil)
format(got)
if !reflect.DeepEqual(got, test.want) {
```

Go permits discarding a return value in statement position, so these keep compiling and keep passing while
testing the pre-expansion path. I confirmed this against `main`: changing the signature to
`func format(tokens Tokens) Tokens` and touching nothing else gives a clean `go build ./...` and a clean
`go vet ./hclwrite/`, and the test binary links. Nothing in golangci-lint's default set flags a discarded
non-error return either. Update all 12 or the patch ships an invisible hole.

Also missing: the issue's actual reproducer as a round-trip assertion (parse → `AppendNewBlock` → `Format` →
`ParseConfig` returns no diagnostics) — that belongs in `examples_test.go` or `round_trip_test.go`; a
two-level case `a { b { c {} } }`; and a labelled nested block.

### House style

The copyright bump is **not** noise — flagging that explicitly since it was called out as a question.
`.copywrite.hcl` pins `copyright_year = 2014`, CI runs `make copyrightcheck` with full git history (PR #798),
and 11 files already carry `2014, 2026` including `hclwrite/ast_body.go`, `hclwrite/ast_block.go` and
`hclsyntax/parser.go`. Merged PR #808 even has a standalone "Update copyright year" commit. The problem is
that it's applied to `format.go` alone: `public.go`, `ast.go`, `generate.go` and `format_test.go` are all
still `2014, 2025` and the copywrite job will fail on them.

No CHANGELOG entry needed — hclwrite PRs #806/#807/#808 didn't add one. Keep the `heimdall_github_prtemplate`
comment and a `## Description` section in the PR body, as those three did. Table tests use
`t.Run(fmt.Sprintf("%02d", i), ...)` with `spew.Sdump` on failure.

### AI-tell / bounce risk — medium-high

The tell is the caller list itself. "File.WriteTo, Format, TokensForValue/Traversal/Tuple/Object/FunctionCall,
format_test" is what you get from reasoning about *named* callers; it is not what you get from running
`rg 'format\('`, which surfaces `ast_body_test.go` first with 10 hits. The second tell is bumping the
copyright year in exactly the one file where the interesting change lives.

Bounce risk is on design rather than authorship. hclwrite currently has an active contributor landing
AST-level newline work and apparentlymart is reviewing on the repo. Lead the description with why the
formatter, not the AST, is the right place.

### Nits

1. Update the `format` doc comment and the `File.WriteTo` doc comment; both now claim whitespace-only.
2. `TokensForValue`/`Traversal`/`Tuple`/`Object`/`FunctionCall` can never contain a block — returning `Tokens`
   there is pure churn. Either leave them on the in-place path or note why uniformity won.
3. `formatExpandSingleLineNestedBlocks` reads consistently with `formatIndent`/`formatSpaces`/`formatCells`,
   but unlike them it operates on raw `Tokens` rather than `[]formatLine`. Worth one comment line.
4. Say what `nestedBlockTypeIndex` does when it walks back into a comment token or a malformed label run.
5. `matchingCloseBrace` has to skip braces inside heredocs and templates; `formatIndent` already special-cases
   `hclsyntax.TokenOHeredoc` and is the precedent.
6. Document whether the returned `Tokens` may alias the input, so callers know not to hold the original.
7. Split it: one commit for the signature change across all callers, one for the new pass.

---

## 2. woodpecker-ci/woodpecker #6849 — bare `host:port` registry validation and matching

**Verdict: DROP**

**Why:** this exact issue already has a closed PR that took a more principled approach and still got told the
code "reads more like a workaround"; this patch is the workaround version of that workaround.

### Correctness

The matcher half does work. `server/pipeline/items.go:80` sets `Hostname: reg.Address` verbatim and
`pipeline/frontend/yaml/compiler/convert.go:137` calls `utils.MatchHostname(container.Image, registry.Hostname)`,
which compares against `reference.Domain(named)` — always scheme-less. Stripping the scheme does make
`http://10.0.1.32:5000` match `10.0.1.32:5000/some/image:tag`.

Ordering is load-bearing and unspecified: the existing `if hostname == "index.docker.io" { hostname = "docker.io" }`
must run *after* the strip, or `https://index.docker.io` stops normalizing.

Trailing slash is unhandled. `http://10.0.1.32:5000/` is what a browser copy-paste produces and it still won't
match. And two chained `TrimPrefix` calls will happily strip `https://http://x` twice; strip once, e.g. via the
index of `"://"`.

The `Validate` half is the weak part. Retrying `url.Parse("http://" + r.Address)` makes the check accept very
nearly anything — `url.Parse` only rejected the bare form because of the colon-in-first-path-segment rule, so
removing that removes the last thing the function checked. On failure it also leaks the injected scheme into
the user-facing string (`Error inserting registry. parse "http://…"`). The file already declares
`errRegistryAddressInvalid` and never uses it on this path.

The deeper problem is *where* normalization happens. `Address` is the unique key
(`xorm:"NOT NULL UNIQUE(s) INDEX 'address'"`), and the dedup and precedence logic in
`server/services/registry/db.go`, `combined.go` and `with_extension.go` all key off `reg.Address` verbatim.
Normalizing only at match time means `http://10.0.1.32:5000` and `10.0.1.32:5000` can both be stored, both
match the same image, and which credential wins becomes ordering-dependent. Normalize on write and the whole
class goes away.

Two scope gaps to state explicitly rather than leave implicit: the web UI is half the issue's declared
component and still carries `<!-- TODO: check input field Address is a valid address -->` in
`web/src/components/registry/RegistryEdit.vue`, and qwerty287's only comment on the issue is about the UI
("`host:port` should get accepted at the UI. Is there a simple way to do that?"). The logless-pull-failure
half is fine to scope out, but say you're scoping it out.

### Tests

Both additions are the right minimum and both are too thin. `Test_matchHostname` should also cover the bare
`10.0.1.32:5000` form (the one that already worked — regression guard), `https://`, a trailing slash,
`https://index.docker.io` against a Docker Hub image, and one negative proving the strip doesn't over-match.

`TestValidateBareHostPort` asserts one accept against a function that now accepts essentially everything, so it
proves very little. Make it table-driven like `server/model/agent_test.go` and `secret_test.go`, and include the
rejects: empty, scheme-plus-path, `http://user:pw@host`, malformed port, and `[::1]:5000` (which plain
`url.Parse` chokes on and `reference.Domain` handles).

Adding `server/model/registry_test.go` is correct — the file has no test coverage today.
`pipeline/frontend/yaml/utils/fuzz_test.go:35` already fuzzes `MatchHostname`, so that side is covered for free.

### House style

`// Copyright 2026 Woodpecker Authors` plus the Apache 2.0 block on the new file is right: woodpecker stamps
creation year, and files added in 2026 (`cmd/shared/tools.go`, `agent/rpc/dial.go`) use 2026. Don't touch the
years on `image.go` (2023) or `registry.go` (2021 + Drone.IO line).

The PR title becomes the squash commit and feeds the generated release notes, so write it as a user-facing bug
line; `Fixes #6849` goes in the body. The template asks you not to force-push and to merge `main` in instead.
And the matcher already depends on `github.com/distribution/reference` — validation should use that grammar,
not `net/url`. That's the consistency argument the earlier PR eventually arrived at.

### AI-tell / bounce risk — high, the highest of the five

PR [#6880 "Accept registry addresses with ports"](https://github.com/woodpecker-ci/woodpecker/pull/6880) is a
closed attempt at this exact issue touching the exact same three files (`server/model/registry.go`,
`server/model/registry_test.go` added, `pipeline/frontend/yaml/utils/image_test.go`). It validated using the
`distribution/reference` grammar — strictly more principled than this patch, which accepts schemes on both
sides. 6543's review: *"the code reads more like a workaround … this looks just like some code copy from
stackoverflow with no reason why."* The author then closed it themselves after `woodpecker-bot` posted an
AgentScan report on their account ("Human? 0% likely to be a human").

So: this repo runs an automated AI-account detector on PRs, a maintainer has already rejected a *better*
version of this fix on this *same* issue as workaround-shaped, and `url.Parse("http://" + addr)` is close to a
literal instance of the pattern he named.

If it goes anywhere, it goes to the issue thread first: answer qwerty287's "is there a more elegant way?" with
the `reference` domain-grammar approach plus normalize-on-write, get an ack, then send something small.

### Nits

1. Strip the scheme once via the `"://"` index instead of two chained `TrimPrefix` calls.
2. `strings.TrimSuffix(hostname, "/")` after the strip.
3. Return `errRegistryAddressInvalid` rather than the raw `url.Parse` error carrying the injected `http://`.
4. Put the scheme strip before the `index.docker.io` → `docker.io` rewrite, not after.
5. Cover `[::1]:5000` — IPv6 with a port is the case `url.Parse` handles worst.
6. Make `TestValidateBareHostPort` a table and include rejects, matching `server/model` convention.

---

## 3. concourse/concourse #9685 — sweeper live `isKnown` so in-flight overlay dirs survive

**Verdict: FIX-FIRST**

**Why:** the direction is the one the issue reporter proposed and the init-then-live stat order is genuinely
race-safe, but the live checker turns any stat failure into "delete it", and the one test named after the race
doesn't test the race.

### Correctness

The ordering argument holds, and it's worth spelling out in the commit body because it's the whole point.
Creation: `initRawVolume` makes `init/<handle>` before the driver creates the overlay dirs, so anything visible
in `os.ReadDir(OverlaysDir)` already has its `init/` entry. Promotion: `os.Rename(vol.dir, liveDir)`
(`volume/filesystem.go:360`) is atomic, and stat-init-then-stat-live cannot miss both — if init is gone the
rename has happened, so live is there.

The blocking issue is error handling. Today `CleanupOrphanedEntries` aborts with `fmt.Errorf("read live dir: %w", err)`
if `live/` can't be read. Replace that with a per-handle stat that returns bare `false` on any error, and an
EIO or EACCES or an ENOTDIR on the parent silently becomes "nothing is known" — which deletes every overlay dir
on the worker. `volumeExists` has to distinguish `fs.ErrNotExist` from everything else and return `true`
(fail-safe) plus a log line on the rest.

Same shape, second instance: "nil `isKnown` means always false" is a fail-dangerous default. A nil predicate
should mean *delete nothing*, or the driver should reject nil outright. As written, a future caller that
forgets the argument wipes `overlays/`.

The signature change lands on the exported `volume.Driver` interface, and the patch description doesn't mention
`driver/btrfs.go:149` or `driver/naive.go:34` — both implement `RemoveOrphanedResources(_ map[string]struct{})`
and both will fail to compile. PR #9458, which introduced this code, touched both (+5 lines each).

`volume/volumefakes/fake_driver.go` is counterfeiter-generated (`//counterfeiter:generate . Driver` in
`driver.go`). Regenerate it with `go generate`; a hand edit gets reverted by the next regen. And
`volume/filesystem_test.go:243-278` currently asserts on `RemoveOrphanedResourcesArgsForCall(0)` as a map — both
of those cases need rewriting against the predicate.

Two things for the commit body rather than the code: the map lookup becomes up to two `os.Stat` per candidate
across two loops (irrelevant at a few hundred handles, but say it), and the race is narrowed rather than
closed — a handle destroyed mid-sweep can still stat as known and get skipped, which is the benign direction.

### Tests

The flagged test is exactly as bad as suspected. `does not remove an in-flight work dir missing from knownHandles`
is passed `knownHandles(inFlight)`, so the handle *is* known and the assertion reduces to the pre-existing
"preserve known handles" case at line 143. It cannot fail if the fix is reverted. Either rename it to what it
actually asserts, or make it test the race: a predicate that returns false on first call and true after, or one
that creates `init/<handle>` on first invocation, modelling "the volume appeared after the listing".

The filesystem-level test (late-created init, survives init→live rename) is the valuable one, because it's the
only place the live-stat property is exercised. Round it out with: handle in `live/` only, handle in neither
(must report unknown), and a stat-error case once the error handling above is fixed.

Style is Ginkgo/Gomega with `Expect(path).To(BeADirectory())` and `DeferCleanup` — the existing file is already
there, keep it. One collision: a helper named `knownHandles(...string)` shadows the local variable
`knownHandles` used in the four existing `It` blocks. Rename the helper or convert every site.

### House style

CONTRIBUTING spells out the commit anatomy: `component: structure-vs-behaviour: imperative summary`, a body
saying *why*, `concourse/concourse#9685` on its own line, and a `Signed-off-by` DCO line. That maps cleanly onto
a split here — one structure commit for `map` → `func` (both drivers, regenerated fake, rewritten fake
assertions), one behaviour commit for `volumeExists`. EasyCLA registration is required. The PR template wants a
bulleted "Changes proposed by this PR" with `closes #9685` and a "Notes to reviewer". Docs go in a separate
linked PR; none needed here.

### AI-tell / bounce risk — low

taylorsilva already replied on #9685: *"Thanks for the detailed report! … Putting it in the backlog to fix. TY!"*
He also authored #9458, the PR that introduced `RemoveOrphanedResources`, whose description ends: *"I used Claude
Opus 4.6 with OpenCode to do most of the work. I reviewed the code and made some modifications."* Disclosure is
normalized here and the maintainer is receptive to a fix in his own recent code.

The one thing to scrub is the mislabelled test. A test name that describes the intent while the body asserts
something else is the classic generated-code signature, and on an otherwise well-argued patch it's the detail
that costs credibility. Fix it before sending.

### Nits

1. `volumeExists` must return `true` on non-`ErrNotExist` stat errors, and log them.
2. Make nil `isKnown` mean "known" (delete nothing), or reject nil.
3. Update `driver/btrfs.go` and `driver/naive.go`; they're currently unmentioned and won't compile.
4. Regenerate `volumefakes` via `go generate`, don't hand-edit.
5. Rename the `knownHandles` helper — it shadows the local variable in four existing `It` blocks.
6. Add a comment on `volumeExists` explaining *why* init is stat'd before live; that ordering is the fix and it
   looks arbitrary otherwise.

---

## 4. rclone/rclone #8253 — `DirMove` returns `ErrorDirExists` instead of merging

**Verdict: SHIP**

**Why:** three lines, restores pre-1.67 semantics, and the errno plumbing needed to make borg's lock work
already exists end to end — I checked.

### Correctness

The end-to-end path is intact and nobody should have to guess at it: `vfs/dir.go:1212` returns the error from
`operations.DirMove` unwrapped, and both mount backends already map it —
`cmd/mount/fs.go:85` (`case vfs.EEXIST, fs.ErrorDirExists: return fuse.Errno(syscall.EEXIST)`) and
`cmd/cmount/fs.go:589-590` identically. So propagating `fs.ErrorDirExists` surfaces as `EEXIST` at the mount
rather than a silent merge, with no additional plumbing. Put that in the PR description; it's the first thing a
reviewer will want to verify.

One claim to soften. `rename(2)` over an *empty* directory succeeds; it fails only when the destination is
non-empty, and then with `ENOTEMPTY` or `EEXIST`. rclone's `ErrorDirExists` doesn't distinguish, and local's
`DirMove` (`backend/local/local.go:1121-1124`) raises it after a bare `os.Lstat`, so it also fires when the
destination is a *file*. Claim "must not silently merge", not "POSIX rename-over-dir must fail".

The honest caveat, better said by you than found by a reviewer: this is backend-dependent. Several backends
return `ErrorCantDirMove` where OneDrive returns `ErrorDirExists` (`backend/archive/archive.go:361`,
`backend/combine/combine.go:618`), and those still fall through to the merging path. The fix is only as good as
each backend's error choice.

Blast radius is otherwise tiny — `operations.DirMove` has exactly two non-test callers. The second one is the
risk to check: `DirMoveCaseInsensitive` (`operations.go:2526`) calls `DirMove` twice and is used by
`fs/sync/sync.go:1323` for `--fix-case`. Step two renames the temp dir onto the target casing; on a
case-insensitive backend the target should already be gone, but this is the one path where a previously
swallowed `ErrorDirExists` becomes a hard failure. Run `go test ./fs/sync/ -run Case` and `TestApplyTransforms`
before sending.

### Tests

Restoring `origDirMove` is a genuine fix, not tidying. `fstest` reuses one cached run (`oneRun`, and
`*r = *oneRun` in `fstest/run.go:166`), so `r.Fremote.Features()` is shared across the whole package and
today's `features.DirMove = nil` leaks into every subsequent test in `fs/operations`. Register it as
`t.Cleanup(func() { features.DirMove = origDirMove })` at capture time so it restores on failure too, rather
than as a trailing assignment.

The new case is well chosen precisely because it isn't a stub: local's real `DirMove` returns
`fs.ErrorDirExists` from its `os.Lstat` guard, so the assertion exercises the production path. Use
`require.ErrorIs` rather than `require.Equal` — testify is already the convention and `ErrorIs` survives any
future wrapping. The unchanged-listing assertion is the part that actually proves "no merge"; keep it and check
both that `B_exists/keep` survives and that `A4`'s contents stayed under `A4`.

Two additions worth making: an empty-destination case (local returns `ErrorDirExists` there too — pin whichever
behaviour you intend), and a `vfs` assertion that `Dir.Rename` yields `EEXIST`, since `vfs/dir_test.go` already
has `TestDirRename` and that's the layer the bug report is actually about.

### House style

CONTRIBUTING is explicit that the changelog is generated from first lines, so:
`operations: make DirMove fail instead of merging when the destination exists - fixes #8253`. Recent merges
match that exactly ("accounting: fix bwlimit burst overflow - fixes #9820", "s3: treat UploadPart success
without ETag as retryable error"). The body should compare before/after behaviour — "writing more is better
than less" is in the guide verbatim. The test-isolation fix is arguably its own commit. No docs change is
required, though a note in `docs/content/` is defensible given it's a user-visible behaviour change.

### AI-tell / bounce risk — low

Small, surgical, lands on precisely the line the issue's own log points at, and the reporter bisected
1.64.2 → 1.67.0 for you. The only generated-sounding note is "POSIX rename-over-dir must fail" as the
justification — it's overstated, and ncw will notice. Ground the rationale in the bisected behaviour change
instead.

### Nits

1. `require.ErrorIs`, not `require.Equal`, for the sentinel.
2. `t.Cleanup` at capture time rather than a trailing restore, so the shared `Features()` is repaired on failure.
3. Add the empty-destination case and pin the intended behaviour.
4. Drop the POSIX phrasing from the commit message; say "must not silently merge".
5. Name the `DirMoveCaseInsensitive` / `--fix-case` path in the body and state that you ran `fs/sync`.

---

## 5. hashicorp/yamux #156 — `ErrTimeout` wraps `os.ErrDeadlineExceeded`, `Temporary() == true`

**Verdict: FIX-FIRST**

**Why:** correct intent, but the `fmt.Errorf` wrap rewrites `ErrTimeout.Error()` to
`"i/o deadline reached: i/o timeout"` — which is the one thing the previously closed attempt at this fix went
out of its way to avoid.

### Correctness

`Unwrap()` on `*NetError` plus `errors.Is(ErrTimeout, os.ErrDeadlineExceeded)` is the right mechanic, and both
deadline sites (`stream.go:160`, `stream.go:249`) return `ErrTimeout` unwrapped, so callers see it. Identity
comparisons stay safe — `err != ErrTimeout` at `session_test.go:305/1011/1069/1151` still works because
`ErrTimeout` remains a singleton pointer.

The error string is the problem. `os.ErrDeadlineExceeded.Error()` is `"i/o timeout"`, so
`fmt.Errorf("i/o deadline reached: %w", os.ErrDeadlineExceeded)` produces `"i/o deadline reached: i/o timeout"`.
yamux sits under Nomad, Consul, Vault and go-plugin; string comparisons and log assertions on that message exist
in the wild, and `session.go:227` logs `ErrTimeout.err` directly. The prior PR (below) solved this with a small
`deadlineReached` type that keeps `Error()` exactly `"i/o deadline reached"` while still unwrapping. There's no
reason to regress a string a previous attempt deliberately preserved.

Second issue nobody has flagged: `session.go:355` returns `ErrTimeout` when a `Ping` exceeds
`ConnectionWriteTimeout` — a config timeout, not a user deadline. After this change
`errors.Is(pingErr, os.ErrDeadlineExceeded)` is true for a case where nobody called `SetDeadline`. Either give
the ping path its own error or accept it deliberately and say so; don't leave it unremarked.

`Temporary() == true` is what the issue asks for and espadolini argues it well for `crypto/tls.Conn`. It is
still a real behaviour change with a specific failure mode: code doing
`if ne, ok := err.(net.Error); ok && ne.Temporary() { retry }` will now spin on an expired deadline instead of
giving up, and `Temporary` is deprecated. This wants maintainer buy-in on the issue, not just a green test.

### Tests

`TestErrTimeoutNetErrorContract` covering `errors.Is`, `Timeout()` and `Temporary()` is the right test in the
right file. Add an assertion pinning `ErrTimeout.Error()` to the exact string — that's the regression this patch
would otherwise introduce and it's the cheapest possible guard.

Extend `session_test.go` around the existing read-deadline case, which already does
`if netErr, ok := err.(net.Error); !ok || !netErr.Timeout()` at line 1028, so the contract is checked on an
error that actually came out of `Stream.Read` rather than only on the package var. The prior PR did exactly
that.

Match local style: `const_test.go` uses bare `if … { t.Fatalf("bad: %v", …) }` and `go.mod` has no requires at
all, so no testify. CI is the Makefile default — `copywriteheaders`, `golangci-lint`, `go test -v -race ./...`.

### House style

`CHANGELOG.md` has an `## Unreleased` section with `### Improvements / Changes / Fixed / Security`. A behaviour
change to an exported error needs an entry under `### Changes`; the patch doesn't touch it.

Copyright: `.copywrite.hcl` pins `copyright_year = 2014` and CI runs `make copywriteheaders` via
`hashicorp/setup-copywrite` v0.25.3. `session.go`, `stream.go`, `session_test.go` and `bench_test.go` are
already at `2014, 2026`; `const.go` and `const_test.go` are still `2014, 2025` and need the bump.

`.github/pull_request_template.md` now opens with an **LLM Usage** checkbox pointing at
`CONTRIBUTING.md#ai-usage`, added in #174 merged 2026-08-28: *"Review and understand every change… Write commit
messages and pull request descriptions yourself."* Tick it honestly. The HashiCorp CLA is required. CONTRIBUTING
also asks that behaviour changes update the relevant comments — the `ErrTimeout` comment currently explains only
the `timeout: true` choice and should explain `temporary` and the `tls.Conn` reason.

### AI-tell / bounce risk — high

[PR #172 "fix: make ErrTimeout Temporary and wrap ErrDeadlineExceeded"](https://github.com/hashicorp/yamux/pull/172)
is this change, closed 2026-08-12 with zero maintainer review. Same three-file shape (`const.go`, `const_test.go`,
`session_test.go`), same `TestErrTimeoutNetErrorContract`-style addition, same `Closes #156`. Its description
states it kept `Error()` exactly `"i/o deadline reached"` via a `deadlineReached` type deliberately, for
"log/string stability".

Re-sending a near-identical patch that is *worse* on the single axis #172 got right is the fastest route to
being closed again. And the one-line `fmt.Errorf("i/o deadline reached: %w", …)` is itself the tell: it's the
obvious generated form, and it yields a doubled message that nobody who ran the code and read the output would
ship. The repo has also just tightened up here — #174 added both the contributing guide's AI section and the
PR-template checkbox, two days before this batch.

Sequence it: comment on #156, note that #172 went unreviewed, ask jrasell whether `Temporary() == true` is
acceptable given the deprecation and the retry-loop concern, and only then open a PR that preserves the error
string and carries the CHANGELOG entry.

### Nits

1. Keep `Error()` as `"i/o deadline reached"`; use a small named type rather than `fmt.Errorf`.
2. Assert the exact `Error()` string in the test.
3. Add the `### Changes` CHANGELOG entry under `## Unreleased`.
4. Bump `const.go` and `const_test.go` to `2014, 2026`.
5. Decide and document what `session.go:355` (ping vs `ConnectionWriteTimeout`) should return.
6. Extend the `ErrTimeout` comment to explain `temporary: true`, not just `timeout: true`.
7. Extend the `Stream.Read` deadline assertions in `session_test.go`, not just `const_test.go`.

---

## Scoreboard

hcl #687 **FIX-FIRST** · woodpecker #6849 **DROP** · concourse #9685 **FIX-FIRST** · rclone #8253 **SHIP** · yamux #156 **FIX-FIRST**
