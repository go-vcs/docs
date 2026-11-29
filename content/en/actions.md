---
title: "Actions"
weight: 24
---

# Actions {#actions}

[go-vcs/actions](https://github.com/go-vcs/actions) is the GitHub Actions
workflow engine, reusable without the forge. It is **not tagged yet**. Two
packages are merged; the rest is coming.

| Part | State |
| --- | --- |
| `expr`, the expression evaluator | available ([#3](https://github.com/go-vcs/actions/pull/3), [#7](https://github.com/go-vcs/actions/pull/7)) |
| `workflow`, the YAML parser | available ([#4](https://github.com/go-vcs/actions/pull/4)) |
| the planner (matrix, `needs`) | coming: under review ([#5](https://github.com/go-vcs/actions/pull/5)) |
| conformance suite | coming: under review ([#6](https://github.com/go-vcs/actions/pull/6)) |
| gitea-runner protocol server | not started |

## expr {#expr}

`github.com/go-vcs/actions/expr` lexes, parses and evaluates the `${{ }}`
language. Contexts are passed in as JSON-shaped values; `hashFiles` and the
status functions are interfaces the caller implements.

```go
v, err := expr.Evaluate("contains(github.event.labels.*.name, 'bug') && matrix.os == 'linux'",
	&expr.Env{Contexts: map[string]any{"github": ev, "matrix": m}})
```

Every input has a bound, each proved by a test:

- **One work budget per template**, counted in bytes (16M units): every node
  visited and every byte hashed, compared, sorted or copied is charged, so a
  loop that allocates nothing is bounded too. A wall-clock deadline (2 s) stands
  behind it.
- **Per-tenant caps on `hashFiles`**: a call that outlives the deadline is
  abandoned; once a tenant has 16 abandoned calls running, its `hashFiles` is
  refused until some return, with at most 64 calls in flight per tenant and
  256 in flight process-wide.
- Expression length 21000 bytes, AST depth 100, results 1 MiB, `fromJSON`
  input 64 KiB, templates 256 KiB and 256 expressions.
- Errors name positions and tokens, never evaluated values, so a secret flowing
  through an expression cannot reach an error message.

The semantics follow the GitHub documentation; case folding is ASCII only
(GitHub folds Unicode), which is a known difference.

## workflow {#workflow}

`github.com/go-vcs/actions/workflow` turns a workflow file into typed Go
values: jobs, steps, matrix, events with their filters, containers, services
and reusable-workflow calls. Every `${{ }}` is syntax-checked at parse time, and
a malformed one is refused with a line number before any run starts.

The parser is strict: unknown and duplicate keys, a second YAML document, a
step with both or neither of `uses` and `run`, an unknown or self `needs`, and
`branches` with `branches-ignore` are errors. Anchors, aliases and `<<` are
supported, under bounds: 256 KiB of input, YAML depth 64, 100000 nodes counted
after alias expansion (a billion-laughs document is refused), 256 jobs, 1000
steps per job. A container's password is redacted in every dump.

Both packages are fuzzed, with their corpus committed.
