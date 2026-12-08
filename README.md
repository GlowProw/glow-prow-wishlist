# Glow Prow Wishlist (愿望清单库)

[Glow Prow](https://glow-prow.top) 官方与社区维护的预设愿望清单（Wishlist）数据仓库。

用于在《碧海黑帆》（Skull and Bones）配装、图鉴、掉落查询中自动标星高亮推荐物品、特定神话词条（perks）与高阶改装（mods）组合。

---

## 愿望清单索引 (Wishlist Index)

| 目录标识 | 清单名称 (zh-CN / zh-TW / en-US) | 支持语言 | 描述 |
| :--- | :--- | :--- | :--- |
| [`test-wishlist`](./test-wishlist/)<br>*(别名 `example`)* | **Glow Prow 全功能示例与综合测试愿望清单**<br>Glow Prow 全功能範例與綜合測試願望清單<br>Glow Prow Comprehensive Test & Example Wishlist | `zh-CN`<br>`zh-TW`<br>`en-US` | 涵盖船体、长炮、半加农炮、攻城臼炮、鱼雷、火箭、传奇装甲、战术家具、飞升素材与世界宝箱的全品类综合测试范例，展示多阶改装组合与词条配置。 |
| [`snb-y3s1-boss-chests-drop-tables`](./snb-y3s1-boss-chests-drop-tables/) | **SNB Y3S1 - 掉落表 - 活动、领地与神话Boss宝箱 (WT4)**<br>SNB Y3S1 - 掉落表 - 活動、領地與神話Boss寶箱 (WT4)<br>SNB Y3S1 - Drop Tables - Event, Domain and Mythic Boss Chests | `zh-CN`<br>`zh-TW`<br>`en-US` | 整理自 ToranBlackwater 的世界等级4掉落统计表，收录各大领地与神话 Boss 宝箱掉落装备与核心素材。 |
| [`no-acquisition-method-items`](./no-acquisition-method-items/) | **此物没有获取途径愿望清单**<br>此物沒有獲取途徑願望清單<br>Items with No Acquisition Method Wishlist | `zh-CN`<br>`zh-TW`<br>`en-US` | 扫描数据库全量物品生成，收录当前数据集中未配置获取线索 (obtainable) 且未配置蓝图的物品。 |

---

## 订阅与访问链接 (Subscription URLs)

### 1. 全功能综合示例 (Test & Example Wishlist)
- **简体中文 (zh-CN)**:
  - GitHub: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/test-wishlist/wishlist.zh-CN.txt`
  - CDN 加速: `https://cdn.jsdelivr.net/gh/GlowProw/glow-prow-wishlist@main/test-wishlist/wishlist.zh-CN.txt`
- **繁体中文 (zh-TW)**:
  - GitHub: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/test-wishlist/wishlist.zh-TW.txt`
  - CDN 加速: `https://cdn.jsdelivr.net/gh/GlowProw/glow-prow-wishlist@main/test-wishlist/wishlist.zh-TW.txt`
- **English (en-US)**:
  - GitHub: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/test-wishlist/wishlist.en-US.txt`
  - CDN 加速: `https://cdn.jsdelivr.net/gh/GlowProw/glow-prow-wishlist@main/test-wishlist/wishlist.en-US.txt`

### 2. Y3S1 掉落表 (Boss Chests Drop Tables)
- **zh-CN**: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/snb-y3s1-boss-chests-drop-tables/wishlist.zh-CN.txt`
- **zh-TW**: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/snb-y3s1-boss-chests-drop-tables/wishlist.zh-TW.txt`
- **en-US**: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/snb-y3s1-boss-chests-drop-tables/wishlist.en-US.txt`

### 3. 无获取途径物品清单 (Items with No Acquisition Method)
- **zh-CN**: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/no-acquisition-method-items/wishlist.zh-CN.txt`
- **zh-TW**: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/no-acquisition-method-items/wishlist.zh-TW.txt`
- **en-US**: `https://raw.githubusercontent.com/GlowProw/glow-prow-wishlist/main/no-acquisition-method-items/wishlist.en-US.txt`

---

## 清单语法规范 (Wishlist Syntax Reference)

```ini
# 元数据头（必填 title 与 description）
title:清单标题名称
description:清单描述与说明内容
version:1.0.0
author:作者名称
author_url:https://github.com/author
update_url:https://raw.githubusercontent.com/.../wishlist.txt

# 分组区块注释与标签
//notes: 分组标题说明 tags:标签1,标签2

# 基础条目
wishlist:item=物品ID#notes: 行内备注

# 携带推荐改装 (mods)
# 改装格式：<等级>.<模组ID>，等级支持 basic(基础) / advanced(高级) / special(特殊) / mythic(传奇)
wishlist:item=culverin3&mods=basic.antiBlast,advanced.antiBlast,special.antiBlast

# 携带固定/推荐词条 (perks)
wishlist:item=tearingCulverin3&perks=tearing

# 词条与多阶改装组合
wishlist:item=basilisk3&perks=raider,piercing&mods=basic.firepower,advanced.direPiercing,special.deathblow#notes: 蛇怪高爆发组合

# 分隔线
----
```
