# Cloudflare 独立发布

该文档适用于独立站和图库。合集发布按 [tools-hub-publishing.md](tools-hub-publishing.md) 执行。

继续使用已有 Pages Git 项目时，核对仓库、生产分支、构建命令和静态输出目录。已有 Worker 核对 Wrangler name、域名、bindings 和实际发布方式。需要 Git 集成时，按 Cloudflare 配置绑定对应仓库，仅授予相关仓库权限。使用预览地址验证后再切正式域名。独立子站自行提供其公开文件和运行依赖。核实选定方案的免费额度。

以下 Wrangler 配置适用于 Worker；Pages 项目使用自己的设置。

## 1. 账户、Worker 与域名

先读取现有 `wrangler.jsonc`、`wrangler.toml` 或框架生成配置、package scripts、remote 与线上地址。复用锁定的 Wrangler 版本。暂未安装时从已验证的精确版本调用，例如 `pnpm dlx wrangler@<version>`。

```bash
pnpm exec wrangler --version
pnpm exec wrangler whoami
```

确认当前账户拥有 `xiaosang.cc` zone 及所需 Worker/域名权限。配置多个账户时选择并记录已核实的 account_id，不从别的项目盲抄。交互登录缺失时使用 `wrangler login`；凭据只由登录或环境提供，不写入代码或输出。

先查现有 Worker、Custom Domains/Routes 与该主机的 DNS 绑定，可使用已认证 Cloudflare 工具、控制台或 API（`GET /accounts/{account_id}/workers/domains`）。同名 Worker 或域名指向其他项目时先解决目标冲突，不能直接覆盖。不要由一条 A/CNAME 或历史记录推断当前 Worker。

域名使用已有映射；新项目可将 repo 名小写、下划线/点等转成连字符，并检查有效 DNS label、长度与碰撞。`keyboard_sentence` → `keyboard-sentence.xiaosang.cc` 是现有映射示例。保留原仓库名称。

Custom Domain 要求账户内有效 Cloudflare zone。绑定会管理对应 DNS 与证书；不要再添加指向 GitHub Pages 或 `workers.dev` 的 CNAME。已有 CNAME 会阻止创建 Custom Domain：先核实旧用途，仅在已授权的迁移中移除该条冲突记录，并保留回退信息。

## 2. 构建与配置

| 项目 | assets.directory | 路由与构建 |
| --- | --- | --- |
| 纯 HTML/CSS/JS | 公开静态目录；必要时 `.` | 根路径 `/`，审查 `.assetsignore` |
| Vite/React/Vue | 通常 `./dist` | `base: '/'`；有客户端 history 路由才启用 SPA fallback |
| 静态导出/多页项目 | 实际 `out/`、`build/`、`docs/` 等 | 保留页面结构，按需 `404-page` |
| SSR/API | 框架 Workers adapter 的产物 | 保留 `main`、bindings、secrets 和运行时配置，不能仅上传源目录 |

生产输出必须含入口与全部运行资源。Vite 等不再默认 `/<repo>/` base，不强制输出/提交 `docs/`。哈希路由或普通多页网站不必启用 SPA。

新建的纯静态配置示例；替换 slug、目录、日期及经核实的账户，已有配置则局部修改，不覆盖 bindings/routes：

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "project-slug",
  "compatibility_date": "2026-10-01",
  "workers_dev": false,
  "assets": { "directory": "./dist" },
  "routes": [
    { "pattern": "project-slug.xiaosang.cc", "custom_domain": true }
  ]
}
```

新 Worker 的 compatibility_date 使用执行当天日期，已有项目不无故升级。`pattern` 是裸主机名，不含 `https://`、路径或 `/*`。纯静态站不需要虚构 `main` 或 ASSETS binding；有 Worker 代码时才按运行时需要配置。

客户端 history 路由的 SPA 在 assets 中增加 `"not_found_handling": "single-page-application"`。有 API 时核实导航与 `run_worker_first` 行为，避免将 API 请求回退为 HTML。

根目录上传时，在 **assets.directory 根目录**放 `.assetsignore`；`.gitignore` 不等于静态上传边界。以下是起点，按实际运行资源调整：

```gitignore
.git/
.github/
node_modules/
.wrangler/
.env
.env.*
.dev.vars
.dev.vars.*
work/
tests/
scripts/
README.md
package.json
package-lock.json
pnpm-lock.yaml
yarn.lock
wrangler.jsonc
wrangler.toml
.gitignore
.assetsignore
```

不能因示例而排除浏览器实际依赖的 scripts/ 或数据。优先使用只含公开文件的产物目录；所有被纳入 assets 的文件均可能公开访问。

## 3. 发布并核实生产版本

从干净检出运行项目构建与现有检查，Worker 可运行 Wrangler dry-run。Git 集成项目推送后，在 Cloudflare 确认该 SHA 的构建与部署状态。失败时修复具体问题，必要时从云端重试。现有手动发布项目使用仓库声明的命令部署同一提交。切换发布方式前核对生产部署与绑定，避免手动部署和 Git 集成同时发布。

核实 Custom Domain 指向目标站点，再验证 HTTPS、当前版本/独有内容、主要 JS/CSS/图片的响应和 Content-Type、浏览器核心功能及深层路由。SPA 的缺失资源可能返回 HTML，200 不是完整验证。

证书传播可有限重试（例如最多 6 次、间隔 10 秒）。仍失败则报告「已部署，域名/TLS 待就绪」，不要无限轮询、禁用证书校验或将故障地址加入作品集。部署失败检查具体错误并修复可处理项，权限或额度受阻时保留产物与配置，不改投未要求的平台。

项目验证成功后，按本次范围由上游发布编排技能（`hn-project-publisher`）更新仓库 Homepage，并交给 `hn-portfolio-sync` 收录和独立部署作品集。

## 图库与历史媒体

图库页面由 `gallery.xiaosang.cc` 的 Pages Git 项目构建，页面与新增图片沿用仓库构建流程。历史媒体由 `gallery-media.xiaosang.cc` 绑定的 `xiaosang-gallery-archive` Pages 项目直接返回，维持 `/media/` 与 `/originals/` 的原路径。正常更新图库时复用归档。[图库恢复手册](https://github.com/holynova/xiaosang-gallery/blob/main/docs/cloudflare.md)

改动归档时，从已验证的清单和备份用仓库的 `scripts/stage_media_archive.py` 暂存文件。先核对 SHA-256 和 Pages 免费额度，再按图库手册部署及绑定。抽测缩略图、详情图、原图下载、Range、缓存、CORS 和 404。保留原域名绑定信息与可恢复部署，确认切换状态后更新清单。

## 参考与证据

- [Cloudflare Pages Git 集成](https://developers.cloudflare.com/pages/get-started/git-integration/)
- [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)

- [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- [资产配置与 .assetsignore](https://developers.cloudflare.com/workers/static-assets/binding/)
- [Custom Domains 与 DNS/证书](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
- [SPA 路由](https://developers.cloudflare.com/workers/static-assets/routing/single-page-application/)

执行时以项目当前配置、线上绑定和官方文档为准，不复制历史 Worker 名到新项目。
