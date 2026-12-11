---
title: "Splendorの盤面をEntityの集合として読むPV network"
date: "2026-08-13T22:00:00+07:00"
isPublished: false
lang: ja
tags: ["splendor", "machine-learning", "architecture"]
---

Splendorというボードゲームにハマって、去年は友達とよく対戦した。最近また遊び始めたが、友達があまりにも強くて全く歯がたたなかった。自分が弱くなってしまったのか？？それを考慮してもその友達は3~4人プレイでもほぼ負けていない。

負けるたびに悔しいので、Splendor AIを開発してコテンパンにすることを決心した。かねてより機械学習には興味があったため、ちょうどいい課題と思う。

Splendorは、宝石トークンを集めて市場のカードを購入し、獲得したカードのボーナスを以降の購入割引として活用しながら勝利点を積み上げていくボードゲームである。場にはレベル1〜3のカードが公開されており、手番ではカードを購入するだけでなく、山札や場からキープ（予約）して手元に確保することもできる。最終的には誰かが15点以上に到達したラウンドでゲームが終了する。

今回は設計方針をまとめていく。(本当はこれまでの進捗をAIに書かせていたが、温かみが欠けるので人間の手で書き直すことにした。この投稿はだいぶ後から書いている。）

## 盤面をtokenにする

銀行、2人のプレイヤー、場札、貴族、予約札をそれぞれ1行のtokenにし、種類ごとのlinear layerで128次元のembeddingにする。山札は順序を見せず、残っている90枚の所属だけを0/1でglobal tokenに入れた。この25 tokenに、positional embeddingなしのmasked self-attentionを2層かける。Entity Transformerの形で、カード同士や貴族との関係はself-attentionの中で組み立てる。

## Policyは候補手を採点する

合法手は局面ごとに数も中身も変わる。固定サイズの行動空間に割り当てるとマスクだらけになるので、合法手を1行ずつ並べて各行を採点する形にした。候補行には行動の種類、宝石トークンの増減、支払いに加えて、その手を指した直後の公開状態（afterstate）を書く。対象カードのembeddingは、self-attentionを通ったEntity tokenからreference indexで取り出して加える。Value headには渡さず、valueはpoolingした状態だけからWDLの3値を出す。

![Entity tokenからstate trunkを経て、WDL headと候補手ごとのpolicy headに分岐するネットワーク構造。](/assets/images/posts/splendor-entity-pv-architecture.svg)

## 不変性を確かめる

設計どおりなら、場札と貴族のスロット、候補の順番を入れ替えても、reference indexを一緒に付け替えれば出力は変わらないはずだ。今日学習したモデルに、乱数で作った256局面を8回流して確かめた。

| 置換の条件 | WDL確率の最大差 | Policy確率の最大差 |
| --- | ---: | ---: |
| Reference indexも付け替える | 2.4e-7 | 1.2e-6 |
| Reference indexを据え置く | 3.6e-7 | 0.84 |

付け替えた場合は、valueもpolicyも浮動小数点誤差の範囲に収まった。参照を据え置くとpolicyだけが大きくずれる。Policyは参照先のカードを実際に見て手を区別しており、その経路はvalueに入っていない。

## パラメータの置き場所

![モジュールごとのパラメータ数。State trunkが全体の61.8%を占める。](/assets/images/posts/splendor-entity-pv-parameters.svg)

約138万パラメータのうち62%がstate trunkにあり、encoderと候補側のMLPは合わせても数%にとどまる。盤面の対称性を構造に任せた分、容量のほとんどをpooling後の局面表現に回せている。

---

この記事は、実装・実験記録をもとに、本文の大部分をLLMが執筆し、筆者が内容を確認・編集しています。
