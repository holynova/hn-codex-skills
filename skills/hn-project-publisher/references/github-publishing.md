# GitHub Source Publishing

GitHub 保存源码和仓库元数据。生产发布按项目选择 [合集 Direct Upload](tools-hub-publishing.md) 或 [独立站](cloudflare-publishing.md)。

已发布项目先走 [existing-project-checks.md](existing-project-checks.md)，仅对实际缺口或待发布变更使用下方操作。已满足的配置与元数据只检查、复用，不重复初始化、提交或写入。

## 身份与来源

```bash
gh auth status
gh api user --jq .login
git status --short --branch
git remote -v
gh repo view OWNER/REPO --json defaultBranchRef,url
```

复用已核实的远端和主分支。源码、README、发布配置及所需的公开产物从同一主分支取用。只有缺少 Git 或包元数据时才初始化。核对 `.gitignore`，排除依赖、凭据和临时缓存，保留必要的 `.env.example`。

## 版本

读取唯一主分支的 package.json、release/tag 或线上版本。仅在本次需要发布应用变更时递增版本，默认 patch，用户指定 minor/major 时遵从；在构建前更新 package.json 与 lockfile。纯检查、仓库/作品集元数据补齐或重部署相同产物不自动递增版本：

```bash
pnpm version patch --no-git-tag-version
```

页面可见版本应来自构建注入或明确静态元素。运行技能的 `validate_release_version.mjs` 检查部署产物，并通过浏览器确认版本实际可见；文本标记存在不等于 UI 显示正确。

## 仓库创建与推送

只暂存本次明确路径。已有远端时直接复用；授权包含创建公开仓库且尚无目标仓库时，在本地提交后：

```bash
gh repo create OWNER/REPO --public --source=. --remote=origin --push
```

既有仓库：

```bash
git add <intentional-paths>
git commit -m "Publish project to Cloudflare"
git push origin <verified-main-branch>
```

不要 force push 或用 `git add -A` 混入用户已有改动。记录发布提交，Cloudflare 产物必须来自该提交及对应 lockfile。

## 公开元数据

项目 Cloudflare HTTPS 与实际内容验证通过后设置 Homepage，描述沿用项目真实简介：

```bash
gh repo edit OWNER/REPO --homepage "$demo_url"
gh api repos/OWNER/REPO --jq '{url:.html_url,homepage:.homepage,default_branch:.default_branch}'
```

Repo 链接、Umami、截图、README 与二维码要求以 SKILL.md 为准，二维码使用同一 Cloudflare Demo 地址。

## 既有 GitHub Pages

保留已有 GitHub Pages 发布作为回退。迁移时检查 CNAME、Actions 与框架 base，只调整本次授权涉及的配置。双部署从同一主分支按实际 URL 前缀分别构建和验证。
