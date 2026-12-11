# 型式設定（一型式一檔）

**左右岸同一型式只算一個**：岸別（臨河側方向）由幾何判定得出，只作鏡射參數（支距正負、尺寸鏈／字左右、點號方向）。DO 內縮、斜牆等由點位幾何自然得出者不列為型式差異。
**箱涵共用（各型式相同，`tools/core/boxstd.py`）**：開口每 20 m 各型式相同（由縫起算 牆柱 1.5｜開口 2.0｜1.5｜2.0｜1.5｜4.0｜1.5｜4.5｜1.5，使用者 2026-12-03）；牆柱（含開口梁）配筋各型式相同，同 TYPE D-1（使用者 2026-12-03）。其他部位配筋依各型式依據。

※ 擋土牆、排水溝引擎目前只有單一岸別的資料驗證過；遇到另一岸資料時需確認鏡射是否正確。
※ 擋土牆引擎 build_wall_m.py 依型式設定的 `draw` 出圖（2026-12-04）：新增擋土牆型式＝specs/wall_X.py（geo_roles＋draw）＋筆記，不改引擎；共用輔助 specs/_wall.py（基樁判定、ψ、% 超高路面）。擋土牆配筋圖 `build.py … --rebar-only` → tools/rebar_wall_m.py（型式設定 `rebar`：kind E／F、號數間距、腳長、氣球方向）；3D `--3d` → tools/rebar3d_wall.py。`--range=起-訖`（里程 m）只取範圍內斷面分頁。相鄰多段（不同型式／測量檔）整合一份：tools/merge_wall_sets.py。

| 型式 | 設定檔 `tools/specs/` | 引擎 | 筆記 | 配筋（編號 2~4） | 角色點判定 |
|---|---|---|---|---|---|
| TYPE D 箱涵（左岸 2K+280~、右岸 R1K+809~，含 DO） | `box_D.py`（別名 D、DR、DO） | box_core.py | TYPE_D箱涵.md | TYPE D-1 | 幾何 |
| TYPE B 箱涵（目前右岸 R1K+265.6~317；頂板懸臂、臨路側台階） | `box_B.py`（B） | box_core.py | TYPE_B箱涵.md | 依據已到（見筆記），程式待建 | 幾何 |
| TYPE A 箱涵（目前左岸 L1K+755~） | `box_A.py`（A） | box_core.py | TYPE_A箱涵.md | 設計 S16-023（沿用 D-1 程式＋prof） | 幾何 |
| TYPE C4 擋土牆 | `wall_C4.py`（C4） | build_wall_m.py | TYPE_C4擋土牆.md | 無 | 幾何 |
| TYPE E1 擋土牆（目前左岸 L0K+250~；L 型、牆背斜面、基樁） | `wall_E1.py`（E1） | build_wall_m.py | TYPE_E1擋土牆.md | 2（rebar_wall_m.py，S17-015）；3 要求時才出；4 rebar3d_wall.py | 幾何 |
| TYPE E2 擋土牆（目前左岸 L0K+670~；E1＋牆頂 U 型溝、集水井） | `wall_E2.py`（E2） | build_wall_m.py | TYPE_E2擋土牆.md | 2（rebar_wall_m.py，S17-015）；3 要求時才出；4 rebar3d_wall.py | 幾何 |
| TYPE F2 擋土牆（目前左岸 L0K+670~；懸臂版＋斜段、牆頂埋路面下） | `wall_F2.py`（F2） | build_wall_m.py | TYPE_F2擋土牆.md | 2（rebar_wall_m.py，S17-015）；3 要求時才出；4 rebar3d_wall.py | 幾何 |
| TYPE A1 擋土牆（目前左岸 L0K+235~250；重力式、無筋） | `wall_A1.py`（A1） | build_wall_m.py | TYPE_A1擋土牆.md | 免配筋（只出編號 1） | 幾何 |
| 排水溝 UA/UB/CA/CB | `ditch.py`（DITCH） | build_ditch_m.py | 排水溝.md | 無 | 點號角色表（見筆記） |

`python -I tools/build.py --list` 可列出目前已建立的型式。

## 新增型式（只加一份，不動其他）
1. 判讀測量資料（CLAUDE.md 判讀規則），先確認是否只是既有型式的另一岸（鏡射）——是的話不必新增。
2. 在 `tools/specs/` 新增 `<型式>.py`：
   - `geo_roles(P)`：依斷面幾何把點對到標準角色名（用 `core/geo.py` 的 `Roles`、`structural`、`detect_consistent`），**不可依點號名稱**；各分頁須一致。
   - `match(wb)`：K3／形狀符合才回傳引擎用設定；箱涵設定欄位見 docs/共用核心與型式設定.md（可複製 `box_A.py` 或用 `box_D.make_spec()`）。
   - `SPEC = dict(key, label, engine, order, alias, doc, match)`。
3. 在 `docs/型式/` 新增同名筆記，**一型式一份、不混搭**：點位意義與判定規則、圖面特例、配筋依據（設計圖號、配筋表、與測量差異）、待確認都寫在這份；保護層、彎鉤、排列等共用規則只引用 docs/配筋共用規則.md，筆記只寫差異。並在上表加一列。
4. `python -I tools/build.py <測量.xlsm> <前綴> --pdf` 自查；有配筋依據才在設定檔掛 `rebar`：`dict(draw, calc, qty="<計算表程式>.py", rebar3d="<3D程式>.py", label="<型式名>", basis)`，引擎依此呼叫，不必改 build_box.py（不可把 D-1 配筋套到其他型式，除非使用者指定）。
5. 跑回歸 `tools/regress/run.sh`，確認其他型式輸出不變。

> 保護層、彎鉤、綁紮順序與並排／堆疊等共用規則見 docs/配筋共用規則.md；型式筆記只寫差異。
