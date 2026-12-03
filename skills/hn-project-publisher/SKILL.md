---
name: hn-project-publisher
description: 发布、更新或迁移个人 Web 项目到 Cloudflare，收录到 xiaosang.cc。按项目选择 tools.xiaosang.cc 工具合集、独立站或图库媒体归档。适用于首次上线、批量迁移、发布检查、更新与 GitHub Pages 迁移。
---

# HN Project Publisher

## 发布目标与范围

GitHub 保存各项目源码。生产沿用现有 Cloudflare 免费方案和自有域名。按本作品集的约束在无需备案、绑卡或开通付费服务的范围内选型。涉及新费用或改用其他平台时报告实际缺口，由用户决定。

**单一分支（强制）**：每个仓库只使用其已核实的一个主分支作为源码与发布来源。项目沿用现有 `main` 或 `master`，作品集使用 `master`；代码、README、Wrangler 配置与作品数据均在各自同一主分支维护。不得为了 Cloudflare 新建 `cloudflare`、`cloudflare-migration`、`deploy`、`gh-pages` 等发布分支，也不得另建长期维护的构建产物分支。

Git 推送保存发布来源。根据实际配置验证 Git 集成的生产部署，或从固定提交构建并用指定的 Direct Upload 流程发布。记录源码 SHA、部署版本和线上内容。

## 选择发布方式

更新既有项目时先检查当前入口和部署，沿用已验证的方式。首次发布或获准改变入口时按下表选择。

| 项目 | 发布目标 |
| --- | --- |
| 可在子路径运行的无状态静态工具 | 默认加入 `hub-tools`，入口为 `https://tools.xiaosang.cc/<slug>/`。[工具合集](references/tools-hub-publishing.md) |
| 需要独立入口、独立浏览器来源或站点级路由的应用，或依赖 SSR、API、bindings 的应用 | 按项目现有配置使用独立 Pages 或 Worker，自定义域名下构建根路径。已有浏览器数据先核实当前 origin 和存储契约。[独立站](references/cloudflare-publishing.md) |
| `xiaosang-gallery` | 前端由 `gallery.xiaosang.cc` 的 Pages Git 项目构建。历史媒体由 `gallery-media.xiaosang.cc` 的归档项目直接返回。[图库归档](references/cloudflare-publishing.md#图库与历史媒体) |
| 作品集首页 | `holynova/holynova.github.io` 的 `master` 发布到 `xiaosang-portfolio`。用线上作品数据验证部署结果。[作品集](references/portfolio-updates.md) |

批量迁移先核对全部项目的源码、现网版本与入口。沿用稳定仓库标识。为每个项目记录目标、适用检查、迁移结果或具体阻塞。分类时核实存储、登录、服务工作线程、API 和共享路由。含浏览器数据的项目先在原 origin 测试读取和写入，只有确认数据迁移路径及回退方式之后才切换 origin。

完整发布包含项目上线、GitHub 仓库 Homepage 更新、作品集收录及作品集自身的 Cloudflare 发布。GitHub Profile (`holynova/holynova`) 沿用原有同步流程；用户只指定 xiaosang.cc 时只更新该作品集。仅准备材料、审阅或局部修复时不扩展成完整发布。复用当前与既有授权，不重复确认已经授权的操作；缺少某个外部动作的授权时先准备具体改动，只暂停该动作。

已有账户、域名、tracker 与项目配置优先于默认约定。Chrome 商店发布交给 `hn-chrome-extension-publisher`。

## 先判断项目状态

执行发布动作前，先根据用户说明、仓库历史、release/tag、既有 Pages/Cloudflare 部署及线上内容判断项目是否曾发布。仅有 GitHub 仓库不代表已上线；站点暂时不可达也不代表从未发布。

- **新项目：从未发布过**。执行下方首次发布流程，补齐发布所需配置、材料和收录。
- **已发布项目：曾经上线过，包含仅发布到 GitHub Pages 的项目**。先读取 [references/existing-project-checks.md](references/existing-project-checks.md)，逐项检查并标记「已满足／需补齐／不在范围／受阻」。只执行缺失、失效或本次变更影响的步骤，不从头重走首次发布流程。迁移到 Cloudflare 只补迁移相关环节，复用既有仓库、材料与作品集条目。

历史证据不完整时先继续核实，不能因为缺少本地配置就当新项目初始化。**检查全部满足且没有待发布变更时，报告检查通过即可；不制造提交、不自动递增版本、不重复部署或更新作品集。** 用户另有明确发布要求时按其范围执行。

## 首次发布流程

以下步骤用于新项目；已发布项目仅按检查结果选取必要步骤作为修复方法。

### 1. 核实项目与发布来源

- 检查 Git 状态、远端、默认分支、包管理器、锁文件、框架构建与现有部署配置。使用项目工具链，默认用 pnpm。从主分支的干净提交发布，避免打包本地未提交内容。
- 确认 GitHub owner/repo、Cloudflare 账户和发布项目、最终地址及产物目录。仓库名和 slug 可以不同，如 `keyboard_sentence` 对应 `keyboard-sentence`。复用已有映射并检查路径冲突。
- 读取上表对应参考文档。SSR 或 API 项目沿用适配运行时的入口与 bindings。
- GitHub 初始化、版本与推送细节见 [references/github-publishing.md](references/github-publishing.md)。需要发布应用变更时在构建前递增项目版本并在页面显示；仅检查或更新仓库/作品集元数据不自动递增应用版本。保留已有版本机制。

### 2. 准备页面与生产产物

- 在 Header、Nav、Footer 或关于面板提供清晰可见的 GitHub 仓库链接。
- 完整个人项目发布时复用或接入一次统一 Umami 脚本；尊重用户排除统计的要求与已有明确 tracker 配置：

  ```html
  <script defer src="https://cloud.umami.is/script.js" data-website-id="e01c9f78-4607-4e60-b01c-77c8190b12b4"></script>
  ```

- 按最终入口构建 base。工具合集使用 `/<slug>/`，独立域名通常使用 `/`。检查资源、导航、动态加载和分享链接。需要双入口时按各自 base 构建并验证。
- 将该站点的构建命令、输出目录与云端发布配置保存在项目中；检查静态上传边界，根目录部署时使用 `.assetsignore`。运行项目原有检查、生产构建以及适用于 Worker 的 Wrangler dry-run，并测试真实页面、资源和路由。

### 3. 截图、二维码与 README

- 启动生产预览，等到真实数据、Canvas 或核心组件渲染完成后截图。移动应用使用 375–430px 宽视口，不使用桌面拉伸截图。保存仓库内的截图，如 `assets/screenshot.png`。
- 二维码编码最终 Cloudflare HTTPS 地址，与 README、仓库 Homepage 和作品集 Demo 保持一致：

  ```bash
  pnpm dlx qrcode -o assets/qr.png "$demo_url"
  ```

- 先读取 [references/readme-workflow.md](references/readme-workflow.md)：保留已有有效 README，补齐缺失语言与过时信息；无 README 时默认创建英文 `README.md` 与中文 `README.zh-CN.md`。默认走 `beautify-github-readme`：缺失时按固定来源优先通过 `skills add`（或 `skill-installer`）自动安装后立即使用；仅在断网、安装不可用/失败或目录冲突时才应急降级到 [内置模板](references/readme-template.md) 并说明原因。已有双语内容合格时直接复用，不为美化制造改动。
- 两种语言均包含真实截图、Repo、Cloudflare Demo、二维码、本地运行及发布命令，未验证地址先标为待验证。新写简介保持中文 ≤500 汉字、英文 ≤500 单词；不因字数限制删减已有技术文档。
- 从技能目录运行校验器，参数路径指向项目；不要假设项目已复制技能脚本：

  ```bash
  node <skill-dir>/scripts/validate_release_readme.mjs <project-dir>/README.md <repo-url> <cloudflare-url> 500 500 --companion <project-dir>/README.zh-CN.md --screenshot <project-dir>/assets/screenshot.png --preserve-length
  node <skill-dir>/scripts/validate_release_version.mjs <project-dir>/package.json <deployable-file-or-dir> <previous-version>
  ```

  README 校验命令按实际文件名调整；单文件双语省略 `--companion`。`--preserve-length` 只报告字数，不以全文长度阻止已有文档发布；简介长度另行审阅。校验检查双语基本信号、互链、链接文本和图片文件，不证明翻译准确；二维码实际内容、截图有效性和线上状态仍需验证。没有历史版本时省略版本校验的最后一项。

### 4. 发布并验证项目

- 只提交本次明确文件，推送到已核实的唯一主分支；复用正确远端。代码与部署配置一并在该分支维护，不使用 Cloudflare 专用分支或 Action。仅在授权包含创建公开仓库且没有目标仓库时使用 `gh repo create`。
- Git 集成项目跟踪源码 SHA 的生产构建与部署。工具合集用完整注册表发布，避免覆盖其他应用。记录 SHA、站点、部署 ID 与域名。
- 验证自定义域名的 HTTPS、当前内容/版本、关键 JS/CSS/图片、路由刷新和核心功能；重试有上限，TLS 失败不可用 `curl -k` 算成功。
- 项目验证后，将 GitHub Homepage 设置为该 Cloudflare 地址。若之前因域名未就绪标注为待验证，更新 README 后提交推送；生产产物含 README 时同步重建部署。

### 5. 收录并发布作品集

读取 [references/portfolio-updates.md](references/portfolio-updates.md)。先验证项目，再将同一 Demo 地址与截图写入作品集；按仓库 URL/name 更新现有条目，避免重复。

`holynova/holynova.github.io` 的 **`master` 是唯一作品数据来源**，当前配置的 Worker 为 **`xiaosang-portfolio`**。以 `categories[].repos[]` 中的 `url` 标识仓库，用 `homepage` 存 Demo。运行作品集检查后提交推送，并按作品集参考文档验证或补齐部署。

回读 `https://xiaosang.cc/data/repos.json` 与发布提交比较，打开作品卡片检查截图及 Repo/Demo 跳转。仅推送作品集仓库或等待 GitHub Pages 不算 xiaosang.cc 已更新。

### 6. 交付状态

先报告「首次发布」或「已发布项目检查补齐」，再按实际结果报告，不使用默认全成功模板。已发布项目明确列出检查已满足项、实际补齐项及按需部署的目标；已满足并复用的项目标为「已检查，复用」，不写成此次重新生成或发布：

```text
Project: GitHub URL / source branch + commit / app version
Cloudflare: deployment method / project / URL / deployment ID / HTTPS and UI checks
Assets: screenshot viewport / QR target / README and version validation
GitHub metadata: Homepage / visible Repo link / Umami status
Portfolio: master commit / xiaosang-portfolio deployment / live JSON + card checks
GitHub Profile: updated + verified / outside scope / pending
Remaining: prepared / pushed / deployed / verified / blocked items
```

项目与作品集分别报告；任何必需环节受阻都保留已完成成果并明确指出，不回退改写 Demo 为未验证地址。
