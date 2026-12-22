# Shikoh Akashi · 明石 子昊

Electrical and Electronic Engineering · The University of Tokyo · [日本語](https://github.com/SAkashi17/SAkashi17/blob/main/README.ja.md)

I build **computer vision systems** and study **computer architecture**. How much can a robot infer on board when it can’t afford to run a detector on every frame?

[KV260](https://github.com/SAkashi17/KV260-Keyframe-Tracking)  ·  [RISC-V](https://github.com/SAkashi17/RV32-Dual-Issue)  ·  [Madoverse](https://github.com/SAkashi17/Madoverse)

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
