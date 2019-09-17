![Meevax Logo](https://github.com/yamacir-kit/meevax/wiki/svg/meevax-logo.v5.svg)

# Overview

Meevax is a programming language.

言語機能の大半が R7RS Scheme そのままに実装されており、基本的な使い勝手もそれに準じています。
しかし、開発者の美的感覚に基づいて導入された少なくない数の非互換要素が存在しており、本文書はその解説を目的としています。

|||
|---|---|
| Paradigms | Multi-paradigm: functional, imperative, meta |
| Stable release | None |
| Typing | Dynamic, latent, strong |
| Filename extensions | .meevax |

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
