# Shikoh Akashi · 明石 子昊

Electrical and Electronic Engineering · The University of Tokyo · [日本語](https://github.com/SAkashi17/SAkashi17/blob/main/README.ja.md)

I study **computer architecture** and build **on-device AI** systems. My projects range from a Japanese swipe keyboard that runs offline to a processor that can issue two instructions per cycle.

[ContraiLM](https://github.com/SAkashi17/ContraiLM) · [KV260](https://github.com/SAkashi17/KV260-Keyframe-Tracking) · [RISC-V](https://github.com/SAkashi17/RV32-Dual-Issue) · [Madoverse](https://github.com/SAkashi17/Madoverse)

## [ContraiLM · Swipe typing for Japanese](https://github.com/SAkashi17/ContraiLM/blob/main/README.en.md)

**AI course project** &nbsp; / &nbsp; Swift · Python · llama.cpp

I built an iPhone keyboard that turns a swipe across Roman letters into Japanese text. Trace `mado wo aketa`, for example, and the keyboard can suggest **窓を開けた** (“I opened the window”). You can lift your finger mid-sentence and keep swiping. Recognition and conversion both run offline.

![A recorded Japanese swipe on the left and a synthetic swipe on the right.](https://raw.githubusercontent.com/SAkashi17/ContraiLM/main/datasets/preview.png)

*Left: my swipe for “I opened the window.” Right: a synthetic swipe for “I’m short of breath.”*

I found that the decoder spent time looking up readings too long to fit in its dictionary. Skipping that step cut mean inference time **from 438 ms to 271 ms (38.2%)** on three long synthetic sentences tested on an iPhone 17 Pro Max.

[How it works](https://github.com/SAkashi17/ContraiLM/blob/main/README.en.md) · [Swipe datasets](https://github.com/SAkashi17/ContraiLM/tree/main/datasets) · [Swift decoder](https://github.com/SAkashi17/ContraiLM/blob/main/nazori-ios/OnDevice/SentenceReader.swift)

## [Detect once, track eleven frames](https://github.com/SAkashi17/KV260-Keyframe-Tracking)

**Idea Award · Semiconductor Hackathon** &nbsp; / &nbsp; C++ · OpenCV · AMD Kria KV260

I implemented keyframe tracking for our team's YOLOv3 pipeline. On a 1,616-frame clip, we needed only **135 detector calls**. Processing throughput rose from **13.4 to 121.2 FPS** on the same board, or **71.3 FPS including video decoding**.

![A synthetic target moves right. The detector runs at frames 0 and 12. Optical flow estimates the boxes at 4 and 8.](trace.png)

*Synthetic replay from the portable tracker. The performance figures above come from the original board experiment.*

[Why 12 frames?](https://github.com/SAkashi17/KV260-Keyframe-Tracking#why-12-frames) · [Read the tracker](https://github.com/SAkashi17/KV260-Keyframe-Tracking/blob/main/tracker.cpp) · [Test cases](https://github.com/SAkashi17/KV260-Keyframe-Tracking/blob/main/tests.cpp)

## [A dual-issue RISC-V processor on an FPGA](https://github.com/SAkashi17/RV32-Dual-Issue)

**Processor design lab · RV32IM** &nbsp; / &nbsp; branch prediction · performance modeling

I explored when a second issue slot actually helps. On an Artix-7, the final in-order core ran at **142.5 MHz** and averaged **1.331 instructions per cycle** on our CoreMark run. The most common obstacle to issuing a pair was a dependency between two neighboring instructions.

[Design decisions and measurements](https://github.com/SAkashi17/RV32-Dual-Issue) · [Performance chart](https://github.com/SAkashi17/RV32-Dual-Issue/blob/main/performance.svg) · [Check the math](https://github.com/SAkashi17/RV32-Dual-Issue/blob/main/analysis.cjs)

## [Madoverse](https://github.com/SAkashi17/Madoverse)

**Personal project** &nbsp; / &nbsp; C++17 · OpenGL · OpenCV · Swift

I built a window into a 3D scene that moves with the viewer. In one mode a camera tracks the viewer's face. In another, an iPhone provides a single viewpoint for a scene spanning three displays.

[Explore Madoverse on GitHub](https://github.com/SAkashi17/Madoverse)
