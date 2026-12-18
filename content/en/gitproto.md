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

### Follow-ups {#odb-followups}

Open and tracked: a [delta base cache](https://github.com/go-vcs/gitproto/issues/28)
for deep chains (#28), a [limit error that keeps the pack directory unsettled](https://github.com/go-vcs/gitproto/issues/29),
so every miss lists it again (#29), and [packs above 2 GiB on 32-bit Linux](https://github.com/go-vcs/gitproto/issues/30)
(#30). The benchmark against git is not published yet, so this page states no
speed figure for `odb`.

`odb.OpenRoot(root *os.Root, lim)` opens the store on a handle
of the objects directory that the caller has already checked, so a swap of the
path after the check cannot redirect the store. It reads no config, so the
caller must have checked that the object format is sha1;
`repo.Repository.Objects` does it.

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
short processes are bounded by `GitRepo.GitTimeout` (30 s by default). Unsupported,
refused with `ErrUnsupported`: repository format above 1, an unknown extension,
sha256, reftable, `include` in the repository config, a gitfile that names a
gitfile, `GIT_ALTERNATE_OBJECT_DIRECTORIES`.

Since v0.12.6, `Refs` (peeling tags) and `CommonCommits` read the object store
through `odb` when it is readable natively, so when the native read answers each
starts no `git` process (one `cat-file` each before). The store is opened once per `GitRepo` and
shared by its calls and goroutines; call `GitRepo.Close` to release it.
`GitRepo.NoNativeObjects` turns the native object reads off, and
`GitRepo.GitTimeout` bounds them as it bounds the `git` processes. On a
30 000-object pack the first call allocates about 865 632 B (the index load)
and later calls about 4 792 B. `git` still answers for reftable
(`for-each-ref`, `symbolic-ref`), alternates, non-SHA-1 object formats or
anything else `odb` refuses, a tag over 1 MiB, a corrupt object, a tag chain
deeper than 64, and a tag git would refuse (one `cat-file` for the refs
concerned). The time against `git` is not measured yet
([#57](https://github.com/go-vcs/gitproto/issues/57)).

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
key case-insensitive, the subsection exact), an `include` or `includeIf`
directive (not followed), or a file it cannot read, parse or hold under
16 MiB. From v0.12.0, repositories that use include/includeIf, a promisor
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
