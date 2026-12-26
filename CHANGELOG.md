# 结构变更记录

## 1.4.0

露卡、住宅评分、染发、当季纪念礼和唤舟套组改用当前客户端配置。五份专题的 source 改为 client，移除 sourceRevision，来源修订以清单为准。露卡解锁新增必填 description。路面和印花有解锁物品时输出 itemId。唤舟商品增加名称和可空的套组映射 memberId，衣橱交易可提供物品名。娱乐用具未配置说明时省略 description。读取器需按签名版本选择规范，读取旧版时保留原有补充资料来源和兼容逻辑。

## 1.3.0

在 `cooking/recipes.json` 中新增可选正整数 `advanceRecipeId`，指向同一快照内进阶目标菜谱的 `id`。该编号来自客户端菜谱配置，与成品编号、分享装和同类盛宴分别处理。多道菜可以进阶到同一个目标，按目标编号反查即可获得全部来源。菜类和品质不限制关联。

沿用 [1.2.0 规范](https://github.com/jesongit/planet-data/tree/ee0cbdb30295aaa4e876672b6757e3adc1275985/schemas) 的编号和其他字段。1.3.0 中缺少此字段表示该菜谱未配置直接进阶。旧版快照没有这项信息。读取方按已验签的版本选择对应规范，无需迁移原有收藏。

## 1.2.0

沿用 [1.1.0 规范](https://github.com/jesongit/planet-data/tree/40952eba86c9e15dc1947f3b3ec6656a70d135ac/schemas) 的实体和图鉴编号、签名、图片寻址及旧字段语义。增加 13 份独立文件和 13 份现有文件的可选字段。校验完整快照时使用本次签名对应的 Schema。仅支持旧版的读取方可继续使用原快照。缺省值不代表零、已解锁或已开放。

- `items/furniture.json`、`items/furniture-sets.json` 和 `items/appearance.json` 补充细分类、获取途径和服饰属性。`collection/entries.json` 增加套组、解锁卡、活动成员、展示编号与研究奖励。图鉴套组不等同商品套装，活动编号不能直接作为季节奖励编号。`candidate` 表示候选译文，不能据此判定研究完成。`creatures/species.json` 新增图鉴栖息地等字段，`activities/achievements.json` 的 `categoryKnown` 标识分类是否已确认。
- `cooking/recipes.json` 的 `defaultSlots` 按 `slot` 关联，不能用精确材料的数组位置代替。`plants/crops.json`、`plants/variants.json`、`plants/flowers.json` 补充虫害、品种、品质和杂交信息。`plants/cultivation.json` 的 `gradeConditions` 为全局条件，保留配置位置与分值。
- `characters/neighbors.json` 新增评价、好感任务、能力说明和委托细节。按委托 ID 关联 `requests` 与 `requestDetails`。`threshold` 与 `thresholdText` 独立保留，条件引用不能作为可执行条件。
- `world/calendar.json` 的起止时间保留配置原文，无时区。`world/travel.json` 提供登陆消耗。`world/islands.json` 的 `levelWeights` 按等级列出权重，不表示概率。`world/home-levels.json` 给出住宅等级、尺寸、消耗和可确认的评分门槛，`testLabel` 仅标注名称中明确带有测试后缀的配置，配置存在不代表可用。
- `economy/wardrobe.json` 按交易行列出服饰币商品与条件。`economy/item-values.json` 按 `itemId` 给出 `valueField14`，可对照鱼价及食材基价，不能据此推断所有物品均可出售。
- `world/luca-levels.json`、`economy/voyage-offers.json`、`activities/souvenir-rewards.json` 为当前客户端的露卡等级消耗、唤舟池及兑换、纪念礼奖励及兑换。唤舟按 `groupId` 关联，纪念礼同档可有多行，空费用不重复计价。
- `world/luca.json`、`world/homes.json`、`items/hair.json`、`activities/souvenirs.json`、`economy/voyage.json` 均标注 `source = supplement` 与 `sourceRevision`。仅作对应修订的补充资料，住宅文件只保留评分标准，其余按等级、花材 ID、奖励 ID 或池 ID 关联。与当前配置不一致时优先采用当前配置，不应用旧值填补当前缺项。

## 1.1.0

自 [data-5](https://github.com/jesongit/planet-data/releases/tag/data-5) 启用。保留 1.0.0 的图鉴主键、图片路径和签名协议。升级时改用 1.1.0 的两份 Schema 校验签名载荷和数据目录，按同一签名快照更新数据和图片索引。仅支持 [1.0.0 规范](https://github.com/jesongit/planet-data/tree/db502fe/schemas) 的读取方可继续使用已验证的 [data-4](https://github.com/jesongit/planet-data/releases/tag/data-4) 快照。

- `economy/shop-details.json` 按货架、商品行 ID 连接 `economy/shops.json`，保留原始数值、条件与追踪器。字段 10 为参考值，不推断货币、限购或最终成交价。
- `characters/letters.json` 按信件 ID 收录正文和明确关联的奖励，不按标题或正文去重。
- `world/regions.json` 补充示意底图、位置来源、岛屿图标及邂逅限制。底图和坐标为补充资料，不能用来推断精确距离。底图的宽高对应原图，标记使用以左上角为原点的归一化坐标。展示时请保留 `credit` 署名。
- `world/islands.json` 增加场景编号、补充分类、客户端字段 26 和 27 的物品引用。`abundanceChest.linkSource` 表明岛屿与奖励组的对应关系来自补充资料，成员和数量从当前客户端读取。没有配置时不补零。
- `activities/season.json` 增加奇季分卷、章节卡图和照片、双语文案及有序任务编号，按编号关联 `activities/quests.json`。章节和任务的名称可能重复，请使用编号关联。
- `activities/chapters.json` 按来源顺序保留任务编号。`activities/quests.json` 将当前任务表无法解析的后继编号单列在 `unresolvedNextTaskIds`。`acceptReferences` 只索引接取条件中出现的任务、活动、友邻好感和等级引用，可能含否定分支和历史编号，不能用来判定解锁。`activities/events.json` 保留按钮文案与字段 12 中的物品数值对，不能据此判定线上开放或发奖。
- `cooking/recipes.json` 补充配方档次、原料槽位、分享装配方及菜谱所在奖励组。分享装有独立编号，不保证是主配方列表中的一条记录。`plants/crops.json` 增加生长阶段编号和周期枚举，`plants/chains.json` 增加种植效果枚举。

## 1.0.0

首个统一结构版本自 `data-3` 启用。游戏修订 `1812834`，提取来源 `1.0.0-d582b6c0ff67`。

- 按领域拆分 43 份游戏数据，另有一份图片映射。图鉴、商品等记录通过 `entity.domain` 和 `entity.id` 引用主实体。相同的名称、说明和图片从主实体取得。
- 家具实体 1132 件，正式图鉴收录其中 953 件。全部正式收录共 2329 条，集中存放在 `collection/official.json`。图鉴之外的业务记录由读取方自行保存。
- 6002 张原图使用完整 SHA-256 作为 ID。三档 WebP 提供固定提交访问，连同原图共四种规格，每种分 16 片。附件索引允许直接引用旧标签中的同内容附件。
- 发布入口保留 Ed25519 签名，新增全局结构版本、结构摘要和历史索引。旧的分端索引、应用业务版本、路径别名和按应用预生成的视图已移除。升级时需重新读取领域文件并建立本地关联。旧格式和新格式的缓存应分开管理。

## 统一版本之前

`data-1`、`data-2` 保留原签名和附件，未赋予全局结构版本。需要旧结构的读取方可固定 [data-2](https://github.com/jesongit/planet-data/releases/tag/data-2)，迁移后再跟随最新发布。
