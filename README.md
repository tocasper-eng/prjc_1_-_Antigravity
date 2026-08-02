# Casper 數位轉型專家 | 高明資訊 GM-ERP & CASPER

個人自我介紹與高明資訊服務介紹的單頁式網站，內容涵蓋 SAP S/4HANA、GM-ERP、ISO 14067 碳足跡管理系統、Power BI 企業培訓與數位轉型顧問服務。

## 線上瀏覽

https://tocasper-eng.github.io/prjc_1_-_Antigravity/

## 檔案結構

| 檔案 | 說明 |
| --- | --- |
| `index.html` | 網站主頁（個人資訊／產品資訊／教學資訊／公司資訊四大區塊） |
| `style.css` | 全站樣式 |
| `casper_profile_avatar.jpg` | 個人頭像 |

外部相依（皆以 CDN 載入，無需安裝）：Google Fonts（Inter / Noto Sans TC / Outfit）、Font Awesome 6.4.0。

## 本機預覽

直接以瀏覽器開啟 `index.html` 即可，或啟動簡易伺服器：

```bash
python -m http.server 8000
# 開啟 http://localhost:8000
```

## 更新流程

修改檔案後推送到 `main`，GitHub Pages 會自動重新部署：

```bash
git add .
git commit -m "更新網站內容"
git push
```
