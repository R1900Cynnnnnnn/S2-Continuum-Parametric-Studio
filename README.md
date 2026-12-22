# RIMLAB S2-Best 连续体机械臂参数化设计工作台（Parametric Design Studio）

纯前端零外部依赖（离线可直接双击打开）的刚柔耦合连续体机械臂参数化设计与力学映射工作台，配套 SolidWorks 2024 零干涉参数化母版与 Bambu Lab H3C 多材料打印规范。

## 本地随时一键打开
- **方式 1（零配置双击）**：直接双击仓库内的 `open_local.bat` 或 `index.html`，无需联网、无需启动后端服务，浏览器即开即用。
- **方式 2（本地 HTTP 服务）**：
  ```powershell
  python -m http.server 8790 --bind 127.0.0.1
  ```
  浏览器访问 `http://127.0.0.1:8790/`。

## 参数分级说明
1. **4 个核心力学调参（与 SolidWorks 全局变量 1:1 绑定）**：`Rw`（腰径 `6.10 mm`）、`Wall`（外壳壁厚 `1.68 mm = 4 圈`）、`H_gap`（自由腰隙 `3.00 mm`）、`R_col`（PLA 箍套半径 `3.56 mm`）。
2. **1 个中心穿线孔径参数**：`R_bore`（默认 `1.25 mm / Ø2.50`，适配官方 `Ø1.5 mm` 凯夫拉绳直穿，取消 PTFE 管）。
3. **2 个默认锁定的缩放基准参数**：`D_disk`（默认 `50 mm`）与 `L_free`（默认 `13.00 mm`），日常调刚度时保持锁定防误触，仅在设计变截面触手/缩比臂时点解锁使用。

## 仓库内容
- `index.html` / `S2_Parametric_Design_Studio.html`：零依赖参数化设计网页（支持单节映射、5 项 FDM 安全护栏、真实脱粘刚度预估、多节变截面整臂 Binary `.stl` 导出及 4 变量 SolidWorks 方程式导出）
- `open_local.bat`：Windows 一键本地打开脚本
- `S2_Final_Project_Master_Summary_and_Parameter_Report.md`：前期全部工作总账与 `S2-Best` 定版参数选型报告
