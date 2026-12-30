# PCB Virtual Multimeter / PCB 虚拟万用表

A zero-setup, browser-based virtual multimeter for Gerber files (JLCPCB/EDA). Features continuity beep testing, IPC-2221 current & voltage rating estimates, current density heat maps, and simulated wires/batteries.

一款基于浏览器、零设置的虚拟万用表，用于 Gerber 文件（JLCPCB/EDA）。支持通断蜂鸣测试、IPC-2221 载流与耐压估算、电流密度热图以及模拟导线和电池放置。

---

## Features / 功能特性

### 🔌 Continuity Beep Testing / 通断蜂鸣测试

Place red and black test probes on your PCB to check connectivity between points, with audible beep feedback.

在电路板上放置红黑表笔，检测各点间导通情况，并提供蜂鸣声反馈。

### ⚡ IPC-2221 Current & Voltage Rating Estimates / IPC-2221 载流与耐压估算

Estimate safe current carrying capacity and voltage ratings based on IPC-2221 standards.

基于 IPC-2221 标准，估算 PCB 走线的安全载流量与耐压值。

### 🌡️ Current Density Heat Maps / 电流密度热图

Visualize current density distribution across your PCB layout with color-coded heat maps.

使用颜色编码的热图，可视化 PCB 布局上的电流密度分布。

### 🔌 Simulated Wires & Batteries / 模拟导线与电池

Place simulated wires and batteries on your board to prototype and test circuit behavior.

在电路板上放置模拟导线和电池，以原型化并测试电路行为。

### 🖥️ Zero-Setup / 零设置

Runs entirely in the browser — no installation, no server, no configuration required. Just open `index.html` and start testing.

完全在浏览器中运行 — 无需安装、无服务器、无需配置。直接打开 `index.html` 即可开始测试。

---

## Usage / 使用方法

### English

1. Open the live demo: `https://hunter-ye1.github.io/pcb-virtual-multimeter/` (after GitHub Pages is enabled)
2. Or open `index.html` directly in your browser
3. Load a Gerber file exported from JLCPCB or your EDA tool
4. Place test probes on the board to check continuity
5. View current/voltage estimates and heat maps
6. Add simulated wires and batteries for circuit testing

### 中文

1. 打开在线演示：`https://hunter-ye1.github.io/pcb-virtual-multimeter/`（启用 GitHub Pages 后）
2. 或直接在浏览器中打开 `index.html`
3. 加载从 JLCPCB 或 EDA 工具导出的 Gerber 文件
4. 在电路板上放置表笔检测通断
5. 查看载流/耐压估算和热图
6. 添加模拟导线和电池进行电路测试

---

## File Structure / 文件结构

```
pcb-virtual-multimeter/
├── index.html        # Main application (single-file web app)
├── README.md         # This file (bilingual English/Chinese)
├── LICENSE           # MIT License
└── .gitignore        # Node.js gitignore template
```

---

## License / 许可证

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

本项目基于 MIT 许可证授权。详情请参阅 [LICENSE](LICENSE) 文件。

---

## GitHub Pages / GitHub Pages 部署

This repository is configured for GitHub Pages. The live site is served from `index.html` at:
- **English**: `https://hunter-ye1.github.io/pcb-virtual-multimeter/`
- **中文**: `https://hunter-ye1.github.io/pcb-virtual-multimeter/`

Enable GitHub Pages in **Settings → Pages** to publish the site.

在 **设置 → 页面** 中启用 GitHub Pages 以发布站点。

---

## Contributing / 贡献

Contributions are welcome! Please open an issue or submit a pull request.

欢迎贡献！请提交 issue 或 发起 pull request。

---

## Acknowledgments / 致谢

- Built for JLCPCB/EDA Gerber file analysis
- IPC-2221 standards for current and voltage ratings
- Open-source community tools and libraries
