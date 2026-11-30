# 科研数据图表生成与编辑（SDCE）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：把"完整严谨"拆成工具调用、代码骨架、自检命令与填满的账本样例。示例值仅演示**填写粒度**，真实案例必须用材料实际内容替换。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("matplotlib", "pandas", "cairosvg", "PIL"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("inkscape", "rsvg-convert", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
按探测结果选路径；无某工具时用备选并在 `uncertainties` 写明，不假报已核验。

## 1. 最小代码骨架：源数据台账 → 数据绑定 → 可编辑图表
关键点：图上每个数值来自 data_ledger 一行；data_binding 记坐标/刻度/对数轴/分组映射；legend_map 逐项核对分类与配色；改数据可重绘。
```python
import json, os
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

ledger = json.load(open("/app/work/data_ledger.json", encoding="utf-8"))
# ledger: [{"id","x","y","unit","condition","source_anchor"}]
bind = json.load(open("/app/work/data_binding.json", encoding="utf-8"))
# bind: {"x_col":"x","y_col":"y","xlabel":"...","ylabel":"...","log_y":false,"group_by":null}
xs = [r[bind["x_col"]] for r in ledger]
ys = [r[bind["y_col"]] for r in ledger]
fig, ax = plt.subplots(figsize=(bind.get("w_in", 6.4), bind.get("h_in", 4.8)))
ax.plot(xs, ys, marker="o", label=bind.get("series_label", "data"))
ax.set_xlabel(bind["xlabel"]); ax.set_ylabel(bind["ylabel"])
if bind.get("log_y"): ax.set_yscale("log")
if bind.get("xlim"): ax.set_xlim(*bind["xlim"])
if bind.get("ylim"): ax.set_ylim(*bind["ylim"])
if bind.get("series_label"): ax.legend()
os.makedirs("/app/output", exist_ok=True)
fig.savefig("/app/output/chart.svg")   # 矢量、文字可选、可编辑
fig.savefig("/app/output/chart.png", dpi=300)
fig.savefig("/app/output/chart.pdf")
plt.close(fig)

```
**硬错误防线**：数值/单位逐字来自 ledger，不改不补不换单位；图例项数 == 分类数；对数轴/刻度有材料依据；SVG 文字可编辑、数据可替换。

## 2. 填满的账本样例（演示粒度；真实案例按材料替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "SDCE",
  "artifacts": {
    "editable_source": "/app/output/chart.svg",
    "export": [
      "/app/output/chart.pdf",
      "/app/output/chart.png"
    ],
    "source_map": "data_ledger.json + data_binding.json + legend_map.json"
  },
  "evidence_map": {
    "pt-1": {
      "claim": "样本 A 在 25℃ 的产率 62%",
      "value": 62,
      "unit": "%",
      "condition": "25℃",
      "source_anchor": "materials[0].csv 第2行 yield 列"
    },
    "pt-2": {
      "claim": "样本 B 在 25℃ 的产率 78%",
      "value": 78,
      "unit": "%",
      "condition": "25℃",
      "source_anchor": "materials[0].csv 第3行 yield 列"
    }
  },
  "export_checks": {
    "format": "SVG/PDF/PNG（实际导出）",
    "resolution": "PNG 300 dpi（实测）",
    "font": "字体名+嵌入情况（探测）",
    "color": "RGB（实测）",
    "linewidth": "最小线宽 pt（实测）"
  },
  "usage_gain_evidence": {
    "baseline": "基础 Agent 照文字估数值画图，单位/对数轴易错且不可重绘",
    "quality_delta": "先锁 data_ledger 再按 binding 数据驱动绘制，逐点可回链",
    "verification": "data_ledger.json 每点含 source_anchor；chart.svg 改数据可重绘"
  },
  "uncertainties": [],
  "human_review_items": [],
  "change_log": [
    {
      "step": 1,
      "action": "抽取真实数值表并逐点锚定来源",
      "reason": "保证数值与单位正确"
    }
  ]
}
```
账本条目须**逐项覆盖**主产物要素，`source_anchor` 指回材料页/段/表行；`export_checks` 用探测实测值填写，不留空、不臆测。

## 3. 产物级自检（不是只查 result.json 字段）
```python
import json, os
L = json.load(open("/app/work/data_ledger.json", encoding="utf-8"))
M = json.load(open("/app/output/result.json", encoding="utf-8"))["evidence_map"]
assert len(L) >= 2, "数据点过少"
for r in L:
    assert "source_anchor" in r and r["source_anchor"], "数据点缺来源: " + str(r.get("id"))
for f in ("chart.svg","chart.pdf","chart.png"):
    p = "/app/output/"+f
    assert os.path.exists(p) and os.path.getsize(p) > 500, f + " 缺失或过小"
svg = open("/app/output/chart.svg", encoding="utf-8", errors="ignore").read()
assert "<text" in svg or "<tspan" in svg, "SVG 无可编辑文字"
print("产物级自检 PASS：点数", len(L), "证据条目", len(M))

```
再运行一次 `python scripts/verify_result.py /app/output/result.json`（作品内实际路径），两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 凭文字描述估数值画图 → 每个数值必须来自 data_ledger 一行并带 source_anchor。
- 对数轴/刻度随手设 → 按材料依据写入 data_binding 并说明。
- 图例颜色与分类数不符 → legend_map 逐项核对，数量一致。
- 只给位图 → 必须交可编辑 SVG + 数据脚本，改数据可重绘。
- 导出参数未实测写"合规"→ export_checks 用探测/文件实测值填。

通用反模式：用占位符冒充真实内容；把无法判断写成事实；声称不存在的 benchmark 分数或软件状态；输出只有位图不可编辑；导出参数未实测却写"合规"。
