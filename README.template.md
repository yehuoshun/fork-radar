<div align="center">

# 📡 fork-radar

**我 fork 过的开源项目，全摊在一页里。**

我只翻 GitHub 第一页 —— 后面的仓库基本不看，fork 也跟着沉底。
这张表把它们捞起来，标出哪些落后上游、哪些我动过手，每天自动刷新。

{{TOTAL_LINE}}

[![fork_radar](https://github.com/yehuoshun/my-cron/actions/workflows/task-fork_radar.yml/badge.svg)](https://github.com/yehuoshun/my-cron/actions/workflows/task-fork_radar.yml)

数据快照：{{GENERATED_AT}}

</div>

> 这张 README 由脚本生成，**别手改**：改文案动 `README.template.md`，改分组和备注动 `curation.json`。

## 怎么读

| 状态 | 含义 |
| --- | --- |
| ✅ 同步 | 和上游完全一致 |
| ⬇️ 落后 N | 上游有 N 个新提交我没跟上 |
| ✏️ 领先 N | 我在 fork 上改出了上游没有的 N 个提交 |
| ✂️ +A / −B | 两边都动过：我多 A 个提交，上游多 B 个 |
| 🗄️ 上游已归档 | 上游作者归档了仓库，不用再等更新 |
| ⛔ 上游已删 | 上游仓库消失（删库或封禁），fork 成了唯一副本 |
| ❔ 未知 | 分支名或接口异常，算不出差异 |

「我的改动」列 = 相对上游多出来的提交数，`—` 表示我没碰过。

## 总览

{{OVERVIEW}}

## 分组

{{GROUPS}}

## 值得回头看

{{WATCHLIST}}

---

## 这套东西怎么用

- **新增 fork 不用管**：只要 fork 了公开仓库，第二天自动出现在表里。想立刻看到就跑 `yehuoshun/my-cron` 的 `Actions → fork_radar · 刷新 fork 快照与 README → Run workflow`。
- **分组放错了**：改 `curation.json` 里那一条的 `group`，下次刷新自动重排。
- **想给自己也做一份**：fork [yehuoshun/my-cron](https://github.com/yehuoshun/my-cron)，配一个能读写自己 `fork-radar` 仓库的 `FORK_RADAR_TOKEN` secret，再跑 `fork_radar` 任务即可；逻辑只用 Python 标准库。

## 本地跑

刷新逻辑在 [yehuoshun/my-cron](https://github.com/yehuoshun/my-cron) 的 `fork_radar` 任务里（`fork_radar/` 包）：

```bash
python -m cron run fork_radar                                       # 抓取 + 渲染 + 提交回本仓库
python tasks/fork_radar.py --dry-run --token-file <token 文件>      # 只算不提交，看会改哪些文件
```

凭据取 `FORK_RADAR_TOKEN` / `GITHUB_TOKEN` / `GH_TOKEN` 环境变量，或 `--token-file` 指定的文件。每次跑约 `2 × fork 数 + 15` 个请求，5000/小时的额度绰绰有余。

## License

MIT，见 [LICENSE](LICENSE)。
