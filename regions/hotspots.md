# 特殊場景流程速查

每張圖是場景操作建議；分歧時保存獨立存檔。圖內的建議不代表唯一合法路線。

## 三城公告板尋寶、亂葬崗
```mermaid
flowchart TD
A[霖安 鐵匠鋪 群芳館 衙門] --> D[三張羊皮碎片]
 B[大梁 太學館 回春堂 繁花樓] --> D
 C[楚襄 丁家 武館 紅袖閣] --> D
 D --> E[自動合成羊皮地圖]
 E --> F[中州依圖解鎖亂葬崗]
```

記得鐵鏟。此懸賞與謎之藏寶圖不同。[全收集](../collection/README.md) · [公告板來源](https://heros-adventure-wiki.xd.cn/gaoshiban)。

## 夜摩坊與沈無欺
```mermaid
flowchart TD
A[大梁客棧 攜10貫] --> B[商人傳聞 解鎖夜摩坊]
 B --> C[子時拍賣]
 C --> D[等級20 關係100 拍賣後次日]
 D --> E{夜坊良友是否觸發}
 E -->|否| F[再參加拍賣或核對條件]
 F --> D
 E -->|是| G{有人找茬}
 G -->|相信兄弟| H[繼續後續事件]
 G -->|不惹事| I[入隊線關閉]
```

夜坊良友觸發條件是社群反覆測試的近似條件，不保證一次成功。[沈無欺](../characters/shen-wuqi.md) · [中州來源](https://heros-adventure-wiki.xd.cn/zhongzhou-gonglue)。

## 荒廢庭院選擇與神女廟
```mermaid
flowchart TD
A[入荒廢庭院] --> B{選項}
 B -->|相助九黎| C[黃泉引路槍 妙音坊關係減30]
 B -->|相助妙音坊| D[漢宮秋月 九黎關係減30]
 B -->|靜觀其變| E[戰勝後解鎖兩派位置]
 C --> F[井中打撈及黃珠]
 D --> F
 E --> F
 F --> G{五色寶珠齊全}
 G -->|是| H[神女廟開箱 圖紙及兩武學]
 G -->|否| I[補收其他四色]
```

全收集建議幫妙音坊，勝後找老婦取得黃色寶珠。若選另兩項，攻略記載可擊殺取得；玩家實測老婦禁止暗取，先留檔，優先考慮讀檔改選。另可打撈殘血刺。詳見[荒廢庭院](map/southwest/02.md)。神女廟獎勵含廣袖流仙裙圖紙、清心玉女掌、玉女劍法。[防具](../equipment/armor.md) · [西南來源](https://heros-adventure-wiki.xd.cn/xinan-gonglue)。

## 萬獸山莊客房等待
```mermaid
flowchart TD
A[正殿初見 碧玉杖] --> B[客房休息後回正殿門口]
 B --> C{偷看或等待}
 C -->|偷看| D[禮節減20]
 C -->|等待| E[經過七刻]
 D --> F[柳浮名一行人戰鬥]
 E --> F
 F --> G[御獸術 求醫問藥]
```

推薦等待，無須犧牲禮節。[萬獸山莊主流程](flow-southwest.md)。

## 藏經樓與三教
```mermaid
flowchart TD
A[釋法寺入門] --> B[佛門戒律及關係]
 B --> C[一樓]
 C --> D[佛法及關係達標 二樓]
 D --> E[銅人陣 三樓]
 E --> F[大日如來經及閱讀]
 F --> G[石碑試煉或三教鎮魔]
 G --> H[冰牢 鬼金羊勿漏]
```

[釋法寺](../sects/buddhist.md) · [獸環](../collection/beast-rings.md) · [內功](../skills/internal.md)。

## 家園：招募、配置與傳承
```mermaid
flowchart TD
A[完成珠光寶氣樓家園事件] --> B[首次大地圖入家園]
 B --> C{角色需要出戰或觸發劇情}
 C -->|是| D[保留主隊與待命]
 C -->|否| E[按五維羈絆派駐]
 E --> F[依需求升設施]
 F --> G[武學刻印 裝備存放]
 G --> H[多周目前檢查共享]
```

[家園配置](../home/README.md) · [角色邀請](../characters/recruit-flow.md)。

## 琅琊劍閣：裝備圖紙
```mermaid
flowchart TD
A[入門] --> B[王大錘與弟子事件]
 B --> C[打造能力與門派任務]
 C --> D[藏兵閣]
 C --> E[鑄劍圖紙]
 D --> F[檢查武器需求]
 E --> F
 F --> G[劍閣內功與絕招]
 G --> H[保留劍痴供DLC後續]
```

[劍閣](../sects/sword-sect.md) · [劍類武器](../equipment/swords.md) · [圖紙](../equipment/crafting.md)。

## DLC 場景
- [白牟澤](../dlc/qingfeng.md)：張立存亡與甲級棍法。
- [紀府與齊王復仇](../dlc/qianying.md)：紀茯苓與九流門。
- [商船及武冢](../dlc/penglai.md)：限時事件及參悟。
- [全場景導航](flows.md) · [不可逆選項](../quests/missables.md)。
