# Seek

极简双模式搜索，可直接部署到 GitHub Pages。

- **direct**：直接调用 DeepSeek 搜索接口，返回网页结果，不消耗模型 Token。
- **ai**：调用 DeepSeek 联网搜索，返回带来源的 Markdown 回答。
- **Web 纯静态**：Web 版没有后端。API Key、缓存、偏好和用量统计都只保存在访问者自己的浏览器里。
- **Lynx 文本模式**：可选的本地 Python 服务，返回无 JS / 无外部资源的纯 HTML；见下方“Lynx / 终端浏览器”。
- **极客界面**：主界面只保留 Logo、搜索框和模式切换（右上角小齿轮进入设置）；全站等宽字体、统一字号，8 套配色，默认 One Dark。
- **克制的答案区**：AI 结果是一块可展开的总结，下面接来源；来源正文默认折叠到两行，可展开查看。
- **链接搜索**：支持 `/direct/%s`、`/ai/%s`、`/mode/%s` 等路径，可直接添加到浏览器的自定义搜索引擎。
- **本机用量**：设置面板内统计 direct 请求数、AI 请求数、Token、缓存命中与 direct 费用估算。

## 部署到 GitHub Pages

把仓库根目录的以下文件推到 GitHub：

```text
index.html
404.html
lynx.html
favicon.svg
.nojekyll
assets/
  app.js
  style.css
```

然后进入仓库 **Settings → Pages**：

- Source 选择 **Deploy from a branch**
- Branch 选择 `main`（或你的默认分支），目录选择 **/(root)**
- 保存后等待 GitHub Pages 构建完成

假设仓库名为 `Seek`，访问地址就是：

```text
https://<username>.github.io/Seek/
```

> `404.html` 不能删。GitHub Pages 是静态托管，不能把 `/ai/foo` 这类路径直接映射到 `index.html`；`404.html` 会接管这些路径，再跳转到应用。首页和普通 `?q=` 链接不依赖它，但路径搜索依赖它。
>
> 如果使用自定义域名，规则相同。路径前缀会按当前部署位置自动识别。
>
> `lynx/server.py` 是可选的本地文本服务，不需要上传到 GitHub Pages。Web 版仍然可以完全静态运行。

## 设置 API Key

第一次搜索时，如果本机还没有 Key，会自动打开设置面板。“记住 Key”默认勾选；保存后再次打开不会重复询问。

- 勾选“记住 Key”：以明文保存在本站点的 `localStorage`，刷新和重开浏览器后仍在。
- 不勾选：保存在 `sessionStorage`，刷新仍在，关闭当前标签页后清除；新标签页需要重新输入。
- Key 请求直接从浏览器发往 `api.deepseek.com`；本站没有后端，不会收到 Key、查询内容或用量。
- Key 的存储键按部署路径命名，其他 Seek 部署不会共用这个 Key。使用 `*.github.io` 时浏览器同源边界仍是 `username.github.io`，同用户的其他项目理论上可读取浏览器存储；需要绝对隔离请使用自定义域名。
- 如果勾选记住后刷新仍丢失，请检查是否处于无痕模式、浏览器是否清理站点数据，或是否换了域名/端口。

## 链接搜索 / 自定义搜索引擎

支持以下写法：

| 路径 | 模式 | 示例 |
| --- | --- | --- |
| `/direct/<query>` | direct | `/direct/rust%20async` |
| `/ai/<query>` | ai | `/ai/DeepSeek%20是什么` |
| `/mode/<query>` | direct 别名 | `/mode/hello` |
| `/mode/ai/<query>` | ai | `/mode/ai/hello` |
| `/?mode=ai&q=<query>` | ai | `/?mode=ai&q=hello` |
| `/?q=<query>` | direct | `/?q=hello` |
| `/#/ai/<query>` | ai | 仅填入搜索框，按 Enter 才请求 |

路径和 `?q=` 查询会自动运行；hash 路由只填入搜索框，避免刷新时意外产生 API 费用。

### Chrome / Edge

1. 打开 `chrome://settings/searchEngines`（Edge 为 `edge://settings/searchEngines`）。
2. 点击“添加”/“网站搜索”。
3. 搜索引擎名称填 `Seek direct`，快捷字词填 `s`。
4. URL 填：

```text
https://<username>.github.io/<repo>/direct/%s
```

5. 在地址栏输入 `s 关键词` 即可。

AI 模式再添加一个：

```text
https://<username>.github.io/<repo>/ai/%s
```

快捷字词可以填 `sa`。

### Firefox

Firefox 可以通过书签关键字实现：

1. 打开任意页面，添加书签。
2. 编辑书签，URL 填 `https://<username>.github.io/<repo>/ai/%s`。
3. 关键字填 `sa`。
4. 地址栏输入 `sa 关键词` 回车。

也可以在支持 OpenSearch 的浏览器里把上述 URL 作为自定义搜索模板。

设置面板的 **link search** 区域会显示当前部署地址对应的完整模板，并有复制按钮。

## Lynx / 终端浏览器

GitHub Pages 只提供静态文件，而 Lynx 不执行 JavaScript，也没有办法在纯 HTML 表单里给 DeepSeek 接口加 `Authorization` 请求头。因此，Lynx 模式需要一个很小的本地服务来代为调用 API。

部署后的静态页 `lynx.html` 是 Lynx 的入口：它没有 JavaScript / CSS，说明如何启动本地服务；当本地服务在 8787 端口运行时，页面上的表单可以直接把查询提交过去。

仓库里的 `lynx/server.py` 只使用 Python 标准库（Python 3.10+），无第三方依赖。它在本地生成纯 HTML 搜索页：

- direct / ai 模式切换
- direct 结果数选择
- 标题、URL、摘要都是可点击链接
- AI 总结按 Markdown 原文显示，代码块保留；来源列表在下
- 本机用量统计：当前进程累计的直接请求、AI Token、费用估算

### 启动

```bash
cd Seek
export DEEPSEEK_API_KEY="your-key-here"
python3 lynx/server.py
```

然后在另一个终端：

```bash
lynx http://127.0.0.1:8787/
```

也可以先打开部署后的静态入口（方便记地址）：

```text
https://<username>.github.io/<repo>/lynx.html
```

静态入口页里的表单提交到 `http://127.0.0.1:8787/search`，所以本地服务需要在 8787 端口运行。

如果启动时没有提供 Key，页面会显示 Key 输入框。也可以在页面里随时点击 `key` 链接替换 Key。

- Key 只保存在该 Python 进程的内存里，不写入文件；进程重启后需要重新输入或通过环境变量提供。
- 文本服务默认只绑定 `127.0.0.1`，不会暴露到局域网。
- 文本服务不做缓存，每次搜索都会请求 API。
- 文本服务有自己的进程内用量统计，访问 `/usage` 查看；它和 Web 版浏览器里的用量统计分开计算。

### 远程使用

如果 Lynx 在另一台机器上，建议用 SSH 端口转发，而不是直接把服务暴露到公网：

```bash
ssh -L 8787:127.0.0.1:8787 user@your-server
lynx http://127.0.0.1:8787/
```

也可以在运行 Lynx 的机器上直接启动 `lynx/server.py`。

### 常用参数

```bash
python3 lynx/server.py --port 8787
python3 lynx/server.py --host 0.0.0.0      # 不建议；除非有认证和 TLS
python3 lynx/server.py --api-base https://your-proxy.example
```

如果不使用环境变量，也可以 `--key` 传入，但它可能出现在进程列表中，不推荐。

文本服务的搜索 URL 也可以直接收藏，和 Web 版一样支持路径搜索：

```text
http://127.0.0.1:8787/search?q=rust&mode=direct
http://127.0.0.1:8787/search?q=DeepSeek&mode=ai
http://127.0.0.1:8787/direct/rust
http://127.0.0.1:8787/ai/DeepSeek
http://127.0.0.1:8787/mode/rust
http://127.0.0.1:8787/mode/ai/DeepSeek
```

## 用量统计

用量统计在设置面板的 **usage** 区域，保存在本机 `localStorage`：

- direct 成功请求次数，以及按 `$0.75 / 1,000 次` 估算的费用
- AI 成功请求次数、输入 / 输出 Token、缓存 Token
- 本地缓存命中次数
- 首次统计时间与最近一次 API 请求时间

只统计成功返回的请求。超时、主动中止，或服务端已经执行但没有返回结果的请求可能已经产生费用，但浏览器无法统计。AI 费用以 DeepSeek 官方账单为准。

价格参考：[DeepSeek 官方价格](https://api-docs.deepseek.com/quick_start/pricing/)

## 配色与排版

默认 **One Dark**，可在设置面板中切换：

- One Dark
- Tokyo Night
- Dracula
- Nord
- Gruvbox
- Solarized Dark
- Catppuccin
- GitHub Light

全站使用同一种字号，设置面板里可整体调整 13–17 px；主界面、结果正文、代码和控件不会出现不同字号，只通过字重、颜色和间距区分层级。

字体为 [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono)，通过 jsDelivr 加载，离线时回退到系统等宽字体。

## 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl / Cmd + K` | 聚焦搜索框 |
| `/` | 聚焦搜索框（不在输入状态时） |
| `Alt + 1 / 2` | 切换 direct / ai |
| `Ctrl / Cmd + ,` | 打开设置 |
| `Esc` | 关闭设置 |

## 安全与限制

- 直接搜索和 AI 搜索都由浏览器直接请求 DeepSeek。若官方接口不允许当前来源（CORS），需要自建后端代理；静态页面无法绕过。
- Markdown 使用固定版本的 marked 渲染，并通过 DOMPurify 清理，远程图片不会自动展示。
- 搜索链接会把查询词放进 URL；敏感查询请自行判断是否分享地址。
- “清除本地数据”会删除 Key、缓存、偏好、主题和用量统计。

## 文件结构

```text
.
├── index.html          # 应用
├── 404.html            # GitHub Pages 路径搜索跳转
├── lynx.html           # Lynx 静态入口 / 说明页
├── favicon.svg
├── .nojekyll           # 关闭 GitHub Pages 的 Jekyll
├── assets/
│   ├── app.js          # 搜索、路由、主题、用量
│   └── style.css       # 终端风格样式与 8 套配色
├── lynx/
│   └── server.py       # 可选的 Lynx 文本服务
└── demo/               # 原始单文件 demo（保留）
```
