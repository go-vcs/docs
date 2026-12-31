---
title: "Gitproto"
weight: 23
---

# Gitproto {#gitproto}

[go-vcs/gitproto](https://github.com/go-vcs/gitproto) is the Git wire protocol
as a Go library, with no knowledge of any forge. v0.1.0 serves protocol v2
`ls-refs` and `fetch`; a full clone takes 0.93 to 0.96 of the time of
`git upload-pack`. [v0.2.0](https://github.com/go-vcs/gitproto/releases/tag/v0.2.0)
adds the request side of a push, the `receivepack` package.
[v0.7.0](https://github.com/go-vcs/gitproto/releases/tag/v0.7.0) adds `odb`,
a read-only on-disk object store.
[v0.11.1](https://github.com/go-vcs/gitproto/releases/tag/v0.11.1) completes and
documents repository discovery, the `repo` package (built up over earlier releases, from v0.9.0; step 3 of
[#23](https://github.com/go-vcs/gitproto/issues/23)), and reads refs natively.
[v0.11.2](https://github.com/go-vcs/gitproto/releases/tag/v0.11.2) and
[v0.11.3](https://github.com/go-vcs/gitproto/releases/tag/v0.11.3) harden the
`git` fallback: see [Refs without `git`](#repo-refs).
[v0.12.1](https://github.com/go-vcs/gitproto/releases/tag/v0.12.1) makes the
non-blocking open portable, so `odb` builds on wasip1 (CI vets wasip1, aix and
solaris), and
[v0.12.2](https://github.com/go-vcs/gitproto/releases/tag/v0.12.2) documents
what the FIFO refusals guarantee there, and
[v0.12.3](https://github.com/go-vcs/gitproto/releases/tag/v0.12.3) narrows the
wasip1 exposure by checking each path before opening it, and
[v0.12.6](https://github.com/go-vcs/gitproto/releases/tag/v0.12.6) peels tags
and checks commits through `odb` instead of `git cat-file`: see
[Refs without `git`](#repo-refs).
[v0.13.0](https://github.com/go-vcs/gitproto/releases/tag/v0.13.0) lets `odb`
return a stored pack entry without inflating it: see
[Stored entries](#odb-entries).
[v0.15.0](https://github.com/go-vcs/gitproto/releases/tag/v0.15.0) adds
`packfile.CheckReachable`, the connectivity check git runs on a push: see
[Connectivity](#connectivity).
[v0.16.0](https://github.com/go-vcs/gitproto/releases/tag/v0.16.0) makes
`GitRepo` refuse a SHA-256 repository with an error: see
[Refs without `git`](#repo-refs).
[v0.17.0](https://github.com/go-vcs/gitproto/releases/tag/v0.17.0) keeps the
bases of delta chains in memory, so `odb` reads deep chains much faster: see
[Delta base cache](#odb-delta-cache).

## receivepack {#receivepack}

`github.com/go-vcs/gitproto/receivepack` reads a push request so that a forge
can decide its policy **before one byte of the pack is read**.

```go
req, err := receivepack.Parse(pktline.NewReader(conn), receivepack.Limits{})
// req.Commands: old id, new id and ref of each command (Create, Delete)
// req.Caps, req.PushOptions, req.WantsPack
a, b, collide, err := req.FoldCollision()
```

| Function | What it does |
| --- | --- |
| `Parse` | Reads the command list and the push options and returns a plain `*Request`; the source is left on the first byte of the pack. |
| `CheckRefName` | Refuses bad ref names: git's `check-ref-format` rules, C1 controls, U+FFFD, invalid UTF-8, names a case-folding file system cannot store safely, and names longer than 65520 bytes. |
| `FoldKey` | The key under which a folding file system (APFS, NTFS) stores a name: canonical caseless match, Unicode D145, Unicode 17.0.0. Call it on names that passed `CheckRefName`; never persist a key. |
| `Request.FoldCollision` | Reports two refs of one request that would become one file. |
| `WriteReport` | Writes `report-status` and `report-status-v2`, wrapped in side-band-64k when negotiated. |
| `Advertise` | Writes the v0 ref advertisement. |

### What is refused {#refused}

Each refusal has a test: `shallow`, push certificates, a too small
`side-band`, unknown capabilities, an `object-format` other than sha1,
malformed ids, bad ref names, duplicate refs, and bounds on commands, push
options and request bytes. `MaxMemoryBytes` is finite by default (64 MiB) and
charged before each allocation. A deadline overrun is an error in `Parse` and
in `FoldCollision`, never a late answer.

`FoldCollision` refuses a `Request` that `Parse` did not make, because only
`Parse` gives it a budget and a deadline. The fold follows the Unicode tables
of the Go toolchain that built the binary, so `CheckRefName` fails closed on a
code point those tables leave unassigned.

### Checked against {#checked}

`FuzzParse` has a committed corpus, and `TestRealGitPush` runs the real
`git push` against a server built on the package.

## odb {#odb}

`github.com/go-vcs/gitproto/odb` (v0.7.0) is a read-only git object database
that implements `packfile.Store`, with no `git` binary. It is step 2 of
[go-vcs/gitproto#23](https://github.com/go-vcs/gitproto/issues/23).

```go
s, err := odb.Open("/srv/git/x.git/objects", odb.Limits{})
defer s.Close()
ty, ok, err := s.Type(ctx, id)        // header only
ty, data, err := s.Read(ctx, id, max) // an absent object wraps packfile.ErrNotFound
```

### What it reads {#odb-reads}

Loose objects and packs with a version 2 `.idx` (pack version 2 or 3), OFS and
REF deltas included. Every loose object is verified against its id, and so is
every packed object by default (SHA-1DC, `packfile.ErrCollision`);
`Limits.TrustPackIndex` turns the pack check off for a store whose packs the
server indexed itself. A pack that appears after `Open` (a `git gc`, a push) is
found by a rescan on a miss; a malformed pack is an error, never "absent".

### Delta base cache {#odb-delta-cache}

Git stores many objects as a chain of deltas over a base. Since v0.17.0, `odb`
keeps the bases it read last in memory, so reading many objects of one chain does
not start from its base each time.

| Field of `odb.Limits` | Effect |
| --- | --- |
| `DeltaCacheBytes` | Bound in bytes: 0 means 96 MiB, git's default for `core.deltaBaseCacheLimit`; a negative value is an error. The least recently used base goes first. |
| `NoDeltaCache` | Turns the cache off. |

`GitRepo` opens its own store with a bound of 16 MiB. The memory in use can be about
a quarter above the bound, because the allocator rounds sizes up.

A read that finds a base in the cache meets the same limits as a read from the
pack, and the object it returns is checked against its id unless `TrustPackIndex`
is set. It does not read the pack below that base, so damage done there since then
goes unseen until the base leaves the cache. A base also leaves once the store
notices that its pack was deleted.

One pass over the 3000 objects of a test repository, in ms, on one core of an AMD
EPYC 7702:

| Deepest chain | No cache | With the cache | With `TrustPackIndex` too | git |
| --- | --- | --- | --- | --- |
| 50 | 1380-1393 | 124-127 | 72-83 | 89-90 |
| 250 | 2698-2717 | 118-121 | 77-82 | 97-99 |

With its default checks `odb` is still slower than git here: 1.2 to 1.4 times in
this session, and up to about 1.7 times in others. The method is in
[BENCHMARK.md](https://github.com/go-vcs/gitproto/blob/main/BENCHMARK.md).

### Limits {#odb-limits}

Each bound is refused with `packfile.ErrLimit` and has a test: one object
(`MaxObjectBytes`, 64 MiB by default), the bytes inflated by one call
(`MaxInflateBytes`), the bytes materialised by applying deltas
(`MaxDeltaWork`), delta chain depth (`MaxDeltaDepth`, 4095 as in git; a cycle
is `ErrCorrupt`), the size of one idx (`MaxIdxBytes`) and of all idx files
together (`MaxIdxTotalBytes`), and the number of packs (`MaxPacks`).

### What is refused {#odb-refused}

Symlinks and FIFOs where a pack, an idx or an object file should be; SHA-256
repositories (`ErrUnsupported`); `objects/info/alternates` with entries; idx
version 1; a zlib stream longer or shorter than declared. The multi-pack-index
and the commit-graph are ignored, since they only speed up lookups.

`Open` refuses alternates, and since v0.16.8 they are checked again before an object
is declared absent: when an entry was added in between, that call fails with
`ErrUnsupported`, because the alternate may hold the object. `GitRepo` then asks
`git`.

### Stored entries {#odb-entries}

Since v0.13.0, `Store.Locate` says how an object is stored, so that a pack writer
can copy its compressed bytes instead of inflating and deflating them again:

```go
e, err := s.Locate(ctx, id) // pack, offset, kind, sizes, delta base, CRC32
if err != nil {
	return err
}
defer e.Close() // the pack stays readable until then, even after a gc
if e.Loose {
	return copyLoose(id) // yours to write: a loose object has no stored entry
}
if err := e.VerifyCRC(ctx); err != nil { // stored bytes against the CRC32 of the idx
	return err
}
_, err = io.Copy(w, e.Raw()) // the zlib stream as stored
return err
```

Check `e.Loose` first. For a loose object `Raw` is empty, so copying it writes
nothing and returns no error, and `VerifyCRC` answers `ErrNoCRC`.

`Store.Base` gives the entry a delta is based on, and
`Store.ObjectAt(ctx, packName, offset)` the object that starts at an offset of a
pack. The CRC32 finds accidental damage, not a hostile pack, whose author also
writes the idx.

This is groundwork for serving a fetch without `git`. v0.14.0 adds an internal
package that plans and writes a pack from these entries, but nothing calls it
yet: `GitRepo.WritePack` still runs `git pack-objects`.

### Follow-ups {#odb-followups}

Open and tracked: [packs above 2 GiB on 32-bit Linux](https://github.com/go-vcs/gitproto/issues/30)
(#30). Reading every object of an ordinary repository is not measured against git
yet; the figures above are for deep delta chains only.

`odb.OpenRoot(root *os.Root, lim)` opens the store on a handle
of the objects directory that the caller has already checked, so a swap of the
path after the check cannot redirect the store. It reads no config, so the
caller must have checked that the object format is sha1;
`repo.Repository.Objects` does it.

## Connectivity {#connectivity}

Before a server publishes the refs of a push, it must know that everything the
new refs reach is present. `github.com/go-vcs/gitproto/packfile` has two checks
for this, both run on the `Result` of `packfile.Index`. Neither runs by itself:
the server calls the one it wants.

```go
// refs: the values of the repository's refs before the push.
// tips: what the push wants its refs to point at.
opt, ok := packfile.ParseReachMode("auto") // git's transfer.connectivityCheck
_, err := packfile.CheckReachable(ctx, res, store, refs, tips, opt)
```

### Which check to call {#connectivity-which}

- `CheckConnectivity(ctx, res, store, tips)` checks every link of every object
  in the pack, against the pack and the store. An object found in the store is
  trusted and not walked. Use it when everything in your store is known to be
  complete.
- `CheckReachable` (v0.15.0) runs `CheckConnectivity`, then walks from the tips
  down to what `refs` reach, as git does. Use it when the store may hold objects
  that no ref reaches, for example a commit left by an interrupted push whose
  tree is missing. `CheckConnectivity` accepts a push built on such a commit;
  `CheckReachable` refuses it.

Both refuse a missing object with `ErrNotConnected` and an object of the wrong
type with `ErrCorrupt`.

### Modes {#connectivity-modes}

`CheckReachable` is a port of git 2.98's `transfer.connectivityCheck`, and
`ParseReachMode` reads the same values:

| Value | Mode | What it verifies |
|---|---|---|
| `full` | `ReachFull`, the default | every tree of every new commit |
| `incremental` | `ReachIncremental` | only what differs from the trees of the commit's parents |
| `auto`, `auto=<n>` | `ReachAuto` | incremental up to 1000 new commits (or `n`), full beyond |

When the repository has no ref yet, the check is always full.

### Limits {#connectivity-limits}

One check reads at most 4 GiB of store objects and tree entries
(`MaxWorkBytes`) and holds at most 512 MiB in memory (`MaxLiveBytes`). A tree
nested deeper than 2048 is refused. Each is an `ErrLimit`. The size of
the push does not bound this work: it also depends on the repository's history
and trees.

### Differences with git {#connectivity-differences}

The verdicts are tested against git 2.98's `receive-pack` in every mode. Four
differences are known, each held by a test:

- a tree entry with a blob mode that names a tree or a commit is always refused;
  git accepts it in some cases;
- a tree entry with a mode git does not know, naming an absent object, is
  refused; git takes it for a submodule link;
- a tag whose `object` line is in upper case is refused; git reads it;
- when existing refs give an object a type it does not have, git can refuse
  every later push; `CheckReachable` still judges the push itself.

The gitproto [README](https://github.com/go-vcs/gitproto#connectivity) gives the
exact cases.

### Speed {#connectivity-speed}

In the published benchmark, `Index` followed by the incremental check is slower
than `git receive-pack`: 65 ms against 6.3 ms for a push of one commit, and
318 ms against 156 ms for 100 commits. The connectivity check itself takes
0.19 ms and 8.8 ms.

For small pushes the difference is the wait for the disk. `Index` flushes the
pack and its index to disk (`fsync`) before it returns. Below 100 objects git
stores a push as loose objects instead, which it does not flush by default. In a
later run on a shared Linux server, pushes of 1 and 10 commits spent over 99 % of
`Index` in those flushes; the rest took about 0.3 ms and 1.1 ms, where the whole
of `git receive-pack` took 7 ms and 17 ms.

The push of 100 commits holds 400 objects, so git keeps the pack and flushes it
too. In the later run flushes were again about 99 % of `Index`, and their time
varied too much between identical runs to say which side is faster: 0.75 s to
2.2 s for `Index`, 1.6 s to 2.1 s for `git receive-pack`. With the flushes turned
off, `Index` took 7.5 ms. The issue is
[#68](https://github.com/go-vcs/gitproto/issues/68).

### Unrelated objects {#connectivity-referenced}

`packfile.CheckReferenced` looks the other way: it refuses, with
`ErrUnreferenced`, a pack that carries an object no tip reaches, so a push
cannot fill the store with unrelated data. The bases that `Index` added to
complete a thin pack are excepted.

## repo {#repo}

`github.com/go-vcs/gitproto/repo` (built up from v0.9.0; v0.11.1 completed and documented it; v0.11.2 and v0.11.3 bound its readers further) finds and opens a repository with no
`git` binary and no environment read: it never starts a process and never calls
`os.Getenv`. It is step 3 of [go-vcs/gitproto#23](https://github.com/go-vcs/gitproto/issues/23).

```go
// Quoted from repo/example_test.go, which is compiled and run by go test.
func serveFrom(ctx context.Context, dir, tenantDir string) (*gitproto.Server, error) {
	// Walk up from dir, as git does from its working directory. For a path
	// you trust to be a git directory: repo.Open("/srv/git/x.git", repo.Options{})
	r, err := repo.Discover(dir, repo.Options{Confine: tenantDir})
	if err != nil {
		var nf *repo.NotFoundError // Start, StoppedAt, Reason
		if errors.As(err, &nf) {
			return nil, fmt.Errorf("no repository above %s: %s", nf.Start, nf.Reason)
		}
		return nil, err
	}
	defer r.Close()

	gr := gitproto.NewGitRepo(r) // refs are read through r, not by path
	refs, err := gr.Refs(ctx)    // HEAD, loose and packed refs, linked worktrees too
	if err != nil {
		return nil, err
	}
	st, err := r.Objects(odb.Limits{}) // object store on the handle Open validated
	if err != nil {
		return nil, err
	}
	defer st.Close()
	fmt.Println(len(refs), "refs")
	return &gitproto.Server{Repo: gr}, nil
}
```

`Open` validates one git directory, follows one gitfile and one `commondir`
hop, and checks the repository format. `Discover` walks up from `start`, trying
at each level `.git` (directory or file) and then the directory itself as a bare
repository; every candidate goes through the code of `Open`. A `Repository`
carries `GitDir`, `CommonDir`, `WorkTree`, `ObjectsDir`, `Bare`, `Linked` and
the format. `OptionsFromEnv(os.LookupEnv)` maps the `GIT_DIR`, `GIT_WORK_TREE`,
`GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`, `GIT_CEILING_DIRECTORIES` and
`GIT_DISCOVERY_ACROSS_FILESYSTEM` variables onto `Options`.

### Options for hostile repositories {#repo-options}

- `Confine`: a directory beneath which every resolved path must lie (an
  `os.Root`); a symlink, `..`, gitfile or `commondir` that leaves it is
  `ErrConfined`. Make it the tenant's directory. `Ceilings` and
  `AcrossFilesystems` fail open, as git's do: `Confine` is the security boundary.
- `NoHops`: refuse a gitfile, a `commondir` and any symlinked path.
- `Bare`: `BareExplicit` (the zero value) is `safe.bareRepository=explicit`;
  `BareAll` accepts any bare repository a walk finds.
- Ownership (`safe.directory`): `SafeDirectories`, `TrustedUIDs`,
  `SkipOwnership`; a refusal is `ErrUnsafe`.
- `GitDir`, `WorkTree`, `CommonDir`, `ObjectsDir`: explicit overrides; with
  `GitDir` set `Discover` does not walk.

### Limits {#repo-limits}

Refused with `packfile.ErrLimit`: a small file (`HEAD`, gitfile, `commondir`)
8 KiB, a config 1 MiB, the config bytes read by all candidates of one
`Discover` (`MaxDiscoverConfigBytes`, default max(8 MiB, 2 x `MaxConfigBytes` +
64 KiB); an explicit value is used as given but never below 64 KiB, and 64 KiB
is charged per candidate opened), and the
walk depth (`MaxWalkDepth`, 4096). Probing uses `lstat` and `stat` only, so no
FIFO blocks the walk.

### Refs without `git` {#repo-refs}

`GitRepo` reads refs natively through `GitRepo.Repo` (HEAD and per-worktree refs
from `GitDir`, shared refs and `packed-refs` from `CommonDir`), so a linked
worktree is read without `git` and a ref swapped for a FIFO is refused at once.
That holds wherever the open can pass `O_NONBLOCK` (every unix). On wasip1,
Go's open cannot ask for a non-blocking open, so every open by path (a config,
a gitfile, a ref, the commondir target, the work tree, a `Confine` base) first
stats the path and refuses a FIFO without opening it. What remains on wasip1
is a host that swaps a file or directory for a FIFO between that stat and the
open: there the host's filesystem is trusted not to.
When a repository must fall back to `git` (reftable, an unparsed config), the
short processes are bounded by `GitRepo.GitTimeout` (30 s by default).
`repo.Open` and `repo.Discover` refuse what they do not support with
`repo.ErrUnsupported`: repository format above 1, an unknown extension under
format 1 (format 0 ignores it, as git does), sha256, reftable, `include` in the
repository config, a gitfile that names a gitfile. `repo.OptionsFromEnv` refuses
`GIT_ALTERNATE_OBJECT_DIRECTORIES` with the same error; `Open` and `Discover` do
not read the environment, so they do not see that variable.

Since v0.12.6, `Refs` (peeling tags) and `CommonCommits` read the object store
through `odb` when it is readable natively, so when the native read answers each
starts no `git` process (one `cat-file` each before). The store is opened once per `GitRepo` and
shared by its calls and goroutines; call `GitRepo.Close` to release it.
`GitRepo.NoNativeObjects` turns the native object reads off, and
`GitRepo.GitTimeout` bounds them as it bounds the `git` processes.

Opening the store has the same bound, counted apart. When the open takes longer,
`git` answers that call and those of the next ten minutes, then the open is tried
again (since v0.16.3). A call that finds another one opening the store waits at
most that long too, then asks `git` (since v0.16.6). Every wait also ends with the
caller's context: a caller whose own deadline is shorter than the open gets that
deadline as its error.

On a 30 000-object pack the first call allocates about 865 632 B (the index load)
and later calls about 4 792 B. `git` still answers for reftable
(`for-each-ref`, `symbolic-ref`), alternates or
anything else `odb` refuses, a tag over 1 MiB, a corrupt object, a tag chain
deeper than 64, and a tag git would refuse (one `cat-file` for the refs
concerned). The time against `git` is not measured yet
([#57](https://github.com/go-vcs/gitproto/issues/57)).

A SHA-256 repository is not supported, even with `git` present, because object
ids are 40 hex digits here. Since v0.16.0, `Refs`, `CommonCommits` and
`WritePack` refuse it with `ErrConfigRefused`; before, `CommonCommits` found
nothing in common, without an error. Every `extensions.objectFormat` entry must
be exactly `sha1`, in the common `config` and in each `config.worktree`, and
whatever `core.repositoryFormatVersion` says. That is stricter than git, which
keeps the last entry of the common `config` and ignores the key when no version
is set. The `config.worktree` files are read before the package opens the object
store or starts `git`; `Refs` may answer without either, for instance when no tag
needs peeling, and then `GitRepo` itself has checked only the common `config`.

Native ref reads are bounded, and a bound is an error, never a truncated
answer: packed-refs 256 MiB, 8 KiB per line or loose file, 64 directory levels
under `refs/`, a million (2^20) refs, loose and packed together, and a separate
budget of 2^20 for the whole loose-ref walk, spent by every entry that does not
become a ref (directory, lock file, FIFO, socket, device, symlink).

### The `git` processes {#repo-git}

Since v0.11.2 `WritePack` checks the alternates chain before it starts
`pack-objects`, as git's `parse_alternates` reads it. It refuses an
`info/alternates` that exists and is not a regular file at any level (a symlink
to a regular file is fine), one over 64 KiB, a read error, and a chain of more
than 1024 object directories. Each entry is realpath'd and unquoted like
`unquote_c_style` and cut at the first NUL; an entry that does not resolve to a
directory is skipped; entries nested deeper than 5 levels are ignored.

With `GitRepo.Repo` nil, `GitRepo` still follows a linked worktree's
`commondir` and checks the alternates chain, the way git reads `GIT_DIR`
(`get_common_dir_noenv` and `is_git_directory`): `Dir` must have a valid `HEAD`
and `objects/` and `refs/` in the common directory, or `WritePack` refuses it;
an empty, unreadable, oversized or non-regular `commondir` (a FIFO, which git
would block on) is refused; a relative `commondir` is taken against `Dir` and
resolved through symbolic links.

Before it starts any `git`, the package reads the repository's configuration
(`config` of the common directory, `config.worktree` of the git directory and
of the common directory) and refuses, with a `*ConfigError` matching
`ErrConfigRefused`, one that has `remote.<name>.vcs`, `remote.<name>.promisor`,
`remote.<name>.partialclonefilter` (git makes a promisor remote from this key
alone), `core.partialclonefilter`, or `extensions.partialclone` (section and
key case-insensitive, the subsection exact), an `extensions.objectFormat` other
than `sha1` (since v0.16.0), an `include` or `includeIf` directive (not followed),
or a file it cannot read, parse or hold under 16 MiB. From v0.12.0, repositories that use include/includeIf, a promisor
remote or a partial clone are therefore refused with `ErrConfigRefused`. This
is the layer that holds on every git: before git 2.45 a config that names a
helper through `remote.<name>.vcs` makes git start that helper as a
sub-command, and nothing in the environment prevents it.

The check reads the configuration before git does, so a repository changed
between the two reads is outside the guarantee; the window is inherent to
checking first. `GIT_NO_LAZY_FETCH` and `GIT_ALLOW_PROTOCOL`, below, remain as
defence in depth.

Every `git` the package starts also gets, as defence in depth,
`GIT_NO_LAZY_FETCH=1` (git 2.45 and later) and `GIT_ALLOW_PROTOCOL=-`. The
second covers the `<scheme>::` URL route only: git matches each allow-list
entry against a transport name, so the value is `-`, not `none` (`none::x`
would run `git-remote-none`) and not empty (`::x` selects the empty name). It
does not constrain a helper that `remote.<name>.vcs` names, which is why the
configuration check comes first.

When the deadline of `GitTimeout` or the context ends a `git` process on unix,
v0.11.3 stops the leader first and signals its process group only if the leader
is still its child, so a process id that was reaped and reused is never
signalled; if the leader is already gone, `Cancel` reports
`os.ErrProcessDone`.

## Try it {#try}

The [playground](https://go-vcs.github.io/playground/) runs `CheckRefName`,
`FoldKey`, `FoldCollision` and `Parse` in your browser, compiled to
WebAssembly: paste ref names to see which are refused and which collide, or a
push request to see its commands.
