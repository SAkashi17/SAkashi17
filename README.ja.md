# 明石 子昊 · Shikoh Akashi

東京大学 工学部 電気電子工学科 · [English](README.md)

ロボットの限られた計算資源で、どこまで周囲を認識できるか。画像処理のアルゴリズムと、それを動かすプロセッサの両面から取り組んでいます。

[KV260](https://github.com/SAkashi17/KV260-Keyframe-Tracking)  ·  [RISC-V](https://github.com/SAkashi17/RV32-Dual-Issue)  ·  [Madoverse](https://github.com/SAkashi17/Madoverse)

## [1回検出して、11フレーム追う](https://github.com/SAkashi17/KV260-Keyframe-Tracking)

**半導体ハッカソン・チームでアイデア賞**｜C++・OpenCV・AMD Kria KV260

私が担当したのは、YOLOv3の検出と検出の間をオプティカルフローでつなぐ追跡処理です。1,616フレームの映像で、検出器を呼び出す回数を135回に削減しました。処理速度は13.4から121.2 FPSへ。動画のデコードを含めると71.3 FPSでした。

![合成映像。0、12フレーム目が検出、4、8フレーム目は追跡による位置更新](trace.png)

*図はPC用に切り出した追跡コードの合成デモ。上の速度はハッカソン時に実機で測定した値です。*

[なぜ12フレームなのか](https://github.com/SAkashi17/KV260-Keyframe-Tracking#why-12-frames) · [追跡コード](https://github.com/SAkashi17/KV260-Keyframe-Tracking/blob/main/tracker.cpp)

## [2命令を同時発行できないのは、どんなときか](https://github.com/SAkashi17/RV32-Dual-Issue)

**後期実験・マイクロプロセッサの設計と実装**｜RISC-V・Artix-7 FPGA

2命令同時発行のインオーダーCPUの設計方針を決め、実機で性能を評価しました。動作周波数は142.5 MHzで、CoreMark実行時には1サイクルあたり平均1.331命令を実行できました。1命令しか発行できなかった原因を調べると、隣り合う命令間のデータ依存が最も多いことが分かりました。

[設計と検証](https://github.com/SAkashi17/RV32-Dual-Issue) · [10段階の性能推移](https://github.com/SAkashi17/RV32-Dual-Issue/blob/main/performance.svg)

## [Madoverse](https://github.com/SAkashi17/Madoverse)

**個人開発**｜C++17・OpenGL・OpenCV・Swift

見る人の位置に合わせて透視投影を更新し、画面の奥に空間が続いているように見せるアプリです。顔を追跡して窓のように景色を描くモードと、iPhoneのカメラを視点にして3画面にまたがる立体を描くモードを作りました。

[Madoverseのリポジトリ](https://github.com/SAkashi17/Madoverse)
