# 型式總表（一型式一檔；左右岸同一型式，岸別只是鏡射）

箱涵共用（`tools/core/boxstd.py`）：開口每 20 m 各型式相同（由縫起算 牆柱 1.5｜開口 2.0｜1.5｜2.0｜1.5｜4.0｜1.5｜4.5｜1.5）；牆柱（含開口梁）配筋各型式同 D-1；頂板、底板、牆身配筋各依型式依據。
擋土牆、排水溝目前只有單一岸別資料驗證過，遇另一岸資料需確認鏡射。新增型式步驟見 docs/共用核心與型式設定.md。

| 型式 | 判定（K3／點數） | 設定 `tools/specs/` | 筆記 | 配筋（編號 2~4） |
|---|---|---|---|---|
| TYPE D 箱涵 | K3＝D*（含 DO） | `box_D.py`（D、DR、DO） | TYPE_D箱涵.md | D-1 |
| TYPE A 箱涵 | K3＝A，18 點 | `box_A.py`（A） | TYPE_A箱涵.md | S16-023（沿用 D-1 程式＋prof） |
| TYPE B 箱涵 | K3＝B，22 點（頂板懸臂） | `box_B.py`（B） | TYPE_B箱涵.md | 依據已到，程式待建 |
| TYPE C4 擋土牆 | K3＝C4，12 點 | `wall_C4.py`（C4） | TYPE_C4擋土牆.md | 無 |
| TYPE E1 擋土牆（L 型） | K3＝E1，8 點 | `wall_E1.py`（E1） | TYPE_E1擋土牆.md | S17-015；2、3、4 |
| TYPE E2 擋土牆（L 型＋牆頂 U 溝） | K3＝E2，12 點 | `wall_E2.py`（E2） | TYPE_E2擋土牆.md | S17-015；2、3 |
| TYPE F2 擋土牆（懸臂版、牆頂埋路面下） | K3＝F2，8 點 | `wall_F2.py`（F2） | TYPE_F2擋土牆.md | S17-015；2、3 |
| TYPE A1 擋土牆（重力式） | K3＝A1，6 點 | `wall_A1.py`（A1） | TYPE_A1擋土牆.md | 本體無筋；13φ@30 剪力筋 |
| 排水溝 | K3＝UA/UB/CA/CB | `ditch.py`（DITCH） | 排水溝.md | 無 |

引擎：箱涵 box_core.py；擋土牆 build_wall_m.py（配筋 rebar_wall_m.py、3D rebar3d_wall.py）；排水溝 build_ditch_m.py。`python -I tools/build.py --list` 列已建立型式。
