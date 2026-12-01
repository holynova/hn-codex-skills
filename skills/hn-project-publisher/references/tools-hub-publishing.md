# 发布到工具合集

生产入口为 `https://tools.xiaosang.cc/<slug>/`。Cloudflare Pages 项目 `hub-tools` 使用 Direct Upload。各工具保留自己的 GitHub 仓库。以作品集 `master` 的注册表、构建脚本和操作手册为准。[工具合集手册](https://github.com/holynova/holynova.github.io/blob/master/scripts/tools-hub.md)

## 准备工具

1. 核实仓库、旧入口、浏览器数据、路由依赖和可公开产物。合集工具共享浏览器 origin。需要隔离凭据或浏览器数据的应用使用独立入口。注册表的构建器从公开 GitHub 提交取文件，私有仓库沿用已授权的配置和可见性。
2. 用 `/<slug>/` 构建，检查 CSS、JavaScript、图片、动态数据、页面刷新和重定向。分享卡和二维码应产生最终 URL。检查服务工作线程 scope；它只应管理该工具的子路径。在预览中验证其他工具的入口及不存在的路径仍按预期响应。
3. 将可公开、可重建的静态产物提交到该应用的已核实主分支。注册表 `scripts/tools-hub.json` 记录 `slug`、必要时不同的 `repository`、`title`、完整 `commit` 和 `artifact`。使用已推送可读取的 40 位 SHA。按手册指定单文件、产物目录或一组公开文件，并包含入口 `index.html`。保持已有目录可见性。原本隐藏或没有收录的公开项目标 `hidden: true`，验证目录不展示且直接链接可用。应用级 `_headers`、`_redirects`、`_routes.json`、`_worker.js` 需要明确的站点级路由决定。构建脚本会拒绝这些文件。

## 预览与生产

1. 从作品集仓库运行 `python3 scripts/build-tools-hub.py "$stage_dir"`。目标须为新路径。用 `--only <slug>` 暂存单个应用仅供预览。预览按手册用非生产分支上传。测试关键操作、深链刷新、静态资源类型、手机视口和错误路径。核对 Pages 免费文件数、单文件大小和部署额度。[Pages 限额](https://developers.cloudflare.com/pages/platform/limits/)
2. 将注册表合入并推送至作品集 `master`，从对应的干净提交运行 `python3 scripts/build-tools-hub.py "$release_dir" --publish`。由同一发布机、同一用户运行。脚本加锁、构建并上传完整合集。既有发布流程使用 `hub-tools` 的生产分支 `master`。
3. 保存脚本输出的应用 SHA 清单和 Pages 部署 ID。核实自定义域名和本次变更涉及的全部项目，抽查至少一个其他项目，再更新对外链接。版本异常时，用 Pages 的已验证生产部署回退，核对各工具仍可访问。[Pages 回退](https://developers.cloudflare.com/pages/configuration/rollbacks/)

## 迁移旧入口

1. 切换前记录旧入口、源部署、仓库 Homepage、作品集条目、依赖和可恢复版本。验证新入口后，用账号级 Bulk Redirect 匹配旧主域名入口有无尾斜杠两种写法，保留查询参数。确认旧深链及旧版静态资源在目标地址可用后，才启用子路径匹配和保留后缀。若旧版脚本或媒体仍依赖旧地址，保留这些路径，只跳转已验证的页面。[Bulk Redirect 行为](https://developers.cloudflare.com/rules/url-forwarding/bulk-redirects/how-it-works/)
2. 测试旧 URL 的状态码、`Location`、深层资源与跟随后最终结果。验证新站后统一 README、二维码、仓库 Homepage 和作品集 Demo。批次表逐项目记录实际状态。
3. 观察期间保留旧挂载和已验证版本。入口回退时只撤回本批次跳转，再恢复元数据。保留合集可访问，照顾缓存过 301 的访客。停用旧挂载前核实依赖和回退方式，并确认范围和现网证据。涉及效果比较时，切换前保存同线路、同时间段和同冷缓存条件的浏览器基线。HTTP 探测单独记录运营商、失败及响应时间。
