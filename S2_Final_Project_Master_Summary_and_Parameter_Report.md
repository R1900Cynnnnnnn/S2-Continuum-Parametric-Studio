# RIMLAB 高抗扭刚柔耦合连续体机械臂（S2-Best）前期工作总账与定版参数选型报告

> **归档日期**：2026-12-22  
> **适用对象**：RIMLAB `PLA Basic + TPU 95A HF` 双材料刚柔耦合连续体机械臂（9 盘 8 节单段 `H = 131.0 mm` / 整臂 3 段 27 节 `H = 441.0 mm`）  
> **实机平台**：Bambu Lab H3C（0.4 mm 喷嘴，Swaptek™ 多头直切 + PETG EasyPeel 易拆支撑）× 9× Dynamixel XM430-W350-T 舵机

---

## 一、简短报告：当前 `S2-Best` 9 盘实打样本为什么选择这套参数？

### 1.1 定版几何参数总表（`S2-Best Ø2.50 mm`）

| 参数符号 | 物理含义 | 定版数值 | 核心工程决策依据 |
| :--- | :--- | :---: | :--- |
| **`Rw`** | 外壳腰部外半径 | **`6.10 mm`** | 比旧基线 `M23 (5.86)` 加粗 `+0.24 mm`，因极惯性矩 $J \propto R^4$，仅微调腰径即可让真实脱粘态抗扭刚度 `kt` 提升 **`+13%`**，同时保持弯扭比 `kt/kb = 1.704`（原论文 `B0` 仅 `0.711`）。 |
| **`Wall`** | 外壳 TPU 壁厚 | **`1.68 mm`** | **精确等于 `4 × 0.42 mm` 喷嘴整数圈线宽**。前期复盘证实：`1.60 / 1.62 / 1.64 mm` 低于单圈线宽的微调会被切片器抹平；按 `0.42 mm` 整数圈（3 圈 `1.26` / 4 圈 `1.68` / 5 圈 `2.10`）步进，切片零量化损失，手感与仿真完全对齐。 |
| **`H_gap`** | 中段自由腰隙 | **`3.00 mm`** | **精确等于 `15` 层（`0.20 mm` 层高）**，给出清晰的无碰撞单节弯角（`24.9°`，9 盘整段可弯 `~200°`）与高轴压刚度 `kz`，防止悬臂受压塌陷。 |
| **`R_col`** | 外置 PLA 箍套外半径 | **`3.56 mm`** | 在不切断官方 CoLI 6 瓣水滴槽根部（`R = 3.62 mm`）的前提下最大化 PLA 承载截面；箍套抗弯截面模量高达 **`30.7 mm³`**（早期实心细柱 `4.58 mm³` 的 **`6.7 倍`**），彻底消除 Z 向层间脆断风险；底座外扩至 `R = 5.56 mm` 与 TPU 外壳 `38.5°` 交吻面点对点齐平（`0.000000 mm³` 零重叠），消灭内腔悬空平顶。 |
| **`R_bore`** | 中心直通穿线孔半径 | **`1.25 mm` (`Ø2.50`)** | 经首层实打验证：原 `Ø1.80 mm` TPU 孔收缩后无法穿过官方 CoLI **`Ø1.5 mm` Kevlar 凯夫拉绳**；取消 PTFE 衬管、扩孔至 `Ø2.50 mm` 并配合 `xy_hole_compensation = 0.15` + `elefant_foot_compensation = 0.15`，655 层 G-code 实测最小喷嘴半径 `1.586~1.598 mm`，H3C 实打 100% 顺畅穿线。 |
| **`R_shaft`** | 连续 TPU 铆芯外半径 | **`2.15 mm`** | 保证中心孔外围 TPU 芯壁厚为 **`0.90 mm > 2 圈线宽 (0.84 mm)`**，防拉裂且满足无支撑稳定成型。 |
| **端盘/中盘锁止** | `39°` 沉头蘑菇头 / `38°` 菱形死锁 | `R_head = 3.36 mm` | 因 `PLA–TPU` 化学平贴剥离强度仅 `0.2~0.5 MPa` 必脱层，两端采用 `39°` 倒锥沉头铆钉（单端防拔干涉体积 `> 31 mm³`）、共享中间盘采用 `38°` 全埋菱形双锥，就算化学粘接 `= 0` 也绝不拔脱；且斜角均 `< 42°` 实现 100% 无支撑打印。 |
| **标准接口孔** | 端盘对接孔 + 外圈驱动绳孔 | `3×Ø2.90 @ PCD Ø32` + `9×Ø2.50 @ PCD Ø42` | 100% 兼容最新机械臂端面连接规范与官方 CoLI 9 绳驱动排布。 |

### 1.2 力学性能标定结果（`h = 0.40 mm` 细网格 3D FEA，对照官方实心沙漏 `B0`）

| 评估状态 | 弯曲刚度 `kb` (N·mm/rad) | 扭转刚度 `kt` (N·mm/rad) | 弯扭比 `kt / kb` | 轴压刚度 `kz` (N/mm) | 说明 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **官方基准 `B0`（实心 TPU 沙漏）** | `420.6` | `299.2` | `0.711` | `63.3` | 抗扭偏弱、无中心穿线孔 |
| **`S2-Best` 理想绑定态（Bonded FEA）** | `525.8` (`+25.0%`) | `694.2` (`+132.0%`) | `1.320` (`1.86×`) | `94.6` (`149%`) | 初始打印未磨合态上限 |
| **`S2-Best` 真实脱粘态（Unbonded FEA）** | **`355.1`** (`-15.6%`) | **`605.0`** (`+102.2%`) | **`1.704`** (`2.40×`) | **`47.2`** | **首次大弯角磨合（听见一次性正常脱粘响声）后的真实稳定工作刚度**：抗扭仍超 `B0` 两倍以上，弯扭比达 `2.40×`！ |

---

## 二、前期全部工作全链路总览（从 0 到 1 里程碑与关键排雷）

### 阶段 1：第一性原理审计与红线固化
- **官方 CoLI 开源基线实测**：直接测量 `CoLI/CAD/Continuum_robot/` 原始 STL，锁定 `Ø50 × 3.0 mm` 圆盘、`13.0 mm` 净空、`16.0 mm` 节距、`R = 3.62..11.00 mm (±12.5°, R1.00)` 六瓣水滴槽、`9×Ø2.50 @ PCD Ø42` 与 `Ø1.5 mm` Kevlar 绳。
- **淘汰废案与红线确立**：量化淘汰了平贴细柱 `SymU62`（剥离脱层 + 柱尖脆断 `SF_Z=0.36`）、细颈燕尾 `Round2`（`SF_Z=0.10`）、免组装球窝 `V5A/V5B`（27 节累积 `7.56 mm` 背隙 + 悬空套索堵孔）、偏心花瓣间穿线（90° 弯曲产生 `±12.6 mm` 夹爪误开合）以及 `60D/64D TPU`（塌盘+卡 AMS）和 `TPU-CF`（磨断裸绳）；锁定 **`100% 上下/左右镜像对称 (pivZ = 0.000 mm)`** 与 **`PLA Basic + TPU 95A HF` 几何机械互锁**。

### 阶段 2：三大对称互锁架构选型（`S1 / S2 / S3`）与 9 合 1 实打取证
- 提出并仿真对比了 `S1`（华夫格锁笼）、`S2`（贯通蘑菇铆芯+外置厚壁 PLA 箍套）、`S3`（6 股穿盘拉筋），打印 `3×3` 9 合 1 实测盘。
- **关键实打破案（打印物理铁律）**：
  1. 实打取证证实 **`interlocking_beam = 1`（微梁互锁）** 是底面花瓣锯齿烂边、双喷头刮蹭黑蓝焦糊及按压碎裂异响的元凶 → **永久强制关闭 `interlocking_beam = "0"`**；
  2. 开启 **`reduce_crossing_wall = "1"`（避免跨越外壁）** + `TPU 220°C` + 扩孔，彻底根治中心孔漏料堵孔；
  3. 排查出早期 `M23/R1/T3/T3L` 手感差异小与排序反转的两大物理根因：**粗体素锯齿反转 (`h=0.50 → 0.40 mm`)** + **低于喷嘴单圈线宽 (`0.42 mm`) 的微调被切片器抹平**。

### 阶段 3：拓竹 Bambu Lab H3C 原生切片母版与 9 盘实样打通
- 基于用户 H3C 实机导出永久三料母版 `H3C_native_3mat_template.3mf`，配置 **PETG 0.00 mm EasyPeel 易拆支撑 + `support_expansion = 2.5 mm` 锯齿易撕边** + 腔内屏蔽柱 `INTERNAL_SUPPORT_BLOCKER`。
- 交付并通过 Bambu Studio 2.9.2 CLI 实切与 655 层 G-code 审核的 **9 盘（8 节）单打/三连打 `.3mf`**（`1×` 耗时 `10h54m`，`3×` 耗时 `25h03m`；水密流形，`PLA ∩ TPU` 布尔重叠 `0.000236 mm³` 零实质重叠）。
- **首件 9 盘实样已在 H3C 顺利打通成型**：`Ø2.50` 中心孔、6 瓣花瓣、`3×Ø2.90 + 9×Ø2.50` 孔位与 PETG 支撑拆件均干净达标。

### 阶段 4：原生 SolidWorks 2024 参数化多实体 CAD（单体 + 9 盘双版本）
- 按真实机械工程师规范重构两套独立参数化零件（全部使用 SolidWorks 原生中文默认命名、仅 **4 个核心全局变量 `Rw / Wall / H_gap / R_col`**、人类画法三角形+原生 `R1.00` 圆角花瓣、`Convert Entities` 0.000 mm 零缝隙贴合、0 自动标注）：
  - **单体 1 节 (`H=19.0 mm`)**：`10/10` 全黑完全定义、`4` 干净实体、`6/6` 对 `0.000000 mm³` 零干涉、`0` 红叉、SolidWorks 导出 STL 经 H3C 实切 `rc=0`（`MinBoreR=1.601 mm, BoreIn=0, CavSup=0`）；
  - **9 盘 8 节 (`H=131.0 mm`，线性阵列架构)**：`16/16` 全黑完全定义、`11` 干净实体、`55/55` 对 `0.000000 mm³` 零干涉、`0` 红叉、SolidWorks 导出 STL 经 H3C 实切 `rc=0`（`MinBoreR=1.586 mm, BoreIn=0, CavSup=0`）。

### 阶段 5：离线零依赖参数化设计网页工作台（`S2_Parametric_Design_Studio.html`）
- 极简工程界面，支持单节结构↔力学实时映射、5 项实时 FDM 安全护栏、真实脱粘态刚度预估、多节变截面整臂（圆柱/触手/倒锥/沙漏）Binary `.stl` 直接导出、以及与 SolidWorks 1:1 对应的 4 变量 `S2_Equations.txt` 一键复制与外部文件联动。
- **独立审查结果**：200 点随机全参数域压力测试 **`0 NaN / 0 负值`**、4 主参数严格单调性 PASS、Binary `.stl` 导出三角面有限值 0 错误、零外部 CDN 依赖（纯离线单文件随时本地打开）、全 3 标签页实时浏览器 0 报错。

---

## 三、核心交付文件索引地图

| 交付类别 | 绝对路径 | 状态 |
| :--- | :--- | :---: |
| **单体 SolidWorks 参数化母版** | `D:\skd_courses\inde_research\RIMLAB\soft-joint-step2\baseline_arm_xm430\SolidWorks_Native_S2_Final\S2_Unified_MultiBody_FullyDefined.SLDPRT` | ✅ 10/10全黑·0干涉·0红叉·H3C实切通过 |
| **9 盘 SolidWorks 线性阵列母版** | `D:\skd_courses\inde_research\RIMLAB\soft-joint-step2\baseline_arm_xm430\SolidWorks_Native_S2_Final\S2_9Disk_8Joint_Unified_FullyDefined.SLDPRT` | ✅ 16/16全黑·0干涉·0红叉·H3C实切通过 |
| **H3C 9 盘单打 `.3mf` (`10h54m`)** | `D:\skd_courses\inde_research\RIMLAB\soft-joint-step2\single_joint\forinderesearch_core_and_routing\s2_best_9disk_benchmark\S2_Best_9Disk_1x_H3C_FINAL.3mf` | ✅ 实打通过 |
| **H3C 9 盘三连打 `.3mf` (`25h03m`)** | `D:\skd_courses\inde_research\RIMLAB\soft-joint-step2\single_joint\forinderesearch_core_and_routing\s2_best_9disk_benchmark\S2_Best_9Disk_3x_H3C_FINAL.3mf` | ✅ 655层审计通过 |
| **参数化设计网页工作台** | `D:\skd_courses\inde_research\RIMLAB\soft-joint-step2\single_joint\forinderesearch_core_and_routing\s2_final_optimal\S2_Parametric_Design_Studio.html` | ✅ 200点压测通过·已上GitHub |
| **全局项目记忆单点真值库** | `D:\skd_courses\inde_research\RIMLAB\RIMLAB_PROJECT_MEMORY.md` | ✅ 实时同步 |
| **硬件控制（9× XM430 控制台）** | `D:\skd_courses\inde_research\RIMLAB\soft-joint-step2\baseline_arm_xm430\xm430_arm_console_web.py` | ✅ 9/9 在线就绪 |
