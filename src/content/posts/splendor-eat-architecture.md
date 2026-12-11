---
title: "SplendorのEATモデルの構造"
date: "2026-12-11T21:00:00+09:00"
isPublished: false
lang: ja
tags: ["splendor", "machine-learning", "architecture"]
---

[8月に書いたEntity Transformer](/posts/splendor-model-architecture)から、モデルの形はかなり変わった。いまのEATは幅256、6層、約647万パラメータのTransformerだ。盤面をEntityの集合として扱い、合法手を1行ずつ採点してpolicyとWDLを出す骨格は同じで、変わったのは入力で計算して渡すものとモデルに任せるものの線引きである。

## 入力にはゲームの事実だけを入れる

8月の版は、手番プレイヤーのボーナスを引いた不足コストや、手を指した直後の盤面（afterstate）を入力に入れていた。いまはどちらも入れない。カードのコストと各席のボーナスの関係は、ほかのEntity同士の関係と同じくself-attentionで組み立てさせる。候補行は効果の種類と正味のトークン移動だけの9次元で、対象カードと貴族はreference indexでEntityから取り出す。派生量は、効果が確認できたときだけ足す方針にした。

Entityは種類を問わず1つの2層MLPで埋め込む。山札と相手の伏せた予約札はまとめて見えない札として扱い、90枚の共通テーブルをtierごとのqueryでattention poolingして、tier summary行に足す。伏せ札フラグの重みは0から始め、隠れ情報を読まない状態から学習が始まるようにした。

![EATの構造。Entityを共通MLPで埋め込み、6層のTransformerを通した後、候補手はstateにcross-attentionして採点され、WDLはvalue queryの読み出しと候補手のpoolingから出る。](/assets/images/posts/splendor-eat-architecture.svg)

## 候補手はstateを読みに行く

各候補手は、Transformerを通ったEntityの行にcross-attentionしてから採点される。候補手同士は互いを見ないので、ある手のスコアは他の候補の並びや数に左右されない。

## valueは候補手を自分の重みで読む

WDLは、学習されたquery 1本でstateを読んだ結果に、候補手をpoolingしたベクトルを連結して出す。poolingの重みはvalue専用の4 headで、policy scorerの中間層をstop-gradientで受け取って計算する。valueの勾配はpolicyの採点部分に届かない。

以前はpolicyの確率をそのまま重みにしていた。幅128の版でvalue専用の重みを試したところ、policyが事前確率1%未満の手に置く重みは1.5%だったのに対し、valueのheadは12〜29%をそこに置いた。valueはpolicyが無視する手も読み、改善は終盤と、探索で最善手が大きく動いた局面に集中していた。

---

この記事は、実装・実験記録をもとに、本文の大部分をLLMが執筆し、筆者が内容を確認・編集しています。
