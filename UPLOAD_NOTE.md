# 大文件说明 / Large Files

本仓库 V1.0 已包含：

- `README.md` / `OPERATION_MANUAL.md` / `VERSION` / `RELEASE_NOTES.md`
- `grain_pest_digital_twin_equations.md`

完整可运行程序（体积较大）请从发布协作目录同步，或在本地使用下列文件名放置：

| 文件 | 说明 |
|------|------|
| `grain_pest_digital_twin.html` | 浏览器交互主程序（约 30KB） |
| `grain_pest_dt_prototype.py` | Python 仿真原型（约 17KB） |
| `example_depth_temp_rh_log.csv` | 26 天多层温湿度示例（约 44KB） |

若你在本机 Grok 项目目录已有上述文件，可直接：

```bash
git clone https://github.com/ebvlihongyuan/grain-warehouse-pest-digital-twin-v1.git
cd grain-warehouse-pest-digital-twin-v1
# 将本地 artifacts 中的 html / py / csv 复制到本目录后
git add grain_pest_digital_twin.html grain_pest_dt_prototype.py example_depth_temp_rh_log.csv
git commit -m "Add interactive app and data V1.0"
git push
```

运行说明见 [OPERATION_MANUAL.md](./OPERATION_MANUAL.md)。
