# C++ランタイム

## DSL純粋原始関数
- atom, null, car, cdr
- セルクラス内に隠蔽した組み込みポインタを用いて定義される

## DSL原始関数
- cons, eq
- DSL純粋原始関数とスマートポインタユーティリティを用いて定義される
- DSL-CONDは組み込み分岐と等価であるため定義されない
- DSL-QUOTE，DSL-LAMBDAはDSL内で存在意義が無いため定義されない

## DSL補助関数
- list, append, pair, assoc, cxr
- 評価機の定義で利用される関数群
- DSL純粋原始関数とDSL原始関数を用いて定義される

# LISPランタイム

## LISP原始関数
- quote, atom, eq, car, cdr, cons, cond, lambda
- 評価機によりDSL関数群を用いて定義される

## LISP補助関数
- 標準ライブラリによりLISP原始関数を用いて定義される
- 評価機の定義肥大化を防ぐため，DSL関数に同名のものが存在してもそれを利用しない

## DSL-NULLとLISP-NULLの違い
- DSL-NULLは組み込みポインタを用いて定義される
- LISP-NULLはDSL-EQを用いたシンボルNILとの比較から定義される

# NILの扱い
- NILはDSL-NILとLISP-NILの区別が存在しない特殊シンボル
  - DSL純粋原始関数の定義にも利用される
- DSLにおいて空リストは如何なる定義にも利用されない
- LISPにおいてNILと空リストの等価性は評価機中でDSL-NULLを用いて定義される
