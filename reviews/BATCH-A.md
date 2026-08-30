# Batch A — pre-submission review

Author under review: Shravanth Reddy <shrvnthrdy@gmail.com>
Reviewer role: senior OSS reviewer, private pre-submission pass. Nothing here has been sent upstream.
Date: 2026-08-30

## How to read the verdicts

- **SHIP** — the code and tests are right. Only mechanical pre-push chores remain (changelog file, PR-body template, CLA). No code changes requested.
- **FIX-FIRST** — there is at least one thing a maintainer will reasonably block on: a real bug, a scope gap the linked issue explicitly names, a missing test case that covers the actual reported failure, or a hard repo requirement.
- **DROP** — the premise doesn't hold, or the cost/benefit doesn't justify the reviewer time.

Each patch already has a local FAIL-then-PASS proof, so "does the test fail before the fix" is not re-litigated below. What I checked instead: does the fix match the code as it exists on the default branch today, does the test cover the *reported* failure rather than the diff, and will the PR clear the repo's gates.

## Per-repo gates I verified against live CI (these differ more than people expect)

| Repo | Sign-off / CLA | Changelog | Test convention |
| --- | --- | --- | --- |
| cri-o/cri-o | `dco` check — `Signed-off-by` required, no CLA | ````release-note```` block in PR body (write `None` if not user-facing) | Unit tests in `package server` with plain `testing`; behaviour tests in `package server_test` with Ginkgo |
| restic/restic | none | file in `changelog/unreleased/issue-NNNN`, format per `changelog/TEMPLATE` | `internal/test` helpers (`rtest.OK`/`Equals`/`Assert`), no testify |
| hashicorp/nomad | `license/cla` + `copywrite` header check | `.changelog/<PR#>.txt` via `make cl` | `ci.Parallel(t)` as the first line, not `t.Parallel()` |
| hashicorp/consul-template | `license/cla` + `Run linters` + copywrite headers | none per PR — maintainers batch `CHANGELOG.md` at release | `TestVaultReadQuery_*`, table-driven, no `t.Parallel()` in `dependency/` |

One author-level action: the HashiCorp/IBM CLA is a single signature that covers both Nomad PRs and the consul-template PR. Sign it before opening any of the three or all three will sit red.

---

## 1. cri-o/cri-o #9675 — `ad7692c` server: clear default seccomp filter for privileged sandboxes

**Verdict: FIX-FIRST**

**Why:** the diagnosis and the three-line fix are both correct, but the issue explicitly names a second call site (`server/container_create.go`) that this commit leaves broken, so as written it ships a release note that overstates what was fixed.

### Correctness

The premise checks out against `main`. `setupSandboxSeccomp` in `server/sandbox_run_linux.go` (lines 1084-1122) reads:

```go
func (s *Server) setupSandboxSeccomp(ctx context.Context, g *generate.Generator, runtimeHandler string, privileged bool, securityContext *types.LinuxSandboxSecurityContext) (string, error) {
	seccompRef := types.SecurityProfile_Unconfined.String()
	setupSeccompForPrivCtr := (privileged && s.config.PrivilegedSeccompProfile != "")

	if !privileged || setupSeccompForPrivCtr {
		...
		seccompRef = ref
	}

	return seccompRef, nil
}
```

There is no `else`, so a privileged sandbox with `PrivilegedSeccompProfile` unset returns `Unconfined` while `g.Config.Linux.Seccomp` still holds whatever `generate.New()` injected. Adding the `else` that nils it is exactly right, and the justification in the commit message is verifiable rather than hand-waved: `internal/config/seccomp.(*Config).Setup` does set `specGenerator.Config.Linux.Seccomp = nil` when the profile field is nil or `Unconfined`, so the privileged path is genuinely the only one that skips the clear. After the fix the returned `seccompRef` and the spec agree, which matters because `seccompRef` is what gets recorded as the container's profile path.

The blocking gap: the issue body links `server/container_create.go#L1082` and says "container-create does the same. So, privileged containers also must be affected." It does — `setupSeccomp` has the identical `if !ctr.Privileged() || setupSeccompForPrivCtr` shape with no `else`. Note that `setupSeccomp` *already* contains the exact idiom the fix needs, as precedent (`server/container_create.go`, lines 1095-1099):

```go
	if s.config.Seccomp().IsDisabled() && specgen.Config.Linux != nil {
		specgen.Config.Linux.Seccomp = nil

		return seccompRef, nil
	}
```

Fix both in one PR as two commits (`server: clear default seccomp filter for privileged sandboxes` / `server: clear default seccomp filter for privileged containers`). Fixing only the sandbox leaves the reporter's actual runc failure reachable for privileged containers, and a maintainer who reads the issue will spot the asymmetry immediately.

One thing to call out deliberately rather than bury: this **reduces** confinement for privileged sandboxes. That is the correct behaviour for `Unconfined` and it is what the issue asks for, but it means clusters that were accidentally getting a default-deny filter on privileged pods lose it on upgrade. That belongs in the release note in plain words, not as "fixed a bug".

No API break. No race — this runs on the single sandbox-creation path before the spec is written.

### Tests

`t.Parallel()` is correct here: `server/container_create_linux_test.go` is `package server`, uses plain `testing`, and calls `t.Parallel()` in five tests. A new `server/sandbox_run_linux_test.go` in `package server` follows that file exactly, and the `_linux_test.go` suffix gives the GOOS constraint without a build tag. Coexisting with the Ginkgo `package server_test` files in the same directory is already the status quo.

Two gaps. First, only the clearing case is covered; nothing pins the cases that must *not* change, so a future over-broad edit that nils `Seccomp` unconditionally would still pass. Add privileged + `PrivilegedSeccompProfile` set (Seccomp must survive) and non-privileged (unchanged). Second, the precondition assertion reaches into the vendored `runtime-tools` default profile to look for `ActErrno`; that couples the test to a vendor detail that has already drifted once (the issue notes the default profile is missing `close_range` and `openat2`). `require.NotNil(g.Config.Linux.Seccomp)` proves the same thing and won't break on a vendor bump.

### House style / commit message

`server: clear default seccomp filter for privileged sandboxes` is a good cri-o subject line — right subsystem prefix, imperative, fits. `Signed-off-by` is present, which is the only identity gate (`dco`); there is no CLA on cri-o.

The PR body template is mandatory and its ````release-note```` block is not optional. This change is user-facing, so put the confinement-reduction note there. Also add `Fixes #9675` in the "Which issue(s) this PR fixes" section so the issue closes on merge.

### AI-tell / bounce risk

`TestSetupSandboxSeccompPrivilegedEmptyProfileClearsDefaultFilter` is a seven-word noun pileup; the neighbouring file's names are `TestAddOCIBindsForDev`. Rename to `TestSetupSandboxSeccompPrivileged`, table-driven over the three cases. Similarly, a comment that re-narrates what `generate.New()` does across multiple lines reads as generated; one sentence pointing at `seccomp.Setup` is enough, since that's the non-obvious part a future reader needs.

Worth knowing: cri-o merged PR #10274 (`Fix runc v1.5.1 checksums`) with an `Assisted-by: Claude Code` trailer in the commit. Disclosing tool assistance is demonstrably safe in this repo, so add the trailer rather than omitting it.

The bigger bounce risk is the one the reporter raised himself: "Do you have integration tests for privileged containers? Or framework for checking resulting OCI spec for various inputs?" The repo has `test/ctr_seccomp.bats` and a `test/checkseccomp` helper. A maintainer may well ask for a bats case that runs a privileged sandbox and asserts an `openat2`-using binary starts. Offer it in the PR body ("happy to add a bats case if you want integration coverage") rather than waiting to be asked.

### Nits

1. Fix `server/container_create.go` `setupSeccomp` in the same PR.
2. Rename the test and make it table-driven over privileged-empty / privileged-with-profile / non-privileged.
3. Precondition assert on `g.Config.Linux.Seccomp != nil`, not on `ActErrno`.
4. `setupSandboxSeccomp` has no `s.config.Seccomp().IsDisabled()` early return, unlike its container twin. It happens not to matter once the `else` lands, but note in the PR body that you checked it, so a reviewer doesn't have to.
5. If the test builds a bare `&Server{}`, add a one-line comment that the privileged-and-empty path reads only `s.config.PrivilegedSeccompProfile`. It's true today and non-obvious, and it's why the test doesn't need a store.
6. Trim the in-code comment to one sentence pointing at `seccomp.Setup`; put the reasoning in the commit body.
7. Fill the ````release-note```` block; describe the confinement change in user terms.

---

## 2. restic/restic #21790 — `1cbdd80` fix(backup): do not follow dir-symlinks in include Glob

**Verdict: FIX-FIRST**

**Why:** the root-cause analysis is exactly right and the approach is the right one, but the mandatory changelog file is missing, the one test is named for the opposite of what it asserts, and forked stdlib code needs attribution before it can be merged.

### Correctness

The diagnosis is correct and I verified the mechanism rather than taking it on faith. `collectTargets` calls `filepath.Glob(line)` per `--files-from` line (`cmd/restic/cmd_backup.go`, lines 424-428):

```go
			var expanded []string
			expanded, err := filepath.Glob(line)
			if err != nil {
				return nil, fmt.Errorf("pattern: %s: %w", line, err)
			}
```

and stdlib's inner `glob` gates descent on `os.Stat`, not `os.Lstat` (Go `src/path/filepath/match.go`, lines 320-328):

```go
func glob(dir, pattern string, matches []string) (m []string, e error) {
	m = matches
	fi, err := os.Stat(dir)
	if err != nil {
		return // ignore I/O error
	}
	if !fi.IsDir() {
		return // ignore I/O error
	}
```

So a wildcard-matched `dosdevices/z:` symlink pointing at `/` is stat-followed, reported as a directory, and read. With the reporter's eleven `*/`-deepening patterns that walks the whole filesystem including `/proc`, which is the memory curve he described. Switching the descent gate to `Lstat` when the component came from a wildcard is the minimal correct fix, and keeping literal prefixes followed is the right call — `filepath.Glob`'s own non-meta fast path already uses `Lstat` only as an existence check, so a fully literal path has always been followed.

Keeping the `pathSeparatorsLimit = 10000` cap is correct and I'd defend it against a reviewer who calls it cargo-culted: it is `globWithLimit`'s own guard, and a fork that drops it reintroduces CVE-2022-30632. Do keep stdlib's wording (`// This limit is used prevent stack exhaustion issues. See CVE-2022-30632.`) verbatim so its provenance is obvious.

One real correctness gap. `followDir` has to be decided per *component*, not per recursion level. In stdlib the recursion is `globWithLimit(dir, depth+1)` and then `glob(d, file, matches)` for each match `d`, so the question "may I follow `d`?" is answered by whether the pattern component that *produced* `d` had a metacharacter. If the flag is threaded as a single `false` through every recursive level, then a **literal** component sitting after a wildcard stops being followed, which contradicts the commit's own stated contract that literal symlink prefixes still expand. Concretely, `prefix/dosdevices/*/mylink/*.cfg` where `mylink` is a real symlinked directory: today it matches, and under a level-wide `followDir=false` it silently stops. Compute `followDir` as `!hasMeta(component)` at each level and add that case to the test.

Second, the Windows path. Stdlib's `cleanGlobPathWindows` leans on `filepathlite.VolumeNameLen`, which is `internal/` and not importable. If the "Windows volume helpers included" are a hand-rolled volume-name parser, that is where the subtle bugs will be (UNC paths `\\server\share`, `\\?\C:\`, drive-relative `C:foo`). restic runs a `Windows Go 1.26.x` job on every PR, so a wrong parser fails visibly — but the safer framing for review is to state in the PR body exactly which stdlib revision you forked and what you changed, so a maintainer can diff it instead of re-deriving it.

Behaviour change to surface: patterns that previously expanded through symlinked directories will now print `pattern %q does not match any files, skipping`. Some people are relying on that expansion. That's a changelog-worthy, arguably documentation-worthy change, not a silent bugfix.

### Tests

`TestCollectTargetsGlobFollowsSymlink` asserts that the glob does **not** follow symlinks. The name says the opposite of the assertion. This is the single most likely thing to make a reviewer distrust the rest of the patch. `TestCollectTargetsGlobDoesNotFollowDirSymlink`.

`TestCollectTargets` already exists in `cmd/restic/cmd_backup_test.go` and establishes the fixture shape — `rtest.TempDir(t)`, a `BackupOptions{FilesFrom: ...}`, `collectTargets(opts, args, t.Logf, nil)`, then `rtest.Equals`. Put the new test beside it and reuse that shape; do not introduce testify.

The bigger issue is placement. A ~150-line fork of stdlib `Glob` in `cmd/restic/glob.go` is tested only indirectly through `collectTargets`, so the fork's own edge cases (bad patterns must still return `filepath.ErrBadPattern`, backslash escaping on non-Windows, `**`-ish deep patterns, the 10000 cap, trailing separators) go uncovered. Move it to `internal/fs/glob.go` with a direct `internal/fs/glob_test.go` that table-tests those against `filepath.Glob` for the no-symlink cases — that's also where restic keeps filesystem helpers, so it answers "why is this in cmd/" before it's asked.

Missing cases: the literal-component-after-wildcard case above; a bad pattern (`[`) still erroring identically to stdlib; and an assertion that the decoy tree under `/z:` was never *read*, not merely that it isn't in the results — otherwise a fix that walks the whole filesystem and then filters the output would pass.

### House style / commit message

`fix(backup): ...` is not restic's convention. Recent merges: `docs: fix contradiction about which files are encrypted`, `CI: add size labels to PRs`, `documentation: Fix incorrect snapshot ID`. Use `backup: do not follow directory symlinks when expanding --files-from patterns`. CONTRIBUTING also asks for a terse first line plus a body explaining the why, and links Chris Beams' post — the body is where the Wine/`dosdevices` mechanism goes.

Hard requirement, currently missing: CONTRIBUTING item 7 requires a file at `changelog/unreleased/issue-21790` using `changelog/TEMPLATE`. Format from a live example:

```
Bugfix: Do not follow directory symlinks when expanding `--files-from` patterns

<what the user saw, in user language>

<what changed>

https://github.com/restic/restic/issues/21790
https://github.com/restic/restic/pull/NNNNN
```

Also: no CLA and no DCO on restic, but `gofmt`, `golangci-lint`, a `Linux (race)` job, a `Windows` job, and a `Check for spelling errors` job all gate. Run codespell locally; a fork of stdlib carries stdlib's comments and those are clean, but new prose isn't.

### AI-tell / bounce risk

The inverted test name is tell number one. Tell number two is a bare `CVE-2022-30632` in a comment with no statement of where the code came from — the number is right, but citing a CVE while omitting "adapted from Go's `path/filepath.Glob`" is backwards priority. Add a provenance header naming the Go version and noting the Go BSD-3 licence, since restic is BSD-2; copying stdlib without attribution is a licensing question, not a style question, and it will stall the PR.

Real bounce risk: MichaelEischer is triaging roughly 25 PRs a month (he added a size-label job for exactly this reason) and will ask "can we avoid forking Glob?" Have the answer ready in the PR body: the descent happens inside stdlib `glob`, there is no hook, and the alternatives (capping match counts, or pruning after expansion) don't prevent the walk that causes the OOM. Say that up front and the fork stops being the discussion.

### Nits

1. Rename to `TestCollectTargetsGlobDoesNotFollowDirSymlink`.
2. Add `changelog/unreleased/issue-21790` in `changelog/TEMPLATE` format.
3. Add a provenance/licence header naming the forked stdlib revision.
4. Compute `followDir` per component (`!hasMeta(component)`), and test the literal-symlink-after-wildcard case.
5. Move to `internal/fs/glob.go` + `internal/fs/glob_test.go`; keep the `collectTargets` test as the integration proof.
6. Retitle the commit `backup: ...`, drop the conventional-commit prefix.
7. Assert the decoy tree is never read, not just absent from results.
8. State in the PR body that this can make previously-matching patterns warn "does not match any files".

---

## 3. hashicorp/nomad #28150 — `d4eb080` artifact: serialize merge for overlapping destinations

**Scope note: this section is about #28150 only. It does not depend on, reference, or share code with #25289 in section 4. Different subsystem, different files, separate PR.**

**Verdict: FIX-FIRST** — the closest of the five to DROP, and the one I'd hold longest.

**Why:** the race is real and reachable, but the patch as described contains a likely hard error (`os.Root.RemoveAll("")` is not a no-op), a global mutex that a Nomad reviewer will push back on, and a lock-wrapper shape that risks self-deadlock — and it does not explain the symptom the issue actually reports.

### Correctness

The premise holds, and better than the commit message claims. Artifacts within a *single* task are downloaded concurrently (`client/allocrunner/taskrunner/artifact_hook.go`, lines 96-112):

```go
	// maxConcurrency denotes the number of workers that will download artifacts in parallel
	maxConcurrency := 3
	...
		for range maxConcurrency {
			wg.Add(1)
			go h.doWork(req, resp, jobsChannel, errorChannel, &wg, responseStateMutex)
		}
```

And the reporter's job has exactly the overlapping shape: task `app` has one artifact to `local/` and another to `local/app/etc`. In `runCmd`, the destructive step is (`client/allocrunner/taskrunner/getter/util.go`, lines 301-314):

```go
	pathToRemove := atFinalDest
	if atTestRecreateDir != "" {
		...
	}

	if err := at.RemoveAll(pathToRemove); err != nil {
		return err
	}
```

so the `local/` artifact can `RemoveAll("local")` and take the sibling artifact's already-merged `local/app/etc` with it. The `atTestRecreateDir` sentinel doesn't save you, because that probe file lives in the *temporary* tree, not the final destination, so it only tells you whether go-getter recreated the temp dir. The bug is genuine and the "don't wipe a destination another artifact already populated" instinct is the right one.

Now the problems.

**`pathToRemove = ""` is not a skip.** `at` is an `*os.Root`, and every `os.Root` operation routes through `splitPathInRoot` (Go `src/os/root.go`, lines 301-304):

```go
func splitPathInRoot(s string, prefix, suffix []string) (_ []string, endsInSlash bool, err error) {
	if len(s) == 0 {
		return nil, false, errors.New("empty path")
	}
```

`rootRemoveAll` strips trailing separators, rejects `.`, then calls `doInRoot`, which splits. An empty name is not `IsNotExist`, so it comes back as `&PathError{Op: "RemoveAll", Path: ""}`. `runCmd` returns that error, `Get` fails, the artifact hook wraps it as a *recoverable* error, and the task restarts — turning a silently-wiped-file bug into a download failure loop on exactly the overlapping-destination case the patch is meant to fix. Guard the call (`if pathToRemove != "" { ... }`) or use a `skipRemove bool`; the sentinel-empty-string idiom does not work against `os.Root`. This one needs a test that asserts the *second* overlapping artifact still succeeds, which the described tests may not do if they only assert leftover files survive.

**Self-deadlock shape.** `sync.Mutex` is not reentrant. If `runCmd` holds `destMergeMu` across the move/merge and `mergeDirectories` also locks it, the first call deadlocks. The described "recursive dir merge uses `mergeDirectoriesLocked`" fixes the recursion but not the `runCmd` → `mergeDirectories` edge. `mergeDirectories` has exactly two callers on `main` (`runCmd` and itself); if `runCmd` moves to `mergeDirectoriesLocked`, the self-locking wrapper has no production callers left and exists only for the tests. Pick one: either the lock lives entirely in `mergeDirectories`/`mergeIntoExisting` and `runCmd` never takes it, or `runCmd` owns it and there is no public wrapper. A test-only lock wrapper is the shape a reviewer will ask you to delete.

**Global mutex is the wrong granularity.** `destMergeMu` is package-level, and the merge runs in the client process (only the *download* is subprocessed). One client runs many allocs; this serializes every artifact merge on the node, so a large slow tree in one alloc head-of-line-blocks unrelated allocs' merges. The contention that actually matters is per-alloc-directory, since `at` is rooted at `env.AllocDir` and destinations can only overlap within one alloc dir. Key the lock on the alloc dir (a `sync.Map` of mutexes, or reuse an existing per-alloc lock) and say why in the commit body. Also keep `chownDestination` — a `filepath.Walk` over the whole tree — *outside* the critical section.

**Rename-failure-means-exists conflates two things.** "Rename failure merges into existing" is the right instinct on Windows, where `renameat` over an existing path is the `Access is denied` from #27398. But a blanket "any rename error → merge into existing" swallows genuine I/O errors, permission problems, and cross-device failures, and converts them into a silent partial merge. Test the specific condition (`errors.Is(err, fs.ErrExist)`, plus the Windows `ERROR_ACCESS_DENIED`/`ERROR_ALREADY_EXISTS` cases) and return anything else.

**The issue linkage is the thing I'd argue about most.** #28150's reported symptom is that the `Downloading Artifacts` event is missing entirely and the task starts with no files. But `TaskDownloadingArtifacts` is emitted unconditionally whenever the task has artifacts (`client/allocrunner/taskrunner/artifact_hook.go`, lines 89-94):

```go
	// Initialize hook state to store download progress
	resp.State = make(map[string]string, len(req.Task.Artifacts))
	...
	h.eventEmitter.EmitEvent(structs.NewTaskEvent(structs.TaskDownloadingArtifacts))
```

For that event to be absent the hook has to not run at all, which points at prestart-done/`PreviousState` bookkeeping (the `req.PreviousState[aid] != ""` skip that the reporter himself fingers as the #27398 regression), not at merge ordering. This patch plausibly explains the *missing files* half and not the *missing event* half. Do not open it as `Fixes #28150`. Open it as its own bug report — "concurrent artifact downloads with overlapping destinations can wipe each other's files" — with a reproducing job, reference #28150 as related, and let the maintainer decide whether they're the same root cause. Claiming a fix for a symptom the diff can't produce is the fastest way to lose reviewer trust, and it also risks the issue being closed while the reporter's actual bug survives.

### Tests

`ci.Parallel(t)` is Nomad's convention and must be the first line where the test can be parallel; `t.Parallel()` is not used. Note `getter/sandbox_test.go` tests deliberately omit it (they spawn the real binary via `subproc.Self()`), so match the neighbours per file rather than applying one rule.

Naming: `TestTaskRunner_ArtifactHook_OverlappingDestLeftover` fits (`..._ConcurrentDownloadSuccess`, `..._PartialDone` already exist). `TestSandbox_Get_overlappingDestLeftover` fits (`TestSandbox_Get_inspection`, `TestSandbox_Get_chown`). `TestUtil_mergeDirectories_leftoverOverlap` fits (`TestUtil_isPathWithin`). **`TestSandboxNoIsolation` does not** — no underscore, no `_Get_` segment; make it `TestSandbox_Get_noIsolation`. And say in the PR what it's for; a test whose name doesn't describe a behaviour under change reads like padding.

Runtime and flake budget: 8 concurrent iterations in a sandbox test that shells out to the Nomad binary, plus 50 iterations in the merge test, on a repo whose CI is already sharded into `tests-groups` matrices. The `TestUtil_mergeDirectories_concurrentOverlap` loop is cheap and worth keeping — Nomad's CI has a race-detector configuration and that's where a merge race should be caught. The 8-iteration sandbox loop is expensive; drop it to a single deterministic ordering, or keep the loop and mark it appropriately, but justify it in the PR body.

Missing case, and it's the important one: assert that with two overlapping artifacts, **both** end up complete — leftover files preserved *and* the second artifact's own files present. As described, the tests check leftover survival, which the `RemoveAll("")` error path would also satisfy on a superficial reading while failing the download.

Windows: the reported bug is Windows-only, `mergeDirectories` has a `runtime.GOOS == "windows"` branch, and the rename-failure path is Windows-specific. Nomad runs `compile (windows-2022)` but the test matrix shown is Linux. State plainly in the PR body which assertions you could not run on Windows.

### House style / commit message

`artifact: serialize merge for overlapping destinations` matches Nomad's `<subsystem>: <description>` convention (`scheduler: fix failedTGAllocs handling...`, `api: Remove pointerOf...`). Good subject; it does need a body explaining the interleaving, since "serialize" alone doesn't tell a reviewer what raced.

Missing hard requirements: `.changelog/<PR#>.txt` via `make cl`, phrased Nomad-style — ````release-note:bug```` then `client: Fixed a bug where concurrent artifact downloads into overlapping destinations could delete each other's files`. The PR body's Contributor Checklist (Changelog / Testing / Documentation) has to be filled in, not deleted. New files need the copywrite header (`// Copyright IBM Corp. 2015, 2026` + `// SPDX-License-Identifier: BUSL-1.1`) or the `copywrite` check fails. `license/cla` needs the CLA signed. If this should land in a patch release, add the `backport/*` label so the `hc-github-team-nomad-core` automation opens the backport.

### AI-tell / bounce risk

Three tells. The `mergeDirectories`/`mergeDirectoriesLocked` pair where the wrapper exists only for tests. The iteration counts (8, 50) presented as evidence of rigour without a stated flake or timing budget. And five new tests including one (`TestSandboxNoIsolation`) whose name doesn't name a behaviour under change — breadth standing in for the one assertion that matters (both artifacts intact).

The biggest bounce risk is not style, it's the framing. A patch that says "fixes #28150" but cannot produce #28150's headline symptom invites a maintainer to close it as a misdiagnosis and lose the real bug with it. Split the framing: file the overlapping-destination race as its own issue with a repro, link #28150 as related, and let the maintainer merge the concurrency fix on its own merits.

### Nits

1. Guard the `RemoveAll`; `at.RemoveAll("")` returns `&PathError{Op:"RemoveAll", Path:""}`, it does not skip.
2. Put the lock in exactly one layer — no test-only self-locking wrapper.
3. Key the mutex on the alloc dir, not the package; keep `chownDestination` out of the critical section.
4. Match a specific rename error (`fs.ErrExist` + the Windows codes), don't treat all rename failures as "exists".
5. Rename `TestSandboxNoIsolation` → `TestSandbox_Get_noIsolation`, or drop it.
6. Add the assertion that both overlapping artifacts end up complete.
7. Add `.changelog/<PR#>.txt` and the copywrite headers; fill the Contributor Checklist.
8. Drive-by while you're in this function: in `mergeDirectories` the Windows branch's `dirFile, err := at.Open(srcDir)` shadows the outer `err`, so the `if err != nil` after the `if/else` is dead on Windows. Harmless today (both inner errors are checked) but worth a separate one-line commit.

---

## 4. hashicorp/nomad #25289 — `d9c2ae4` client: honor shutdown_delay on task restart

**Scope note: unrelated to #28150 in section 3. Different subsystem (`taskrunner` lifecycle vs `getter`), different files, separate PR. Do not co-submit.**

**Verdict: SHIP**

**Why:** the fix lands in the right place with the right ordering, and the test mirrors the existing stop-path test that the maintainers already trust — only mechanical pre-push items are missing.

### Correctness

The bug is exactly as described. `restartImpl` runs the pre-kill hooks and then kills immediately, with nothing between them (`client/allocrunner/taskrunner/lifecycle.go`, lines 108-122):

```go
	// Run the pre-kill hooks prior to restarting the task
	tr.preKill()

	// Grab a handle to the wait channel that will timeout with context cancelation
	// _before_ killing the task.
	waitCh, err := handle.WaitCh(ctx)
	if err != nil {
		return err
	}

	// Kill the task using an exponential backoff in-case of failures.
	if _, err := tr.killTask(handle, waitCh); err != nil {
```

whereas `handleKill` (task_runner.go:1044) does the delay right after prekill, with `ShouldIgnoreShutdownDelay` → `TaskSkippingShutdownDelay`, else `TaskWaitingShuttingDownDelay` and a select over `tr.shutdownDelayCtx.Done()` and the timer. Inserting the same block between `preKill()` and `killTask` is the correct placement, and the ordering matches the documented service lifecycle the reporter quotes: deregister (prekill), wait, then signal. Both event constants exist. The `waitCh` / `shutdownDelayCtx` / `time.After` / `ctx.Done()` select is right, and including `ctx.Done()` is important — `Restart` is called with a caller context and must stay cancellable through the new wait.

Two things to think about rather than change:

`ShouldIgnoreShutdownDelay` reads `tr.alloc.DesiredTransition`, which is set by alloc *stop* with `-no-shutdown-delay`. A restart has no desired transition of its own, so a stale flag from an earlier stop request could skip the delay on a subsequent restart. Mirroring `handleKill` is the defensible choice and I would not block on it, but say in the PR body that you considered it, because it's the first question a reviewer familiar with this code will ask.

`Restart` becomes slower by up to `shutdown_delay`, and its callers include the HTTP alloc-restart endpoint and the template manager's re-render restart. That's the intended behaviour — the reporter explicitly wants the template-rerender restart to wait — but confirm no caller has a timeout shorter than a plausible `shutdown_delay`, and mention the CLI/API latency change in the PR body. It's the kind of thing that shows up as "`nomad alloc restart` hangs" a release later.

No race: the added code runs on the same goroutine, between two existing sequential steps. No API break.

### Tests

Placement is right, and this is the detail most people get wrong: `TestTaskRunner_ShutdownDelay` and `TestTaskRunner_NoShutdownDelay` both live in `task_runner_linux_test.go` (which carries `//go:build linux`), alongside `TestTaskRunner_RestartTask`. Putting `TestTaskRunner_Restart_ShutdownDelay` there genuinely mirrors the stop-path test rather than inventing a home for it. `mock_driver` + `1000 * testutil.TestMultiplier() * time.Millisecond` matches the existing test's shape, including its "no shutdown escape hatch for this delay, so don't set it too high" reasoning.

The one substantive gap: asserting `killDur >= delay` is a weaker claim than the bug. The existing stop-path test does something better — it watches `mockConsul.GetOps()` and fails with `t.Fatal("killed while service still registered")` if the kill lands before deregistration. That's the property the reporter actually cares about (traffic must stop arriving before the task dies); a bare duration check would also pass if a sleep were added anywhere on the path. Mirror the Consul ops loop. Asserting the `TaskWaitingShuttingDownDelay` event is good and worth keeping.

Also add `TestTaskRunner_Restart_NoShutdownDelay` next to the existing `TestTaskRunner_NoShutdownDelay`, covering the `ShouldIgnoreShutdownDelay` branch and `TaskSkippingShutdownDelay`. Half the new code is that branch and nothing exercises it.

`ci.Parallel(t)` as the first line, matching every neighbour.

### House style / commit message

`client: honor shutdown_delay on task restart` is a fine Nomad subject line. `taskrunner:` would be marginally more precise, but `client:` is used in this repo and reads correctly in a changelog. Body should link #25289 and note that the delay now applies to template-triggered restarts, since that's the user-visible consequence.

Missing mechanical items: `.changelog/<PR#>.txt` via `make cl` — ````release-note:bug```` then `client: Fixed a bug where task restarts did not honor shutdown_delay`. Fill the Contributor Checklist; its Documentation item matters here because the `shutdown_delay` docs describe the stop path only and now need a restart sentence — Nomad docs moved to the `web-unified-docs` repo, so that's a second small PR to reference. Sign the CLA. Consider a `backport/*` label.

### AI-tell / bounce risk

Low. The main thing a reviewer will see is that the delay block is a near-verbatim copy of `handleKill`'s, and the natural request is to extract a helper (`func (tr *TaskRunner) waitForShutdownDelay(ctx context.Context) `) used by both paths. Doing that pre-emptively is cheap and removes the objection; it also guarantees the two paths can't drift.

Second, smaller: this issue has been open since March 2025 with four linked prior issues (#10920, #5980, #10578, #7251/#7663). Read #7663 before submitting — if a maintainer already rejected an approach there, addressing that in the PR body is what gets this looked at instead of queued.

### Nits

1. Extract the shared delay helper and call it from both `handleKill` and `restartImpl`.
2. Mirror the stop-path test's Consul ops assertion — dereg must precede kill — not just `killDur >= delay`.
3. Add `TestTaskRunner_Restart_NoShutdownDelay` for the `ShouldIgnoreShutdownDelay` branch.
4. Add `.changelog/<PR#>.txt`; fill the Contributor Checklist.
5. Note the `ShouldIgnoreShutdownDelay`-on-restart semantics in the PR body.
6. Note the `nomad alloc restart` latency change, and confirm no caller's timeout is shorter than `shutdown_delay`.
7. Reference #7663 and the other linked issues so a maintainer doesn't have to re-derive the history.

---

## 5. hashicorp/consul-template #2149 — `5aa95c0` fix(vault_read): don't cache isKVv2 fallback on probe error

**Verdict: FIX-FIRST**

**Why:** the three-line fix is right and matches one of the four remedies the issue proposes, but the test proves the cache isn't written rather than proving recovery — which is the actual bug — and unbounded re-probing needs a word about the permanently-failing case.

### Correctness

The latch is exactly where described (`dependency/vault_read.go`, lines 148-162):

```go
	// Check whether this secret refers to a KV v2 entry if we haven't yet.
	if d.isKVv2 == nil {
		mountPath, isKVv2, err := isKVv2(vaultClient, d.rawPath)
		if err != nil {
			log.Printf("[WARN] %s: failed to check if %s is KVv2, "+
				"assume not: %s", d, d.rawPath, err)
			isKVv2 = false
			d.secretPath = d.rawPath
		} else if isKVv2 {
			d.secretPath = shimKVv2Path(d.rawPath, mountPath, clients.Vault().Namespace())
		} else {
			d.secretPath = d.rawPath
		}
		d.isKVv2 = &isKVv2
	}
```

`d.isKVv2 = &isKVv2` sits outside the branches, so the error path writes `false` and the `d.isKVv2 == nil` gate never reopens — KV v1 for the life of the dependency, which is the reporter's "until process restart". Leaving `d.isKVv2` nil on error and only assigning on a successful probe is correct and is precisely the issue's second suggested behaviour ("keep KV version as unknown until detection succeeds"). Say that in the PR body; aligning with an option the reporter already named shortens the discussion.

Keeping `d.secretPath = d.rawPath` on the error path is defensible so the in-flight read has a path, though that read will almost always fail too (the probe failed for a reason). Returning the probe error directly would give a clearer message than a downstream 403 at a path you know might be wrong. Reviewer's call; mention that you considered it.

The one thing that needs an answer before this merges: with `d.isKVv2` left nil, the probe re-runs on **every** `readSecret` until it succeeds. That's correct for a transient outage and it's the whole point. But `isKVv2` probes `sys/internal/ui/mounts/<path>`, and a token whose policy doesn't grant that gets a *permanent* error. Today that's one WARN and one wasted call per dependency, ever. After this change it's one WARN and one wasted call per render, forever, per dependency — for consul-template embedded in Nomad with many templates, that's real log volume and real Vault load, and it's the kind of regression that gets a revert rather than a follow-up. Options, cheapest first: rate-limit the WARN; or treat a 403/permission-denied as a definitive "not v2" (cache it) while leaving connectivity errors uncached; or bound the re-probe with a backoff. I'd take the second — it distinguishes "can't reach Vault" from "am not allowed to ask", which is the distinction the bug is actually about. Whatever you pick, address it in the PR body or a reviewer will find it.

Not a new race, but worth knowing: `d.isKVv2` and `d.secretPath` are written without a lock. `CanShare()` returns `false` so there's one watcher per dependency and this was already true pre-patch. The patch does increase how often those fields are written. No change requested; don't claim a race fix.

No API break — `VaultReadQuery` fields are unexported and `readSecret` is internal.

### Tests

The test as described asserts `d.isKVv2` stays nil and `secretPath` falls back to `rawPath`. That tests the diff. It does not test the bug. The reported failure is that consul-template *never recovers*: after connectivity returns it keeps reading `/v1/secret/foo/bar` instead of `/v1/secret/data/foo/bar`. The test must prove recovery, and that's straightforward with `httptest`: fail `GET /v1/sys/internal/ui/mounts/secret/foo/bar` on the first call, succeed with a KV v2 mount response on the second, then assert `d.secretPath` becomes `secret/data/foo/bar` and `*d.isKVv2 == true`. Without that assertion the patch could regress to the latched behaviour and the test would still pass.

Asserting on the unexported `d.isKVv2` is white-box; the observable property is `d.secretPath`, and `TestShimKVv2Path` already establishes what the v2 path should look like. Assert `secretPath` primarily and treat `isKVv2` as a secondary check.

`http://127.0.0.1:1` with `MaxRetries=0` will normally give an immediate ECONNREFUSED, but on a CI runner where that port is filtered rather than refused you inherit the Vault client's default timeout and the test hangs until the package timeout. Set an explicit short `Timeout` on the `api.Config`, or use an `httptest` server you close — which you need anyway for the recovery case.

Naming: the file's convention is `TestVaultReadQuery_Fetch_KVv1`, `TestVaultReadQuery_Fetch_KVv2`, `TestVaultReadQuery_String`, `TestShimKVv2Path`. `TestVaultReadQuery_isKVv2_NotCachedOnProbeError` puts an unexported identifier in the middle of a test name, which nothing else in that file does. `TestVaultReadQuery_Fetch_KVv2ProbeErrorNotCached` reads like its neighbours. Prefer driving through `Fetch` if you can, since every other test in the file does; if `readSecret` is genuinely necessary to isolate the probe, note why in a comment. No `t.Parallel()` — that file doesn't use it.

Add: a permanent-403 probe case, once you've decided what should happen there.

### House style / commit message

`fix(vault_read): ...` isn't the convention for this package. Recent merges into `dependency/`: `dependency: fix runaway credential creation on renewal failure` (#2166), `template: preserve existing file when writeToFile receives empty content` (#2167). One CI-only PR used `fix(ci):`, but the package-prefix form is what code changes use. Retitle: `dependency: don't cache isKVv2 fallback when the mount probe fails`.

Changelog: do **not** add one. #2166 and #2167 — both bugfixes in this package — touched no `CHANGELOG.md`; maintainers batch it at release time (#2157 is that release-prep PR). Adding an entry creates a conflict. Do follow #2166's lead and put `Fixes #2149` in the body.

Gates: `license/cla` (same signature as the Nomad PRs), `Run linters`, and `Run test cases (with consul)` / `(with consul-enterprise)`. The PR template carries a PCI review checklist — fill it, don't delete it; #2166 and #2168 both kept it. Copywrite headers are `// Copyright IBM Corp. 2014, 2025` + `// SPDX-License-Identifier: MPL-2.0`; the existing `vault_read.go` and `vault_read_test.go` already have them, so don't hand-edit years — let the tool do it.

### AI-tell / bounce risk

The conventional-commit prefix on a repo that doesn't use it for code changes is the visible tell. The subtler one is the test asserting on the internal `d.isKVv2 == nil` — a test written against the diff rather than against the reported failure, which is why it misses recovery. Fixing that one gap does more for this PR's credibility than everything else on the list.

Bounce risk is otherwise low: the diff is tiny, the issue is well-described by a real user hitting it through Nomad, and the reporter enumerated acceptable fixes. The likeliest maintainer question is the permanently-failing-probe case above. The second likeliest is "should there be an explicit `kv_version` config option?" — the issue's fourth suggestion. Answer it in the body: this fix is orthogonal and doesn't preclude that option later.

### Nits

1. Add the recovery assertion: probe fails, then succeeds, `secretPath` becomes the `/data/` path.
2. Rename to `TestVaultReadQuery_Fetch_KVv2ProbeErrorNotCached`.
3. Retitle the commit `dependency: don't cache isKVv2 fallback when the mount probe fails`.
4. Decide and state what happens on a permanent 403 probe error; rate-limit the WARN at minimum.
5. Use `httptest` with an explicit short client timeout instead of `127.0.0.1:1`.
6. Assert on `secretPath` as the primary observable; keep `isKVv2` secondary.
7. Add `Fixes #2149`, fill the PCI checklist, add no `CHANGELOG.md` entry.

---

## Scoreboard

**1. cri-o #9675 FIX-FIRST · 2. restic #21790 FIX-FIRST · 3. nomad #28150 FIX-FIRST (nearest to DROP) · 4. nomad #25289 SHIP · 5. consul-template #2149 FIX-FIRST**
