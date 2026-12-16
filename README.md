# 星布谷地游戏资料

这里提供网站、小程序和桌面工具箱使用的游戏资料。可以按编号查单张图片，也可以下载整包。每份 [正式发布](https://github.com/jesongit/planet-data/releases/latest) 都有签名清单。GitHub 自动生成的 Source code 压缩包只包含仓库说明和验签公钥。

## 按用途下载

| 下载 | 适合的场景 | 内容 |
|---|---|---|
| [纯数据](https://github.com/jesongit/planet-data/releases/latest/download/data.zip) | 搜索、图鉴、第三方开发 | 两端 JSON、图片路径和实体别名，无图片 |
| [缩略图](https://github.com/jesongit/planet-data/releases/latest/download/images-thumb.zip) | 搜索结果、背包、列表 | WebP，长边最多 128 px，Q78 |
| [标准图](https://github.com/jesongit/planet-data/releases/latest/download/images-standard.zip) | 移动网站、小程序、图鉴网格 | WebP，长边最多 256 px，Q82 |
| [高清图](https://github.com/jesongit/planet-data/releases/latest/download/images-hd.zip) | 详情、立绘、放大预览 | WebP，长边最多 1024 px，Q88 |
| [原图](https://github.com/jesongit/planet-data/releases/latest/download/images-original.zip) | 原始尺寸、地图细节、二次处理 | 保留本版网站引用的源图片格式和字节 |

三档 WebP 保留宽高比和透明背景，小图不放大。每个图片包内的 `index.json` 指向包内相对路径。只需选择合适的规格。下载多个包时分别解压，以免覆盖同名索引。

## 查单张图片

[缩略索引](https://raw.githubusercontent.com/jesongit/planet-data/images-thumb/index.json) · [标准索引](https://raw.githubusercontent.com/jesongit/planet-data/images-standard/index.json) · [高清索引](https://raw.githubusercontent.com/jesongit/planet-data/images-hd/index.json) · [全部规格映射](https://raw.githubusercontent.com/jesongit/planet-data/data/images.json)

例如查看家具 `2448` 星礼烛光台，可以在浏览器控制台运行以下代码。示例使用最新分支方便浏览，正式应用应按下文固定提交。

```js
const base = 'https://raw.githubusercontent.com/jesongit/planet-data/images-standard/'
const response = await fetch(base + 'index.json')
if (!response.ok) throw new Error(`HTTP ${response.status}`)
const { files } = await response.json()
const path = files['furniture/2448.webp']
if (path) console.log(new URL(path, base).href)
```

`furniture/2448.webp` 是索引中的查询键。访问实际文件时使用返回的路径。路径文件名为内容的 SHA-256，便于缓存和去重。部分条目缺少可靠的编号映射，请使用数据中的 `assets/...` 逻辑路径，去掉开头的 `/`。建议缓存索引，避免每次显示图片时都下载索引。

## 仓库结构

- [main](https://github.com/jesongit/planet-data/tree/main) 保存使用说明和 [Ed25519 公钥](https://github.com/jesongit/planet-data/blob/main/signing.pub)。
- [data](https://github.com/jesongit/planet-data/tree/data) 保存 `web/`、`toolbox/` 及 `images.json`。`aliases` 将实体别名映射到逻辑路径，`files[逻辑路径]` 提供 `thumb`、`standard`、`hd`、`original` 四种位置。原图位置相对于原图压缩包。
- [images-thumb](https://github.com/jesongit/planet-data/tree/images-thumb)、[images-standard](https://github.com/jesongit/planet-data/tree/images-standard)、[images-hd](https://github.com/jesongit/planet-data/tree/images-hd) 分别存放独立 WebP 和索引。按需读取即可，无需克隆整个仓库。
- 网站和工具箱各有 `official.json`，按分类和标记编号统计正式进度。手账中保留正式图鉴以外的记录。

## 正式应用如何锁定版本

1. 从可信渠道预先固定资料公钥。读取 [最新签名清单](https://github.com/jesongit/planet-data/releases/latest/download/planet-data.json)，分别 Base64 解码 `payload` 与 `signature`。使用 Ed25519 验证 payload 原始字节，验签通过后再解析 JSON。拒绝 `sequence` 回退或同一序号内容变化。
2. 单图使用 `branches[分支名]` 下的 `commit`、`index` 和 `sha256`。从 `https://raw.githubusercontent.com/jesongit/planet-data/<commit>/<index>` 获取索引，校验 SHA-256。图片沿用同一个提交，路径取自 `files`，下载后校验文件名中的摘要。分支可能领先于正式版，跨分支读取时以签名清单列出的各自提交为准。
3. 整包读取 `packages.index`，原有应用可继续使用 `web.index` 或 `toolbox.index`。按文件描述从 `https://github.com/jesongit/planet-data/releases/download/<tag>/<name>` 下载，校验 `size` 和 `sha256` 后读取二级索引 `files`，再按同样方式校验目标附件。纯数据包不含旧版索引引用的图片分片，需要时单独获取。
4. GitHub Release 网络传输失败时可尝试在完整下载地址前加 `https://gh.pid.im/`。签名或内容校验失败时停止安装并保留旧版。网站可按需代理和缓存单图，小程序需配置可访问的合法域名。
