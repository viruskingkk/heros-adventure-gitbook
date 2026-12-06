# 勤王救駕與楚襄兵禍

普通路線：等級50、名聲6、家園已開、至少第5天午時後接囚龍之地傳書。葉家軍勤王、將軍府送信、燕軍前置亦可解鎖行轅大營。

| 階段 | 選擇／操作 | 結果 |
| --- | --- | --- |
| 行轅大營 | 大帳左上方櫃子 | 昆吾圖紙 |
| 囚籠 | 保護陛下離開，皇帝存活至出口 | 金牌令箭、婁金狗獸環 |
| 吟詩 | 會試會元並護送途中吟詩四次 | 文武狀元 |
| 暫不逃走 | 先補戰力 | 延後救援 |
| 救駕後5日且完顏烏珠存活 | 楚襄圍城 | 城內可經髒街密道出城 |
| 城外 | 先赴葉家軍求援 | 第二場戰鬥可助戰 |
| 迎敵兩戰 | 勝利 | 完顏烏珠、蕭元霸、完顏亮死亡；英雄像換為主角 |
| 迎敵兩戰 | 失敗 | 楚襄城破 |
**不可逆：** 圍城前先做相關隊友及英雄像祈福；將軍府身份需另外查呂文桓生死分支。

```mermaid
flowchart TD
 A[行轅大營] --> B{皇帝存活至出口}
 B -->|是| C[令箭與獸環]
 B -->|否| D[圍城]
 C --> D
 D --> E{守城兩戰}
 E -->|勝| F[楚襄城守護者]
 E -->|敗| G[楚襄城破]
 F --> H[浮屠寺前置]
  click A href "rescue-siege" "查看相關攻略" _self
  click B href "rescue-siege" "查看相關攻略" _self
  click C href "rescue-siege" "查看相關攻略" _self
  click D href "rescue-siege" "查看相關攻略" _self
  click E href "rescue-siege" "查看相關攻略" _self
  click F href "rescue-siege" "查看相關攻略" _self
  click G href "rescue-siege" "查看相關攻略" _self
  click H href "temple-court" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [行轅大營](rescue-siege.md) · [皇帝存活至出口](rescue-siege.md) · [令箭與獸環](rescue-siege.md) · [圍城](rescue-siege.md) · [守城兩戰](rescue-siege.md) · [楚襄城守護者](rescue-siege.md) · [楚襄城破](rescue-siege.md) · [浮屠寺前置](temple-court.md)

[大理寺](temple-court.md) · [江南怪](../characters/jiangnan.md) · [獸環](../collection/beast-rings.md) · [刀](../equipment/blades.md)。

[主線原始攻略](https://heros-adventure-wiki.xd.cn/zhuxian-gonglue)（CC BY-SA 3.0）；普通、老頭門、葉家軍共通路線，燕軍與九流門專線另查。
