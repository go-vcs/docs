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

## Try it {#try}

The [playground](https://go-vcs.github.io/playground/) runs `CheckRefName`,
`FoldKey`, `FoldCollision` and `Parse` in your browser, compiled to
WebAssembly: paste ref names to see which are refused and which collide, or a
push request to see its commands.
