# ShiroBot MemePlugin

独立的表情包插件：本地表情库、群聊自动采集、QQ 商城表情入库、
按关键词/情绪检索。

## 能力

- 本地图片：PNG / JPEG / GIF / WebP，原始字节保存，不重编码，保留动图。
- 群聊采集：默认只收表情图（`SubType=sticker`、GIF/WebP）和 `QIncomingMarketFace`；
  可用 `#meme save` 手动收录被引用的图片；`#meme off` 按群关闭。
- 去重：SHA-256 精确去重 + dHash 视觉指纹（可选）+ 商城表情 EmojiId/PackageId；索引原子写；容量上限和 LRU 清理。
- 检索：标签、描述、情绪（happy/sad/angry/confused/shy/daily），支持关键词。
- 换图：每轮检索优先避开本会话最近 30 张图。若全部发过，先避开上一张，再允许重复。使用次数不影响检索排名。
- 发送：通用 `ImageSegment`；QQ 适配器可用时尝试 `QOutgoingImage.SubType="sticker"`，
  失败自动回退普通图片。
- AI 聊天工具：通过 AI 聊天插件的契约提供 `send_meme` 工具（只选图）和同名的回复后动作（在 AI 聊天发出文字后发图）。
  优先搜索完整短语。未命中时按空格、标点或“的”拆词，连写的中文也会尝试按图库标签拆分。优先选择命中词数最多的图片，并保留指定的情绪条件。
  关键词仍未命中时，按指定情绪选图。未指定情绪时从关键词推断。手动搜索和 `meme.select` 仍严格匹配。
  运行时只交换 JSON，两个插件都可以单独卸载和更新。
- 冷却：每会话冷却和每小时上限，避免刷屏。

## AI 回复配图

在 AIChat 的「插件工具」中接入 `chat.tool.send_meme`，工具说明和参数覆盖留空，以便模型读取 Meme 当前提供的说明。无需开启群聊主动插话。

- 普通回复时，模型可用 `as_reaction=true` 提交自己准备表达的内容关键词和情绪。Meme 按 `[meme]` 下的 `reply_meme_chance_percent` 决定是否配图，默认 30，范围 0–100。同一条消息重复调用不会增加概率。只有选到合适的表情、AIChat 确认已发文字时才会附图。
- 用户明确要图时，用 `as_reaction=false` 跳过配图概率。若关键词和情绪均无匹配，先选日常表情（`daily`），最后从全库随机选一张。旧调用方省略该参数时沿用此行为。

概率只作用于模型提交的配图请求。Meme 无法读取最终回复正文，模型未调用工具时不会自动补发。

## 安装

在插件市场中安装.

## 命令

```text
#meme                    查看帮助
#meme list [关键词]      查看数量
#meme random [关键词]    随机发送一张
#meme save               引用图片/商城表情后收录
#meme add <url> [标签]   管理员添加外部图片
#meme tag <ID> <标签>    管理员修改标签（ID 可用列表中的 8 位前缀）
#meme del <ID>           管理员删除（ID 可用前缀）
#meme off / on           管理员开关本群自动采集
#meme stats              查看容量
#meme retag [all]        管理员：AI 重新标注；all 标注全部
#meme clean [confirm]    管理员：预览/删除 AI 判定为截图、照片的内容
```

## 许可证

[GPL-3.0-only](LICENSE)
