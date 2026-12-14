# my-astro-site

一个用 Astro（minimal 模板）构建的纯静态站点，通过 Cloudflare Pages 的 **Git 集成** 实现自动部署：每次推送到 `main` 分支，Cloudflare 自动拉取代码、构建并发布到生产域名。

- GitHub 仓库：https://github.com/amdy2026/my-astro-site
- Cloudflare 账户：`amdy2026`（idalee327@gmail.com），Account ID `2f49c91d1ef762611ea85698b84749c4`
- Cloudflare Pages 项目：`my-astro-site`
- 生产域名：`https://my-astro-site.pages.dev`（以 Cloudflare 实际分配为准）

---

## 1. 项目结构

```text
/
├── public/            # 静态资源（图片、favicon 等）
├── src/
│   └── pages/
│       └── index.astro
├── astro.config.mjs
├── package.json
├── tsconfig.json
└── .gitignore         # 已忽略 dist/、node_modules/、.astro/ 等
```

Astro 会把 `src/pages/` 下的 `.astro` / `.md` 文件按文件名映射为路由，`public/` 下的文件原样拷贝到站点根目录。

## 2. 常用命令

在项目根目录执行：

| 命令 | 作用 |
| :--- | :--- |
| `npm install` | 安装依赖 |
| `npm run dev` | 本地开发服务器 `localhost:4321` |
| `npm run build` | 构建生产站点到 `./dist/` |
| `npm run preview` | 本地预览构建产物 |
| `npm run astro ...` | 运行 Astro CLI（如 `astro add`、`astro check`） |

---

## 3. 部署流程（Cloudflare Pages Git 集成）

部署模式：**原生 Git 集成**，不需要在仓库里写 CI 配置文件，也不需要手动管理 API Token。构建配置保存在 Cloudflare 项目设置里，由 Cloudflare 在每次 push 时自动执行。

### 3.1 一次性初始化（已完成，留档）

1. **创建 Astro 项目**
   ```sh
   npm create astro@latest my-astro-site -- --template minimal
   cd my-astro-site
   npm install
   ```

2. **初始化 Git 并首次提交**
   ```sh
   git init -b main
   git config user.name "Idalee327"
   git config user.email "idalee327@gmail.com"
   git add -A
   git commit -m "Initial Astro site"
   ```

3. **创建 GitHub 仓库并推送**（用 GitHub CLI）
   ```sh
   gh repo create my-astro-site --public --source=. --remote=origin --push
   ```
   仓库地址：https://github.com/amdy2026/my-astro-site

4. **在 Cloudflare 控制台创建 Git 集成项目**
   - 打开 https://dash.cloudflare.com/2f49c91d1ef762611ea85698b84749c4/pages/new
   - `Connect to Git` → 选择 **GitHub** → 首次需授权 Cloudflare GitHub App
   - 选择仓库 `amdy2026/my-astro-site` → `Begin setup`
   - 构建配置：
     - Project name：`my-astro-site`
     - Production branch：`main`
     - Framework preset：`Astro`
     - Build command：`npm run build`
     - Build output directory：`dist`
     - Root directory：留空（`/`）
   - `Save and Deploy`

### 3.2 日常发布（每次改代码）

```sh
# 1. 改代码后提交
git add -A
git commit -m "your change"

# 2. 推送到 main —— Cloudflare 自动构建部署
git push origin main
```

推送后可在 Cloudflare Dashboard 的 Pages 项目 → Deployments 里查看构建日志与状态。生产域名更新通常 1–2 分钟内生效。

### 3.3 手动命令行部署（备用）

如果需要在 Git 之外手动部署某个构建产物（前提：本地已 `wrangler login` 且 Pages 项目已存在）：

```sh
npm run build
wrangler pages deploy dist --project-name my-astro-site --branch main
```

> 注意：若项目是 Git 集成类型，Cloudflare 通常以 Git 推送为准；手动 `wrangler pages deploy` 生成的是「直接上传」部署，可能与 Git 部署并存。日常发布推荐直接用 `git push`。

---

## 4. 环境与工具

- Node.js `22`（`package.json` 中 `engines.node` 声明为 `"22"`，本项目构建环境为 v22.23.4）
- npm `10.9.9`
- Wrangler `4.173.1`（本机已安装并登录）
- GitHub CLI `gh 2.106.1`（用于创建/管理仓库）
- 本机有代理环境变量，浏览器访问 GitHub / Cloudflare 时需确保网络可达

## 5. 排错备忘

- **GitHub 设备码授权**：`gh auth login --web` 在代理环境下可能失败，可改用设备码流程：
  ```sh
  curl -s -X POST https://github.com/login/device/code \
    -H "Accept: application/json" \
    -d "client_id=178c6fc778ccc68e1d6a" \
    -d "scope=repo,workflow,read:org,delete_repo"
  ```
  浏览器打开 `https://github.com/login/device` 输入返回的 `user_code` 授权，再用 `access_token` 执行 `gh auth login --with-token`。设备码有效期约 15 分钟，过期需重新生成。
- **Pages 项目类型**：「直接上传」与「Git 集成」是两种模式，直接上传项目无法原地切换为 Git 集成；若需改为 Git 集成，删除旧项目后新建同名项目即可（内容可从 GitHub 完整重建）。
- **Cloudflare 构建 Node 版本**：Cloudflare Pages 默认使用 Node 18/20，而本项目 `engines.node` 要求 Node 22。仅改 `package.json` 不会改变 Cloudflare 的构建环境，必须在 Cloudflare 项目 → Settings → Environment variables 中添加 `NODE_VERSION = 22`（ Production 和 Preview 都加），否则构建会因 Node 版本不满足而失败。
- **验证线上访问**：`curl -s -o /dev/null -w "%{http_code}" https://my-astro-site.pages.dev`
