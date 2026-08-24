# 交接檔（handoff）

> ⚠️ 本 repo 是 public，本檔會公開。

## ⏯️ 目前做到哪

2026-08-24 完成「雙軌化」：首頁改為**純病人衛教視角**（6 卡：GLP-1 衛教、減重大冒險、
幽門衛教單張、骨鬆衛教單張、肺鏈衛教單張、肌少症小測驗），專業工具集中到 **/pro**
（noindex、與病人版互相獨立、無互通連結——僅 pro 頁尾可回病人版）。
另完成：診間 QR 海報（設計畫布 A/B 兩案＋B 案 A3@300DPI 印刷檔）、
HP 衛教圖卡 pptx 轉 PDF（11 頁）。
2026-08-24（稍晚）：首頁與 QR 總表陸續上架**肌少症怎麼吃、怎麼練**（sarcopenia-clinic/education.html）
與**健康體重管理（民眾版）**（healthy-weight-public，七章指南＋BMI/腰圍自評）。
現況：首頁 **8 張衛教卡片**、QR 總表 9 格。

## 🚦 目前狀態

網站完整可運行、已驗證上線。工作樹乾淨、與遠端同步。

## ➡️ 下一步

1. **GLP-1 衛教簡單版**（使用者指定待辦）：現行 obesity-education-clinic 對民眾太複雜，
   要重做簡單版；完成後把首頁 GLP-1 卡片連結換過去
2. 新工具上架規則：衛教類 → 首頁＋qr/；專業類 → pro/

## ⚠️ 注意事項

- **首頁只放病人衛教**、**/pro 與病人版維持獨立**（皆為使用者明確決策，別破壞）
- 已下架不再上首頁：weight-clinic、weight-maintain-clinic（在 /pro 有列）
- 多 session 協作：push 被拒先 `git pull --rebase` 再推
- 海報印刷檔在 `C:\Users\phili\OneDrive\文件\診間QR海報\`；設計畫布連結見 Obsidian／對話紀錄
- Pages 瀏覽器快取最長 10 分鐘，Ctrl+F5

## 🕐 最後更新

2026-08-24｜Claude Code @ 使用者主力筆電｜Git push：✅ 已推
