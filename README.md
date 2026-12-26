# 星布谷地游戏资料

[最新正式版](https://github.com/jesongit/planet-data/releases/latest) · [签名入口](https://github.com/jesongit/planet-data/releases/latest/download/planet-data.json) · [浏览数据](https://github.com/jesongit/planet-data/tree/data) · [版本规则](VERSIONING.md) · [变更记录](CHANGELOG.md)

这里按游戏领域整理物品、图鉴、植物、生物、料理、友邻、岛屿、活动和交易资料。读取单个 JSON、单张图片或离线分片均无需克隆仓库。GitHub 自动生成的 Source code 归档只对应默认分支，实际资料通过下列入口获取。

## 公共镜像

新接入请使用 [Distributor 下载指南](https://cdn.pid.im/docs/integration/)。从[签名目录](https://cdn.pid.im/api/v1/projects.json)选择 `data` 项目，按版本清单读取资料与三档图片。

### 旧版镜像（已停止更新）

[旧镜像签名入口](https://xdata.pid.im/planet-data.json) 和历史文件保留供旧客户端读取，不再跟随正式版更新。沿用下文公钥和验签规则，以镜像入口中已验签的 `sequence` 选择路径。

- 数据清单为 `https://xdata.pid.im/releases/data-<sequence>/manifest.json`，核对签名中的 `branches.data.sha256`。数据文件在同一前缀下，按清单的长度和 SHA-256 校验。
- 在同版 `assets/images.json` 中查询 `files[原图ID][规格]`，访问 `https://xdata.pid.im/images/<规格>/<相对路径>`。规格为 `thumb`、`standard` 或 `hd`。校验文件名中的 SHA-256。原图和 ZIP 仍从 GitHub 的签名附件索引获取。
- 镜像不可用时可按同一签名快照从 GitHub 下载。校验失败时保留已验证快照。旧版不可用时不要拼接其他版本的文件。

### 旧版维护记录

[旧版分发工作流](.github/workflows/sync-r2.yml) 已停用。新的 [R2 任务](.github/workflows/distributor-r2.yml) 独立同步 Distributor 的签名目录，继续使用 `xdata` 环境。以下仅记录旧版工作流启用时的操作。

从 `main` 手动运行时，`latest` 补齐当前正式版并切换镜像入口，`data-N` 仅补齐历史文件。勾选 `check_only` 只验证发行包。首次启用或中断后手动执行 `latest` 即可。不删除旧对象，同序号不同内容或已存在对象冲突时停止。仅支持从 `data-3` 开始的 1.x 发布协议，新主版本需先审核。

`xdata` 环境需要变量 `R2_ACCOUNT_ID` 和仅限 `planet-data` 桶的对象读写密钥 `R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY`。仅允许可信维护者发布 `data-*` 标签或修改 `main` 的工作流。版本目录与图片按不可变内容缓存，根入口禁用缓存。分发不使用签名私钥，也不会修改 GitHub 发布。

## 从一件家具开始

在 [家具列表](https://raw.githubusercontent.com/jesongit/planet-data/data/items/furniture.json) 找到 `id = 2448` 的星礼烛光台。`image` 是原图 SHA-256。用它查询 [标准图索引](https://raw.githubusercontent.com/jesongit/planet-data/images-standard/index.json) 的 `files`，即可得到相对于该图片分支的路径。以下示例适合临时浏览，程序接入请固定签名中的提交。

```js
const raw = 'https://raw.githubusercontent.com/jesongit/planet-data/'
async function read(path) {
  const res = await fetch(raw + path)
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  return res.json()
}
const items = await read('data/items/furniture.json')
const item = items.find(x => x.id === 2448)
const index = await read('images-standard/index.json')
console.log(item.name, raw + 'images-standard/' + index.files[item.image])
```

## 领域和关联

[数据清单](https://raw.githubusercontent.com/jesongit/planet-data/data/manifest.json) 的 `files` 列出本版全部逻辑路径、字节数与 SHA-256。每个领域文件都能单独下载。实体编号以所在领域为作用域，不依赖数组顺序，也不要按显示名称关联。

| 路径 | 主要内容 |
|---|---|
| `items/` | 家具、服饰、套装、材料、货币、动作等。套装通过 `memberIds` 指向对应物品 |
| `collection/` | 图鉴条目、正式收录和奖励。`official.json` 中 `entryId` 指向 `entries.json` 的 `id`，`category` 和 `entityId` 标识对应实体 |
| `creatures/`、`plants/`、`cooking/` | 物种与栖息地、种子与变种、食材和配方。配方编号和产物 `productId` 可以不同 |
| `characters/`、`world/` | 友邻和偏好、信件与奖励、岛屿资源、生物分布、星图和相遇条件 |
| `activities/`、`economy/` | 章节与任务关联、成就、活动、商品、销售条件和价格参数 |
| `assets/images.json` | `files[图片 ID]` 给出四种规格的相对路径 |

图鉴和商品可含 `entity`。例如 `{"domain":"items/furniture","id":1101}` 指向 `items/furniture.json` 内的 `id = 1101`。相同名称、说明和图片可省略，先读取主实体的展示字段，再应用当前记录的显式值，保留各自的编号。仅使用清单中已知的领域路径。

正式图鉴单独列出收录关系。家具 `2448` 有实体，本版不计入正式收录。`points` 通常为固定分值，生物为一至三星对应的累计分值，取对应星级一项。`cooking`、`flowers`、`crop-variants` 分别关联配方、花株和变种，图鉴编号对应产物、花材和果实。`plants`、`materials` 直接使用图鉴编号。

从 [data-5](https://github.com/jesongit/planet-data/releases/tag/data-5) 起使用 1.1.0 结构。`characters/letters.json` 按信件编号区分同文但奖励不同的信件。`economy/shop-details.json` 的 `offers` 通过 `id` 与 `economy/shops.json` 的 `offers` 关联。新增字段及兼容性说明见[变更记录](CHANGELOG.md)。

1.2.0 结构增加住宅等级、旅行、日历、服饰交易等资料。友邻委托以编号关联 `requests` 和 `requestDetails`。标有 `source = supplement` 的记录保留对应修订，使用时优先读取当前配置。校验完整快照前，请先按签名入口中的结构版本和摘要选择对应规范。

1.3.0 在 `cooking/recipes.json` 中增加可选的 `advanceRecipeId`。用它查找同表中 `id` 相同的目标菜谱。查找进阶来源时，保留所有 `advanceRecipeId` 等于当前菜谱 `id` 的记录。两端可以跨菜类或品质相同。1.2.0 及更早版本未提供这一关联。

1.4.0 起，露卡解锁、住宅评分、染发、当季纪念礼和唤舟套组随客户端配置更新。这五份专题使用 `source = client`，来源修订取清单中的 `game.dataRevision`。读取旧版时仍需识别 `sourceRevision`。路面和印花可通过 `itemId` 关联解锁物品。唤舟商品的 `memberId` 可为空，核对套组时先检查商品本身是否为成员，再检查该映射。详见[变更记录](CHANGELOG.md)。

## 图片与离线包

| 规格 | 内容 | 浏览分支 |
|---|---|---|
| `thumb` | 长边最多 128 px，WebP Q78 | [缩略图](https://github.com/jesongit/planet-data/tree/images-thumb) |
| `standard` | 长边最多 256 px，WebP Q82 | [标准图](https://github.com/jesongit/planet-data/tree/images-standard) |
| `hd` | 长边最多 1024 px，WebP Q88 | [高清图](https://github.com/jesongit/planet-data/tree/images-hd) |
| `original` | 保留所引用素材的原始字节 | 仅离线分片 |

WebP 保留透明度和宽高比，不放大小图。每种规格按**原图 ID 的首个十六进制字符**分成 16 片。路径为 `<首位>/<该规格字节的 SHA-256>.<扩展名>`。例如 ID 以 `f` 开头的标准图位于 `images-standard-f.zip`。单图地址中的文件名摘要可能与原图 ID 不同。

[附件索引](https://github.com/jesongit/planet-data/releases/latest/download/index-packages.json) 的 `files` 给出 `data.zip` 和 `images-<规格>-<0至f>.zip` 的实际下载位置。`data.zip` 包含完整 JSON 目录和索引，不含图片。可只下载缺少的档位和分片。相同摘要的本地文件可复用，未变化的包可能仍保存在历史标签下。

## 可靠下载

1. 从可信渠道预先固定 [Ed25519 公钥](signing.pub)。读取上方签名入口，分别按标准 Base64 解码 `payload` 和 `signature`。先验证 payload 原始字节，再解析 UTF-8 JSON。检查 `sequence`、`schemaVersion` 和既有版本记录。历史选择见 [版本规则](VERSIONING.md)。
2. `branches[分支名]` 给出 `commit`、`index` 和 `sha256`。从 `https://raw.githubusercontent.com/jesongit/planet-data/<commit>/<index>` 下载并校验索引。数据文件按 `files` 比对长度与摘要。图片按索引相对路径下载并核对文件名摘要。各分支分别使用自己的固定提交，分支头可能领先正式版。
3. `packages` 和 `history` 分别描述附件索引和历史索引。按 `{tag,name,size,sha256}` 从 `https://github.com/jesongit/planet-data/releases/download/<tag>/<name>` 获取，校验字节数和完整 SHA-256 后再解析。各 ZIP 同样按其自身描述定位并验证。仅接受本仓库的合法标签和文件名，禁止目录穿越及不安全解压。
4. 网络连接失败可尝试在完整 Release 地址前加 `https://gh.pid.im/`。校验失败时停止安装，保留上次可用快照。暂存并验证同一发布所需内容后再切换版本。

[签名载荷 Schema](schemas/manifest.schema.json) 描述解码后的入口。[领域 Schema](schemas/catalog.schema.json) 的根对象以清单中的文件路径为键，值为对应文件解析后的 JSON，不含清单自身。可单独使用 `properties[路径]` 校验一份文件。签名中的 `schemaSha256` 为领域 Schema 原文件的 SHA-256。规范用于校验对应版本，增量读取时可仅关注所需字段。
