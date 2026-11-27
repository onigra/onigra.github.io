---
title: "MacBookのキーボードを掃除するためにキーボードを無効にしたい2026"
slug: "keyboard-souji-surukun"
date: "2026-11-28T00:00:00+09:00"
---

[過去にMacBookのキーボードを無効にする方法を紹介して](https://onigra.github.io/blog/2014/07/19/neko-jama/)、また掃除のために無効にしたくなった。
[KeyboardCleanTool](https://folivora.ai/keyboardcleantool/) でもいいんだけど、昨今のソフトウェアサプライチェーンのリスクを気にして、自分でできる別の方法を模索したくなったので作ってみた。
できたのがこれ。

https://github.com/onigra/keyboard-souji-surukun

## コンセプト

- karabiner-Elements でキーボードを無効にするルール
- ルールを有効にしてる間はキーボードが無効になる
- マウスとトラックパッドは動くので、掃除し終わったら無効にする

![](/images/keyboard-souji-surukun.jpg)

## 余談

- 試しにキーボード無効にした時に、戻す方法がなくなって何度か再起動するなどした
- 最初はシェルスクリプトで作って、無効にしたらcliが実行できなくなって、やっぱり再起動した
- 他にもオンオフするGUIとか作ったりしたんだけど、KeyboardCleanToolほどいい感じにならなくて、結局karabiner-ElementsのオンオフUIを頼る形が一番シンプルだと判断してこれに落ち着いた。
- 結論、KeyboardCleanToolはよくできてる
