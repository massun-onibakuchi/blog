---
title: "SplendorのEATモデルの構造"
date: "2026-12-11T21:00:00+09:00"
isPublished: false
lang: ja
tags: ["splendor", "machine-learning", "architecture"]
---

[8月に書いたEntity Transformer](/posts/splendor-model-architecture)から、モデルの形はかなり変わった。いまのEATは幅256、6層、約647万パラメータのTransformerだ。盤面をEntityの集合として扱い、合法手を1行ずつ採点する骨格は同じで、変わったのは入力で渡すものとモデルに任せるものの線引きだ。

## 入力にはゲームの事実だけを入れる

8月の版が入力に入れていた不足コストや、手を指した直後の盤面（afterstate）は、いまは入れない。カードのコストと各席のボーナスの関係はself-attentionで組み立てさせる。候補行は効果の種類と正味のトークン移動だけの9次元で、対象カードと貴族はreference indexでEntityから取り出す。

Entityは種類を問わず1つの2層MLPで埋め込む。山札と相手の伏せた予約札は見えない札として扱い、90枚の共通テーブルをtierごとのqueryでattention poolingして、tier summary行に足す。

## 本体はgated SwiGLU Transformer

本体は幅256、8 head、6層のpre-LN Transformerで、positional embeddingは持たない。feed-forwardはSwiGLU（$W_2(\mathrm{SiLU}(W_g x)\odot W_v x)$、中間幅640）にした。attentionの出力には入力から作ったsigmoidのgateを要素ごとに掛け、読んだ内容をどれだけ残すかを行ごとに決めさせる。

![EATの構造。Entityを共通MLPで埋め込み、6層のTransformerを通した後、候補手はstateにcross-attentionして採点され、WDLはvalue queryの読み出しと候補手のpoolingから出る。](/assets/images/posts/splendor-eat-architecture.svg)

## 候補手はstateを読みに行く

各候補手は、Transformerを通ったEntityの行にcross-attentionしてから採点される。候補手同士は互いを見ないので、ある手のスコアは他の候補の並びや数に左右されない。

## valueは候補手を自分の重みで読む

WDLは、学習されたquery 1本でstateを読んだ結果に、候補手をpoolingしたベクトルを連結して出す。poolingの重みはvalue専用の4 headで、policy scorerの中間層をstop-gradientで受け取って計算する。valueの勾配はpolicyの採点部分に届かない。

policyの確率を重みにしていた幅128の版でvalue専用の重みを試したところ、事前確率1%未満の手にpolicyは1.5%しか重みを置かないが、valueのheadは12〜29%を置いた。valueはpolicyが無視する手も読んでいる。

---

この記事は、実装・実験記録をもとに、本文の大部分をLLMが執筆し、筆者が内容を確認・編集しています。
