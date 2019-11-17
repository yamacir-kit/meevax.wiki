![Meevax Logo](https://github.com/yamacir-kit/meevax/wiki/svg/meevax-logo.v5.png)

# Overview

<!--
Meevax は Lisp-1 に分類されるプログラミング言語処理系です。
Lisp 方言の一つである Scheme に非常によく似た特徴を持っており、事実、Scheme をベースに設計した言語です。

そして、Meevax はロボティクスに用いることを目的として開発されています。
現在、とりわけロボティクスのために存在していたり便利だったりするような機能はありませんが、
他の Scheme 処理系に対して特筆すべき Meevax の特徴として、C ではなく Modern C++ に組み込まれて利用されることを前提としているという点が挙げられます。

開発者は Scheme に惚れ込んで Meevax を設計しましたが、


（もし、C++11/14 で Meevax を利用したいという方が居れば、Issue や Twitter を用いて開発者に知らせてください。
Meevax の名前が知られる頃には主戦場は C++17 に移行しているだろうと見込んで C++17 で開発を行っていますが、
）

さて、Meevax は言語のキャッチコピーとして「Programmable programming language」を掲げています。


その設計のベースとして最も相応しいプログラミング言語 Scheme でした。


Lisp はプログラマが言語設計者であることを想定した言語であると言われることがあります。
これは、
-->


<!--
|||
|---|---|
| Paradigms | Multi-paradigm: functional, imperative, meta |
| Stable release | None |
| Typing | Dynamic, latent, strong |
| Filename extensions | .meevax |
-->

<br/>

# Language Core

大雑把に言って、言語コアは以下の必要最小限度の機能のみを持ちます。

1. オブジェクト外部表現の内部表現化
1. オブジェクト内部表現の外部表現化
1. SECD 仮想マシンおよび、そのコンパイラ
1. 残りのすべての言語機能を構築するために必要なプロシージャおよびスペシャルフォーム
1. ダイナミックリンカ

## Read

「オブジェクト外部表現の内部表現化」を担当する手続きです。

### for C++er

「手続き」はいわゆる関数と同じものと考えて差し支えありません。
これは、厳密に数学的な「関数」とは限らないため区別のためにこのように呼ばれます。
逆説的に言えば、Meevax は関数型プログラミングを推奨しそれを強くサポートする言語ではありますが、純粋関数型ではなく、副作用を許容する言語であるということです。

## Write

「オブジェクト内部表現の外部表現化」を担当する手続きです。

## Compile and Disassemble

SECD マシン語へのコンパイル、およびそのマシン語へのユーザアクセスを担う機能です。

式は read されると即座にコンパイルされ、実行されます。
そのため、単に利用する立場からすれば、特に意識する必要の無い機能です。
ただ、後述するマクロシステムの理解のため、「入力された式は read され、compile され、評価される」という一連の実行フェーズは覚えておくべきでしょう。

将来的に `compile`、`disassemble` の名称でユーザ空間から利用可能にする計画がありますが、現時点（0.2）では実装されておらず、また、それが必要になることは無いと考えられています。

### for CLer and Schemer

非推奨扱いですが、Meevax のクロージャは「式と環境のペア」という原則に忠実に実装されているため、ペアアクセッサにより両者を自由に取り出し、利用・変更することが可能です。
クロージャの car 部にはコンパイル済みの SECD マシン語が proper list として、cdr 部にはレキシカル環境が association list として格納されています。
ただし、これを変更したりした場合の安全性は保証されません。
また、将来的に内部表現が変更される可能性があることに留意してください。

また、SECD マシンは Peter Landin の SECD マシンに対してアレンジが加えられている点にも留意してください（SECDR-Scheme のものに近いです）。

## Primitive Procedure and Special Forms

純粋な言語コアが提供する手続きおよびスペシャルフォームを以下に列挙します。
この内容は言語仕様がある程度固まるまで、頻繁に増えたり減ったりします。

| Binding | Category | Description |
|:--|:--|:--|
| begin                          | syntax | 逐次実行 |
| call-with-current-continuation | syntax | 与えられたプロシージャを現在の継続を引数として起動する |
| define                         | syntax | 変数定義 |
| environment                    | syntax | 環境コンストラクタ |
| if                             | syntax | 条件分岐 |
| lambda                         | syntax | クロージャコンストラクタ |
| quote                          | syntax | オブジェクト外部表現のリテラル化 |
| set!                           | syntax | 代入 |

# Standard Libraries

## Pair

すべてのリストはペア型から構築されます。

## String

## Array

## Filesystem
