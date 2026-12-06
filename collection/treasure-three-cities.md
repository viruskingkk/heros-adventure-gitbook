# 三城乙級謎題尋寶與羊皮地圖

三城公告板各有一個謎題尋寶任務，順序不限。建議備三柄鐵鏟。

| 城鎮 | 路線 | 碎片 |
|---|---|---|
| [楚襄城](treasure-chuxiang.md) | 丁家門口 → 武館木人樁 → 紅袖閣與鐵匠鋪之間 | 三 |
| [大梁城](treasure-daliang.md) | 太學館門口 → 回春堂門口 → 繁華似錦樓門口 | 二 |
| [霖安城](treasure-linan.md) | 鐵匠鋪附近 → 群芳館附近 → 衙門附近 | 一 |

```mermaid
flowchart TD
 A[三城公告板] --> B[楚襄城]
 A --> C[大梁城]
 A --> D[霖安城]
 B --> E[集齊三片自動合成羊皮地圖]
 C --> E
 D --> E
 E --> F[神捕門西北方解鎖亂葬崗]
 F --> G[廣陵散及三生石收集]
 click A href "../quests/" "支線" _self
 click B href "treasure-chuxiang" "楚襄攻略" _self
 click C href "treasure-daliang" "大梁攻略" _self
 click D href "treasure-linan" "霖安攻略" _self
 click E href "#亂葬崗" "後續" _self
 click F href "../regions/map/daliang/12" "亂葬崗" _self
 click G href "../romance/stones" "三生石" _self
```

備用連結：[楚襄](treasure-chuxiang.md) · [大梁](treasure-daliang.md) · [霖安](treasure-linan.md) · [亂葬崗](../regions/map/daliang/12.md) · [三生石](../romance/stones.md)。

## 亂葬崗

合成後參照中州地圖，前往神捕門西北方。挖墓每次仁德、禮節各減10，隨機可能獲三生石。挖完11座墓可觸發古朴竹簡事件；音律達100可直接辨識廣陵散，否則可找太學館鑑定。夜間摸金門事件另有取得途徑，先存檔，避免不必要的道德損失。勿將此任務與落魄江湖人的「謎之藏寶圖」混淆。

[中州攻略](https://heros-adventure-wiki.xd.cn/zhongzhou-gonglue) · [寶藏密室攻略](https://www.taptap.cn/moment/586874148484022289)。外部連結開新分頁依 GitBook 全站設定。
