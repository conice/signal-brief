# 准点 Cron Worker 部署说明

采用上游同款方案：Cloudflare 免费版 Cron Worker 每 30 分钟准点触发一次 GitHub Actions，彻底解决 GitHub Actions 原生 `schedule` 延迟数小时的问题。

- **Cloudflare Cron Worker**（本目录）：每 30 分钟准点触发一次 GitHub Actions（`<1ms` CPU / `1` 子请求），解决 GitHub Actions 原生 `schedule` 延迟与丢弃
- **GitHub Actions 计算节点**：抓取信源、去重、翻译、生成双语早报并部署站点

## 一次性配置步骤

### 1. 生成 GitHub Fine-Grained PAT

前往 `https://github.com/settings/personal-access-tokens/new` 创建：

- Resource owner：`conice`
- Repository access：Only select repositories → `conice/signal-brief`
- Repository permissions：`Actions` 选 **Read and write**
- 生成后复制保存，只显示一次

### 2. 部署准点 Cron Worker（本目录）

需要本机有 Node.js 18+。在仓库根目录执行：

（手机上装不了 wrangler 时，改用 [TUTORIAL_WEB.md](./TUTORIAL_WEB.md) 的 Cloudflare 网页控制台教程，无需本机环境。）

```bash
cd cloudflare_worker
npx wrangler login
npx wrangler secret put GH_PAT   # 粘贴上一步生成的 PAT
npx wrangler deploy
```

部署后访问 `https://signal-brief-cron.<你的子域>.workers.dev/health`，返回 `"ok": true` 且 `"has_pat": true` 即完成。

之后每到整点或半点，GitHub 仓库 Actions 页会出现一条 `workflow_dispatch` 触发的 `Build & Deploy Signal Brief` 运行记录。
