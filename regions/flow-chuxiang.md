# 襄樊：楚襄城、髒街、軍糧與英雄會｜建議流程圖

**路線規劃而非強制順序。** 分歧前留檔，限時事件先處理；角色門檻以個別事件頁面為準。

```mermaid
flowchart TD
A[楚襄城入城] --> B[客棧傳聞與英雄像]
 B --> C[髒街失物]
 C --> D[江南怪救援與密道]
 D --> E[武備庫 楊幺兒及軍糧]
 E --> F[英雄會與葉銀瓶]
 F --> G[白雲觀與道玄宗三城事件]
 G --> H[公告板尋寶及午時拍賣]
 H --> I{是否準備觸發圍城}
 I -->|否| J[前往其他城市]
 I -->|是| K[先完成英雄像與重要角色]
  click A href "chuxiang" "查看相關攻略" _self
  click B href "chuxiang" "查看相關攻略" _self
  click C href "../quests/street" "查看相關攻略" _self
  click D href "../characters/jiangnan" "查看相關攻略" _self
  click E href "../characters/yang-yaoer" "查看相關攻略" _self
  click F href "../characters/ye-yinping" "查看相關攻略" _self
  click G href "flow-chuxiang" "查看相關攻略" _self
  click H href "../collection/" "查看相關攻略" _self
  click I href "flow-chuxiang" "查看相關攻略" _self
  click J href "flow-chuxiang" "查看相關攻略" _self
  click K href "chuxiang" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [楚襄城入城](chuxiang.md) · [客棧傳聞與英雄像](chuxiang.md) · [髒街失物](../quests/street.md) · [江南怪救援與密道](../characters/jiangnan.md) · [武備庫 楊幺兒及軍糧](../characters/yang-yaoer.md) · [英雄會與葉銀瓶](../characters/ye-yinping.md) · [白雲觀與道玄宗三城事件](flow-chuxiang.md) · [公告板尋寶及午時拍賣](../collection/README.md) · [是否準備觸發圍城](flow-chuxiang.md) · [前往其他城市](flow-chuxiang.md) · [先完成英雄像與重要角色](chuxiang.md)


## 髒街
```mermaid
flowchart TD
A[失物] --> B{臂力至少6}
 B -->|是| C[比試臂力]
 B -->|否| D[單挑或其他選項]
 C --> E[補償分歧]
 D --> E
 E --> F[江南怪友好與救人]
 F --> G[邀請與密道]
 G --> H[午時拍賣收室火豬]
  click A href "../quests/street" "查看相關攻略" _self
  click B href "../quests/street" "查看相關攻略" _self
  click C href "flow-chuxiang" "查看相關攻略" _self
  click D href "flow-chuxiang" "查看相關攻略" _self
  click E href "../quests/street" "查看相關攻略" _self
  click F href "../characters/jiangnan" "查看相關攻略" _self
  click G href "../characters/recruit-flow" "查看相關攻略" _self
  click H href "map/daliang/07" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [失物](../quests/street.md) · [臂力至少6](../quests/street.md) · [比試臂力](flow-chuxiang.md) · [單挑或其他選項](flow-chuxiang.md) · [補償分歧](../quests/street.md) · [江南怪友好與救人](../characters/jiangnan.md) · [邀請與密道](../characters/recruit-flow.md) · [午時拍賣收室火豬](map/daliang/07.md)


[失物](../quests/street.md) · [江南怪](../characters/jiangnan.md) · [軍糧](../quests/grain.md) · [楊幺兒](../characters/yang-yaoer.md) · [葉銀瓶](../characters/ye-yinping.md)。圍城前先查[勤王救駕](../main/rescue-siege.md)；懸賞尋寶線索丁家→武館→紅袖閣。

[返回區域攻略](chuxiang.md) · [全場景導覽](flows.md) · [角色邀請](../characters/recruit-flow.md) · [來源](https://heros-adventure-wiki.xd.cn/chuxiang-gonglue)（CC BY-SA 3.0）。
