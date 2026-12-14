---
title: Known issues
sidebar_position: 10
description: Upstream DuckDB bugs that surface in extension builds — today, an all-NULL list literal that read back as garbage through the C API before DuckDB 2.0.
---

# Known issues

Upstream bugs and platform quirks that bite extension builds, each with a workaround and, where
upstream has fixed one since, the release that carries the fix. They are largely not duckfn's doing.
The two **version-related** issues — the old Rust 1.86 pin on the official CI's wasm build, and why a
`panic!` behaves differently on WebAssembly depending on the Rust version — now live under
[DuckDB version compatibility](./duckdb-versions/index.md): see
[The wasm build toolchain](./duckdb-versions/wasm-toolchain.md) and
[Rust unwinding on WebAssembly](./duckdb-versions/rust-wasm-unwinding.md). For usage questions — why a
function does not show up, or why `-unsigned` is needed — see [FAQ](./faq.md).

Problems with the *layout* — the crate roots, `error[E0583]`, and the IDE flagging a separate wasm
root — live in [Project structure](./getting-started/project-structure.md) instead, because they are
about how the project is put together rather than about something going wrong.

## All-NULL list literals arrived corrupted before DuckDB 2.0

**Status: fixed upstream.** [`duckdb/duckdb#25616`](https://github.com/duckdb/duckdb/issues/25616) is
closed, and the queries below return the expected values on DuckDB 2.0.0 and 2.0.1. On 1.5.6 and
older they came back as `[NULL, 0, 0, 0]` and `{a=NULL, b=0}` instead — zeros from uninitialised
memory, a different value in every process. The section stays for two reasons: an extension built with
a v1.2.0 C API floor still loads on those engines, and this bug is why the list / map / struct suites
type at least one element of such a literal.

```sql {"type":"duckfn"}
SELECT dfn_echo_list_integer_n([NULL, NULL, NULL, NULL]);
-- [NULL, NULL, NULL, NULL]          on 1.5.6 and older: [NULL, 0, 0, 0]
```

```sql {"type":"duckfn"}
SELECT dfn_echo_map_varchar_integer_n(map(['a', 'b'], [NULL, NULL]));
-- {a=NULL, b=NULL}                 on 1.5.6 and older: {a=NULL, b=0}
```

**Why.** It was an upstream DuckDB bug, not a conversion mistake in duckfn. The list's child vector
stayed a *constant* NULL vector: a logical length of four backed by a single physical element.
DuckDB's own code flattens such vectors (`UnifiedVectorFormat`, `Vector::Flatten()`), but the C API
exposed only `duckdb_vector_get_data()` and `duckdb_vector_get_validity()`, with no vector
representation and no logical-index accessor — so an extension that indexed the child vector by
logical index read past the buffer after the first element. DuckDB 2.0 fixed that: reading the child
by logical index now yields the right value at every index, which is all a conversion like duckfn's
relies on.

**When it triggered.** Only for literals in which *every* element is an untyped `NULL`:

| Expression | DuckDB ≤ 1.5.6 | DuckDB ≥ 2.0 |
| --- | --- | --- |
| `[NULL, NULL, NULL, NULL]` | corrupted | correct |
| `[NULL, NULL, NULL, NULL]::INTEGER[]` | corrupted — typing the whole list did not help | correct |
| `[NULL, NULL::INTEGER, NULL, NULL]` | correct | correct |
| `[NULL::INTEGER, NULL::INTEGER, NULL::INTEGER, NULL::INTEGER]` | correct | correct |
| `[1, 1, 1, 1]` | correct | correct |
| a list produced by a table or by an expression | correct | correct |

**Workaround, only if you have to serve engines ≤ 1.5.6.** Type at least one *element* —
`[NULL, NULL::INTEGER, NULL, NULL]` — rather than the list, or hand the function a value that comes
from a query instead of a literal. Reported against DuckDB v1.5.4 and v1.5.5, reproduced on v1.5.6,
fixed upstream in v2.0.0.

## See also

- [The wasm build toolchain](./duckdb-versions/wasm-toolchain.md) and
  [Rust unwinding on WebAssembly](./duckdb-versions/rust-wasm-unwinding.md) — the version issues, now
  under DuckDB version compatibility.
- [FAQ](./faq.md) — the errors people hit while writing functions.
- [Build and release](./development/build-and-release.md) — what the pipeline does on a version tag.
- [Architecture](./development/architecture.md) — how registration and dispatch actually work.
