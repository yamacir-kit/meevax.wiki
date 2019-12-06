# Overview

Meevax is implemented by a version of the C++ standard that satisfies the
following conditions:
1. The latest standard supported by GCC
2. The GCC is the default version installed on Ubuntu
3. The Ubuntu is the LTS version specified by the ROS2 distribution
4. The ROS2 distribution must be the most populous LTS at that time

Currently, Meevax is implemented by C++17, which is stable with GCC 7.4, which
defaults to Ubuntu 18.04 LTS specified by ROS2 Dashing.

<!--
この項では Meevax コアシステムの実装に利用されている、Meevax Core C++ Library の利用について解説します。

Meevax Core C++ Library はコアシステムの実装のためだけではなく、それ自体をユーザが無制限に利用することを前提に設計されています。

そのため、まずはじめに認識して欲しい事実は次のとおりです。
> Meevax のフル機能を利用するためには、Meevax 以上にモダン C++ および C/C++ を用いた Unix システムプログラミングに熟達している必要があります。

そもそも、Meevax は独立したプログラミング言語としてではなく、モダン C++ のダイナミックなフロントエンドインタフェースを志向して設計されています。
C++ にとってコーディングが面倒な処理を Meevax が担い、代わりに Meevax には不得手な速度が必要な部分の処理を C++ に任せるという、相補的な存在を目指しています。

しかし、たとえフロントエンドインタフェースに過ぎないとしても、やがてフル機能のプログラミング言語としての能力が求められることが予想されたため、はじめから Meevax にはこの世界で最も力のある言語としての姿を与えました。
それが Lisp です。
そのため、Meevax は Lisp ではあるものの、問題の解決のために Lisp の流儀に則ることを強制しませんし、その必要もありません。
どちらかといえば、要所要所でモダン C++ の流儀に乗っ取ることは少なからずあるでしょう。
-->

