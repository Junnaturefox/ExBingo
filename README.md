# ExBingo

<details open>
<summary>中文说明</summary>

## 简介

ExBingo 是一个多人 **Bingo** 模组：每队一张 5×5 卡片，格子写着要收集的物品或要完成的进度，先完成目标的队伍获胜。

它是 [Yet Another Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo) 的 NeoForge 1.21.1 移植版。

模组只包含原版内容；想加入其他模组的物品/进度，可以自己做棋盘（见[教程](模组内容教程/README.md)）。

## 安装

| 项目 | 要求 |
|---|---|
| Minecraft | 1.21.1 |
| 加载器 | NeoForge 21.1.234 |
| Java | 21 |
| 许可证 | LGPL-3.0-only |

## 一局怎么玩

1. `/join <队伍>` 选队，或管理员用 `/bingo shuffleteams <队伍数>` 随机分队
2. 管理员 `/bingo start`（或在大厅菜单点「开始」）
3. 按 `Y` 看卡片，完成格子上的目标
4. 先达到胜利目标的队伍获胜，显示结算
5. 结算后可准备下一轮，或直接点「下一轮」

## 功能

- **队伍共享箱**：`/tc` 或按 `B` 打开；可选是否计入物品目标
- **同队传送**：`/teamtp <玩家>`
- **旁观者入队**：对局中可向某队发起申请，队内玩家同意即可
- **屏幕 HUD**：卡片、得分提示、队伍进度，按键可显隐
- **战绩统计**：历史对局、最佳用时、连胜
- **赛后投票**：准备倒计时期间投票选「下一轮」或「返回大厅」
- **长局自动减压**：实体过多时清理远处的掉落物、箭和普通生物（玩家、坐骑、命名实体保留）

## 棋盘

内置四个：**物品**、**进度**、**精简**、**挑战**。

- 管理员可关闭/启用：`/bingo carddisable <棋盘>`、`/bingo cardenable <棋盘>`、`/bingo carddisable list`
- 其他模组的内容默认不进卡片：用 `/bingo filter` 选入，或写自定义棋盘
- 筛选表达式、难度表、种子等细节见[指令教程](模组内容教程/Bingo指令教程.md)

## 可选联动

装了就多出对应功能，不装也能正常玩：

| 模组 | 作用 |
|---|---|
| **JEI** | 在卡片目标上查看合成配方 |
| **Simple Voice Chat** | 按队伍自动分语音频道，获胜方转旁观 |
| **Xaero 小地图** | 同步同队远处玩家位置，回大厅清理本局缓存 |
| **Curios** | 每局重置时清空饰品栏 |

权限不需要额外模组：管理员改设置，普通玩家正常参与。

## 常用指令

| 指令 | 作用 |
|---|---|
| `/bingo` | 查看当前对局设置 |
| `/bingo start [ignore_warnings]` | 开始对局 |
| `/bingo end` | 结束当前对局 |
| `/bingo reset` | 重置并回到大厅 |
| `/bingo resume` | 继续没打完的对局 |
| `/bingo nextround` | 结算后直接开下一轮 |
| `/bingo world seed [种子\|random]` | 查看 / 指定下一局地图种子 |
| `/bingo book` | 拿教程书 |
| `/bingo lobby [confirm]` | 切换到大厅模式 |
| `/bingo card`、`/bingo reroll` | 查看 / 重掷自己的卡片 |
| `/join <队伍>`、`/join spectators` | 加入队伍 / 旁观 |
| `/ready`、`/ready cancel` | 准备 / 取消准备 |
| `/tc`、`/teamtp <玩家>`、`/coords` | 队伍箱、传送队友、分享坐标 |
| `/bingostats`、`/bingoprefs` | 战绩、个人偏好 |

其余指令（对局规则、棋盘筛选、数据维护等）见[指令教程](模组内容教程/Bingo指令教程.md)。

## 按键

| 功能 | 默认键 |
|---|---|
| 查看卡片 | `Y` |
| 打开队伍箱 | `B` |
| 显示 / 隐藏 HUD | 未绑定（可在「控制」里设置） |

## 配置文件

一般不用改。服务端配置在 `config/exbingo/`，改完 `/reload` 或重启生效；`config.json` 是主配置，`game-options.json` 是对局默认规则，`tierlists/` 是难度表。游戏内设置界面与 `config.json` 双向同步，以 JSON 为准。

## 自己编译

```bash
./gradlew build   # 产物 build/libs/exbingo-<版本>.jar
./gradlew test    # 单元测试
```

需要 **JDK 21**，首次编译较慢（要下载并反编译游戏本体）。

## 文档

- [模组内容教程](模组内容教程/README.md) —— 把其他模组的内容加进棋盘
- [自定义棋盘教程](模组内容教程/自定义棋盘教程.md) —— 精确指定每个目标
- [Bingo 指令教程](模组内容教程/Bingo指令教程.md) —— 指令速查

## 致谢与许可

这个模组能存在，靠的是前人的工作：

- **[Yet Another Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo)** —— 原版模组，作者 horrificdev 与所有贡献者。玩法、代码、数据与翻译都源自这里，本项目只是把它移植到 NeoForge 1.21.1。
- **[ExBingo](https://github.com/yinfires/ExBingo)** —— 最初的 NeoForge 1.21.1 移植由 **yinfires** 完成，此后的维护、测试与反馈也离不开每一位参与者。
- **[YetAnotherBingo-TeamChest](https://github.com/ImCZFy/YetAnotherBingo-TeamChest)** —— ChengZhiFy 的作品（MIT），队伍共享箱与同队传送的设计参考了它。

本项目以 `LGPL-3.0-only` 分发。完整来源与鸣谢见 [NOTICE](NOTICE)，许可全文见 [LICENSE](LICENSE) 与 [COPYING](COPYING)，版本历史见 [CHANGELOG.md](CHANGELOG.md)。

</details>

<details>
<summary>English</summary>

## About

ExBingo is a multiplayer **Bingo** mod: each team gets a 5×5 card of items to collect or advancements to earn, and the first team to finish the goal wins.

It is a NeoForge 1.21.1 port of [Yet Another Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo).

Vanilla content only; to add other mods' content, write your own board (see the [guides](模组内容教程/README.md)).

## Requirements

| | |
|---|---|
| Minecraft | 1.21.1 |
| Loader | NeoForge 21.1.234 |
| Java | 21 |
| License | LGPL-3.0-only |

## Playing a round

1. Join with `/join <team>`, or let an operator split everyone with `/bingo shuffleteams <count>`
2. An operator runs `/bingo start` (or clicks "Start" in the lobby menu)
3. Press `Y` for your card and go after the goals
4. The first team to reach the win goal wins; the results screen appears
5. Ready up for the next round, or click "Next Round" to start it right away

## Features

- **Team chest**: `/tc` or `B`; optionally counts towards item goals
- **Team teleport**: `/teamtp <player>`
- **Spectator join requests**: ask a team to join, any member can approve
- **HUD**: card, score messages, team progress; keybind to show/hide
- **Statistics**: past games, best times, win streaks
- **Post-game voting**: vote for "next round" or "return to lobby" during the countdown
- **Long-round cleanup**: distant drops, arrows and ordinary mobs are removed when there are too many entities (players, mounts and named entities are kept)

## Boards

Four built-in boards: **Items**, **Advancements**, **Simplified**, **Challenge**.

- Operators toggle them with `/bingo carddisable <board>`, `/bingo cardenable <board>`, `/bingo carddisable list`
- Other mods' content stays off cards by default: filter it in with `/bingo filter`, or write a custom board
- Filter syntax, tier lists, seeds and more: see the [command reference](模组内容教程/Bingo指令教程.md)

## Optional integrations

Install them for extra features; the mod works without them.

| Mod | Effect |
|---|---|
| **JEI** | Open recipes from a card target |
| **Simple Voice Chat** | Team voice channels; winners move to spectators |
| **Xaero's Minimap** | Sync distant teammates; clear the round's cache in the lobby |
| **Curios** | Clear accessory slots on reset |

No permissions mod needed: operators change settings, everyone else just plays.

## Common commands

| Command | Effect |
|---|---|
| `/bingo` | Show current round settings |
| `/bingo start [ignore_warnings]` | Start the round |
| `/bingo end` | End the current round |
| `/bingo reset` | Reset and return to the lobby |
| `/bingo resume` | Continue a resumable round |
| `/bingo nextround` | Start the next round after results |
| `/bingo world seed [seed\|random]` | Show/set the next round's map seed |
| `/bingo book` | Get the tutorial book |
| `/bingo lobby [confirm]` | Switch to lobby mode |
| `/bingo card`, `/bingo reroll` | View / reroll your card |
| `/join <team>`, `/join spectators` | Join a team / spectate |
| `/ready`, `/ready cancel` | Ready up / cancel |
| `/tc`, `/teamtp <player>`, `/coords` | Team chest, teleport to a teammate, share coordinates |
| `/bingostats`, `/bingoprefs` | Statistics and personal preferences |

Everything else (round rules, card filters, data maintenance, ...) is in the [command reference](模组内容教程/Bingo指令教程.md).

## Keybinds

| Action | Default key |
|---|---|
| View card | `Y` |
| Open team chest | `B` |
| Show / hide HUD | unbound (set it in Controls) |

## Configuration

Usually nothing to change. Server config lives in `config/exbingo/`; run `/reload` or restart after editing. `config.json` is the main config, `game-options.json` holds the default round rules and `tierlists/` the difficulty lists. The in-game settings screen syncs with `config.json`, which is authoritative.

## Building

```bash
./gradlew build   # produces build/libs/exbingo-<version>.jar
./gradlew test    # unit tests
```

Requires **JDK 21**. The first build is slow (downloads and decompiles the game).

## Documentation

- [Mod content guide](模组内容教程/README.md) — bringing other mods' content into cards
- [Custom board tutorial](模组内容教程/自定义棋盘教程.md) — specifying every goal precisely
- [Command reference](模组内容教程/Bingo指令教程.md) — command cheat sheet

## Credits & License

This mod exists thanks to the work of others:

- **[Yet Another Bingo](https://modrinth.com/mod/yet-another-minecraft-bingo)** — the original mod by horrificdev and all its contributors. The gameplay, code, data and translations come from there; this project only brings them to NeoForge 1.21.1.
- **[ExBingo](https://github.com/yinfires/ExBingo)** — the initial NeoForge 1.21.1 port was written by **yinfires**; later maintenance, testing and feedback came from everyone who contributed.
- **[YetAnotherBingo-TeamChest](https://github.com/ImCZFy/YetAnotherBingo-TeamChest)** — by ChengZhiFy (MIT). The team chest and team teleport are modelled on it.

Distributed under `LGPL-3.0-only`. Full sources and credits are in [NOTICE](NOTICE); the license texts are in [LICENSE](LICENSE) and [COPYING](COPYING); release history is in [CHANGELOG.md](CHANGELOG.md).

</details>
