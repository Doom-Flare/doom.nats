# doom.nats · 自然生成与刷怪规则

如果地图只需要增加怪物数量，可以调高容量上限。要限制某一类生物出现的位置，则可以单独设置群系、光照和脚下方块等条件。

启用接管模式后，数据包负责选点、检查生成条件和处理生物消失。它会修改原版自然生成规则，安装前请记录世界当前的设置。

[English](README.en.md) · [许可条款](LICENSE)

## 下载与安装

| Minecraft Java 版 | 下载文件 |
|---|---|
| 1.21.5 | [doom.nats-v4.32.0-mc1.21.5.zip](dist/doom.nats-v4.32.0-mc1.21.5.zip) |
| 1.21.6–1.21.8 | [doom.nats-v4.32.0-mc1.21.6-1.21.8.zip](dist/doom.nats-v4.32.0-mc1.21.6-1.21.8.zip) |
| 1.21.9–1.21.10 | [doom.nats-v4.32.0-mc1.21.9-1.21.10.zip](dist/doom.nats-v4.32.0-mc1.21.9-1.21.10.zip) |
| 1.21.11–26.2 | [doom.nats-v4.32.0-mc1.21.11-26.2.zip](dist/doom.nats-v4.32.0-mc1.21.11-26.2.zip) |
| 26.3 | [doom.nats-v4.32.0-mc26.3.zip](dist/doom.nats-v4.32.0-mc26.3.zip) |

选一份与游戏版本匹配的压缩包。可用 [SHA256SUMS.txt](dist/SHA256SUMS.txt) 核对下载文件。

1. 解压后，找到直接包含 `pack.mcmeta` 的目录。若目录名带版本后缀，可改为 `doom.nats`。将它放到存档的 `datapacks/` 下。服务器使用实际世界目录。
2. 检查 目录层级，例如 `datapacks/doom.nats/pack.mcmeta`。若有两层同名目录，保留含有 `pack.mcmeta` 的那一层。
3. 执行 `/reload`，再用 `/datapack list enabled` 确认已启用。

需要排查加载或生成问题时，可加装 [日志包](dist/doom.log-multi.zip) 和 [自检包](dist/doom.nats-selftest.zip)。[实验版](docs/wiki/实验性变体-v4x.md) 支持额外的生成条件和回调，与上表的常规版共用命名空间，同一世界只能启用其中一份。

## 调整数量

用 `/function doom.nats:debug/all` 查看当前计数。测试时尽量保持玩家位置、难度和模拟距离一致。下例把容量上限调到基准值的 150%。

```mcfunction
/data modify storage doom.nats:config qty set value 150
/function doom.nats:cfg/apply
```

容量决定最多能有多少生物。实际数量还受可用区块、光照和生成间隔影响。调低上限后，已有生物会随消失规则逐步减少。将 `qty` 设回 `100` 并重新应用，即可恢复默认比例。

## 修改生成条件

只想调整单个物种时，从[游戏内规则示例](docs/wiki/快速上手-在游戏里改规则.md)开始。修改前记录已有配置，尤其是会整体替换的列表。需要批量维护规则时，查看[生成器说明](src/README.md)。

## 停用与卸载

先执行 `/function doom.nats:mode/off`。这会清理本包生成的生物、停止后续生成，并开启原版自然生成。确认后再移除数据包并执行 `/reload`。如果地图原本关闭了自然生成，请恢复原设置。

## 参考资料

- [安装、升级和校验](docs/wiki/安装与升级.md)
- [配置项与生效方式](docs/24-玩家能改动的一切.md)
- [版本兼容性](docs/25-兼容与版本.md)
- [已知限制](docs/wiki/已知限制.md)
- [文档索引](docs/README.md) · [更新记录](CHANGELOG.md)
