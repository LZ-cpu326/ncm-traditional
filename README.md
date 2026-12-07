# 網易雲音樂（繁體）

把網易雲音樂**電腦版**的介面從簡體轉成台灣繁體（OpenCC 台灣用詞）。不會修改網易雲本身的任何檔案，網易雲更新後也能繼續用。

只支援 Windows。

## 下載

到 [最新版本](https://github.com/LZ-cpu326/ncm-traditional/releases/latest) 下載 `NcmTraditional.zip`，解壓縮後照裡面的「使用說明.txt」操作。

安裝後程式會自動更新，不用再回來下載。

## 原理

用本機除錯埠（只開在 127.0.0.1）啟動網易雲，再把簡轉繁腳本注入畫面。網易雲開著的時候，同一台電腦上的其他程式也能透過這個埠操控網易雲；不放心的話就不要用。

## 這個 repo

這裡只放發布檔，自動更新也是從這裡的 Releases 下載。這是非官方的小工具，與網易雲音樂無關。

簡繁轉換使用 [opencc-js](https://github.com/nk2028/opencc-js)（MIT / Apache-2.0）。
