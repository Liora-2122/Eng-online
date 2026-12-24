# 部署到 GitHub + Vercel（自托管版，无水印）

本文把「每日英语 · 口语与写作」从本地 HTML 变成一个手机能用的网址，并做到以后更新只改一个文件。
全程免费，不用买服务器。

---

## 0. 成品是什么

- 一个 **GitHub 仓库**，里面只有一个 `index.html`
- 一个 **Vercel 网址**，形如 `https://english-daily-xxxx.vercel.app`
- 手机浏览器打开该网址 → 添加到主屏幕，当成 App 用

前置条件：

| 项目 | 说明 |
|---|---|
| 文件 | `每日英语-部署包/index.html`（约 150 KB，单文件，无其它依赖） |
| GitHub 账号 | 免费注册即可 |
| Vercel 账号 | 用 GitHub 账号登录，免费 Hobby 计划足够 |
| Supabase 账号 | 只在需要跨设备同步时用，纯本机用可以不配 |
| AI Key | 只在需要「直接批改」时用，手动模式可以不配 |

---

## 1. 建立 GitHub 仓库

1. 打开 `https://github.com`，注册或登录。
2. 右上角 **+** → **New repository**。
3. 填写：
   - **Repository name**：`english-daily`（只用小写字母、数字、连字符）
   - **Description**：可留空
   - 可见性：**Public**（免费版 Vercel 连接公开仓库最省事；Private 也能连，需要额外授权）
   - **不要**勾 “Add a README file”，**不要**加 .gitignore，**不要**选 license
4. 点 **Create repository**，页面会跳到空仓库。

---

## 2. 把 index.html 传到仓库根目录

1. 在空仓库页面点 **Add file** → **Upload files**。
2. 从电脑里把 `每日英语-部署包` 文件夹中的 **index.html** 拖进上传区。
   - **只传这一个文件**，不要连文件夹一起传（否则会变成 `每日英语-部署包/index.html`，多一层目录）。
3. 下方 Commit 区保持默认，点绿色 **Commit changes**。
4. 核对三点：
   - 仓库首页文件列表里**只有** `index.html`；
   - 它位于**根目录**（路径就是 `/index.html`，没有子文件夹）；
   - 文件名**全小写**，扩展名是 `.html`。

> 想用命令行也可以（把 `<你的用户名>` 换成你的 GitHub 用户名）：
> ```bash
> cd 每日英语-部署包
> git init
> git add index.html
> git commit -m "init"
> git branch -M main
> git remote add origin https://github.com/<你的用户名>/english-daily.git
> git push -u origin main
> ```

---

## 3. 在 Vercel 导入这个仓库

1. 打开 `https://vercel.com`，点 **Continue with GitHub** 登录（**必须用 GitHub 登录**，否则读不到你的仓库）。
2. 首次会弹授权页，点 **Authorize Vercel**（可以只授权这一个仓库）。
3. 右上角 **Add New…** → **Project**。
4. 在 **Import Git Repository** 列表里找到 `english-daily`，点 **Import**。
5. 配置页基本全默认，只核对：

   | 字段 | 取值 |
   |---|---|
   | Framework Preset | **Other** |
   | Root Directory | `./`（保持默认） |
   | Build Command | 留空 |
   | Output Directory | 留空 |
   | Install Command | 留空 |
   | Environment Variables | 不填 |

6. 点 **Deploy**，等 20–60 秒。
7. 出现 “Congratulations” 后，点 **Visit** 打开，页面应与本地看到的一致。

> 提示：Vercel 可能显示 “No Framework Detected”，这是正常的——本项目就是纯静态单页，不需要构建。

---

## 4. 第一次打开后要做的配置（约 2 分钟）

### 4.1 AI 批改（要用「直接批改」才需要）

1. 底部 **我的** → **设置** → **AI 批改** 卡片。
2. 模式选 **接口直连**。
3. 填写：

   | 字段 | DeepSeek 示例 | 说明 |
   |---|---|---|
   | 接口地址 | `https://api.deepseek.com/v1/chat/completions` | 必须带 `/chat/completions`；OpenAI 兼容格式 |
   | API Key | `sk-...` | 只存在本机浏览器 |
   | 模型名 | `deepseek-chat` | 换成别家时改成对方的模型名 |
   | 代理地址 | 留空 | 只有被 CORS 拦住时才需要 |

4. 每日批改次数上限建议保持 10 次，防误点。
5. 点 **保存 AI 设置**。批改面板里就会出现「直接批改」。
6. 填完可以先在任一段写一句话，点「批改 → 直接批改」试一次。

> 常见问题：`403 / error code 1003` 表示 Key 与服务商不匹配（多半是地址栏留着别家的域名）；`404` 表示接口地址少了 `/v1/chat/completions`。

### 4.2 云同步（要跨设备才需要）

1. 在 Supabase 建一个免费项目，拿到 **Project URL** 和 **publishable key**（旧项目是 anon key，两种都能填；**不要填 secret key**）。
2. 回到应用：**我的 → 设置 → 云同步**，填项目地址、key、邮箱、密码。
3. 点 **测试连接**：显示认证正常 + 数据表就绪才算通。
4. 如果提示 `PGRST205`：点 **建表步骤**，把弹出的 SQL 整段粘到 Supabase 的 SQL Editor 执行一次（建 `progress` 表 + RLS + GRANT）。
5. 如果提示 `42501 permission denied`：同样是缺 GRANT，SQL 里那两句 `grant ...` 必须执行。
6. Supabase → Authentication 里做两件事：
   - **Site URL** 改成你的 Vercel 网址（默认是 `localhost:3000`，不改会导致邮件确认链接打不开）；
   - 自己用的话可以关闭 **Confirm email**，省掉邮箱验证。
7. 点 **注册**（已有账号就点 **登录并同步**）。之后每次练完，点一次 **立即同步** 才会真正上传——设计如此，不会在你写作时自动弹。

---

## 5. 手机端安装

1. 手机浏览器打开 Vercel 网址（Safari / Chrome 均可）。
2. **重要**：以后固定用同一个浏览器，数据按「域名 + 浏览器」分别存储。
3. iOS：分享 → **添加到主屏幕**；Android Chrome：菜单 → **添加到主屏幕 / 安装应用**。
4. 首次打开在手机上再填一次 AI 与云同步配置（配置不跟设备走），然后点「立即同步」把电脑上的进度拉过来。

---

## 6. 以后怎么更新（关键）

我每次改完都会把新版放到同一位置：`每日英语-部署包/index.html`（文件名不变）。
你只需把它替换到 GitHub 上，Vercel 会自动重新部署。

**方法 A：网页上传（推荐，手机上也能做）**

1. 打开仓库 → 点 `index.html` → 右上 **…** → **Delete file** → **Commit changes**（先删，避免同名覆盖出问题）；
2. 回仓库首页 → **Add file** → **Upload files** → 拖入新版 `index.html` → **Commit changes**；
3. Vercel → 项目 → **Deployments**，会看到一条新的 Production，状态从 Building 变 **Ready**（约 30 秒）；
4. 手机上刷新页面即可（下拉刷新，或关标签重开）。

**方法 B：命令行**

```bash
cd 每日英语-部署包
git add index.html
git commit -m "update"
git push
```

**更新时千万不要做的事**

- 不要点浏览器的「清除网站数据 / 清除缓存和 Cookie」——那会连带清掉你填的 Key、Supabase 登录状态和未同步的草稿。
- 不要改文件名、不要挪进子文件夹。
- 不要试图在 Vercel 后台手工编辑文件（会被下次部署覆盖）。

---

## 7. 排错速查

| 现象 | 原因 | 处理 |
|---|---|---|
| 打开是 404 / Not Found | 仓库根目录没有 `index.html`，或文件名大小写不对 | 确认路径为 `/index.html` |
| 页面打开是白屏 | 上传的是 MD 或压缩包 | 重新上传 HTML 文件本身 |
| Vercel 报 “No Framework Detected” | 正常现象 | 无需处理 |
| 部署了但页面还是旧的 | 浏览器缓存 | 先确认 Deployment 已 Ready，再在网址后加 `?v=2` 打开一次 |
| Private 仓库导入失败 | 未授权该仓库 | Vercel 的 GitHub 集成里补授权，或改 Public |
| 批改失败：网络/跨域被拦 | 服务商不允许浏览器直连 | 换一家支持 CORS 的服务商，或填自建代理地址 |
| 批改 403 / 1003 | Key 与接口域名不匹配 | 核对地址是不是 `api.deepseek.com` |
| 同步报 `invalid login credentials` | 这个 Supabase 项目里没有该账号 | 先点「注册」 |
| 同步报 `PGRST205` | 没建 `progress` 表 | 点「建表步骤」执行 SQL |
| 同步报 `42501` | 缺 GRANT 权限 | 执行 SQL 里的两条 `grant` |
| 邮件确认链接打不开 | Supabase Site URL 还是 localhost | 改成 Vercel 网址 |
| 两台设备进度不同 | 只在本机保存，没点同步 | 两端都点「立即同步」 |

---

## 8. 可选进阶

- **自定义域名**：Vercel → 项目 → Settings → Domains，添加你的域名，按提示改 DNS。
- **访问保护**：Hobby 计划的 Password Protection 是付费功能；只想自己用，把网址别公开即可。
- **数据备份**：应用内 **我的 → 数据 → 导出 JSON** 是最可靠的一次性备份（不含 Key 与云同步配置，可安全分享）。
- **AIGC 标识**：自己托管的页面没有平台水印；如果要公开发布，建议在页脚自行标注“本页内容由 AI 辅助生成”。
