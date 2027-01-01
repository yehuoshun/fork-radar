# fork-radar 项目约定

- `README.md` 与 `data/forks.json` 是生成物，**别手改**：由 [yehuoshun/my-cron](https://github.com/yehuoshun/my-cron) 的 `fork_radar` 任务每天刷新并提交。
- 文案改 `README.template.md`，分组与备注改 `curation.json`；刷新逻辑已搬到 my-cron 的 `fork_radar/` 包，本仓库的 `scripts/` 与 `.github/workflows/update.yml` 已停用（保留作历史参考）。
- 改完 `README.template.md` 或 `curation.json` 后，在 my-cron 手动跑一次 `fork_radar` workflow 让 README 重算。
- 只用 Python 标准库，不引入第三方依赖。
- 提交信息：`范围: 改了什么(为什么)`，范围用 `scripts` / `docs` / `data` / `chore`；一修改一 push。
