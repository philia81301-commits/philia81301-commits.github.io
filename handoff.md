# 交接檔（handoff）

> ⚠️ 本 repo 是 public，本檔會公開。

## ⏯️ 目前做到哪

2026-12-01：減重衛教卡片改名為**腸泌素針劑減重**（原「GLP-1 減重衛教」），
首頁卡片標題、QR 按鈕名稱、QR 總表（`qr/index.html`）同步改；
卡片說明改為「分五個階段的飲食、運動與用藥衛教，附可列印衛教單。」
連結與 QR 圖檔（`assets/qr/glp1-edu.svg`）不變。衛教網頁本身的改名在 obesity-education-clinic repo。

前次（2026-08-24）：首頁改為**純病人衛教視角**，專業工具集中到 **/pro**
（noindex、與病人版互相獨立、無互通連結——僅 pro 頁尾可回病人版）；
上架肌少症怎麼吃怎麼練、健康體重管理（民眾版）。

## 🚦 目前狀態

網站完整可運行、已上線。

## ➡️ 下一步

1. **腸泌素衛教簡單版**（使用者指定待辦）：現行 obesity-education-clinic 對民眾太複雜，
   要重做簡單版；完成後把首頁「腸泌素針劑減重」卡片連結換過去
2. 新工具上架規則：衛教類 → 首頁＋qr/；專業類 → pro/

## ⚠️ 注意事項

- **首頁只放病人衛教**、**/pro 與病人版維持獨立**（皆為使用者明確決策，別破壞）
- 已下架不再上首頁：weight-clinic、weight-maintain-clinic（在 /pro 有列）
- 多 session 協作：push 被拒先 `git pull --rebase` 再推
- 海報印刷檔在使用者 OneDrive「文件\診間QR海報」；設計畫布連結見 Obsidian／對話紀錄
- Pages 瀏覽器快取最長 10 分鐘，Ctrl+F5

## 🕐 最後更新

2026-12-01｜Claude Code（Opus 5.5）@ X108521｜Git push：✅ 已推（本筆收工 commit）
前一筆：2026-08-24｜Claude Code @ 使用者主力筆電｜✅ 已推
