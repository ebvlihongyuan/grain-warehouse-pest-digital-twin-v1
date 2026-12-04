# 粮仓虫害多物理场数字孪生 V1.0

**Grain Warehouse Pest Multi-Physics Digital Twin**

通过多物理场数字孪生技术，建立粮仓虫害与温度、水分、通风的关系模型，并集成通风控制（连续 / 间歇 / 温差自动启停）、磷化氢熏蒸与氮气气调的快速预演。

---

## 快速开始

### Web 交互版（推荐）

1. 克隆或下载本仓库  
2. 用浏览器直接打开 `grain_pest_digital_twin.html`  
3. 无需服务器与依赖（图表需访问 Chart.js CDN）

### Python 版

```bash
pip install numpy matplotlib
python grain_pest_dt_prototype.py
```

---

## 主要能力

- **2D 热湿耦合网格**（浅圆仓 / 立筒仓 / 平房仓）
- **6 种害虫**：米象、玉米象、谷蠹、赤拟谷盗、锈赤扁谷盗、锯谷盗
- **入库指标**：水分、粮温、容重、破碎率
- **CSV 多层温度 + 湿度** 时间序列同化
- **通风控制**：连续 · 间歇定时 · 温差自动启停（可限夜间）
- **风机运行时数 / 占空比** 能耗对比
- 磷化氢 Ct、氮气低氧（简化）
- 2D 仓型轮廓场 + 简化 3D 等距视图

---

## 文件说明

| 文件 | 说明 |
|------|------|
| `grain_pest_digital_twin.html` | 浏览器交互主程序 |
| `grain_pest_dt_prototype.py` | Python 算法原型 |
| `grain_pest_digital_twin_equations.md` | 简化方程与参数 |
| `OPERATION_MANUAL.md` | **完整使用说明手册** |
| `example_depth_temp_rh_log.csv` | 多层温度+湿度示例 |
| `example_depth_temp_log.csv` | 仅温度示例 |
| `VERSION` | V1.0 |

详细操作步骤、CSV 格式、通风规则与常见问题见：

**[OPERATION_MANUAL.md](./OPERATION_MANUAL.md)**

---

## 通风控制一览

| 模式 | 规则 |
|------|------|
| 连续 | q>0 全程开（可限夜间 20:00–08:00） |
| 间歇 | 周期内前 t_on 小时开（默认 8h/16h） |
| 温差自动 | 粮温-环境温 ≥ ΔT_on 开，≤ ΔT_off 关 |

---

## 声明

本项目为研究与教学演示原型。参数来自文献典型范围，实际储粮与熏蒸决策须结合本地品种、仓型、抗性监测与法规要求进行标定。不构成商业决策的唯一依据。

---

**V1.0** · 2026-12-04 · 粮仓虫害多物理场数字孪生
