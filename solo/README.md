# 《發燒的第七天》手機自學版

學員用自己的手機一個人完成整套課程，系統儲存每位學員的作答，講師在分析頁統整。

- 學員網址：`https://lgshlgsh-lab.github.io/pneumonia/solo/`
- 講師分析：`https://lgshlgsh-lab.github.io/pneumonia/solo/analysis.html`（密碼同課堂版主持人密碼）

## 學員流程

1. 輸入姓名、職級、員工編號
2. 前測 10 題（不公布答案）
3. 互動劇情：15 個決策，支線依學員自己的選擇走（選錯會進 α／β／γ 支線與救援題，可能繞路或進 ICU）
4. 個人答錯時出現三題「再多想一點」；三題答錯 2 題以上會看到講師補充
5. 結局依自己的路徑（A–D），接著看「你走過的路」
6. 後測 10 題，看到前後測對照
7. 滿意度調查（不記名）

中途關掉沒關係：用同一個員工編號再進來會接著做。做完可以按「再做一次」，上一次的成績保留在紀錄裡。投影片可以點「放大」，直立手機會自動轉向填滿螢幕。

## 資料存放

和課堂版共用同一個 Firebase 專案，放在兩個新的路徑：

| 路徑 | 內容 |
| --- | --- |
| `solo/<員工編號>` | 姓名、職級、前後測、每題選項與對錯、進階思考題、Trust、結局、時間、歷次作答 |
| `solo_survey/<自動編號>` | 滿意度調查，只存職級，不存姓名與員工編號 |

### Firebase 規則

在 Firebase 主控台 → Realtime Database → 規則，加入 `solo` 與 `solo_survey` 兩段（保留原本的 `rooms`、`rooms_adaptive`）：

```json
{
  "rules": {
    "rooms": { "$pin": { ".read": true, ".write": true, ".validate": "$pin.length <= 6" } },
    "rooms_adaptive": { "$pin": { ".read": true, ".write": true, ".validate": "$pin.length <= 6" } },
    "solo": {
      ".read": true,
      "$emp": { ".write": true, ".validate": "$emp.length <= 20" }
    },
    "solo_survey": {
      ".read": true,
      "$id": { ".write": "!data.exists()" }
    }
  }
}
```

注意：這組規則和課堂版一樣是公開讀寫，知道資料庫網址的人都讀得到學員姓名與成績；分析頁的密碼只是門閂。若要真正保護個資，需要改用 Firebase Authentication，再把 `.read` 限定給講師帳號。

## 沒有設定 Firebase 時

作答只存在學員那支手機的瀏覽器裡；分析頁會改讀同一個瀏覽器裡的紀錄（只適合測試）。

## 檔案

- `index.html`：學員端（讀 `../data.js`、`../adaptive/data.js`、`../adaptive/config.js` 與兩邊的圖片，不另存一份題庫）
- `analysis.html`：講師分析，可依開始日期、職級、狀態篩選，下載學員資料與題目統計 CSV
- 題目、圖片改了適性版就會同步，原版與課堂適性版都不受影響
