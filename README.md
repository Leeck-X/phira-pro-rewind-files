# Phira Pro · 练习模式失误回溯

把本仓库的文件按相同路径覆盖到官方源码上，就能编译出「官方版 + 练习模式失误回溯」的客户端。

**基线**：官方 [`Phira-Pro/Phira-Pro`](https://github.com/Phira-Pro/Phira-Pro) commit `6c2f3b5`（兼容了percy插件的api）。

## 用法

```bash
# 方式一：直接覆盖（保持目录结构）
git clone https://github.com/Phira-Pro/Phira-Pro.git
cd Phira-Pro && git checkout 6c2f3b5
cp -r /path/to/phira-pro-rewind-files/prpr /path/to/phira-pro-rewind-files/phira .

# 方式二：打补丁
git apply /path/to/phira-pro-rewind-files/rewind.patch
```

编译：推到自己仓库后跑官方 `Android Build`（手动触发，产物 `arm64-v8a`），或本地 `cargo build --release -p phira`。

## 替换的文件

| 文件 | 作用 |
|---|---|
| `prpr/src/config.rs` | 回溯档位与时长/无敌/次数配置、取值夹紧 |
| `prpr/src/judge.rs` | 判定器快照/恢复、无敌期内非完美判定按 Perfect 计 |
| `prpr/src/scene/game.rs` | 快照采样、失误检测（只认到点没接住的音符）、落点选择、瞬时回溯、暂停提示（仅练习模式生效） |
| `prpr/src/locales/{zh-CN,en-US}/game.ftl` | 局内提示文案 |
| `phira/src/scene/song.rs` | 谱面菜单里的三档练习入口 |
| `phira/src/page/settings.rs` | 设置 → 谱面 里的回溯参数 |
| `phira/src/page/settings/search_catalog.rs` | 设置搜索条目 |
| `phira/locales/{zh-CN,en-US}/settings.ftl` | 设置页文案 |
| `phira/locales/{zh-CN,en-US}/song.ftl` | 练习入口文案 |

## 功能

**入口**：谱面页右上角「…」菜单，原来的「练习」变成三档：

- **练习模式·EZ** —— 和原来一样，不回溯
- **练习模式·HD** —— 出现 Bad / Miss 就回溯
- **练习模式·IN** —— 出现任意非 Perfect 就回溯

参数在 **设置 → 谱面 → 练习回溯**：

| 项 | 默认 | 说明 |
|---|---|---|
| 回溯时长 | 5 秒 | 回到失误前多少秒（1–15） |
| 无敌时间 | 3 秒 | 按真实秒数计，不受谱面倍速影响（0–10） |
| 每局次数 | 10 | 0 = 不限（0–20） |
| 失误后 | 直接回溯 | 直接回溯 / 只暂停 / 暂停，点继续后回溯 |

行为细节：

- 回溯瞬时完成：判定、连击、血条整体回滚到指定时刻后直接从落点开始播放，没有淡入/黑屏/倒计时，也没有多余的倒退。
- 「只暂停 / 暂停后回溯」会在失误那一刻冻结画面，点「继续」后走原版那段 3-2-1 倒计时：只暂停档就是原版行为（后退 3 秒、数完继续），暂停后回溯档是回溯落地后再数一遍。
- 「暂停，点继续后回溯」这一档已经给过玩家反应时间，落地**不再送无敌**（无敌只在「直接回溯」档生效）。
- 落点自动避开 Hold 体内部与紧邻的音符，并保留落点之前的历史快照，连续失误时能继续往回退。
- 无敌时间内任何非 Perfect（Bad / Miss / Good / Great / Ok / Meh）一律按 **Perfect** 记录：不扣血、不断连、不影响准确率、不额外播放击打音效。
- 无敌期内不再触发新的回溯，避免落地后连环回滚；无敌结束后 IN 档仍要求全程 Perfect。
- 只有「音符到了它该被打的时刻却没被接住」才算失误：Tap/Hold 的 Bad·Miss、Drag/Flick 的 Miss 都会回溯；提前乱点出来的 Bad（音符还没到点）不算；Drag/Flick 被手指顺带判定成 Perfect 的情况也不会算失误。
- 只在练习模式生效；练习模式本身就不计成绩、不上传，因此不影响排行与最佳成绩。

## 注意

- 这些是**整文件**替换，不是最小 diff。官方后续版本若改动同名文件，其他功能的更新会被覆盖；升级时请改用 `rewind.patch` 重新应用。
- 只影响练习模式，普通游玩 / 观演 / 段位的判定逻辑没有改动。
