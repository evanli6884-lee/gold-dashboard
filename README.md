# 静态发布目录

公开地址：https://evanli6884-lee.github.io/gold-dashboard/ （单页卡 `/board.html`）
仓库：https://github.com/evanli6884-lee/gold-dashboard

这里只放可公开的两个页面，不含脚本、凭据或原始归档。

| 文件 | 内容 |
|---|---|
| `index.html` | **对外版**：一句话结论 + 12 张图表，约 31 KB，无内部版本/质量标签 |
| `board.html` | 公众号单页卡，约 8 KB |

对内完整版（10 页、6.8 MB、含质量告警与修订哈希）只留在 `~/investment-research/au_tracker/gold_dashboard.html`，不上传公开仓库。

## 更新

在 Mac 上执行：

```sh
~/investment-research/au_tracker/sync_publish.sh
cd ~/investment-research/publish
git add . && git commit -m "data 2026-12-08" && git push
```

`sync_publish.sh` 会先重建看板与单页卡，再把最新文件复制过来并设为 644。

## 发布前检查

- 页面顶部显示数据日与生成时间；页脚有来源、口径与"不构成投资建议"。
- 不上传 `TUSHARE_TOKEN`、钥匙串条目、MCP 配置、Codex/WorkBuddy 连接信息。
- 本目录是只读发布快照；不要在这里改数据，改 `au_tracker/` 后重新同步。
