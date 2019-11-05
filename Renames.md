識別子の改名案（内部 API 含む）

要件は次の通り。
- コンストラクタ手続きに名詞を直接用いない（変数名 `list` を開放する）こと

| R7RS | Meevax | 備考 |
|:--|:--|:--|
| list   | list-of     | |
| vector | vector-of   | `#(...)` は read time evaluation に予約済み | 
| cond   | conditional | |
| begin  | sequential  | |