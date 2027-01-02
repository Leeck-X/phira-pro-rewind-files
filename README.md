# Phira Pro · 失误回溯

把本仓库的文件按相同路径覆盖到官方源码上，就能编译出「官方版 + 失误回溯」的客户端。

**基线**：官方 [`Phira-Pro/Phira-Pro`](https://github.com/Phira-Pro/Phira-Pro) commit `060f6259`（2027-01-01，含设置页抽屉主题与设置搜索、Pulse 示例插件与界面编辑工具、英语/印尼语翻译完善等最新改动）。

## 用法

```bash
# 方式一：直接覆盖（保持目录结构）
git clone https://github.com/Phira-Pro/Phira-Pro.git
cd Phira-Pro && git checkout 060f6259
cp -r /path/to/phira-pro-rewind-files/prpr /path/to/phira-pro-rewind-files/phira .

# 方式二：打补丁
git apply /path/to/phira-pro-rewind-files/rewind.patch
```

编译：推到自己仓库后跑官方 `Android Build`（手动触发，产物 `arm64-v8a`），或本地 `cargo build --release -p phira`。

## 替换的文件

| 文件 | 作用 |
|---|---|
| `prpr/src/config.rs` | 回溯开关、触发档位、时长/无敌/次数配置、取值夹紧 |
| `prpr/src/judge.rs` | 判定器快照/恢复、无敌期内非完美判定按 Perfect 计 |
| `prpr/src/scene/game.rs` | 快照采样、失误检测（只认到点没接住的音符）、落点选择、瞬时回溯、无敌倒计时 |
| `prpr/src/scene/ending.rs` | 结算页：开启回溯时成绩等级图标随机旋转几度 |
| `phira/src/replay.rs` | 回放录制：回溯时丢弃落点之后的旧事件，录像不重开，回放保留完整手势与得分 |
| `prpr/locales/{zh-CN,en-US}/game.ftl` | 局内提示文案 |
| `phira/src/page/settings.rs` | 设置 → 谱面 里的回溯参数 |
| `phira/src/page/settings/search_catalog.rs` | 设置搜索条目 |
| `phira/locales/{zh-CN,en-US}/settings.ftl` | 设置页文案 |

## 功能

**入口**：**设置 → 谱面 → 失误回溯**（开关，默认关闭）。

| 项 | 默认 | 说明 |
|---|---|---|
| 失误回溯 | 关 | 总开关 |
| 回溯触发 | Full Combo | 血条归零 / Full Combo（出 Bad·Miss 就回溯）/ All Perfect（非 Perfect 就回溯） |
| 回溯时长 | 5 秒 | 回到失误前多少秒（1–15） |
| 延迟回溯 | 0 秒 | 失误后等几秒再回滚（0–5，按真实秒数计，不受倍速影响），落点仍按失误那一刻算 |
| 无敌时间 | 3 秒 | 按真实秒数计，不受谱面倍速影响（0–10） |
| 每局次数 | 10 | 0 = 不限（0–20） |

行为细节：

- 延迟回溯设为 N 秒时，失误后先照常打 N 秒，到点再回滚到「失误时刻 − 回溯时长」。
- 回溯瞬时完成：判定、连击、血条整体回滚到指定时刻后直接从落点开始播放，没有淡入/黑屏/倒计时，也没有多余的倒退。
- 落点自动避开 Hold 体内部与紧邻的音符，并保留落点之前的历史快照，连续失误时能继续往回退。
- 只要出现非 Perfect 的判定就算失误并回溯：Tap/Hold 的 Bad·Miss、Drag/Flick 的 Miss、以及提前乱点出来的 Bad 都算；Drag/Flick 被手指顺带判定成 Perfect 的不算。
- 无敌时间内任何非 Perfect（Bad / Miss / Good / Great / Ok / Meh）一律按 **Perfect** 记录：不扣血、不断连、不影响准确率、不额外播放击打音效。
- 无敌期内不再触发新的回溯，避免落地后连环回滚；无敌结束后按触发档位继续判定。
- 结算小特效：开启回溯打出的成绩，等级图标会绕自身中心随机歪 8°–16°，一眼能认出这是开回溯打出来的局。
- 局内 HUD：落点后连击数下方显示无敌倒计时；无敌结束后换成「距上次失误」计时，一直走到下一次失误；下方常驻「回溯 剩余/上限」（上限设 0 时显示「不限」）。

## 注意

- 这些是**整文件**替换，不是最小 diff。官方后续版本若改动同名文件，其他功能的更新会被覆盖；升级时请改用 `rewind.patch` 重新应用。
- 只在**普通游玩**生效；练习模式 / 观演 / 段位不提供回溯，判定逻辑没有改动。
