**繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

# 巧虎・搶救七彩花大冒險

**七片花瓣，八次跳躍。你能讓巧虎一次過河，連鞋子都不弄濕嗎？**

[**▶ 馬上挑戰花瓣橋**](https://shimajiro-rainbow-petal-bridge.vercel.app/)　·　[下載離線版（1.12 MB）](https://github.com/smallma/shimajiro-rainbow-petal-bridge/raw/refs/heads/main/flower-adventure/index.html)

[![巧虎跳向第二片花瓣，夥伴在對岸加油](docs/jump.jpg)](https://shimajiro-rainbow-petal-bridge.vercel.app/)

琪琪的花店裡，最後一株花苗也快枯了。溪面上有七片花瓣，每踩亮一片，就能找回一種顏色。對岸的小花已經開始幫哥哥數了，換你來跳！

## 把空白鍵交給下一位

第一個人先選「簡單」，看著綠色落點圈試跳。按住 **空白鍵**，等巧虎蹲低、力度到 **100%** 再放開。落穩後，他會自己轉向下一片。換人時切回「中等」，收起箭頭和落點圈，看看誰能先連跳八次、平安上岸。

| 操作 | 電腦 | 手機或平板 |
| --- | --- | --- |
| 蓄力跳 | 按住空白鍵，放開起跳 | 長按下方跳躍鈕，放開起跳 |
| 瞄準花瓣 | 點花瓣，或輕按 A、D 微調 | 點花瓣，簡單模式也可點「瞄準下一片」 |
| 移動 | W、S 前進或後退 | 在岸上點同一側的地面 |
| 看清落點 | 拖曳轉鏡頭、滾輪縮放 | 拖曳轉鏡頭、雙指縮放 |

<details>
<summary>七片都亮了，為什麼還要再跳一次？（結局有雷）</summary>

第八跳才會落在右岸。琪琪、小花、妙妙、桃樂比和呼呼會圍過來，把巧虎高高拋起！記得點「回琪琪的花店」，看看七種顏色最後去了哪裡。

![五位夥伴把巧虎拋到半空中](docs/party.jpg)

</details>

**[換你來跳，看看能點亮幾片花瓣](https://shimajiro-rainbow-petal-bridge.vercel.app/)**

<details>
<summary>離線玩與程式設計</summary>

用支援 WebGL 的桌面瀏覽器開啟 [flower-adventure/index.html](flower-adventure/index.html) 就能離線玩。Three.js、角色圖像和程式都在這個檔案裡。搜尋 `currentAt` 看水流方向、`platformAt` 看花瓣的落腳判定、`victoryDance` 看夥伴如何接住巧虎。

</details>

非官方同人遊戲。巧虎及相關角色的權利歸原權利人所有。
