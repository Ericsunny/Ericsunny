<img align="right" width="32%" src="./assets/optics.svg" alt="相机镜头、滤光片与图像传感器分解示意图">

# Ericsunny

**嵌入式 Linux 驱动开发 · BSP / Camera**

研二在读，寻找 2026 秋至 2027 春的实习机会。

### [RK3568 MIPI 相机驱动与事件录像](https://github.com/Ericsunny/rk3568-camera-driver)

**OV8858**　用 C 编写 V4L2 传感器驱动，修复 `TRY_FMT` 意外改变采集分辨率的问题。

**IMX415**　ISP 主路负责 1080p30 编码和 RTSP 预览，副路检测到人员后触发事件录像。

[驱动源码](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/driver/ov8858_sm/ov8858_sm.c) · [排障记录](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/docs/stability/kernel-issues.md) · [录像架构](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/docs/improvement/entrance-delivery.md) · [实板数据](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/evidence/2026-12-12-entrance-delivery/README.md)

### 其他项目

**[EdgeScope](https://github.com/Ericsunny/EdgeScope)**　用 C++17 采集 Linux 进程和硬件指标，追踪视频帧延迟。

**[i.MX6ULL 环境控制终端](https://github.com/Ericsunny/smarthome-imx6ull)**　分线程采集温湿度和光照，避免单个传感器超时拖慢其他采集。

**[Embedded Linux Bench](https://github.com/Ericsunny/embedded-linux-bench)**　用 16 道工单和一项 GDB 实操评测大模型的排障能力。
