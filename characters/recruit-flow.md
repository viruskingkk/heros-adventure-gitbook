# 角色邀請入隊流程圖

```mermaid
flowchart TD
A[查角色所在區域] --> B{角色邀請類型}
 B -->|城鎮支線| C[完成個人事件]
 B -->|門派| D[核對入門及貢獻]
 B -->|陣營| E[核對互斥和主線]
 B -->|DLC| F[確認已啟用及事件]
 C --> G[核對關係 屬性 特殊道具]
 D --> G
 E --> G
 F --> G
 G --> H{邀請選項開啟}
 H -->|是| I[邀請後查個人強化與結緣]
 H -->|否| J[查未完成前置]
 I --> K[戰鬥或家園配置]
  click A href "recruit-flow" "查看相關攻略" _self
  click B href "recruit-flow" "查看相關攻略" _self
  click C href "recruit-flow" "查看相關攻略" _self
  click D href "recruit-flow" "查看相關攻略" _self
  click E href "../main/" "查看相關攻略" _self
  click F href "recruit-flow" "查看相關攻略" _self
  click G href "recruit-flow" "查看相關攻略" _self
  click H href "recruit-flow" "查看相關攻略" _self
  click I href "../romance/" "查看相關攻略" _self
  click J href "recruit-flow" "查看相關攻略" _self
  click K href "../home/" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [查角色所在區域](recruit-flow.md) · [角色邀請類型](recruit-flow.md) · [完成個人事件](recruit-flow.md) · [核對入門及貢獻](recruit-flow.md) · [核對互斥和主線](../main/README.md) · [確認已啟用及事件](recruit-flow.md) · [核對關係 屬性 特殊道具](recruit-flow.md) · [邀請選項開啟](recruit-flow.md) · [邀請後查個人強化與結緣](../romance/README.md) · [查未完成前置](recruit-flow.md) · [戰鬥或家園配置](../home/README.md)


**不要將入隊、結緣與家園安置混為一談。** 失心腐志丹等可能只是限期同行。詳細條件以角色頁及遊戲面板為準。

## 常查角色

### 葉銀瓶
```mermaid
flowchart TD
A[楚襄英雄會及與葉銀瓶交手] --> D[葉家軍]
 B[大梁 正確判案] --> D
 C[霖安 成功追凶] --> D
 D --> E[葉鵬舉同意 邀請]
  click A href "ye-yinping" "查看相關攻略" _self
  click D href "../sects/ye-army" "查看相關攻略" _self
  click B href "../quests/verdict" "查看相關攻略" _self
  click C href "recruit-flow" "查看相關攻略" _self
  click E href "recruit-flow" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [楚襄英雄會及與葉銀瓶交手](ye-yinping.md) · [葉家軍](../sects/ye-army.md) · [大梁 正確判案](../quests/verdict.md) · [霖安 成功追凶](recruit-flow.md) · [葉鵬舉同意 邀請](recruit-flow.md)


[葉銀瓶](ye-yinping.md) · [大梁判案](../quests/verdict.md)。

### 楊幺兒
```mermaid
flowchart TD
A[野狼谷 取得梨花槍] --> B[卸下梨花槍放背包]
 B --> C[楚襄武備庫]
 C --> D{認同志向}
 D -->|是| E[邀請]
 D -->|否| F[事件關閉]
 E --> G[破廟密室 梨花槍法及奧義]
  click A href "recruit-flow" "查看相關攻略" _self
  click B href "recruit-flow" "查看相關攻略" _self
  click C href "../regions/chuxiang" "查看相關攻略" _self
  click D href "recruit-flow" "查看相關攻略" _self
  click E href "recruit-flow" "查看相關攻略" _self
  click F href "recruit-flow" "查看相關攻略" _self
  click G href "../regions/nameless" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [野狼谷 取得梨花槍](recruit-flow.md) · [卸下梨花槍放背包](recruit-flow.md) · [楚襄武備庫](../regions/chuxiang.md) · [認同志向](recruit-flow.md) · [邀請](recruit-flow.md) · [事件關閉](recruit-flow.md) · [破廟密室 梨花槍法及奧義](../regions/nameless.md)


[楊幺兒](yang-yaoer.md)。

### 顧傾城
```mermaid
flowchart TD
A[霖安群芳館解謎] --> B[上樓試題]
 B --> C[取得青睞及相關道具]
 C --> D[西南妙音坊]
 D --> E[核對個人邀請條件]
  click A href "../quests/courtesan" "查看相關攻略" _self
  click B href "../quests/courtesan" "查看相關攻略" _self
  click C href "recruit-flow" "查看相關攻略" _self
  click D href "../regions/map/southwest/04" "查看相關攻略" _self
  click E href "recruit-flow" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [霖安群芳館解謎](../quests/courtesan.md) · [上樓試題](../quests/courtesan.md) · [取得青睞及相關道具](recruit-flow.md) · [西南妙音坊](../regions/map/southwest/04.md) · [核對個人邀請條件](recruit-flow.md)


[顧傾城](gu-qingcheng.md) · [群芳館](../quests/courtesan.md)。

### 江南怪
```mermaid
flowchart TD
A[髒街失物] --> B[提升關係]
 B --> C[癩皮狗 二麻子事件]
 C --> D[救人及復命]
 D --> E[邀請及密道]
 A --> F[剿髒街風險]
  click A href "../quests/street" "查看相關攻略" _self
  click B href "recruit-flow" "查看相關攻略" _self
  click C href "recruit-flow" "查看相關攻略" _self
  click D href "recruit-flow" "查看相關攻略" _self
  click E href "recruit-flow" "查看相關攻略" _self
  click F href "../quests/street" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [髒街失物](../quests/street.md) · [提升關係](recruit-flow.md) · [癩皮狗 二麻子事件](recruit-flow.md) · [救人及復命](recruit-flow.md) · [邀請及密道](recruit-flow.md) · [剿髒街風險](../quests/street.md)


[江南怪](jiangnan.md) · [髒街](../quests/street.md)。

### 洛千雪與華青青
```mermaid
flowchart TD
A[開局三日之約] --> B{門派}
 B -->|神捕門| C[洛千雪門派邀請]
 B -->|燕子窩| D[華青青 暗取3]
 C --> E[入隊後個人遊歷]
 D --> F[入隊後山洞事件]
 E --> G[退出前查結緣及互斥]
 F --> G
  click A href "../regions/nameless" "查看相關攻略" _self
  click B href "../sects/" "查看相關攻略" _self
  click C href "../romance/luo-qianxue" "查看相關攻略" _self
  click D href "../romance/hua-qingqing" "查看相關攻略" _self
  click E href "recruit-flow" "查看相關攻略" _self
  click F href "../home/" "查看相關攻略" _self
  click G href "../romance/" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [開局三日之約](../regions/nameless.md) · [門派](../sects/README.md) · [洛千雪門派邀請](../romance/luo-qianxue.md) · [華青青 暗取3](../romance/hua-qingqing.md) · [入隊後個人遊歷](recruit-flow.md) · [入隊後山洞事件](../home/README.md) · [退出前查結緣及互斥](../romance/README.md)


[洛千雪](luo-qianxue.md) · [華青青](hua-qingqing.md) · [神捕門](../sects/constables.md) · [燕子窩](../sects/swallows.md)。

### 唐婉兒
```mermaid
flowchart TD
A[萬獸山莊 善者不來] --> B[求醫問藥]
 B --> C[珍稀藥引]
 C --> D[浪子回頭]
 D --> E[聖山之難]
 E --> F[唐婉兒的煩惱]
 F --> G[正式邀請]
  click A href "../regions/flow-southwest" "查看相關攻略" _self
  click B href "../regions/flow-southwest" "查看相關攻略" _self
  click C href "../regions/map/southwest/03" "查看相關攻略" _self
  click D href "../regions/flow-southwest" "查看相關攻略" _self
  click E href "../regions/flow-southwest" "查看相關攻略" _self
  click F href "../romance/tang-waner" "查看相關攻略" _self
  click G href "recruit-flow" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [萬獸山莊 善者不來](../regions/flow-southwest.md) · [求醫問藥](../regions/flow-southwest.md) · [珍稀藥引](../regions/map/southwest/03.md) · [浪子回頭](../regions/flow-southwest.md) · [聖山之難](../regions/flow-southwest.md) · [唐婉兒的煩惱](../romance/tang-waner.md) · [正式邀請](recruit-flow.md)


[唐婉兒](tang-waner.md) · [萬獸山莊](../regions/flow-southwest.md)。

### 紀茯苓
```mermaid
flowchart TD
A[DLC 法場行刑] --> B[女鬼索命]
 B --> C[紀家有女]
 C --> D{救治}
 D -->|救治| E[存活 邀請]
 D -->|旁觀| F[死亡]
 E --> G[地圖三次刺客 強化]
 G --> H[復仇及結緣後續]
  click A href "../dlc/qianying" "查看相關攻略" _self
  click B href "../dlc/qianying" "查看相關攻略" _self
  click C href "../dlc/qianying" "查看相關攻略" _self
  click D href "recruit-flow" "查看相關攻略" _self
  click E href "recruit-flow" "查看相關攻略" _self
  click F href "../quests/missables" "查看相關攻略" _self
  click G href "recruit-flow" "查看相關攻略" _self
  click H href "../romance/" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [DLC 法場行刑](../dlc/qianying.md) · [女鬼索命](../dlc/qianying.md) · [紀家有女](../dlc/qianying.md) · [救治](recruit-flow.md) · [存活 邀請](recruit-flow.md) · [死亡](../quests/missables.md) · [地圖三次刺客 強化](recruit-flow.md) · [復仇及結緣後續](../romance/README.md)


[紀茯苓](ji-fuling.md) · [DLC](../dlc/qianying.md)。

## 其他角色

[85位角色索引](README.md) · [互斥與結緣](recruitment.md) · [場景路線](../regions/flows.md)。其餘角色的精確入隊圖尚待逐人核對；不以模板假裝個別條件已查證。

來源：[2026隊友事件](https://www.gamersky.com/handbook/202608/2188882.shtml) · [Wiki攻略導航](https://heros-adventure-wiki.xd.cn/gonglve)。

## 女性結緣

[25位女性角色結緣流程](../romance/README.md) · [三生石](../romance/stones.md) · [西南分歧](../romance/southwest.md)。
