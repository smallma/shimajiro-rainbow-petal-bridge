[繁體中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · **简体中文**

# 巧虎・抢救七彩花大冒险

**七片花瓣，八次跳跃。你能帮巧虎一口气过河，连鞋子都不弄湿吗？**

[**▶ 马上挑战花瓣桥**](https://shimajiro-rainbow-petal-bridge.vercel.app/)　·　[下载离线版（1.12 MB）](https://github.com/smallma/shimajiro-rainbow-petal-bridge/raw/refs/heads/main/flower-adventure/index.html)

[![巧虎跳向第二片花瓣，伙伴们在对岸加油](docs/jump.jpg)](https://shimajiro-rainbow-petal-bridge.vercel.app/)

琪琪的花店里，最后一株花苗也快枯了。每踩亮一片花瓣，就能为小岛找回一种颜色。小花已经在对岸帮哥哥数数了，快来试试第一跳！

## 和家人轮流挑战

先选“簡單”，看着绿色落点圈练习。按住**空格键**，等巧虎蹲下、力度达到 **100%** 再松手。落稳后，巧虎会自动转向下一片。换人时切到“中等”，收起箭头和落点圈，看谁能先连跳八次、顺利上岸。

游戏界面为繁体中文。用手机玩时，长按下方的“按住蓄力跳”就能蓄力。

| 操作 | 电脑 | 手机或平板 |
| --- | --- | --- |
| 蓄力跳 | 按住空格键，松开起跳 | 长按跳跃按钮，松开起跳 |
| 瞄准 | 点击花瓣，或轻按 A、D 微调 | 点花瓣，简单模式也可以点“瞄準下一片” |
| 移动 | W、S 前进或后退 | 点击同一侧河岸的地面 |
| 调整视角 | 拖动旋转，滚轮缩放 | 拖动旋转，双指缩放 |

<details>
<summary>七片花瓣都亮了，为什么还要再跳一次？（含剧透）</summary>

第八跳才会落在右岸。琪琪、小花、妙妙、桃乐比和呼呼会围过来，把巧虎高高抛起！接着点“回琪琪的花店”，看看七种颜色最后去了哪里。

![五位伙伴把巧虎抛到空中](docs/party.jpg)

</details>

**[轮到你了，看你能点亮几片花瓣](https://shimajiro-rainbow-petal-bridge.vercel.app/)**

<details>
<summary>离线游玩与程序设计</summary>

用支持 WebGL 的桌面浏览器打开 [flower-adventure/index.html](flower-adventure/index.html) 就能离线玩。Three.js、角色图像和游戏逻辑都在这个文件里。搜索 `currentAt` 查看水流方向、`platformAt` 查看落点判定、`victoryDance` 查看伙伴们如何接住巧虎。

</details>

非官方同人游戏。巧虎及相关角色的权利归原权利人所有。
