# 结构变更记录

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
