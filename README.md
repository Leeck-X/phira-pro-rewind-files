# Phira Pro · 失误回溯（核心替换文件）

把本仓库的 9 个文件按相同路径覆盖到官方源码上，就能编译出「官方版 + 失误回溯」的客户端。

**基线**：官方 [`Phira-Pro/Phira-Pro`](https://github.com/Phira-Pro/Phira-Pro) commit `6c2f3b5`（兼容了percy插件的api）。

## 用法

### 方式一：直接覆盖（推荐）

```bash
git clone https://github.com/Phira-Pro/Phira-Pro.git
cd Phira-Pro
git checkout 6c2f3b5

# 把本仓库的 prpr/ 与 phira/ 两个目录整体拷进去，保持目录结构
cp -r /path/to/phira-pro-rewind-files/prpr /path/to/phira-pro-rewind-files/phira .
```

### 方式二：打补丁

```bash
git clone https://github.com/Phira-Pro/Phira-Pro.git
cd Phira-Pro
git checkout 6c2f3b5
git apply /path/to/rewind.patch
```

### 编译

- 官方 CI：把改好的代码推到自己仓库，在 Actions 里手动跑 `Android Build`（`workflow_dispatch`），产物为 `arm64-v8a` 的 APK。
- 本地：`cargo build --release -p phira`（需要官方要求的 Rust 工具链与系统依赖）。

## 替换的文件

| 文件 | 作用 |
|---|---|
| `prpr/src/config.rs` | 5 个设置项与取值夹紧、计入「不可上传项」 |
| `prpr/src/judge.rs` | 判定器快照/恢复、无敌期 Bad·Miss 按 Perfect 计 |
| `prpr/src/scene/game.rs` | 快照采样、失误检测、回溯落点选择、执行回溯、倒计时显示 |
| `prpr/src/locales/{zh-CN,en-US}/game.ftl` | 局内提示文案 |
| `phira/src/page/settings.rs` | 设置 → 谱面 页的回溯设置 |
| `phira/src/page/settings/search_catalog.rs` | 设置搜索条目 |
| `phira/locales/{zh-CN,en-US}/settings.ftl` | 设置页文案 |

## 功能

设置 → **谱面** → 「失误回溯」。

| 设置项 | 默认 | 说明 |
|---|---|---|
| 失误回溯 | 关 | 总开关 |
| 回溯触发 | Bad / Miss | 可选：血条归零 / Bad·Miss / 任意非 Perfect |
| 回溯时长 | 5 秒 | 回到失误前多少秒（1–15） |
| 无敌时间 | 3 秒 | 按真实秒数计，不受谱面倍速影响（0–10） |
| 每局次数 | 10 | 0 = 不限（0–20） |

- 回溯时判定、连击、血条整体回滚到指定时刻，画面淡入并显示「回溯 5.0 秒」，恢复后显示无敌倒计时。
- 落点会自动避开 Hold 体内部与紧邻的音符，并保留落点之前的历史快照，连续失误时能继续往回退。
- 无敌时间内任何 Bad / Miss 一律按 **Perfect** 记录：不扣血、不断连、不额外播放击打音效。
- 开启后与自动游玩同口径：**不上传成绩，也不计入最佳成绩**（本地历史与回放照常保存）。

## 注意

- 这些是**整文件**替换，不是最小 diff。官方若在后续版本改动同名文件，其他功能的更新会被这些文件覆盖；升级时请改用 `rewind.patch` 在新版本上重新应用。
- 功能改变成绩口径（无敌期失误按 Perfect 计），仅供个人/自建版本使用。
