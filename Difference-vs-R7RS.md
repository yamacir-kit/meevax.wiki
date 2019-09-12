In this section, we describe difference between Meevax and R7RS Scheme, and its reason.

## first-class environment
おそらく Scheme との最大の相違点として、Meevax は第一級環境（first-class environment）を全面的に採用したという点が挙げられます。
これにより、環境は当然として、マクロシステムやライブラリシステム、名前空間が環境を軸に整理されています。

## case-insensitivity
Meevax はデフォルトで case-sensitive であり、R7RS における `#!fold-case` および `#!no-fold-case` 相当の機能は存在しません。