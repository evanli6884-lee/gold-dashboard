# 静态发布目录

这里只放可公开的两个页面，不含脚本、凭据或原始归档。

| 文件 | 内容 |
|---|---|
| `index.html` | 金澜 · 黄金市场观察台（完整交互看板，10 页，约 6.8 MB） |
| `board.html` | 公众号可发布单页卡（1080px 宽，深色，含来源与免责声明） |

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
