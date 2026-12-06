# 東南：梅山道、梅關驛、凰木港與柴王審判｜建議流程圖

**路線規劃而非強制順序。** 分歧前留檔，限時事件先處理；角色門檻以個別事件頁面為準。

```mermaid
flowchart TD
A{選擇東南路線} -->|江湖人士| B[唐太君康復 聲名狼藉]
 A -->|葉家軍| C[索要軍餉後五日 未完成聲名狼藉]
 B --> D[血色宴會 梅山道]
 C --> E[接受東南兵亂]
 D --> F[梅關驛 凰木港共通事件]
 E --> F
 F --> G{路線分支}
 G -->|助柴王| H[柴王線 鴻蒙鐧法]
 G -->|助韓安仁| I[自由線 繞梁]
 G -->|葉家軍| J[平叛線 尉繚子]
 I --> K[審判柴王]
 J --> K
  click A href "flow-southeast" "查看相關攻略" _self
  click B href "../characters/tang-tai-jun" "查看相關攻略" _self
  click C href "../sects/ye-army" "查看相關攻略" _self
  click D href "flow-southeast" "查看相關攻略" _self
  click E href "flow-southeast" "查看相關攻略" _self
  click F href "map/southeast/02" "查看相關攻略" _self
  click G href "flow-southeast" "查看相關攻略" _self
  click H href "flow-southeast" "查看相關攻略" _self
  click I href "flow-southeast" "查看相關攻略" _self
  click J href "flow-southeast" "查看相關攻略" _self
  click K href "flow-southeast" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [選擇東南路線](flow-southeast.md) · [唐太君康復 聲名狼藉](../characters/tang-tai-jun.md) · [索要軍餉後五日 未完成聲名狼藉](../sects/ye-army.md) · [血色宴會 梅山道](flow-southeast.md) · [接受東南兵亂](flow-southeast.md) · [梅關驛 凰木港共通事件](map/southeast/02.md) · [路線分支](flow-southeast.md) · [柴王線 鴻蒙鐧法](flow-southeast.md) · [自由線 繞梁](flow-southeast.md) · [平叛線 尉繚子](flow-southeast.md) · [審判柴王](flow-southeast.md)


## 梅關驛、凰木港與審判
```mermaid
flowchart TD
A[梅山關 躲雨] --> B[梅關驛 毒豬案及荒宅]
 B --> C[凰木港 戲班 鏢局 海神廟]
 C --> D[完成當前陣營主線]
 D --> E{自由或葉家軍審判路線}
 E -->|是| F[越蠻營地銀子及證人]
 F --> G[有證據 在說謊 第一批鏢]
 G --> H[成功定罪 武學獎勵]
 E -->|否| I[柴王線另走]
  click A href "flow-southeast" "查看相關攻略" _self
  click B href "map/southeast/02" "查看相關攻略" _self
  click C href "map/southeast/03" "查看相關攻略" _self
  click D href "../main/" "查看相關攻略" _self
  click E href "../sects/ye-army" "查看相關攻略" _self
  click F href "flow-southeast" "查看相關攻略" _self
  click G href "flow-southeast" "查看相關攻略" _self
  click H href "flow-southeast" "查看相關攻略" _self
  click I href "flow-southeast" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [梅山關 躲雨](flow-southeast.md) · [梅關驛 毒豬案及荒宅](map/southeast/02.md) · [凰木港 戲班 鏢局 海神廟](map/southeast/03.md) · [完成當前陣營主線](../main/README.md) · [自由或葉家軍審判路線](../sects/ye-army.md) · [越蠻營地銀子及證人](flow-southeast.md) · [有證據 在說謊 第一批鏢](flow-southeast.md) · [成功定罪 武學獎勵](flow-southeast.md) · [柴王線另走](flow-southeast.md)


**互斥：** 三線各有獨有獎勵；聲名狼藉完成即關閉葉家軍線。自由線或柴王線完成廖家往事可收廖月龍。葉家軍攻越蠻營地勿選燒山，以免漏八極奔雷掌。詳[東南](southeast.md) · [廖月龍](../characters/liao-yuelong.md) · [葉家軍](../sects/ye-army.md)。

[返回區域攻略](southeast.md) · [全場景導覽](flows.md) · [角色邀請](../characters/recruit-flow.md) · [來源](https://heros-adventure-wiki.xd.cn/dongnan-gonglue)（CC BY-SA 3.0）。
