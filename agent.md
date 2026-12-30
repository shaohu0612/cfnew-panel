# CFnew 独立面板 — 智能体开发指南 (`agent.md`)

本文档用于指导 AI 智能体与开发者快速理解本项目的定位、架构、核心功能、目录职责、开发工作流及安全约束，确保后续二次开发与上游同步高效、安全、可控。

---

## 1. 项目目的与架构定位

**CFnew 独立面板 (`cfnew-panel`)** 是基于上游 [byJoey/cfnew-panel](https://github.com/byJoey/cfnew-panel) 维护的独立控制面板，核心设计思想是 **控制面与数据面分离**：

- **控制面（本项目，运行于 Vercel Functions / Node.js 22 / Docker）**：
  - 负责控制台 Web UI 渲染、配置读写转发、优选 IP/域名管理、服务端在线探测以及多客户端订阅生成。
  - **无数据库、无面板侧 KV**：所有持久化配置均保存在用户自己的 Cloudflare Worker KV 中；浏览器端仅通过 `localStorage` 保存主题偏好与“记住节点”选项。
- **数据面（配套 [CFnew 精简内核](https://github.com/byJoey/cfnew/tree/core-only)，运行于 Cloudflare Worker）**：
  - 只负责代理流量转发（WS / XHTTP / 出站代理 / ECH / IPv6）以及自身 KV 配置读写。
  - **代理节点流量直接连接用户的 Worker，不经过面板服务器**；生成节点时的 SNI / Host 必须始终指向 Worker 域名，而不是面板域名。

---

## 2. 核心功能

1. **双模式接入与鉴权**
   - **公共模式（环境变量 `w` 留空）**：首页展示连接表单，支持接入任意兼容的 Worker；通过 `/panel?host=...&uuid=...` 和 `/sub?host=...&uuid=...` 访问。
   - **固定 Worker 模式（设置环境变量 `w=https://your-worker.example.com`）**：只允许管理指定 Worker，首页返回纯文本 `hello`，拒绝通过查询参数跨 Worker 访问；直接通过 `/:UUID`（或自定义入口路径 `d`）进入控制台、`/:UUID/sub` 获取订阅。
   - **自定义路径 `d` 兼容**：支持大小写敏感的多级路径与中文路径登录，登录后自动解析并切换为稳定 UUID，修改 `d` 不影响当前页面重载与已复制订阅。
2. **多客户端订阅生成 (`src/engine.mjs`, `src/singbox.mjs`)**
   - 支持目标格式：`base64`、`v2ray`、`clash`、`stash`、`singbox`、`surge`、`loon`、`quanx`；开启家宽链式后支持 `vg`。
   - 未指定 `target` 参数时按 `User-Agent` 自动识别客户端。
   - **sing-box 1.12+ 自包含配置**：内置压缩分流规则 `src/singbox-rules.json.gz`，无需客户端启动时联网拉取规则集；支持 FakeIP、DoH/DoT/TCP DNS 及自动测速分组。
3. **优选地址管理与榜单 (`src/preferred.mjs`, `src/preferred-sources.mjs`)**
   - **内置 + 动态优选榜单**：内置 `src/preferred-catalog.json`，运行时每 5 分钟异步从 `preferred-data` 分支刷新一次（超时 2.5s 自动回退内置数据），支持 IP / 域名独立按 `10 / 20 / 100` 选档。
   - **公开榜单 TXT 接口**：提供 `/preferred/{ip|domain}/top{10|20|100}.txt` 供外部或订阅引用。
   - **在线列表拉取与服务端探测**：支持拉取并标准化远程 TXT / CSV 优选列表（`/api/preferred/list`），以及从面板服务器向 Cloudflare 支持端口探测连通性与数据中心（`/api/preferred/probe`）。
4. **Worker 配置转发与保护机制 (`src/server.mjs`, `src/release.mjs`)**
   - 转发 `/api/config`、`/api/preferred-ips`、`/region`、`/test-api` 至目标 Worker。
   - 写入配置成功后在内存中缓存 70 秒快照（`recentConfig`），消除 Cloudflare KV 跨边缘节点的短暂读写不一致。
   - 支持 **Free CPU 保护** 开关及内核版本比对（`PANEL_VERSION` vs `config.coreVersion`），旧内核给出升级提示与下载链接。
5. **Geist 风格 UI 与零外链资源 (`src/styles/theme.tailwind.css`, `src/bridge.js`)**
   - 基于 Tailwind CSS 4 编译为 `src/theme.css`，随面板自托管 `Geist` / `Geist Mono` 字体，不依赖外部 CDN。
   - 支持跟随系统、浅色、深色三档外观，底部未保存变更条与 `Ctrl+S` / `Cmd+S` 快捷保存。

---

## 3. 目录与模块说明

| 路径 | 职责 |
| --- | --- |
| `api/index.mjs` | Vercel Serverless Function 顶层入口，转发至 `src/api/index.mjs` |
| `src/api/index.mjs` | Vercel 请求适配层：流式限制请求体上限（1 MiB）、注入安全响应头、处理 `HEAD` 请求 |
| `src/server.mjs` | 核心 HTTP 路由与业务逻辑：Worker 校验、API 转发、缓存、优选代理、页面注入与订阅分发 |
| `src/engine.mjs` | 订阅生成引擎与控制台 HTML 渲染核心（支持全协议与多客户端格式） |
| `src/singbox.mjs` | sing-box 1.12+ 配置生成器（DNS、Inbound/Outbound、内联 Rule-Set 路由） |
| `src/preferred.mjs` | 公网 IP/SSRF 校验、远程优选列表抓取/CSV 规范化、节点端口在线探测 |
| `src/preferred-sources.mjs` | 优选榜单加载/校验、档位选择（`cfnew:ip=...&domain=...`）、去重与公开 TXT 响应 |
| `src/preferred-catalog.json` | 随代码打包的默认优选榜单快照（`domains`, `ips`, `defaultIpv4`, `defaultIpv6`） |
| `src/release.mjs` | `PANEL_VERSION` 常量与配套精简内核版本比对及更新说明 |
| `src/index.html` | 公共模式首页模板（连接表单） |
| `src/bridge.js` | 注入控制台页面的前端脚本（UUID 地址规范化、主题切换、内核更新提示、目录高亮） |
| `src/styles/theme.tailwind.css` | Tailwind CSS 4 样式源文件 |
| `src/theme.css` | 编译压缩后的运行时样式（**修改源文件后必须重新编译并提交**） |
| `src/singbox-rules.json.gz` | 内置 sing-box 分流规则数据包（许可见 `singbox-rules.LICENSE` / `NOTICE.md`） |
| `src/tools/build-vercel.mjs` | 使用 `esbuild` 打包独立的压缩 Vercel 部署包 |
| `src/tools/refresh-preferred.mjs` | 使用 Playwright + `wetest.vip` 刷新 `preferred-catalog.json` 的脚本 |
| `src/tools/update-singbox-rules.py` | 更新内置 sing-box 分流规则的 Python 工具 |
| `src/test/*.test.mjs` | Node.js 原生 `node:test` 测试套件，覆盖鉴权、订阅、大列表、优选、Free CPU、Vercel 入口、版本与策略 |
| `test/core-fixture.mjs` | 隔离测试用的本地精简内核夹具（**仅用于测试，不参与部署**） |
| `.github/workflows/` | `docker.yml`（多平台镜像构建推送）、`refresh-preferred.yml`（定时刷新优选榜单） |
| `vercel.json` / `Dockerfile` / `compose.yaml` | 部署配置（Vercel 重写所有路径到 `/api/index`，不启用构建框架） |

---

## 4. 核心路由速览

- `GET /`：公共模式返回连接首页；固定 `w` 模式返回 `hello`
- `GET /health`：健康检查，返回 `{"ok": true}`
- `GET /rules-license`：返回内置分流规则许可说明
- `GET /fonts/geist.woff2` & `/fonts/geist-mono.woff2`：内置字体静态响应
- `GET /preferred/{ip|domain}/top{10|20|100}.txt`：公开优选榜单 TXT
- `GET /panel?host=...&uuid=...` / `GET /:access`：渲染控制台页面并注入 `window.CFNEW` 与 `bridge.js`
- `GET /sub?host=...&uuid=...&target=...` / `GET /:access/sub?target=...`：生成客户端订阅
- `GET|POST|DELETE /worker-api/:base64Host/:uuid/:suffix` 或 `/:access/:suffix`：转发 Worker 配置与优选管理 API（白名单：`/api/config`、`/api/preferred-ips`、`/region`、`/test-api`）
- `POST /api/preferred/list` & `POST /api/preferred/probe`：鉴权后拉取远程优选列表 / 探测节点连通性

---

## 5. 开发、测试与构建命令

- **运行环境要求**：Node.js `22.x`（本项目运行时**零第三方 npm 依赖**，`devDependencies` 仅用于打包和编译 CSS）。
- **本地启动**：
  ```bash
  npm start
  # 固定单一 Worker 模式（Linux/macOS）：
  w=https://your-worker.example.com npm start
  # Windows PowerShell：
  $env:w="https://your-worker.example.com"; npm start
  ```
- **运行完整测试套件**：
  ```bash
  # Linux / macOS:
  npm test
  # Windows PowerShell（因 package.json 使用 POSIX 环境变量语法）:
  $env:CFNEW_TEST_CORE='./test/core-fixture.mjs'; node --test src/test/*.test.mjs
  ```
- **修改样式后编译 CSS**（需先 `npm ci`）：
  ```bash
  npm run build:css
  ```
  务必将更新后的 `src/theme.css` 一并提交，因为 Vercel 与 Docker 运行时直接读取已编译的 CSS，不执行构建步骤。
- **生成独立压缩 Vercel 包**：
  ```bash
  npm run build:vercel -- <空目录路径>
  ```
- **同步上游更新**：
  ```bash
  git fetch upstream
  git merge upstream/main
  # 同步后务必运行完整测试套件验证
  ```

---

## 6. 智能体开发规范与红线

1. **严格守住安全边界**
   - **禁止削弱 SSRF 防护**：所有对 Worker 和外部优选列表/探测目标的出站请求必须经过 `isPublicAddress` / DNS 固定（pinning）校验；`CFNEW_ALLOW_PRIVATE=yes` 仅限本地隔离测试，严禁在生产代码或默认配置中开启。
   - **禁止突破单 Worker 隔离**：设置环境变量 `w` 时，所有入口（页面、订阅、API 转发、优选接口及内存缓存）必须先通过 `selectWorker` 校验，不得绕过或串用缓存。
   - **保护凭据与响应头**：保持 `Cache-Control: no-store`、`Referrer-Policy: no-referrer`、`X-Content-Type-Options: nosniff`；切勿在错误页或日志中回显未授权的 UUID、无效 `w` 原值或敏感路径；保持 1 MiB 请求体上限（流式计数，不信任 `Content-Length`）。
2. **保持零运行时依赖与无构建部署**
   - 不要向 `dependencies` 添加运行时依赖；服务端逻辑坚持使用 Node.js 22 内置模块（`node:http`, `node:https`, `node:dns/promises`, `node:net`, `node:zlib` 等）。
   - 修改 `src/styles/theme.tailwind.css` 后必须执行 `npm run build:css` 并提交 `src/theme.css`；新增静态运行时资源时需同步检查 `src/tools/build-vercel.mjs` 中的 `assets` 列表和 `src/server.mjs` 中的 `protectedPath` 保护规则。
3. **节点与配置正确性**
   - 生成任何客户端订阅节点时，SNI / Host 与代理入口必须基于 Worker 域名，不可误用面板域名。
   - 任何新功能或修复必须补充或通过 `src/test/*.test.mjs` 中的自动化测试，不得破坏旧内核兼容提示与既有订阅格式。
4. **许可与署名合规**
   - 本项目遵循根目录 `LICENSE`（CFnew 源码使用与署名许可 1.1）及 `NOTICE.md`，二次开发与 AI 辅助修改均须保留原作者署名与来源说明，不得移除或篡改许可文件及内置规则许可。
