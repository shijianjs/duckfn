---
title: Issues in older DuckDB versions
sidebar_position: 4
description: Upstream DuckDB bugs that only engines up to 1.5.6 have — each with the release that fixed it and the workaround while you still have to run there.
---

# Issues in older DuckDB versions

An extension is not rebuilt per engine release: one built with a v1.2.0 C API floor is accepted from
DuckDB 1.3 upwards (see [Version numbers and the ABI](./c-api-and-abi.md)). The same file therefore
ends up on engines that carry upstream bugs a newer one no longer has. This page is exactly those
bugs: real, fixed upstream, and still there if you serve older versions.

Every entry names the release that carries the fix; from that release on, nothing below applies.

## All-NULL list literals read back as garbage — fixed in DuckDB 2.0.0

[`duckdb/duckdb#25616`](https://github.com/duckdb/duckdb/issues/25616) is closed. The queries below
return these values on DuckDB 2.0.0 and 2.0.1; on 1.5.6 and older the second comment is what you get
instead — zeros from uninitialised memory, a different value in every process.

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
relies on. This bug is also why the list / map / struct test suites type at least one element of such
a literal.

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

- [Version numbers and the ABI](./c-api-and-abi.md) — the load decision, and how far one build reaches.
- [The wasm build toolchain](./wasm-toolchain.md) and
  [Rust unwinding on WebAssembly](./rust-wasm-unwinding.md) — the other two version issues.
- [FAQ](../faq.md) — the errors people hit while writing functions.
- [Architecture](../development/architecture.md) — how registration and dispatch actually work.
