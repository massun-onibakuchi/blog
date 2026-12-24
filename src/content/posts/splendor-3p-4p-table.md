---
title: "3人戦・4人戦Splendorへの拡張と着順学習・オラクル情報を使った学習"
date: "2026-12-19T21:00:00+09:00"
isPublished: true
lang: ja
tags: ["splendor", "machine-learning", "search"]
---

2人戦向けに育ててきたSplendorのEATモデルを、3人戦と4人戦の卓へ拡張した。
多人数になるだけで深い探索ができなくなると見込んでいた。

図1(a)のとおり、PUCT-128でも自分の次の手番まで探索が届いて次の手を選べる割合は、2人戦の33.4%から3人戦で10.8%、4人戦では3.4%まで落ちる。1巡が4手になるため、探索木は自分の次の手番をほとんど見ないまま先を丸める。

探索付き自己対局（PUCT-256）は1 L4時間あたり約3,150配置しか生成できない。そこで探索を挟まない自己対局（毎時7.3万〜9.1万局）へ切り替え、学習時だけ他席の伏せ札を開示する全知Q-critic（Expected-SARSA($\lambda$)）の事後期待値を方策側へ蒸留するVRPO-v2を組んだ。さらに4人戦の評価軸を着順の対比較（Bradley-Terry）へ切り替え、偶然手番を広げるchance widening（cw）も組み合わせた。図1(b)のとおり、推論遅延を増やさずに探索付き着順学習のベースライン（B0L）比+36.3 Elo（PUCT-32）〜+42.5 Elo（PUCT-128＋cw）、その前段階の着順モデル（S3c4）比+97.9 Elo、勝者総取りで学習した初期の4人戦モデル（Lapis Table）比では+433.1 Elo（着順点59.3%対16.9%）に達し、Lapis 4Pとしてブラウザ版へ載せた。

[ここ](https://sml-web.bakuchi.workers.dev/)から「Custom Game」を選んで4Pから遊べる。対戦した限りではかなり手強くて勝てなかった。

![4人戦Web対局画面（Lapis 4P）。4席の盤面とともに、候補手の訪問数や期待順位の推移を表示している。](/images/posts/splendor-3p-4p-table/lapis-4p-web-play.png)

![図1. 3・4人戦における探索到達とVRPO-v2の性能比較。(a) PUCT-128自己対局で探索が自席の次の手番へ届く割合。(b) 4人戦におけるVRPO-v2の従来モデルに対するBGA着順点差（95%信頼区間）。](/images/posts/splendor-3p-4p-table/table-reach-and-vrpo.svg)

