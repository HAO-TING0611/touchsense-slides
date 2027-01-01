# 觸見 TouchSense 專題簡報

線上播放：<https://hao-ting0611.github.io/touchsense-slides/>

戴在手背上的感測手套，手碰到東西之前先提醒高溫、低溫和尖銳物。

| 操作 | 按鍵 |
|---|---|
| 下一步／上一步 | → ／ ←，觸控螢幕左右滑 |
| 全螢幕 | F |
| 全部頁面 | O |
| 直接到某一頁 | 網址後面加 `#頁碼`，例如 `#19` |

程式碼與 App 安裝檔：<https://github.com/HAO-TING0611/TouchSense>

## iPhone 版的處理

`index.html` 裡標了 `iphone:start`／`iphone:end` 的三段是給 iPhone 用的：Safari 會把每一層 1920×1080 的動畫圖層用 3 倍解析度存，CSS `transform: scale` 縮小也一樣，第 1 頁就要 500 MB 以上，分頁會當掉。做法是在 iPhone 改用很寬的 viewport，圖層就只有螢幕大小；手機和平板也只預載後兩頁的圖。重新打包時要把這三段一起放回打包腳本的網頁樣板，不然問題會回來。

這裡放的是打包好的網頁，不是原始檔。照片出處標在簡報的頁面上；字型是 Noto Sans TC 與 Roboto Flex（SIL Open Font License 1.1）。
