- Dynamic IVF partition sizing (`isqrt(rows)`) replaces mono-partition vector indexes; multi-partition `nearest`/`rrf` queries use `ann_nprobes` unless `ann_nprobes = 0`. See [vector search][vector-search].

[vector-search]: ../docs/user/search/index.md#vector-search
