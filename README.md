# iQOO Neo9 · 3D 工程拆解实验室

一个单文件、可交互的 iQOO Neo9（红白魂）3D 工程拆解页面：按公开参数 1:1 建模，100 个零件沿 Z 轴分层装配，支持自由旋转、缩放、拆解/复原、点击零件查看工程档案。

## 在线体验

- GitHub Pages：<https://is-mu.github.io/iqoo-neo9-teardown/>
- 直接打开：下载 `index.html` 双击即可（需要联网加载 Three.js 与字体 CDN）

## 主要特性

- **100 个独立零件**：玻璃盖板、AMOLED 屏、屏下指纹、中框、主板、副板、骁龙 8 Gen 2、LPDDR5X、UFS 4.0、Q1 电竞芯片、电源管理、射频、影像模组、VC 均热板、双电芯、BMS、扬声器、马达、USB-C、SIM 卡座、天线 FPC、散热石墨、屏蔽罩、各类 IC / 滤波器件等。
- **高精度主板**：正面 6 层 HDI 走线、微过孔、焊盘 footprint（FCBGA / BGA-153 / QFN / LGA-40 / 晶振 / BTB）；背面独立 PCB 贴图（过孔阵列、缝合地孔环、去耦电容焊盘、探针测试点、光学定位点、DataMatrix 丝印）。
- **真实封装结构**：芯片背面为方形金属针脚 / 镀金焊盘（非圆球焊球），主副板、中框、电池、均热板等零部件均带有细节纹理与微结构。
- **流畅交互**：拖动旋转、上下拖看顶边/底边、滚轮或双指缩放、右键平移、点击零件聚焦、F 翻面、↑↓ 俯仰、双击复位、Tab 收起/展开面板。
- **单文件交付**：全部样式、脚本、贴图生成逻辑内联在 `index.html` 中；无构建步骤、无本地依赖。

## 本地运行

```powershell
# 克隆后直接打开 index.html，或启动一个静态服务器
python -m http.server 8080
```

然后访问 `http://localhost:8080/`。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面入口（GitHub Pages 使用，内容与原始中文文件名版本一致） |
| `iQOO Neo9 3D拆解实验室.html` | 同内容中文文件名版本，便于本地保存与识别 |
| `LICENSE` | PolyForm Noncommercial License 1.0.0 协议全文 |
| `README.md` | 项目说明 |

## 授权协议

Copyright (c) 2026 **Is-Mu** (<https://github.com/Is-Mu>)

本项目采用 **PolyForm Noncommercial License 1.0.0** 授权：

- 允许个人学习、研究、实验、业余项目及非营利组织在**非商业目的**下使用、修改与分发。
- **禁止任何形式的商业使用**，包括但不限于商业产品、付费服务、商业项目交付、商业展示或变现。
- 分发本项目或其修改版本时，必须附带本协议文本或协议链接，并保留 `Required Notice: Copyright 2026 Is-Mu (https://github.com/Is-Mu)` 版权声明。
- 如需商业授权，请通过 GitHub Issues 或仓库主页联系作者另行取得书面许可。

协议全文见 [LICENSE](./LICENSE)，官方文本：<https://polyformproject.org/licenses/noncommercial/1.0.0>

## 第三方依赖

- [Three.js 0.160.0](https://threejs.org/)（MIT License），通过 jsDelivr / cdnjs 加载。
- 字体 Noto Sans SC、Barlow Condensed（SIL Open Font License），通过字体 CDN 加载；加载失败时自动回退到系统字体。

> 本项目为个人非商业性质的工程可视化作品；iQOO、Neo9 等商标归其权利人所有，本项目与 vivo / iQOO 官方无关。