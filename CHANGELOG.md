# ExBingo Changelog / ExBingo 更新日志

写法：用玩家能看懂的话，中文在前、英文在后，版本之间用 `——————` 分隔。
Format: player-facing language, Chinese first, English second, `——————` between releases.

——————

## 1.2.1 - 2026-11-28 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Bug fix

**中文**

- 对局进度现在真的随世界存档保存了（1.2.0 说的那条其实没接上）。
- 旧版本打开新存档不再覆盖数据，新存档保留为 `.newer`，升级回来改回文件名即可。
- 大厅菜单偶尔「左半边点不动」、关闭大厅世界后区块记录泄漏：已修。
- Xaero 回大厅缓存清理偶尔不触发、重启后卡在「加载中」：已修。
- 兼容：只与当前版本和 1.2.0 客户端互通，更旧的客户端只能看到聊天/标题提示；存档自动升级。

**English**

- Round progress is now really saved with the world save (the 1.2.0 note was wrong).
- Older builds preserve a newer save as `.newer` instead of overwriting it; rename it back after upgrading.
- Fixed the lobby menu not responding on its left half, and team-picker chunk records leaking.
- Fixed Xaero cache cleanup sometimes not triggering, and players stuck on "loading" after a restart.
- Compatibility: only the current and 1.2.0 clients interoperate; saves are upgraded automatically.

——————

## 1.2.0 - 2026-11-28 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 新增：结算界面「下一轮」按钮与 `/bingo nextround`；赛后投票选「下一轮 / 返回大厅」；`/bingo world seed` 指定下一局种子；记分板显示队伍人数、得分与「已准备 X/Y」；其他模组可读取棋盘信息。
- 调整：`shuffleteams` 严格按队伍数均分；高分屏 HUD 点击更准；离线玩家数据不再滞留内存；结算与观战界面刷新降频。
- 修复：`/bingo start` 无玩家卡死或假成功、`/ready cancel` 失效、准备倒计时无限重试、`/bingo debug` 不可用、`shuffleteams` 无玩家崩溃清队、`/join` 凭空建队、控制台执行报错、卡片生成失败崩服、窄窗口卡片设置崩溃、难度「+/-」重叠、临时空队刷日志、准备阶段崩溃后永久卡住、不可获得清单失效、文档与游戏不符。

**English**

- Added: "Next Round" button and `/bingo nextround`; post-game voting; `/bingo world seed`; scoreboard team counts, scores and "Ready X/Y"; a card API for other mods.
- Changed: `/bingo shuffleteams` spreads players evenly; accurate HUD clicks on high-DPI screens; offline player data released; less frequent results/spectator refreshes.
- Fixed: `/bingo start` hanging or falsely succeeding, `/ready cancel` not cancelling, the countdown retrying forever, `/bingo debug`, `shuffleteams` crashing and wiping teams, `/join` creating teams, console command errors, card generation crashes, the narrow-window card screen, overlapping difficulty buttons, empty teams spamming the log, getting stuck after a starting-phase crash, the unobtainable list, and incorrect docs.

——————

## 1.1.3 - 2026-11-25 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 新增：物品栏「团队箱子」按钮（配方书旁），等于 `/tc`。
- 修复：教程书分页截断、点击队伍箱按钮崩溃、单人存档之间大厅模式串味、专用服务器大厅模式串档。

**English**

- Added: a "Team Chest" button in the inventory next to the recipe book, same as `/tc`.
- Fixed: truncated tutorial pages, a crash from the button, and lobby mode leaking between saves.

——————

## 1.1.2 - 2026-11-23 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Bug fix

**中文**

- 修复：装了 Curios 时每局重置没有真正清空饰品栏。

**English**

- Fixed: accessory slots were not actually cleared on reset with Curios installed.

——————

## 1.1.1 - 2026-11-22 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Bug fix

**中文**

- 调整：移除 Enigmatic Legacy 的专属处理（只影响装了该模组的服务器）；README 只列实际联动的 4 个模组。

**English**

- Changed: removed the Enigmatic Legacy specific handling; the README now lists only the four integrated mods.

——————

## 1.1.0 - 2026-11-22 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 调整：移除 12 个模组专属棋盘，只留原版四个（物品、进度、精简、挑战）；升级时清理旧棋盘文件但保留玩家改过的；移除早已失效的联动入口。
- 修复：启动/`/reload` 崩溃（配置反复自我重载）、坏配置不备份、统计失败卡住对局、空计分板报错、`/bingodata` 通配符只生效一条、多连线重复计分、时间限制一跳归零、单人记录混入多人、旧队伍箱界面报错、断线后请求崩溃、HUD 监听泄漏、旁观入队界面硬编码中文。

**English**

- Changed: removed 12 mod boards leaving the four vanilla ones; upgrades clean old board files but keep edited ones; removed dead integration entries.
- Fixed: startup/`/reload` crashes from config re-entry, corrupt configs not backed up, a failed stats write freezing the round, empty scoreboard errors, `/bingodata` wildcards applying once, duplicate line scoring, time limit jumping to zero, singleplayer records in multiplayer stats, stale team chest menus, disconnect crashes, HUD listener leaks, hardcoded Chinese in the spectator screen.

——————

## 1.0.9 - 2026-11-22 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Bug fix

**中文**

- 修复：启动、`/reload` 或改配置后崩溃（配置同步反复自我重载）。

**English**

- Fixed: crashes on startup, `/reload` or after editing the config (config sync re-triggering itself).

——————

## 1.0.6 - 2026-07-16 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 新增：长局自动清理远处实体；`allowNonOpGameConfiguration` 允许非 OP 改配置；旁观者申请入队；自定义棋盘教程。
- 调整：长局周期性工作降频；全员下线时暂停计时与判定。
- 修复：对局中关服状态不一致、开局阶段关服对局没被保护、配置迁移删棋盘、旧配置覆盖新配置、自定义棋盘限制丢失、重连误清 Xaero 缓存。

**English**

- Added: long-round entity cleanup; `allowNonOpGameConfiguration`; spectator join requests; a custom board tutorial.
- Changed: less frequent periodic work in long rounds; timers pause while everyone is offline.
- Fixed: inconsistent state after a mid-round shutdown, unprotected rounds during startup phases, config migrations deleting boards, stale configs overwriting newer ones, custom board restrictions lost, reconnects clearing the Xaero cache.

——————

## 1.0.5 - 2026-07-12 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 新增：附魔之瓶经验掉落可配置（默认 100–500）。
- 修复：重置或开局时跨维度传送失败，玩家卡在加载中。
- 兼容：L2Complements 棋盘、Enigmatic Legacy 大厅遗物处理。

**English**

- Added: configurable Bottle o' Enchanting XP (100–500 by default).
- Fixed: cross-dimension teleports failing on reset, leaving players stuck loading.
- Compatibility: L2Complements board and Enigmatic Legacy lobby relic handling.

——————

## 1.0.4 - 2026-07-07 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 新增：队伍共享箱（`/tc`、按键 `B`）、箱子物品可计入目标、同队传送（`/teamtp`）、队伍功能开关、按棋盘来源调权重。
- 调整：连服务器时可在配置界面读改服务端设置；教程书补充队伍功能；模组棋盘调级、颜色变体合并。
- 修复：内存紧张时实体不显示/方块回弹/看到虚空、难度预设顺序错乱、收纳袋配方被覆盖。
- 兼容：语音连接重建时渲染大厅实体导致崩溃。

**English**

- Added: team chest (`/tc`, key `B`), optional counting towards goals, team teleport (`/teamtp`), team toggles, board-source weights.
- Changed: the config screen reads/edits server settings; the lobby book explains team features; mod boards rebalanced, colour variants merged.
- Fixed: entities not rendering and blocks rubber-banding under memory pressure, reordered difficulty presets, overridden bundle recipe.
- Compatibility: a client crash from lobby entities during a voice connection reset.

——————

## 1.0.3 - 2026-07-07 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 新增：游戏内配置入口、难度标记 S/A/B/C/D、Xaero 队友位置同步与路径点消息。
- 调整：难度标记用目标自身档位；减少无谓刷新。
- 修复：准备阶段重启覆盖选项、卡片空框、地形加载过早（卡虚空/挖不动）、重置后世界没接管、大厅左键崩溃、HUD 显示旧卡、JEI 收藏异常、收纳袋不可用。
- 兼容：难度标记支持原版与 Better Advancements。

**English**

- Added: in-game config entry, difficulty markers (S/A/B/C/D), Xaero teammate positions and shared waypoints.
- Changed: markers use the objective's own tier; fewer needless refreshes.
- Fixed: options overwritten after a lobby-phase restart, empty cards, terrain loading too early, recreated worlds not picked up, a lobby left-click crash, stale HUD cards, JEI bookmarking, unavailable bundle content.
- Compatibility: markers work with vanilla and Better Advancements.

——————

## 1.0.2 - 2026-07-04 · MC 1.21.1 · NeoForge 21.1.234 · LGPL-3.0-only · Feature update

**中文**

- 新增：可在卡片界面收藏物品。
- 调整：暮色森林棋盘分级调整，移除不适合的目标。
- 修复：网络较慢的玩家在地形加载完前被送入世界（卡虚空、挖不动）。

**English**

- Added: favourite items from the card screen.
- Changed: rebalanced the Twilight Forest board.
- Fixed: high-latency players entering the world before their terrain loaded.
