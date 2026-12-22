# 明石 子昊 · Shikoh Akashi

東京大学 工学部 電気電子工学科 · [English](README.md)

限られた計算資源でAIをどう動かすかに興味があります。スマホだけで動く日本語キーボードの開発から、処理を支えるプロセッサの設計まで取り組んでいます。

[ContraiLM](https://github.com/SAkashi17/ContraiLM) · [KV260](https://github.com/SAkashi17/KV260-Keyframe-Tracking) · [RISC-V](https://github.com/SAkashi17/RV32-Dual-Issue) · [Madoverse](https://github.com/SAkashi17/Madoverse)

## [ContraiLM｜ローマ字をなぞって日本語を入力するキーボード](https://github.com/SAkashi17/ContraiLM)

**人工知能演習・自由課題**｜Swift・Python・llama.cpp

ローマ字のキーをなぞると、日本語の文を入力できるiPhone用キーボードを作りました。たとえば `mado wo aketa` となぞると、「窓を開けた」が変換候補に出ます。文の途中で指を離しても、続きをなぞれます。入力の認識から漢字変換まで、すべて端末内で処理します。

![左は「窓を開けた」となぞった軌跡、右は「息切れがします」の合成軌跡](https://raw.githubusercontent.com/SAkashi17/ContraiLM/main/datasets/preview.png)

*左は私が「窓を開けた」となぞった軌跡、右は「息切れがします」に合わせて合成した軌跡です。*

辞書には14文字までの読みしか登録できないのに、長い文でも毎回検索していることに気づきました。そこで、予測した読みが15文字以上なら辞書検索を省くようにしました。iPhone 17 Pro Maxでの計測では、対象となった合成文3件の平均推論時間が**438 msから271 msに短縮されました（38.2%減）**。

[仕組みと評価](https://github.com/SAkashi17/ContraiLM) · [公開データ](https://github.com/SAkashi17/ContraiLM/tree/main/datasets) · [Swiftの実装](https://github.com/SAkashi17/ContraiLM/blob/main/nazori-ios/OnDevice/SentenceReader.swift)

## [1回検出して、11フレーム追う](https://github.com/SAkashi17/KV260-Keyframe-Tracking)

**半導体ハッカソン・チームでアイデア賞**｜C++・OpenCV・AMD Kria KV260

毎フレーム物体を検出する代わりに、YOLOv3で一度検出した物体を、その後の11フレームはオプティカルフローで追跡する処理を実装しました。1,616フレームの映像で検出は**135回**。処理速度は**13.4 FPSから121.2 FPS**に上がり、動画のデコードを含めても**71.3 FPS**でした。

![合成映像。0、12フレーム目が検出、4、8フレーム目は追跡による位置更新](trace.png)

*図はPC上で合成映像を使って追跡処理を再現したものです。処理速度はハッカソンで実機を使って測定しました。*

[なぜ12フレームなのか](https://github.com/SAkashi17/KV260-Keyframe-Tracking#why-12-frames) · [追跡コード](https://github.com/SAkashi17/KV260-Keyframe-Tracking/blob/main/tracker.cpp)

## [2命令を同時発行できないのは、どんなときか](https://github.com/SAkashi17/RV32-Dual-Issue)

**後期実験・マイクロプロセッサの設計と実装**｜RISC-V・Artix-7 FPGA

2命令同時発行のインオーダーCPUの設計方針を決め、実機で性能を評価しました。動作周波数は142.5 MHzで、CoreMark実行時には1サイクルあたり平均1.331命令を実行できました。1命令しか発行できなかった原因を調べると、隣り合う命令間のデータ依存が最も多いことが分かりました。

[設計と検証](https://github.com/SAkashi17/RV32-Dual-Issue) · [10段階の性能推移](https://github.com/SAkashi17/RV32-Dual-Issue/blob/main/performance.svg)

## [Madoverse](https://github.com/SAkashi17/Madoverse)

**個人開発**｜C++17・OpenGL・OpenCV・Swift

顔を左右に動かすと、窓をのぞき込んだときのように、画面の奥に見える景色が変わります。カメラで顔の位置を追跡するモードと、iPhoneを視点にして3台のディスプレイにひと続きの立体空間を描くモードを作りました。

[Madoverseのリポジトリ](https://github.com/SAkashi17/Madoverse)
