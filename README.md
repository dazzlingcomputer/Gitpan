# Gitpan


> 把 **GitHub 私有仓库** 当作网盘：部署在 **Cloudflare Workers** 上，界面类似 Alist，支持大文件分片上传、在线预览、文件分享、文件夹打包下载。


## 功能


- **文件管理**：上传文件 / 文件夹（支持拖拽）、新建文件夹、重命名、移动、复制、删除、搜索、排序
- **下载**：单文件直接下载（支持断点续传 / Range）；多选或文件夹会自动打包成 ZIP 流式下载（支持 ZIP64）
- **在线预览**：图片、文本 / 代码（另附视频、音频、PDF），支持上一个 / 下一个切换；**Word / Excel / PowerPoint 文档通过微软 Office 在线查看器预览**
- **文件分享**：选中文件或文件夹后一键生成分享链接，可设置分享标题、有效期（1 天 / 7 天 / 30 天 / 永久）和提取码（无 / 随机 / 自定义）；访问者无需登录即可浏览、预览、下载（含打包下载）；在“我的分享”中集中管理分享记录
- **大文件上传**：按 20 MB 分片，多线程并发上传；一次只处理一个文件；任务框实时显示**已上传大小 / 文件总大小**、百分比、速度、剩余时间，标题处显示全部任务的总进度；全部结束后显示“全部上传完成”或“部分上传完成，X个成功，Y个失败”
- **低内存**：浏览器每次只读取 3 MB 参与编码，分片由浏览器托管，不会把整个大文件读进内存；Worker 端全程流式转发，不缓冲
- **界面**：自适应 PC / 手机，深色模式，全程过渡动画；设置页可上传 Logo（自动裁成圆形，存放在仓库）、修改网站标题
- **安全**：访问密码登录（签名 Cookie，30 天）；GitHub Token 只存在于 Worker 环境变量中，不会下发到浏览器


## 环境变量


| 变量 | 必填 | 说明 | 示例 |
| --- | --- | --- | --- |
| `PASSWORD` | 是 | 进入网站的密码（同时用于签发登录 Cookie、分享提取码 Cookie 和 Office 预览临时链接的签名） | `123456` |
| `NAME` | 是 | 存储仓库所属的 GitHub **用户名**（组织仓库则填组织名） | `dazzlingcomputer` |
| `REPO` | 是 | 存储仓库的**名称**（不含用户名） | `gitpan-storage` |
| `TOKEN` | 是 | GitHub API Token | `github_pat_xxxxxxxx` |
| `BRANCH` | 否 | 使用的分支，默认为仓库默认分支 | `main` |


> `PASSWORD` 和 `TOKEN` 是敏感信息，请在 Cloudflare 里设置为 **Secret（密钥）**，不要提交到代码仓库。
>
> 修改 `PASSWORD` 后，已登录的会话、已验证提取码的访问记录以及已发出的 Office 临时链接都会失效；分享链接和分享记录本身不受影响。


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
>
> 本地 `wrangler dev`（localhost）下 **Office 预览不可用**，因为微软服务器需要从公网访问你的 Worker 才能拉取文件。其余功能不受影响。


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
  - 选中后：重命名（仅选中 1 项时）、移动、复制、下载、**分享**、删除
- **页面底部按钮**
  - **设置**：修改网站标题、上传 Logo、调整上传线程数、切换主题、查看仓库用量、退出登录
  - **我的分享**：查看、复制、删除分享记录
- 同名文件上传、移动或复制时会自动重命名为 `名称 (1).扩展名`
- 大文件上传速度取决于你的上行带宽和 GitHub 接口；手机或小内存设备建议在设置里把上传线程数设为 1–2
- 上传队列中已存在的相同文件（相同目录、路径、名称、大小和修改时间）再次添加时会被自动忽略，避免重复上传


### 文件分享


1. 勾选要分享的文件或文件夹，点击右下角的 **分享** 按钮
2. 在弹窗中设置：
   - **分享标题**：留空时自动使用文件名（多项时为“名称 等 N 项”）
   - **有效期**：1 天 / 7 天 / 30 天 / 永久有效（默认 7 天）
   - **提取码**：
     - *无提取码*：任何拿到链接的人都可访问
     - *随机生成*：6 位字符（已排除易混淆字符），可点击刷新重新生成
     - *自定义*：4–16 位，仅限字母和数字
3. 点击“分享”生成链接 `https://你的域名/s/<分享ID>`，可复制链接，或一键复制“链接 + 提取码”
4. 对方打开链接，输入提取码（如有）后，可以浏览目录、在线预览、下载单个文件，以及下载所选 / 全部内容（自动打包为 ZIP）
5. 在主页底部点击 **我的分享**，可查看每条分享的状态（有效 / 已过期）、内容、创建时间、有效期、提取码和链接，并复制链接或删除分享


分享的行为说明：

- 分享页面为**只读**，访问者不能上传、拖拽、修改或删除任何内容
- 分享的是文件夹时，访问者可以进入其子目录浏览，但无法访问分享范围以外的内容
- 分享内容**跟随源文件变化**：源文件被删除、移动后，会自动从分享中消失
- 删除分享只会让链接失效，**不会删除文件本身**
- 过期的分享访问时会提示已过期，记录仍保留在“我的分享”中，可手动删除；有效期创建后不可修改，需要请重新创建
- 提取码验证通过后，访问者浏览器会记住最多 7 天（不会超过分享本身的有效期）；提取码输入错误时服务端会延迟约 0.7 秒再返回，以增加暴力猜测的成本


### Office 文档预览


- 支持格式：`doc docx docm xls xlsx xlsm ppt pptx pptm pps ppsx`
- 原理：Worker 为文件生成带签名、有效期 **2 小时**的临时公开链接，交给微软 `view.officeapps.live.com` 的嵌入查看器拉取并渲染；登录后和分享页面都可使用
- 使用条件与注意事项：
  - Worker 必须可被公网访问（本地 `localhost` 不可用）
  - 微软对过大的文档可能拒绝渲染，此时请直接下载查看
  - 文件内容会被微软服务器读取，**涉及敏感文档请勿使用该预览**
  - 临时链接在有效期内，任何持有者都可读取对应文件


## 存储结构


文件不会以原始形式存放，而是分片保存，仓库里只有 `.gitpan/` 目录：


```
.gitpan/index.json           文件 / 文件夹索引（列表中不显示）
.gitpan/config.json          网站配置：标题、Logo 版本等（列表中不显示）
.gitpan/shares.json          分享记录（首次创建分享时生成，列表中不显示）
.gitpan/logo.bin             网站 Logo
.gitpan/blobs/<文件ID>/00000  文件分片，每片 ≤ 20 MB
```


- 上传时各分片并发创建为 Git blob（互不冲突），全部完成后只用**一次提交**写入，既快又不会出现 409 冲突
- 移动 / 重命名只修改索引；复制只是让新路径引用同一批 blob，不会重新上传
- 创建 / 删除分享只修改 `shares.json`，不会改动索引和文件分片
- `shares.json` 的结构为 `{ "v": 1, "items": { "<分享ID>": { id, title, items, code, created, exp } } }`，其中 `items` 为被分享的文件 / 文件夹 ID，`exp` 为 `0` 表示永久有效
- **提取码以明文保存在 `shares.json` 中**（用于在“我的分享”里展示），请务必保持存储仓库为私有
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
| 分享页提示“分享不存在” | 分享链接有误，或该分享已被所有者删除 |
| 分享页提示“分享已过期” | 分享超过有效期，请联系分享者重新创建 |
| 分享页提示“需要提取码” | 该分享设置了提取码，输入正确的提取码后即可访问 |
| Office 预览一直转圈 / 无法打开 | ①确认 Worker 可被公网访问（不是 localhost）；②文档可能过大或已损坏；③浏览器或插件拦截了 `officeapps.live.com` 的 iframe；④临时链接已超过 2 小时，关闭后重新打开预览即可 |


## 限制与注意事项


- **Cloudflare 套餐**：
  - 免费版每次请求最多 50 个子请求、CPU 时间较短，适合少量小文件；下载超过约 1 GB 的单个文件、或打包大型文件夹（ZIP 需要计算 CRC32）会触发限制
  - 经常处理大文件 / 大文件夹建议使用 **Workers 付费版**（$5/月起，子请求上限 1000、CPU 上限更高）
  - 上传基本不消耗 Worker CPU（分片以流的方式转发）
  - 分享的下载、打包下载和 Office 预览同样经由 Worker 转发，会消耗 Worker 的请求额度和流量，**分享给大量访问者前请评估套餐额度**
- **GitHub**：
  - 仓库建议控制在几 GB 以内（GitHub 对仓库体积有软上限），超大数据不适合放在 GitHub
  - 删除文件只会从最新版本移除，Git 历史仍会保留数据，**仓库体积不会因删除而变小**
  - 接口有限流（内容写入约每分钟 80 次、每小时 500 次），20 MB 分片按此约相当于每小时 10 GB 左右
  - 请遵守 GitHub 服务条款，不要用于存储违规或受版权保护的内容
- **安全**：
  - 请使用足够强的 `PASSWORD`；Token 仅授予存储仓库的权限
  - Gitpan 的数据没有额外加密，私有仓库的访问权限即为数据安全边界
  - 分享链接和提取码一旦发出，持有者即可访问对应内容，请按需设置有效期和提取码，并及时在“我的分享”中删除不再需要的分享
  - 分享提取码和 Office 临时链接的签名都依赖 `PASSWORD`，请勿使用弱密码
- 上传文件夹时，空文件夹不会被创建（浏览器不提供空目录信息）；拖拽上传可保留目录结构
- Office 预览依赖微软在线服务，其可用性和文件大小限制由微软决定


## 项目结构


```
gitpan/
├── worker.js          完整的 Worker（后端 API + 前端页面，单文件，可直接粘贴到控制台）
├── wrangler.toml      wrangler 配置
├── package.json
├── .dev.vars.example  本地开发环境变量示例
└── README.md
```


## 接口一览


**页面**

`GET /`（网盘主界面，需登录） · `GET /s/<分享ID>`（分享页面，公开）


**需登录的接口**

`GET /api/list` · `GET /api/search` · `POST /api/mkdir` · `POST /api/rename` · `POST /api/move` · `POST /api/copy` · `POST /api/delete` · `POST /api/upload/dirs` · `PUT /api/upload/blob` · `POST /api/upload/finish` · `GET /api/file` · `GET /api/zip` · `GET|PUT /api/config` · `PUT|DELETE /api/logo`

分享与预览：`POST /api/share/create` · `GET /api/share/list` · `POST /api/share/delete` · `GET /api/office-url`


**公开接口（无需登录，仅限分享范围内的内容）**

`GET /api/s/info` · `POST /api/s/verify` · `GET /api/s/list` · `GET /api/s/file` · `GET /api/s/zip` · `GET /api/s/office`

`GET /o/<文件ID>.<过期时间>.<签名>/document.<扩展名>`：带签名的 Office 预览临时链接，由微软服务器访问，2 小时后失效


## 更新日志


### 0.1.0b

**新增**
- 文件 / 文件夹分享：分享标题、有效期、提取码（无 / 随机 / 自定义）、链接复制
- “我的分享”管理页面（查看状态、复制链接、删除分享）
- 访客分享页：浏览、预览、单个下载、下载所选 / 全部（ZIP）
- Word / Excel / PowerPoint 在线预览（微软 Office 在线查看器）
- 上传进度显示“已上传 / 总大小”，并在标题处显示全部任务的总进度

**修复**
- 设置页网站标题“保存”按钮文字竖排
- 拖拽上传文件 / 文件夹时重复创建上传任务

**调整**
- 文件读取（Range / HEAD）与 ZIP 打包逻辑抽取为公共函数，普通下载、分享下载和 Office 预览共用
- 页面底部按钮区自适应换行
- 新增 doc / docx / xls / xlsx / ppt / pptx 的 MIME 类型，CSP 放行微软查看器的 iframe

### 0.0.1b

- 初始版本


## 许可


MIT