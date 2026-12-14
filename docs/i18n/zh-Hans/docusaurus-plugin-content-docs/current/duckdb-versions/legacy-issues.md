---
title: 旧版本 DuckDB 上的问题
sidebar_position: 4
description: 只有 1.5.6 及更早引擎才有的 DuckDB 上游 bug —— 每条注明从哪一版起修好，以及还要在老引擎上跑时怎么绕开。
---

# 旧版本 DuckDB 上的问题

扩展不是按引擎版本各编一份：声明 v1.2.0 C API 下限的产物，DuckDB 1.3 往上都收（见
[版本数字与 ABI 兼容性](./c-api-and-abi.md)）。同一份文件因此也会落到那些带着上游 bug、而新引擎已经
没有这些 bug 的版本上。本页收的就是这一类：真实存在、上游已修复，但只要还要服务老版本就仍会碰上。

每条都注明从哪一版起不再需要它 —— 从那一版开始，下面的内容一律不适用。

## 全 NULL 的列表字面量读回脏数据 —— DuckDB 2.0.0 修复

[`duckdb/duckdb#25616`](https://github.com/duckdb/duckdb/issues/25616) 已关闭。下面两条查询在
DuckDB 2.0.0 与 2.0.1 上返回第一个注释里的值；1.5.6 及更早拿到的则是后半句那个 —— 那些 0 是未初始化
内存，换一个进程运行，打印出来的可能是别的值。

```sql {"type":"duckfn"}
SELECT dfn_echo_list_integer_n([NULL, NULL, NULL, NULL]);
-- [NULL, NULL, NULL, NULL]          1.5.6 及更早：[NULL, 0, 0, 0]
```

```sql {"type":"duckfn"}
SELECT dfn_echo_map_varchar_integer_n(map(['a', 'b'], [NULL, NULL]));
-- {a=NULL, b=NULL}                 1.5.6 及更早：{a=NULL, b=0}
```

**原因。** 这是 DuckDB 上游的 bug，不是 duckfn 的转换错误。该列表的 child 向量当时仍是
*constant* NULL 向量：逻辑长度是 4，但背后只有一个物理元素。DuckDB 内部代码会先把它展平
（`UnifiedVectorFormat`、`Vector::Flatten()`），但 C API 只暴露了 `duckdb_vector_get_data()` 与
`duckdb_vector_get_validity()`，既没有向量表示（vector representation），也没有按逻辑索引访问的接口 ——
扩展按逻辑索引去读 child 向量时，从第二个元素起就读到了缓冲区之外。DuckDB 2.0 把它修好了：按逻辑索引
读 child，每个下标都拿到正确的值，而这也正是 duckfn 这类转换对它做的全部操作。这同时也是 LIST /
MAP / STRUCT 那几份用例为什么给字面量里至少一个元素标类型的原因。

**触发条件（当时）。** 仅限**每个元素**都是未标注类型 `NULL` 的字面量：

| 表达式 | DuckDB ≤ 1.5.6 | DuckDB ≥ 2.0 |
| --- | --- | --- |
| `[NULL, NULL, NULL, NULL]` | 脏数据 | 正常 |
| `[NULL, NULL, NULL, NULL]::INTEGER[]` | 脏数据 —— 给整个列表标类型没用 | 正常 |
| `[NULL, NULL::INTEGER, NULL, NULL]` | 正常 | 正常 |
| `[NULL::INTEGER, NULL::INTEGER, NULL::INTEGER, NULL::INTEGER]` | 正常 | 正常 |
| `[1, 1, 1, 1]` | 正常 | 正常 |
| 来自表或表达式计算结果的列表 | 正常 | 正常 |

**规避办法（只在还要支持 1.5.6 及更早引擎时需要）。** 给至少一个**元素**标类型
（`[NULL, NULL::INTEGER, NULL, NULL]`），而不是给列表标类型；或者不要直接传字面量，让值由查询产生。
已确认影响 DuckDB v1.5.4 与 v1.5.5，v1.5.6 上仍能复现，上游在 v2.0.0 修复。

## 另见

- [版本数字与 ABI 兼容性](./c-api-and-abi.md) —— 加载时那道关卡，以及一份产物能走多远。
- [wasm 构建工具链](./wasm-toolchain.md) 与 [Wasm 下的 panic 处理](./rust-wasm-unwinding.md) ——
  另外两个版本问题。
- [常见问题](../faq.md) —— 写函数时实际踩到的那些报错。
- [架构](../development/architecture.md) —— 注册与派发到底怎么运作。
