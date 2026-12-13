# 🌫️ 台灣空氣品質 AQI 地圖

22 縣市空氣品質一覽：地圖色圈 + 依 AQI 由差到好排序的縣市卡片，點選看詳情與健康建議。

**▶ 線上看：https://kavalan-whisky.github.io/tw-aqi/**

## 功能
- Leaflet + OpenStreetMap 地圖，依美國 AQI 分級著色（良好／普通／敏感族群不健康／不健康／非常不健康／危害）
- 全台平均、最差、最佳縣市摘要；搜尋縣市
- 詳情：AQI 量表、PM2.5、PM10、O₃、NO₂ 與分級健康建議（口罩／戶外活動）
- 連不上資料時顯示明確標示的範例資料

## 資料來源
[Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)（CAMS 大氣模式，免費、免金鑰），
一次批次查詢 22 縣市座標的 `us_aqi, pm2_5, pm10, ozone, nitrogen_dioxide`。

## 免責聲明
本站為非營利、僅供教育與資訊參考。資料為 CAMS 模式推估，**不是**環境部測站實測值，
可能與官方 AQI 有明顯差異；健康建議僅為一般性參考，敏感族群請以環境部
「空氣品質監測網」官方資訊與醫師建議為準。

## 技術
單一 `index.html`（Leaflet CDN），手機優先，部署於 GitHub Pages（`main` / root）。
