---
name: hn-project-publisher
description: 个人 Web 项目端到端发布编排总控：组合调用 hn-website-completeness-check、hn-web-analytics、beautify-github-readme、hn-cloudflare-deploy 与 hn-portfolio-sync，完成新旧项目定性、页面准备、截图与二维码、双语 README、Cloudflare 上线验收、GitHub Homepage 与 xiaosang.cc 作品集收录。适用于首次完整上线、批量迁移或全链路发布查缺补漏。
---

# HN Project Publisher（发布编排总控）

本技能负责**统筹全局规范、判断新老项目、编排执行顺序并守住上线红线**，具体专业环节委派给对应子技能执行，不重复内联各子技能的大段实现细节。

## 子技能组合架构

```text
                       ┌──► hn-website-completeness-check（可选：上线前完整度体检）
                       ├──► hn-web-analytics             （接入或排查 Umami 统计）
hn-project-publisher   ├──► beautify-github-readme       （生成或补齐中英文 README）
  （薄总控：定范围、    ├──► hn-cloudflare-deploy         （Cloudflare 部署/迁移 + HTTPS 验收）
   判新老、控顺序、     └──► hn-portfolio-sync            （收录进 xiaosang.cc + 线上 JSON 回读）
   守红线、出汇总）
```

| 环节 | 委派子技能 | 说明 |
| --- | --- | --- |
| 发布前页面完整度体检 | `hn-website-completeness-check` | 检查或补齐 favicon、可见 Repo 链接、分享卡、元信息与移动端 |
| 统计接入与排查 | `hn-web-analytics` | 完整个人项目发布沿用统一 Umami Cloud 实例（见下文）；尊重排除统计与既有明确 tracker |
| 双语 README 生成与美化 | `beautify-github-readme` | 按 [references/readme-workflow.md](references/readme-workflow.md) 自动安装与调用，不可用时才应急降级内置模板 |
| Cloudflare 部署与迁移 | `hn-cloudflare-deploy` | 负责 `tools.xiaosang.cc` 合集、独立站或图库归档部署与真实 HTTPS/路由验收 |
| 作品集与 Profile 收录 | `hn-portfolio-sync` | 负责 `xiaosang.cc` 条目/截图更新、`xiaosang-portfolio` 发布、线上回读与可选 Profile 同步 |
| Chrome 扩展上架 | `hn-chrome-extension-publisher` | 范围外直转，不由本编排处理 |

## 全局硬约束（跨子技能统一生效）

- **免费方案与既有账户**：GitHub 保存源码，生产沿用现有 Cloudflare 免费方案和自有域名；涉及新费用或改用其他平台时报告实际缺口，由用户决定。已有账户、域名、tracker 与项目配置优先于默认约定。
- **单一分支（强制）**：每个仓库只使用其已核实的一个主分支作为源码与发布来源（项目沿用 `main` 或 `master`，作品集使用 `master`）。代码、README、Wrangler 配置与作品数据均在各自同一主分支维护，**严禁**为 Cloudflare 新建 `cloudflare`、`cloudflare-migration`、`deploy`、`gh-pages` 等发布分支或长期构建产物分支。
- **全网地址强一致与事务顺序**：只有经 `hn-cloudflare-deploy` 验证通过的正式 HTTPS 地址，才可写入二维码、GitHub Homepage 与 `hn-portfolio-sync`；所有公开入口使用同一 Demo 地址。
- **最小改动与授权边界**：仅准备材料、审阅或局部修复时不扩展成完整发布；复用既有授权，缺某个外部动作授权时先准备具体改动并只暂停该动作。

## 先判断项目状态

执行任何改动或发布前，先根据用户说明、仓库历史、release/tag、既有部署及线上内容判断状态（仅有 GitHub 仓库不代表已上线；站点暂时不可达也不代表从未发布）：

- **新项目（从未发布过）**：按下方编排顺序走完首次发布流程。
- **已发布项目（含仅发过 GitHub Pages）**：先读取 [references/existing-project-checks.md](references/existing-project-checks.md)，逐项标记「已满足／需补齐／不在范围／受阻」，**只执行缺失、失效或本次变更影响的子技能步骤**。检查全部满足且无待发布变更时，直接报告通过——**不制造提交、不自动递增版本、不重复部署或更新作品集**。

## 端到端编排顺序

以下顺序用于新项目；已发布项目仅按检查清单触发必要环节：

1. **核实源码、目标入口与版本**：
   - 检查 Git 状态、远端、唯一主分支、包管理器（默认 pnpm）与锁文件；从干净提交出发。
   - 确认 GitHub owner/repo、目标 `demo_url`（与 `hn-cloudflare-deploy` 对齐映射及路径冲突）。
   - 版本与推送细节见 [references/github-publishing.md](references/github-publishing.md)：仅在本次需要发布应用变更时于构建前递增版本并在页面显示；纯检查或元数据补齐不自动递增版本。

2. **页面与产物准备（按需调用体检与统计子技能）**：
   - 确保页面提供清晰可见的 GitHub 仓库链接；可按需调用 `hn-website-completeness-check` 查缺补漏。
   - 通过 `hn-web-analytics` 接入或核对统计；完整个人项目发布默认复用统一 Umami Cloud 脚本（尊重排除统计与既有明确 tracker）：

     ```html
     <script defer src="https://cloud.umami.is/script.js" data-website-id="e01c9f78-4607-4e60-b01c-77c8190b12b4"></script>
     ```

   - 按目标入口（合集 `/<slug>/` 或独立站 `/`）验证构建、资源与 dry-run。

3. **截图、二维码与双语 README（调用 `beautify-github-readme`）**：
   - 启动生产预览，等真实数据/Canvas/核心组件渲染完成后截图保存（如 `assets/screenshot.png`；移动应用用 375–430px 视口）。
   - 用最终 `demo_url` 生成二维码：

     ```bash
     pnpm dlx qrcode -o assets/qr.png "$demo_url"
     ```

   - 读取 [references/readme-workflow.md](references/readme-workflow.md)，默认优先通过 `beautify-github-readme` 创建/补齐中英文 README（缺失时按固定来源优先 `skills add`、回退 `skill-installer` 自动安装；仅断网/安装失败/冲突时应急降级到 [内置模板](references/readme-template.md)）。
   - 运行技能自带校验器（未验证地址在 README 草稿中先标待验证）：

     ```bash
     node <skill-dir>/scripts/validate_release_readme.mjs <project-dir>/README.md <repo-url> <cloudflare-url> 500 500 --companion <project-dir>/README.zh-CN.md --screenshot <project-dir>/assets/screenshot.png --preserve-length
     node <skill-dir>/scripts/validate_release_version.mjs <project-dir>/package.json <deployable-file-or-dir> <previous-version>
     ```

     单文件双语省略 `--companion`；无历史版本时省略版本校验最后一项。

4. **推送代码并执行 Cloudflare 部署与验收（调用 `hn-cloudflare-deploy`）**：
   - 只提交本次明确文件并推送到唯一主分支；必要且授权包含新建公开仓库时使用 `gh repo create`。
   - 委派 `hn-cloudflare-deploy` 完成部署（或工具合集 `hub-tools` 全量发布）、批量迁移跳转及真实 HTTPS/版本/资源/路由验收；记录源码 SHA、部署 ID 与最终 URL。
   - **验通后**，设置 GitHub Homepage 为该 Cloudflare 地址；若 README 之前标为待验证，更新后补推（若生产产物含 README 则同步重部署）。

5. **收录并验证作品集（调用 `hn-portfolio-sync`）**：
   - 仅在项目 HTTPS 验通后，委派 `hn-portfolio-sync` 将同一 Demo 地址与截图写入 `holynova/holynova.github.io` 的 `master`、发布 `xiaosang-portfolio` 并在线回读 `https://xiaosang.cc/data/repos.json`；范围包含时一并同步 `holynova/holynova` Profile。

6. **汇总交付状态**：
   - 先报告「首次发布」或「已发布项目检查补齐」，严格按实际结果填写，已满足项标为「已检查，复用」；项目与作品集分别报告，任何阻塞保留已完成成果且不回退 Demo 为未验证地址：

   ```text
   Project: GitHub URL / source branch + commit / app version
   Cloudflare: deployment method / project / URL / deployment ID / HTTPS and UI checks
   Assets: screenshot viewport / QR target / README and version validation
   GitHub metadata: Homepage / visible Repo link / Umami status
   Portfolio: master commit / xiaosang-portfolio deployment / live JSON + card checks
   GitHub Profile: updated + verified / outside scope / pending
   Remaining: prepared / pushed / deployed / verified / blocked items
   ```
