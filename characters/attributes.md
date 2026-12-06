# 五維加點、丹藥與培養

**分清基礎五維、升級自由點、丹藥與事件加成。** 五維基礎可鍛鍊至10；主角每10級一自由點，隊友每5級一點。忘憂丹可重置自由點，五顆資質丹的使用不可重置。

| 屬性 | 主要用途 | 鍛鍊方向 |
|---|---|---|
| 臂力 | 物理輸出與暴擊 | 採集等方式；隊友需核實可用方法 |
| 敏捷 | 先手、集氣 | 場景移動，留意每日上限 |
| 體質 | 生命與防禦 | 食用有品質的食物 |
| 悟性 | 武學消耗、攻防面板 | 儒聖館雕像可提供全隊經驗 |
| 福緣 | 暴擊、連擊、格擋等 | 楚襄英雄像、鑑定等；隊友需確認 |

## 推薦加點模板（編輯建議）

| 流派 | 自由點優先 | 備選 |
|---|---|---|
| 主輸出 | 臂力 | 敏捷／體質 |
| 先手控場 | 敏捷 | 體質 |
| 前排承傷 | 體質 | 臂力 |
| 回復支援 | 敏捷 | 體質 |
| 唐婉兒專屬福緣支援 | 福緣 | 敏捷 |
| 純家園隊友 | 對應設施屬性先到10 | 其他點保留 |

悟性並非無條件越高越好：低悟性有特殊內力與連擊效益；打算低悟流先不要亂升。10、25點是部分特性門檻，不保證每個角色都能達到。悟性的等級面板增益會隨當前值計算，不需要低等級時搶先投入。

```mermaid
flowchart TD
 A[加入新隊友] --> B[確認專屬特性與原生武學]
 B --> C{主要任務}
 C -->|輸出| D[臂力優先]
 C -->|先手控制或醫療| E[敏捷優先]
 C -->|承傷| F[體質優先]
 C -->|家園| G[設施對應基礎五維]
 D --> H[先練基礎再決定丹藥]
 E --> H
 F --> H
 G --> H
  click A href "./" "查看相關攻略" _self
  click B href "../skills/" "查看相關攻略" _self
  click C href "attributes" "查看相關攻略" _self
  click D href "attributes" "查看相關攻略" _self
  click E href "attributes" "查看相關攻略" _self
  click F href "attributes" "查看相關攻略" _self
  click G href "attributes" "查看相關攻略" _self
  click H href "attributes" "查看相關攻略" _self
```

**節點攻略（備用連結）：** [加入新隊友](README.md) · [確認專屬特性與原生武學](../skills/README.md) · [主要任務](attributes.md) · [臂力優先](attributes.md) · [敏捷優先](attributes.md) · [體質優先](attributes.md) · [設施對應基礎五維](attributes.md) · [先練基礎再決定丹藥](attributes.md)


[Wiki 五維](https://heros-adventure-wiki.xd.cn/wuweitisheng) · [巴哈五維指南](https://forum.gamer.com.tw/C.php?bsn=76900&snA=633) · [巴哈開局培養](https://forum.gamer.com.tw/C.php?bsn=76900&snA=1597) · [全角色](README.md) · [家園](../home/README.md)。
