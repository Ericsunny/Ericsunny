<img src="./assets/optics.svg" width="100%" alt="Ericsunny · Embedded Linux · BSP &amp; Camera Drivers">

<p align="center">
  研二 · 寻找<strong>驱动实习</strong> · 2026 秋–2027 春 &emsp;
  <a href="mailto:sunxiaoyinjust@163.com">sunxiaoyinjust@163.com</a>
</p>

## <img src="./assets/camera.svg" width="26" height="26" align="absmiddle" alt=""> RK3568 相机系统

**OV8858**　用 C 编写 V4L2 传感器驱动，修复 `TRY_FMT` 意外改变采集分辨率的问题。

**IMX415**　ISP 主路负责 1080p30 编码和 RTSP 预览，副路检测到人员后触发事件录像。

[仓库](https://github.com/Ericsunny/rk3568-camera-driver "项目主页") / [驱动](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/driver/ov8858_sm/ov8858_sm.c "OV8858 驱动源码") / [排障](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/docs/stability/kernel-issues.md "格式协商与停流错误") / [架构](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/docs/improvement/entrance-delivery.md "IMX415 录像架构") / [实测](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/evidence/2026-12-12-entrance-delivery/README.md "RK3568 实板测试数据")

## <img src="./assets/layers.svg" width="26" height="26" align="absmiddle" alt=""> 其他项目

**[EdgeScope](https://github.com/Ericsunny/EdgeScope)**　用 C++17 采集 Linux 进程和硬件指标，追踪视频帧延迟。

**[i.MX6ULL 环境控制终端](https://github.com/Ericsunny/smarthome-imx6ull)**　分线程采集温湿度和光照，避免单个传感器超时拖慢其他采集。

**[Embedded Linux Bench](https://github.com/Ericsunny/embedded-linux-bench)**　用 16 道工单和一项 GDB 实操评测大模型的排障能力。
