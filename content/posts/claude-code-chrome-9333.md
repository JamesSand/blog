+++
date = '2026-12-19T12:15:00-06:00'
draft = false
title = '让 Claude Code 在命令行里遥控我的 Chrome：9333 调试端口方案'
summary = 'Claude Code 自己上网有三个限制：没有登录、常被 Cloudflare 拦、不能截图点按钮。解法是给它一个开着调试端口 9333 的 Chrome，让它用 Chrome DevTools Protocol 在后台标签页里干活。本文讲清楚原理、两种接法、一次调用的完整过程，以及“别动用户标签页”等踩坑经验。'
tags = ['Claude Code', 'Chrome', 'Automation', 'macOS']
+++

*2026-12-19 整理 · 我平时用 Claude Code 在终端里干活，经常需要它去看一个要登录的网页：查邮件、看 OpenReview、读一张 Google Sheets。这篇记下目前在用的做法：在 Mac 上给它一个专用的 Chrome，开着调试端口 9333，它通过这个端口像人一样操作浏览器。*

---

## 1. 为什么要给 agent 一个真浏览器

Claude Code、Codex 这类 agent 自己上网，靠的是 WebFetch、curl 或者无界面浏览器。这些方式有三个硬伤：

- **没有你的登录。** Gmail、Outlook、学校系统、银行，一打开就是登录页。
- **经常被 Cloudflare 拦。** 403、“Just a moment…”，脚本过不去。
- **不能截图、点按钮、填表。** 只能拿到原始 HTML。

真 Chrome 这三点都没问题。剩下的问题只是：**一个只会在终端里跑命令的程序，怎么去控制一个图形界面的浏览器？**

## 2. 原理：Chrome 自带一个“遥控口”

Chrome 启动时加一个参数 `--remote-debugging-port=9333`，就会在本机监听 `127.0.0.1:9333`，接受 **Chrome DevTools Protocol（CDP）** 指令。按 F12 打开的开发者工具，背后用的就是这套协议。

这个端口提供两种入口：

- **HTTP 的 `/json/*`**：列出所有标签页（`/json/list`）、新开（`/json/new`）、关闭（`/json/close/<id>`）。用 `curl` 就能调。
- **WebSocket**：连上之后发 JSON 指令，比如 `Runtime.evaluate`（在页面里跑 JS）、`Input.insertText`（打字）、`Page.captureScreenshot`（截图）、`Target.createTarget`（开标签页）。

所以 Claude Code 根本不需要“浏览器插件”。它只要会跑 Bash 命令：用 `curl` 或几个 Node 小脚本往 9333 发指令，Chrome 照做，结果打印回终端，Claude 读到后再回答我。

![Claude Code 通过 9333 端口控制 Chrome 的流程](/blog/figures/claude-code-chrome-9333/01-how-it-works.svg)
*图 1. 整体流程。橙色框是关键：Chrome 开出来的本机调试端口。左边走 HTTP 管理标签页，右边走 WebSocket 发 CDP 指令。网站看到的是一个已经登录的真浏览器，结果沿右侧虚线回到终端。本文绘制。*

## 3. 一次调用里发生了什么

我写了几个只依赖 Node 24 自带 `WebSocket` 和 `fetch` 的小脚本，不用 `npm install`。最常用的是 `bgtab.mjs`：开一个后台标签页，跑一段 JS，拿到结果，关掉。比如：

```bash
echo 'document.title' > /tmp/t.js
node bgtab.mjs https://mail.google.com/mail/u/0/ /tmp/t.js 5
```

它按顺序做六件事：

1. **问端口要总控地址。** `GET 127.0.0.1:9333/json/version`，返回一个 `ws://…/devtools/browser/…`。
2. **用 WebSocket 连上去。** 之后每条指令都是 `{id, method, params}` 形式的 JSON，回复里带同一个 `id`。
3. **开一个后台标签页。** `Target.createTarget {url, background: true}`，拿到一个 `targetId`。后台标签页不抢焦点，我正在看的页面不会被切走。
4. **挂到这个标签页上，等它加载。** `Target.attachToTarget {targetId, flatten: true}`，再打开 `Emulation.setFocusEmulationEnabled`，让没焦点的页面也能响应输入。
5. **在页面里跑 JS。** `Runtime.evaluate {expression, awaitPromise: true, returnByValue: true}`，把结果原样拿回来。
6. **按 `targetId` 关掉自己开的标签页**（`Target.closeTarget`），把结果打印到终端。

核心代码就这么几行：

```js
const b = await connect(await browserWsUrl());
const { targetId } = await b.send('Target.createTarget', { url, background: true });
const { sessionId } = await b.send('Target.attachToTarget', { targetId, flatten: true });
await b.send('Emulation.setFocusEmulationEnabled', { enabled: true }, sessionId);
await sleep(waitSec * 1000);
const r = await b.send('Runtime.evaluate',
  { expression, awaitPromise: true, returnByValue: true }, sessionId);
console.log(show(r));
await b.send('Target.closeTarget', { targetId });
```

其他脚本是同一思路的变体：

| 脚本 | 作用 |
|---|---|
| `bgtab.mjs` | 开后台标签页、跑 JS、打印结果、关掉；加 `--keep` 就不关 |
| `eval-target.mjs` | 在指定 `targetId` 的标签页里跑 JS，不切换标签页 |
| `cdp-call.mjs` | 对指定标签页发任意一条 CDP 指令（导航、打字、截图） |
| `netcapture.mjs` | 后台加载页面，把它自己发出的 XHR/fetch 响应存成文件 |
| `navback.mjs` | 列出或恢复某个标签页的历史记录 |

## 4. 9333 背后接哪个 Chrome：两种接法

对 Claude 来说，端口永远是 9333，用法完全一样。区别在背后接的是哪个 Chrome。

![9333 背后的两种 Chrome](/blog/figures/claude-code-chrome-9333/02-two-modes.svg)
*图 2. 两种接法。A 是一个单独的调试 Chrome；B 多了一个本机转发程序，接到日常用的 Chrome。两者都占 9333，同时只能开一个。本文绘制。*

### A. 独立的调试 Chrome（默认）

```bash
open -na "Google Chrome" --args \
  --user-data-dir="$HOME/Library/Application Support/Chrome-Debug" \
  --remote-debugging-port=9333 \
  --no-first-run --no-default-browser-check
```

两个要点：

- **必须用单独的 profile 文件夹。** 新版 Chrome 不允许用启动参数在默认 profile 上开调试端口。
- **`-n` 不能少。** 不加的话，macOS 会把参数交给已经开着的日常 Chrome，参数被直接忽略，端口不会出现。

第一次启动后，在这个窗口里把要用的网站登录一遍，登录状态会一直留在这个 profile 里。如果在里面登录了同一个 Google 账号，密码管理器里同步的密码也都在，重新登录时方便。

我把启动包成了一个脚本 `chrome9333.sh`，它会检查并修复几种常见状态：端口已经是对的 Chrome 就不动；被别的 profile 的 Chrome 占着就关掉重开；调试 profile 开着但没带端口（比如从 Dock 点开的）就重启。判断“对不对”看的是进程命令行里的 `--user-data-dir=`，而不只是端口通不通。

### B. 转发到日常 Chrome（不想重新登录时）

日常 Chrome 可以在 `chrome://inspect/#remote-debugging` 里打开调试开关，端口是 9222。但它有两个不便：

- **每来一个新连接都弹窗，要人点“允许”。** 而 agent 每跑一次脚本就是一个新连接。
- **`/json/list`、`/json/version` 返回 404。** 只能用 `DevToolsActivePort` 文件里的完整地址连，很多工具不支持。

解法是一个本机转发程序 `daily-chrome-proxy.mjs`：它自己跟日常 Chrome 只保持**一条**长连接（所以 Chrome 每次启动只弹一次窗），对外在 9333 模仿出一个普通的调试端口，`/json/*` 和 WebSocket 都有。转发还负责隔离：每个连进来的程序只能用自己 attach 的 session，断开时转发替它 detach。

```bash
scripts/daily9333.sh          # 启动转发，Chrome 弹窗点一次“允许”
scripts/daily9333.sh status
scripts/daily9333.sh stop
```

代价是安全上少了一层：转发去掉了 Chrome 的逐次确认，本机任何程序都能通过 9333 控制日常 Chrome，包括所有已登录的账号。所以不用的时候要 `stop`。

## 5. 告诉 Claude 规矩：写进 CLAUDE.md

光有端口还不够，Claude 得知道什么时候该用、怎么用才不添乱。我把一段浏览器规则放进 `CLAUDE.md`，大意是：

- 公开网页先用普通抓取；要登录、被 Cloudflare 拦、要截图或点按钮时，才用 9333。
- 连不上（`curl -s 127.0.0.1:9333/json/version` 没反应）就让我运行启动脚本，而不是自己乱开浏览器。
- **不要动我的标签页**：不切换、不导航、不关闭不是自己开的标签页。
- **永远先开新标签页**，开完立刻从 `/json/list` 查到它的 `targetId`，之后每一步都按 id 走。
- 只读优先用后台标签页；同站数据优先在自己的标签页里 `fetch(url, {credentials: 'include'})`，不来回跳转。
- 关标签页之前看一眼内容，可能我已经在用它了。
- 开始前和结束后各存一次 `/json/list`，对比确认只多出、只少了自己的标签页。
- 误动了我的标签页，用 `Page.getNavigationHistory` 和 `Page.navigateToHistoryEntry` 跳回去，然后告诉我。

经验是：**要把完整规则放进去，只写一行摘要不够**，agent 只读到摘要时还是会犯。

## 6. 后台标签页的几个小技巧

- `innerText` 在后台标签页里可能是空的，改用 `textContent`。
- 没焦点时有些输入框、搜索框不响应，打开 `Emulation.setFocusEmulationEnabled`。
- 邮件列表这类虚拟列表只渲染可见区域，用 `Emulation.setDeviceMetricsOverride` 把视口高度设到 6000 左右。
- 打字用 `Input.insertText`；回车用 `Input.dispatchKeyEvent` 发一个带 `text: '\r'` 的 `keyDown`，再发一个 `keyUp`。
- 有的网站会改写 `Promise`，`awaitPromise` 拿回来的值是坏的。这时让脚本把结果存进 `window.__x`，再跑一次 eval 读出来。

拿数据有三种办法，按优先级：

| 办法 | 适用 |
|---|---|
| 页内 `fetch(url, {credentials: 'include'})` | 登录靠 cookie 的网站，大多数都是 |
| 读 DOM | 只在页面上显示的东西 |
| 抓网络请求（`Network.enable` + `Network.getResponseBody`） | 登录 token 在 JS 读不到的地方，自己 fetch 返回 401，但页面能正常加载（比如 OpenReview 的 api2） |

## 7. 踩过的坑

**agent 覆盖了我自己的标签页。** 这是最常见、对人影响最大的坑。agent-browser 的 `open` 作用在“当前活动标签页”上，而活动标签页随时会变：我自己在点、另一个 agent 会话在用、连接重置后回到第一个。`t1`、`t2` 这种编号在重连后也会重排。结果就是我正开着的 Gmail 被换成了别的网站。根治办法就是上面的规则：先开新标签页，之后只认 `targetId`。

**端口被错的 Chrome 占着。** 9333 是通的，但 agent 看到的 Chrome 什么都没登录，也找不到窗口：别的工具在 9333 上起了一个全新 profile 的无窗口 Chrome。只检查端口通不通的脚本会以为一切正常。教训：要看进程用的是哪个 profile。

**别去搬 cookie。** 想把日常 Chrome 的 Cookies 数据库直接复制到调试 profile，省得重新登录。不行：不同 profile 的加密钥匙可能不同，复制过去的 cookie 会被悄悄丢掉，不报错；Google 这类网站还可能因此要求重新验证身份。老老实实手动登录一次就好。

**扩展会自己装进来。** 调试 Chrome 登录 Google 账号后，日常 Chrome 里装的扩展过几秒也出现了。要在调试 Chrome 的 `chrome://settings/account` 里关掉扩展同步，而且顺序是先关同步、再删扩展，反过来删除操作可能同步回日常 Chrome。

**Mac 变卡，`replayd` 占满 CPU。** 两个 Chrome 是同一个 App（bundle id 都是 `com.google.Chrome`），如果 Chrome 有屏幕录制权限，两个进程会互相把对方挤掉、无限重连。`tccutil reset ScreenCapture com.google.Chrome` 撤掉权限后恢复正常。

**标签页越开越多。** 调试 Chrome 不会自己关标签页，几天就能积到三四十个、占 20 GB 内存。定期看看 `/json/list`。

还有一些零碎的：`/json/new?<url>` 会把网址里 `&` 后面的部分截掉，带参数的网址要先开 `about:blank` 再 `Page.navigate`；调试 Chrome 重启不会恢复标签页，重启前先 `curl -s 127.0.0.1:9333/json/list > tabs.json` 存一份；Google Scholar 连续请求大约第 5 次就会出验证码，别在上面跑批量脚本。

## 8. 安全上要清楚的几件事

- 端口只监听 `127.0.0.1`，外网连不进来。转发程序还会拒绝带 `Origin` 头的请求（网页发起的）和 Host 不是本机的请求，防 DNS rebinding。
- 但在本机上，任何程序都能通过 9333 控制这个 Chrome，权限和我本人一样，能发邮件、改设置。这是方便换来的代价。
- Claude 拿不到密码管理器里存的密码，CDP 和页面 JS 都读不到。它用的是已经登录好的 cookie。
- 银行这类网站一般不鼓励自动化访问，频繁操作可能触发风控，最好只是偶尔看一下。

## 9. 远程机器上也能用

如果 agent 跑在一台没有图形界面的 Linux 服务器上（比如通过 VS Code Remote-SSH 连过去），可以用 SSH 反向隧道把 Mac 的 9333 借过去：

```
Host myserver
  HostName <地址>
  User <用户名>
  RemoteForward 9333 127.0.0.1:9333
```

之后服务器上 `curl -s 127.0.0.1:9333/json/version` 有回应就是通了。一个坑：VS Code 重连时旧连接还占着远程的 9333，新连接的转发会失败，但 ssh 只给个警告，看起来一切正常。这时在 Mac 上单独开一条只做转发的连接：`ssh -f -N -o ExitOnForwardFailure=yes myserver`。

## 10. 总结

- Claude Code 不需要浏览器插件。Chrome 自带的 CDP 调试端口加几个 Node 脚本，就能让一个只会跑命令的 agent 操作真浏览器。
- 默认用独立 profile 的调试 Chrome；不想重新登录时，用一个只保持一条连接的转发程序接日常 Chrome。
- 真正花心思的不是“能控制”，而是“不添乱”：后台标签页、只认 `targetId`、做完对比标签页列表。
