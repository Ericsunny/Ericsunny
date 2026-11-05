## 你好,我是 Ericsunny 👋

**嵌入式 Linux 驱动方向 · 研二在读 · 找 BSP/Camera 驱动实习(2026 秋 ~ 2027 春)**

熟悉 Linux 内核驱动开发(V4L2/media/字符设备/平台驱动/设备树)、MIPI CSI-2 相机子系统 bring-up、用户态 C 与多线程编程;习惯用数据说话——每个结论都有对应的测量方法。

### 🔭 主项目

- **[RK3568 MIPI 相机子系统 Bring-up](https://github.com/Ericsunny/rk3568-camera-driver)** — OV8858 V4L2 驱动与 bring-up、IMX415 ISP / OV8858 CIF 双摄、故障定位与事件录像。查看[启动 panic 原始日志](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/evidence/2026-10-27-上电调试/boot3-camera-in-panic.log)、[对焦前后图](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/evidence/m1/focus_3way.png)和[验证边界](https://github.com/Ericsunny/rk3568-camera-driver/blob/main/docs/39-交接快照与任务队列.md)。历史零拷贝实验输入和输出均为 native;camd 的 --npu-native 仅输入 native、evrec 为拷贝路径。仓库 31 份 Markdown(30 份编号文档 + manifest)、200+ commits。
- **[i.MX6ULL 智能安防系统](https://github.com/Ericsunny/smarthome-imx6ull)** — 八类外设驱动(GPIO/I2C/SPI/PWM/中断)从零编写 + Qt 上位机,人脸识别考勤联动,整机演示验收

### 🛠 技术栈

`C` `Linux Kernel Driver` `Device Tree` `V4L2/media controller` `MIPI CSI-2` `DMA-BUF` `Rockchip BSP` `Qt` `Git` `Python`

### 📮 联系

邮箱见 GitHub 主页 · 简历与更多细节欢迎邮件索取
