---
name: hn-cloudflare-deploy
description: 将个人 Web 项目部署、更新或迁移到 Cloudflare（按项目选择 tools.xiaosang.cc 工具合集 hub-tools、独立 Pages/Worker 或 xiaosang-gallery 图库归档），配置自定义域名与静态边界并完成 HTTPS、资源与路由验收。适用于仅重新部署应用、从 GitHub Pages 迁移到 Cloudflare 或排查线上部署。作品集收录交给 hn-portfolio-sync，完整端到端发布交给 hn-project-publisher，Chrome 商店发布交给 hn-chrome-extension-publisher。
---

# HN Cloudflare 部署

负责把个人 Web 项目部署、更新或迁移到 Cloudflare 免费方案与自有域名下，并做真实 HTTPS 与路由验收；不负责修改 README/二维码或更新 `xiaosang.cc` 作品集条目。

## 范围与硬约束

- **免费额度与既有账户**：沿用现有 Cloudflare 免费方案和自有域名；涉及新费用或改用其他平台时报告实际缺口，由用户决定。已有账户、域名与项目配置优先于默认约定。
- **单一主分支（强制）**：每个仓库只使用已核实的一个主分支（项目沿用 `main` 或 `master`，作品集合集注册表使用 `master`）维护源码与 Wrangler 配置。**严禁**为了 Cloudflare 新建 `cloudflare`、`cloudflare-migration`、`deploy`、`gh-pages` 等发布分支，也不得另建长期维护的构建产物分支。
- **单一职责边界**：只部署被授权的站点目标。需要补齐 README/二维码/Homepage 或整套发布编排时交给 `hn-project-publisher`；需要收录进 `xiaosang.cc` 时交给 `hn-portfolio-sync`；Chrome 扩展上架交给 `hn-chrome-extension-publisher`。

## 部署目标选型

更新既有项目时先检查当前入口和实际绑定，沿用已验证的方式；首次部署或获准改变入口时按下表选择：

| 项目类型 | 发布目标与参考 |
| --- | --- |
| 可在子路径运行的无状态静态工具 | 默认加入 `hub-tools`，入口 `https://tools.xiaosang.cc/<slug>/`。[工具合集](references/tools-hub-publishing.md) |
| 需要独立入口、独立浏览器 origin 或站点级路由，或依赖 SSR、API、bindings 的应用 | 使用独立 Pages 或 Worker，自定义域名下构建根路径 `/`。[独立站](references/cloudflare-publishing.md) |
| `xiaosang-gallery` | 前端由 `gallery.xiaosang.cc` Pages Git 项目构建；历史媒体由 `gallery-media.xiaosang.cc` 归档直出。[图库归档](references/cloudflare-publishing.md#图库与历史媒体) |

## 执行与验收流

1. **核实入口与数据契约**：
   - 检查 Git 状态、远端、唯一主分支与干净提交（使用已推送的干净提交或独立检出，避免打包未提交改动）。
   - 核实现有 Worker、Pages 项目、Custom Domains/Routes、DNS 记录与浏览器存储（`localStorage`/IndexedDB/Cookie/Service Worker）。含浏览器数据的项目先在原 origin 测试读写，确认迁移路径及回退方式后再切换 origin。
   - 批量迁移先核对全部项目的源码、现网版本与入口，沿用稳定仓库标识并逐项目记录目标、检查与阻塞。

2. **配置构建、`base` 与上传边界**：
   - 工具合集按 `/<slug>/` 构建 `base`；独立域名通常按 `/` 构建。检查静态资源、动态数据、深链刷新与分享链接。
   - 独立站按实际框架配置 `wrangler.jsonc` / `wrangler.toml`；根目录直接上传静态文件时必须在 `assets.directory` 根目录配置 `.assetsignore` 隔离 `.git/`、`.env*`、`node_modules/` 等非公开文件。
   - 运行项目原有检查、生产构建以及适用于 Worker 的 `wrangler deploy --dry-run`。

3. **执行部署**：
   - **工具合集**：将可公开静态产物推送至应用主分支并取得 40 位 SHA，在作品集仓库 `master` 更新 `scripts/tools-hub.json`，先单应用预览验证，再从干净 `master` 运行 `python3 scripts/build-tools-hub.py "$release_dir" --publish` 全量发布 `hub-tools`，避免覆盖其他工具。
   - **独立站 / 图库**：Git 集成项目推送主分支后跟踪该 SHA 在 Cloudflare 的构建与部署状态；手动发布项目从干净提交运行仓库声明的部署命令。记录源码 SHA、站点/Worker 名、部署 ID 与域名。

4. **真实线上验收**：
   - 核实 Custom Domain 指向目标站点，验证 HTTPS、当前版本/独有内容、主要 JS/CSS/图片的响应码与 `Content-Type`、核心交互功能及深层路由（防止 SPA 缺失资源返回 200 HTML 的假成功）。
   - 证书传播可有限重试（例如最多 6 次、间隔 10 秒）；仍失败则报告「已部署，域名/TLS 待就绪」，**禁止**无限轮询、使用 `curl -k` 算成功或把未验通地址交给下游收录。

5. **旧入口迁移与回退（迁移场景）**：
   - 切换前验证新入口 200 且指向目标部署；切换后用 Bulk Redirect 覆盖旧入口有无尾斜杠写法并保留查询参数，从旧入口跟随完整跳转链核对终点、深链与无循环/4xx/5xx。
   - 观察期间保留旧挂载和可恢复版本；回退时先撤回本批次跳转再恢复外部元数据。

## 交付状态模板

按实际结果输出，受阻时保留已完成产物与配置，不虚报上线：

```text
Cloudflare: deployment method / project / URL / source branch + SHA / deployment ID / HTTPS and UI checks
Remaining: prepared / deployed / verified / blocked items
```
