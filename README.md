# 大埔施工圖（Claude Code 專案）

1. 安裝 Python 3（勾 Add to PATH）：`pip install openpyxl matplotlib`；計算表重算（編號 3）另需 LibreOffice（沒裝也能產出，Excel 開啟時重算）。
2. 在此資料夾執行 `claude`；Claude 自動讀 `CLAUDE.md`，其餘筆記在 `docs/` 需要時才讀。
3. 給測量資料：「判讀 D:\測量\xxx.xlsm」或 `/測量資料 <路徑>`。

| 位置 | 內容 |
|---|---|
| CLAUDE.md | 核心規則＋筆記索引 |
| docs/、docs/型式/ | 主題筆記；一型式一份（總表 docs/型式/README.md） |
| tools/ | `build.py` 單一入口、`core/` 共用、`specs/` 型式設定、`regress/` 回歸測試 |
| data/ | 範例底檔、測試斷面、右岸斷面 json、契約原檔 |
| old/筆記備份_20261211/ | 2026-12-11 精簡前的筆記原檔 |

Claude Code 裡新定的規則寫回本資料夾，不會同步到 claude.ai 專案設定。
