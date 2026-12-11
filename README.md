# 大埔施工圖（Claude Code 專案）

## 開始使用
1. 把整個「大埔施工圖」資料夾放到電腦上（例如桌面）。
2. 安裝 Python 3（勾選 Add to PATH），再執行：`pip install openpyxl matplotlib`
3. 在此資料夾開啟終端機，輸入 `claude` 啟動 Claude Code。Claude 會自動讀 `CLAUDE.md`（所有規則）與 `docs/00_交接.md`（最新進度）。
4. 給測量資料：直接說「判讀 D:\測量\xxx.xlsm」，或輸入 `/測量資料 <檔案路徑>`。

## 資料夾
| 位置 | 內容 |
|---|---|
| CLAUDE.md | 所有定案規則（編號 1~5、交付、繪圖慣例、鋼筋、判讀、數量計算） |
| docs/ | 交接＋各主題判讀筆記、契約項次表、STF-013；**配筋共用規則.md**（箱涵、擋土牆保護層、彎鉤、綁紮順序與並排／堆疊的唯一依據） |
| tools/ | 產生 DXF／xlsm 的程式：`build.py` 單一入口；`core/` 共用核心；`specs/` 各型式設定（一型式一檔）；`regress/` 回歸測試（固定間距斷面圖／斷面產生器改在另一專案） |
| docs/型式/ | 各型式筆記（一型式一份，總表 README.md） |
| data/範例/ | 計算表範例底檔、TYPE D-1 節段資料、契約項次 |
| data/右岸斷面json/ | 右岸多構造頂板俯視圖（topview_multi）用的已擷取資料 |
| .claude/commands/ | `/測量資料` 指令 |

## 注意
- 在 Claude Code 新定的規則會寫回 CLAUDE.md，不會自動同步回 claude.ai 的「大埔施工圖」專案（兩邊各自獨立）。
- 計算表重算（編號 3）需要 LibreOffice；沒裝也能產出，開啟時 Excel 會自動重算。
