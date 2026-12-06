# 中州：大梁城、擂台、夜摩坊與家園｜建議流程圖

**路線規劃而非強制順序。** 分歧前留檔，限時事件先處理；角色門檻以個別事件頁面為準。

```mermaid
flowchart TD
A[進大梁城] --> B{DLC法場事件是否觸發}
 B -->|有| C[查紀茯苓前置及戰力]
 B -->|無| D[市集及限時人物]
 C --> D
 D --> E[衙門葉銀瓶判案]
 E --> F[珠光寶氣樓 家園]
 F --> G[客棧傳聞與夜摩坊]
 G --> H[回春堂與橋上老人]
 H --> I[擂台及比武招親]
 I --> J[太學館等尋寶線索]
 J --> K[登基前完成郡主與相關支線]
  click A href "daliang" "查看相關攻略" _self
  click B href "../dlc/qianying" "查看相關攻略" _self
  click C href "../dlc/qianying" "查看相關攻略" _self
  click D href "flow-daliang" "查看相關攻略" _self
  click E href "../characters/ye-yinping" "查看相關攻略" _self
  click F href "../home/" "查看相關攻略" _self
  click G href "map/daliang/07" "查看相關攻略" _self
  click H href "flow-daliang" "查看相關攻略" _self
  click I href "daliang" "查看相關攻略" _self
  click J href "../collection/" "查看相關攻略" _self
  click K href "../romance/fuqing" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [進大梁城](daliang.md) · [DLC法場事件是否觸發](../dlc/qianying.md) · [查紀茯苓前置及戰力](../dlc/qianying.md) · [市集及限時人物](flow-daliang.md) · [衙門葉銀瓶判案](../characters/ye-yinping.md) · [珠光寶氣樓 家園](../home/README.md) · [客棧傳聞與夜摩坊](map/daliang/07.md) · [回春堂與橋上老人](flow-daliang.md) · [擂台及比武招親](daliang.md) · [太學館等尋寶線索](../collection/README.md) · [登基前完成郡主與相關支線](../romance/fuqing.md)


## 衙門判案
```mermaid
flowchart TD
A[搶包裹案] --> B[兩人比賽跑步]
 B --> C[指認李毛蛋]
 C --> D[成功判案]
 A --> E[錯誤指認]
 E --> F[葉銀瓶入隊受阻]
  click A href "../quests/verdict" "查看相關攻略" _self
  click B href "../quests/verdict" "查看相關攻略" _self
  click C href "../quests/verdict" "查看相關攻略" _self
  click D href "../quests/verdict" "查看相關攻略" _self
  click E href "flow-daliang" "查看相關攻略" _self
  click F href "../characters/ye-yinping" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [搶包裹案](../quests/verdict.md) · [兩人比賽跑步](../quests/verdict.md) · [指認李毛蛋](../quests/verdict.md) · [成功判案](../quests/verdict.md) · [錯誤指認](flow-daliang.md) · [葉銀瓶入隊受阻](../characters/ye-yinping.md)


## 大梁擂台與家園
```mermaid
flowchart TD
A[名聲提升] --> B[珠光寶氣樓家園事件]
 B --> C[首次進家園]
 C --> D[依戰力挑戰擂台]
 D --> E[招親事件]
 E --> F[登基前結緣檢查]
  click A href "flow-daliang" "查看相關攻略" _self
  click B href "../home/" "查看相關攻略" _self
  click C href "../home/" "查看相關攻略" _self
  click D href "daliang" "查看相關攻略" _self
  click E href "../romance/fuqing" "查看相關攻略" _self
  click F href "../romance/" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [名聲提升](flow-daliang.md) · [珠光寶氣樓家園事件](../home/README.md) · [首次進家園](../home/README.md) · [依戰力挑戰擂台](daliang.md) · [招親事件](../romance/fuqing.md) · [登基前結緣檢查](../romance/README.md)


[家園](../home/README.md) · [判案](../quests/verdict.md) · [福箐郡主](../characters/fuqing.md) · [紀茯苓DLC](../dlc/qianying.md)。懸賞尋寶太學館→回春堂→繁花樓；不動山是防具。

[返回區域攻略](daliang.md) · [全場景導覽](flows.md) · [角色邀請](../characters/recruit-flow.md) · [來源](https://heros-adventure-wiki.xd.cn/zhongzhou-gonglue)（CC BY-SA 3.0）。
