# WelcomeBonus 迎新管家（只供查看）

平台申請迎新一覽：已領取總值、未領取、進行中、60 日內待取消、冷河完可再申請，
狀態 chips、搜尋、排序、隱藏金額 ***。App 入面唔改資料，更新一律喺 Google Sheet 改。

## 資料來源

Google Sheet（唯讀）：分享設定 **Anyone with the link → Viewer** 就夠，唔使 Editor，
唔使 Supabase、唔使跑 SQL。第一次開 app 貼上分享連結，連結只存喺嗰部機嘅
localStorage，唔會入 GitHub。未連接前顯示示範資料（24 行，已領取總值 HK$14,800.22）。

預期欄位（第一行標題）：銀行／產品／申請日／取消日／冷河結束／已（已取消）／
禮品金額／禮品／已領取／備註。日期可以係「1月2024」「2024年1月」文字或日期格；
申請日空白或「-」當長期持有；已取消用 ✓／「已」／Y 標示；已領取三態：Y／✓／「已」=已領取、Fail／失敗=攞唔到（唔計入未領取）、空白=未領取。

## 設定

1. 開 public repo `WelcomeBonus` 並開 GitHub Pages，畀寫入權限
2. Push index.html、manifest.json、README.md；icon.png 要親手上載
3. 開 app 貼 Sheet 連結連接一次
