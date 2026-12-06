## Certificate: [Real_Time_Embedded_Systems.pdf](https://github.com/user-attachments/files/35950740/RTES_Certificate.pdf)

# Real-Time Camera Pipeline (Raspberry Pi 4)
created by Javier Ferrer

### A. Overview:
A real-time image pipeline on a Raspberry Pi 4 that captures webcam video, picks the sharpest frame, builds an edge map and logs timing, all on fixed deadlines (Linux SCHED_FIFO, Rate-Monotonic priorities). It exists as six C variants and holds about 7 ms of frame-timing jitter.

### B. Motivation: 
Vision systems in robots, drones and inspection lines fail when a frame is late, not when the average is slow. The goal was to get predictable timing from a general-purpose Linux board and to measure how each way of passing data between tasks affects it.

## 1. Hardware Block Diagram
<img width="1536" height="1024" alt="rt_pipeline_architecture_v2" src="https://github.com/user-attachments/assets/b828807a-173d-4c90-ad44-a8e429c64de4" />

### Architecture Design Flow: 
A 300 Hz sequencer clock wakes four stages in order: Capture (30 Hz) → Pick sharpest (10 Hz) → Find edges (5 Hz) → Save & log (1 Hz). The faster the stage, the higher its priority (Rate-Monotonic); the camera driver fills 10 memory buffers and each stage hands its result to the next.

## 2. Target Build System
Built natively on the Pi (Raspberry Pi OS / Debian) with GCC and GNU Make (-O2 -Wall -Wextra, linking -lpthread -lrt -lm, plus -lzmq for the ZeroMQ variant).

## 3. Hardware Platform
Raspberry Pi 4 Model B (quad-core Cortex-A72) with a USB UVC webcam (640×480 YUYV, 30 fps) and a microSD card. In most variants core 2 is reserved for the real-time stages.

## 4. Open Source Projects Used
Linux kernel (V4L2/uvcvideo camera driver, SCHED_FIFO scheduler), glibc POSIX threads/semaphores/timers, GCC and GNU Make, ZeroMQ (one variant), Raspberry Pi OS (Debian) and syslog for logging.

## 5. Source Code Organization
Six single-file C programs, one per execution/IPC model: rt_refactored.c (baseline, threads + semaphores), rt_mmapped.c, rt_sockets.c, rt_multiprocess.c, rt_multicore.c, rt_zmq_webcam.c. A benchmark_harness/ folder adds the Makefile, setup and run scripts, and analyze_results.py.

## 6. Quick Start (Deployment)
sudo apt install build-essential libzmq3-dev, then make all and sudo ./rt_refactored (root is needed for SCHED_FIFO). Edge-map images land in ./frames/, per-frame latency and jitter go to syslog (journalctl | grep Cycle_Latency_ms); set the camera path (/dev/videoN) in the source first.
