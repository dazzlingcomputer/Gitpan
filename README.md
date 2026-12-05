# Gitpan

> 把 **GitHub 私有仓库** 当作网盘：部署在 **Cloudflare Workers** 上，界面类似 Alist，支持大文件分片上传、在线预览、文件夹打包下载。当前版本：**0.0.1b**

## 功能

- **文件管理**：上传文件 / 文件夹（支持拖拽）、新建文件夹、重命名、移动、复制、删除、搜索、排序
- **下载**：单文件直接下载（支持断点续传 / Range）；多选或文件夹会自动打包成 ZIP 流式下载（支持 ZIP64）
- **在线预览**：图片、文本 / 代码（另附视频、音频、PDF），支持上一个 / 下一个切换
- **大文件上传**：按 20 MB 分片，多线程并发上传；一次只处理一个文件；任务框实时显示进度、速度、剩余时间；全部结束后显示“全部上传完成”或“部分上传完成，X个成功，Y个失败”
- **低内存**：浏览器每次只读取 3 MB 参与编码，分片由浏览器托管，不会把整个大文件读进内存；Worker 端全程流式转发，不缓冲
- **界面**：自适应 PC / 手机，深色模式，全程过渡动画；设置页可上传 Logo（自动裁成圆形，存放在仓库）、修改网站标题
- **安全**：访问密码登录（签名 Cookie，30 天）；GitHub Token 只存在于 Worker 环境变量中，不会下发到浏览器

## 环境变量

| 变量 | 必填 | 说明 | 示例 |
| --- | --- | --- | --- |
| `PASSWORD` | 是 | 进入网站的密码 | `123456` |
| `NAME` | 是 | 存储仓库所属的 GitHub **用户名**（组织仓库则填组织名） | `dazzlingcomputer` |
| `REPO` | 是 | 存储仓库的**名称**（不含用户名） | `gitpan-storage` |
| `TOKEN` | 是 | GitHub API Token | `github_pat_xxxxxxxx` |
| `BRANCH` | 否 | 使用的分支，默认为仓库默认分支 | `main` |

> `PASSWORD` 和 `TOKEN` 是敏感信息，请在 Cloudflare 里设置为 **Secret（密钥）**，不要提交到代码仓库。

## 部署前准备（GitHub）

1. **创建私有仓库**，例如 `gitpan-storage`（Private）。建议勾选 “Add a README file”；空仓库也可以，Gitpan 会自动初始化。
2. **创建 Token**（任选一种）：
   - 推荐 **Fine-grained token**：GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token
     - *Repository access*：选择 **Only select repositories**，只勾选存储仓库
     - *Permissions → Repository permissions*：**Contents** 设为 **Read and write**
   - 或 **Classic token**：勾选 `repo` 权限
3. 记下：用户名 → `NAME`，仓库名 → `REPO`，Token → `TOKEN`。

## 部署方式一：命令行（wrangler）

```bash
# 1. 获取项目并安装依赖
cd gitpan
npm install

# 2. 登录 Cloudflare
npx wrangler login

# 3. 修改 wrangler.toml 里的 NAME 和 REPO

# 4. 设置密钥（会提示你输入值）
npx wrangler secret put PASSWORD
npx wrangler secret put TOKEN

# 5. 部署
npx wrangler deploy
```

部署成功后终端会输出访问地址，形如 `https://gitpan.<你的子域>.workers.dev`。

本地调试：复制 `.dev.vars.example` 为 `.dev.vars` 并填写，然后运行 `npx wrangler dev`。

> 注意：`wrangler deploy` 会以 `wrangler.toml` 的 `[vars]` 为准覆盖控制台里手动添加的普通变量。如果你更习惯在控制台管理变量，请删掉 `[vars]` 段，或把 `NAME` / `REPO` 也改用 `wrangler secret put` 设置。

## 部署方式二：手动部署（Cloudflare 控制台，无需命令行）

1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Create Worker**
2. 起个名字（例如 `gitpan`），点击 **Deploy**（先用默认的 Hello World 部署）
3. 点击 **Edit code**，**删除**编辑器里的全部内容，把本项目的 **`worker.js`** 全部内容粘贴进去，点击右上角 **Deploy**
4. 回到 Worker 页面 → **Settings** → **Variables and Secrets** → **Add**，依次添加：
   - `PASSWORD`（类型选 **Secret**）
   - `NAME`（类型 Text）
   - `REPO`（类型 Text）
   - `TOKEN`（类型选 **Secret**）
   - 可选：`BRANCH`（Text）
   
   添加完成后点击 **Deploy** 使变量生效
5. 打开 Worker 的 `*.workers.dev` 地址，输入 `PASSWORD` 即可使用

> 如果页面提示“还差一步：配置环境变量”，说明变量名拼写有误或尚未生效，页面会列出缺失的变量名。

## 使用说明

- **打开**：单击文件夹进入，单击文件弹出预览；**只有勾选左侧复选框才算选中**
- **右下角按钮**（鼠标悬停显示说明）
  - 未选中：上传文件、上传文件夹、新建文件夹
  - 选中后：重命名（仅选中 1 项时）、移动、复制、下载、删除
- **页面底部“设置”**：修改网站标题、上传 Logo、调整上传线程数、切换主题、查看仓库用量、退出登录
- 同名文件上传、移动或复制时会自动重命名为 `名称 (1).扩展名`
- 大文件上传速度取决于你的上行带宽和 GitHub 接口；手机或小内存设备建议在设置里把上传线程数设为 1–2

## 存储结构

文件不会以原始形式存放，而是分片保存，仓库里只有 `.gitpan/` 目录：

```
.gitpan/index.json           文件 / 文件夹索引（列表中不显示）
.gitpan/config.json          网站配置：标题、Logo 版本等（列表中不显示）
.gitpan/logo.bin             网站 Logo
.gitpan/blobs/<文件ID>/00000  文件分片，每片 ≤ 20 MB
```

- 上传时各分片并发创建为 Git blob（互不冲突），全部完成后只用**一次提交**写入，既快又不会出现 409 冲突
- 移动 / 重命名只修改索引；复制只是让新路径引用同一批 blob，不会重新上传
- **请不要手动改动 `.gitpan/` 下的内容**，否则索引可能与分片不一致

## 常见问题：404 Not Found

| 现象 | 原因与解决 |
| --- | --- |
| 页面提示 “找不到仓库 xxx/xxx” | ①`NAME` 必须是仓库**所有者**的用户名；②`REPO` 只填仓库名，不要带用户名或 `.git`；③检查拼写和大小写；④Fine-grained Token 必须在 *Repository access* 里勾选该仓库，且 **Contents** 为 *Read and write*；⑤Classic Token 访问私有仓库需要 `repo` 权限。提示里会附带 Token 所属账号，便于核对 |
| “找不到分支 xxx” | 只在设置了 `BRANCH` 时出现，请检查分支名，或删除 `BRANCH` 使用默认分支 |
| “TOKEN 无效或已过期” | Token 填错、被撤销或已过期，重新生成后更新 `TOKEN` |
| “只有只读权限” | Token 缺少写权限，把 Contents 改为 Read and write |
| 浏览器直接显示 Cloudflare 的 404 / 页面无法访问 | 访问的不是 Worker 地址：确认使用部署后给出的 `*.workers.dev` 或已绑定的自定义域名；若是新建的 workers.dev 子域，等待几分钟生效 |
| “接口不存在（404）” | 部署的 `worker.js` 不是完整或最新版本，请重新粘贴 / 重新 `wrangler deploy` |
| 刚上传完的文件偶发 404 | GitHub 读取节点偶尔有短暂延迟，Gitpan 已自动重试；仍失败时等几秒刷新即可 |
| 提示“文件夹不存在” | 该文件夹已被删除，页面会自动回到根目录 |

## 限制与注意事项

- **Cloudflare 套餐**：
  - 免费版每次请求最多 50 个子请求、CPU 时间较短，适合少量小文件；下载超过约 1 GB 的单个文件、或打包大型文件夹（ZIP 需要计算 CRC32）会触发限制
  - 经常处理大文件 / 大文件夹建议使用 **Workers 付费版**（$5/月起，子请求上限 1000、CPU 上限更高）
  - 上传基本不消耗 Worker CPU（分片以流的方式转发）
- **GitHub**：
  - 仓库建议控制在几 GB 以内（GitHub 对仓库体积有软上限），超大数据不适合放在 GitHub
  - 删除文件只会从最新版本移除，Git 历史仍会保留数据，**仓库体积不会因删除而变小**
  - 接口有限流（内容写入约每分钟 80 次、每小时 500 次），20 MB 分片按此约相当于每小时 10 GB 左右
  - 请遵守 GitHub 服务条款，不要用于存储违规或受版权保护的内容
- **安全**：请使用足够强的 `PASSWORD`；Token 仅授予存储仓库的权限；Gitpan 的数据没有额外加密，私有仓库的访问权限即为数据安全边界
- 上传文件夹时，空文件夹不会被创建（浏览器不提供空目录信息）；拖拽上传可保留目录结构

## 项目结构

```
gitpan/
├── worker.js          完整的 Worker（后端 API + 前端页面，单文件，可直接粘贴到控制台）
├── wrangler.toml      wrangler 配置
├── package.json
├── .dev.vars.example  本地开发环境变量示例
└── README.md
```

## 接口一览（需登录）

`GET /api/list` · `GET /api/search` · `POST /api/mkdir` · `POST /api/rename` · `POST /api/move` · `POST /api/copy` · `POST /api/delete` · `POST /api/upload/dirs` · `PUT /api/upload/blob` · `POST /api/upload/finish` · `GET /api/file` · `GET /api/zip` · `GET|PUT /api/config` · `PUT|DELETE /api/logo`

## 许可

MIT
