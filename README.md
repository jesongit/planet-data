# 星布谷地游戏资料

本仓库通过 [GitHub Releases](https://github.com/jesongit/planet-data/releases) 为网站和桌面工具箱分发同一版本的游戏资料和图片。下载数据请使用发布附件。GitHub 自动生成的 Source code 压缩包只包含仓库说明及验签公钥。

- [最新签名清单](https://github.com/jesongit/planet-data/releases/latest/download/planet-data.json)
- [最新网站索引](https://github.com/jesongit/planet-data/releases/latest/download/index-web.json)
- [最新工具箱索引](https://github.com/jesongit/planet-data/releases/latest/download/index-toolbox.json)
- [Ed25519 公钥](./signing.pub) 使用标准 Base64 编码。应用应通过可信渠道核对并固定公钥。

## 安装与校验

1. 获取签名清单。分别 Base64 解码 `payload` 和 `signature`，用固定公钥验证原始字节后再解析 JSON。检查 `sequence` 单调递增，同一序号只能对应相同内容。
2. 从 `web.index` 或 `toolbox.index` 读取 `tag`、`name`、`size` 和 `sha256`。使用 `https://github.com/jesongit/planet-data/releases/download/<tag>/<name>` 下载对应索引，按大小及 SHA-256 校验。更新时使用固定标签可以避免跨版本混用。
3. 按二级索引 `files` 提供的逻辑路径和附件描述下载所需文件，校验后切换本地版本。网络失败时可以尝试在完整 GitHub 地址前添加 `https://gh.pid.im/`。签名或摘要不符时停止安装并保留旧版本。

两端 `official.json` 给出正式图鉴范围和积分。工具箱手账允许记录额外条目，统计正式进度时请按对应分类和标记编号取交集，保留其他已有标记。
