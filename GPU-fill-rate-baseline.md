An ideal web-page is rendered by shading each pixel exactly once with no work done by the shader. We can estimate this case by drawing a full-screen rectangle and capturing the GPU time, which is what [gl-bench](https://github.com/kvark/gl-bench) tool does.

On this page, we are going to collect different numbers reported by the tool:

| System      | Driver | Renderer | Resolution | HiDPI | Full-screen | MP fill | MP reject |
| ----------- | ------ | -------- | ---------- | ----- | ----------- | ------- | --------- |
| Windows 7   | 21.19.407.0 | Radeon (TM) RX 480 Graphics | 1920x1080 | 1 | 0.07 ms | 32 mcs | 6 mcs |
| windows 10  | 22.19.677.257 | AMD Radeon (TM) R7 360 Series | 1680x1050 | 1 | 0.14 ms | 77 mcs | 16 mcs |
| Windows 10  | 22.19.677.1 | AMD Radeon (TM) R9 380 Series | 1920x1080 | 1 | 0.14 ms | 65 mcs | 9 mcs |
| Windows 10  | 23.20.793.0 | Radeon (TM) RX 480 Graphics | 1920x1080 | 1 | 0.07 ms | 35 mcs | 6 mcs |
| Windows 10  | 23.21.13.8813 | GeForce GTX 560 Ti/PCIe/SSE2 | 1920x1080 | 1 | 0.12 ms | 55 mcs | 6 mcs |
| Windows 10  | 23.21.13.8813 | NVIDIA GeForce GTX 1070 | 1920x1080 | 1 | 0.05ms | 24 mcs | 3 mcs |
| Linux/GLX   | Mesa 17.0.7 | Intel(R) Ivybridge Mobile | 1920x1080 | 1 | 1.60 ms | 772 mcs | 51 mcs |
| Linux/GLX   | Mesa 17.2.6 | Intel(R) Haswell Mobile | 1366x768 | 1 | 0.54 ms | 512 mcs | 36 mcs |
| Linux/GLX   | Mesa 17.2.4 | Intel(R) HD Graphics 520 | 2560x1440 | 1 | 0.83 ms | 225 mcs | 16 mcs |
| linux | 4.5 (Core Profile) Mesa 18.3.3 | Mesa DRI Intel(R) Haswell Mobile | 3200x1800 | 1.6666666 | 1.96 ms | 339 mcs | 25 mcs |
| Linux       | 4.12.0-1-amd-staging | AMD VEGA10 | 1920x1080 | 1 | 0.21 ms | 100 mcs | 19 mcs |
| Linux       | Mesa 17.2.6 | AMD Radeon (TM) RX 480 Graphics | 1920x1080 | 1 | 0.25 ms | 119 mcs | 26 mcs |
| Linux       | 384.90 | GeForce GTX 860M/PCIe/SSE2 | 1920x1080 | 1 | 0.17 ms | 84 mcs | 14 mcs |
| macos 10.12 | 10.12.6 | Intel HD Graphics 4000 | 1440x771 | 1 | 0.33 ms | 297 mcs | 19 mcs |
| macos 10.12 | 10.12.6 | Intel HD Graphics 4000 | 2880x1685 | 1 | 1.38 ms | 284 mcs | 17 mcs |
| macos 10.13 | 10.13.2 | Intel(R) HD Graphics 530 | 1440x786 | 2 | 1.25 ms | 1104 mcs | 73 mcs |
| macos ?     | ?       | Intel Iris Pro | 1440x759 | 2 | 0.68 ms | 620 mcs | 44 mcs |
| macos 10.11 | 10.14.73 | Intel Iris Pro | 3440x1315 | 1 | 0.72 ms | 158 mcs | 10 mcs |
| macos 10.13 | 10.13.2 | AMD Radeon Pro 460 | 1440x786 | 2 | 0.36 ms | 319 mcs | 84 mcs |
| macos 10.12 | 10.12.6 | NVIDIA GeForce GT 650M | 2880x1685 | 1 | 1.43 ms | 293 mcs | 23 mcs |



### Old table data (deprecated)

| System      | Driver | Renderer | Resolution | Full-screen | Mega-pixel |
| ----------- | ------ | -------- | ---------- | ------------ | ------------------ |
| Linux/GLX   | Mesa 17.2.2 | Intel(R) HD 4600 (Haswell, 0x412) | 3840x2160 | 1.64 | 0.20 |
| Windows10   | 23.21.13.8813 | NVIDIA GeForce GTX 960 | 1920x1080 | 0.09 | 0.04 |

