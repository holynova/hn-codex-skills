---
name: hn-portfolio-sync
description: 收录或更新项目到 xiaosang.cc 作品集（holynova/holynova.github.io 的 master 分支与 xiaosang-portfolio Worker），同步双语简介与截图，运行作品集校验并回读线上 repos.json 验证，按授权范围同步 GitHub Profile（holynova/holynova）。适用于单独新增/修改/隐藏作品集条目、补发 xiaosang-portfolio 或核对线上作品集。项目自身应用部署交给 hn-cloudflare-deploy，完整端到端发布交给 hn-project-publisher。
---

# HN 作品集同步

负责维护 `https://xiaosang.cc/` 作品集条目、截图与 `xiaosang-portfolio` Cloudflare 发布，并按需同步 GitHub Profile；不负责构建或部署被收录项目的站点本身。

## 范围与硬约束

- **单一数据来源**：`holynova/holynova.github.io` 的 **`master`** 是唯一作品数据来源，当前配置的 Worker 为 **`xiaosang-portfolio`**。严禁新建发布分支；有无关改动或分支分歧时使用干净检出或 detached worktree。
- **先验真、后收录**：只有线上 HTTPS 已验证通过的 Demo 地址才可写入作品集；与项目 README、二维码、GitHub Homepage 使用同一地址。
- **不制造无效改动**：已有条目、截图、链接均准确且线上 `https://xiaosang.cc/data/repos.json` 与 `master` 一致时，直接复用并跳过写入与部署；若只是 `master` 已正确但线上落后，仅补部署 `xiaosang-portfolio` 并回读，不重复水提交。
- **严格区分目标**：用户只指定 `xiaosang.cc` 时不额外改 `holynova/holynova` Profile；完整发布按既有流程同步 Profile。某个目标受阻时继续另一个独立目标并记录状态。

## 执行与验收流

详细字段规范、JSON 结构与操作命令见 [references/portfolio-updates.md](references/portfolio-updates.md)：

1. **核实目标与现网基线**：
   - 读取 `origin/master` 最新 `data/repos.json` 与 `js/detail-app.js`；用 `url`（GitHub 仓库 URL）或 `name` 在 `categories[].repos[]` 中查找目标条目（以 `url` 存 Repo、`homepage` 存 Demo）。
   - 检查线上 `https://xiaosang.cc/data/repos.json` 是否已与 `master` 一致、对应项目是否仅需补缺口或补部署。

2. **更新条目与截图（仅缺口或新增时）**：
   - 已有项目原地更新并保留 `stars`、`is_featured` 等既有属性与历史例外；新增项目放入已有合适分类，不擅自新建分类或设为精选。
   - 同步有效截图至 `screenshots/<repo-name>.png`，重算 `totalRepos` 与执行当天 `lastUpdated`。

3. **运行作品集校验并推送 `master`**：
   - 运行仓库检查：`node scripts/sync-metadata.mjs`、`node scripts/check-demo-links.mjs`、`node scripts/verify-data-source.mjs`、`git diff --check`，并确认新增截图存在且 JSON 可解析。
   - 提交本次数据、截图及受影响的 sitemap / llms.txt，合入并推送 `master`。

4. **部署 `xiaosang-portfolio` 并在线回读**：
   - 确认 Workers Builds 对该 `master` SHA 的发布状态；无有效 Git 发布时，从该提交独立干净检出运行 `wrangler deploy`（记录当前构建与部署 ID）。仅推送仓库或等待 GitHub Pages **不算** `xiaosang.cc` 已更新。
   - 在线回读 `https://xiaosang.cc/data/repos.json` 并与发布提交比对；在 `https://xiaosang.cc/` 打开项目卡片核对双语简介、截图、Repo/Demo 跳转，并回归代表性旧项目确认未退回旧 Pages 地址。

5. **同步 GitHub Profile（范围包含时）**：
   - 按 `holynova/holynova` 实际默认分支更新根 README 表格同一项目行与缩略图并推送，打开 Profile 页面验证渲染与链接。

## 交付状态模板

按实际执行范围与结果报告，不把局部失败冒充成功：

```text
Portfolio: master commit / xiaosang-portfolio deployment / live JSON + card checks
GitHub Profile: updated + verified / outside scope / pending
Remaining: prepared / pushed / deployed / verified / blocked items
```
