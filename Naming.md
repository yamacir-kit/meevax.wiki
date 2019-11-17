識別子の改名案（内部 API 含む）

要件は次の通り。
- 省略しない（なんの略語なのかを説明したくない・短くしたければ自分でエイリアスを定義しろ）
- コンストラクタ手続きに名詞を直接用いない（変数のために識別子 `list` を空けておきたい）
- コンストラクタ手続きはその型名から始まる（ソートしたときに綺麗に並ぶように）
- `->` を用いない（お気に入りのフォントでハイフンと山括弧の高さが揃わないのが気になって禿げそうだから）

| Meevax | R7RS | 備考 |
|:--|:--|:--|
| list-of          | list         | |
| vector-of        | vector       | `#(...)` は read time evaluation に予約済み |
| vector-from-list | list->vector | |
| conditional      | cond         | |
| sequential       | begin        | |
| equivalent?      | eqv?         | |
