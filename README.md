# halcyon-online-plugin

[中文](#中文) · [English](#english)

---

## 中文

[Halcyon](https://github.com/Kifranei/Halcyon) 的**账号型在线音源插件**集合。
插件是独立的 `.js` 文件，由用户在应用内自行导入，运行于 QuickJS 沙箱，与主程序完全分离——应用不内置、不分发任何平台解析逻辑。

### 使用方法

1. 应用内：**设置 → 音乐库与扫描 → 音源插件管理 → 导入**（本地文件或链接）。
2. 导入后插件按声明的登录方式出现在账号面板：Cookie / 扫码 / 免登录。
3. 登录（或免登录）后，插件出现在首页「音乐库来源」菜单中，可像网易云账号一样浏览歌单、搜索、播放、查看歌词与评论。

### 插件一览

| 文件 | 平台 | 登录 | 能力 |
| --- | --- | --- | --- |
| `plugin-template.js` | — | — | 契约模板，写新插件从这里开始 |
| `kuwo.js` | 酷我音乐 | 免登录 | 搜索 / 播放(128k) / 歌词 / 推荐歌单 / 最近播放 |
| `kugou.js` | 酷狗音乐 | 免登录 | 搜索 / 播放(≤320k·依权限) / 歌词 / 排行榜歌单 / 最近播放 |
| `qq.js` | QQ音乐 | 免登录 | 搜索 / 播放(m4a) / 歌词 / 榜单歌单 / MV / 最近播放 |
| `migu.js` | 咪咕音乐 | 免登录 | 搜索 / 播放(302·音质阶梯) / 歌词 / 歌单 / 最近播放 |
| `qishui.js` | 汽水音乐 | 扫码·Cookie·免登录 | 播放(m4a) / 歌词 / 评论 / 榜单·相关推荐 / 推荐歌单；搜索与我的歌单需登录 |

### 契约速览（API v1）

`module.exports` 导出插件对象，宿主按需调用 `plugin.<method>(ctx, ...args)`：

- 清单：`platform`、`id`、`version`、`apiVersion: 1`、`account.methods`（`"cookie"`/`"qrcode"`/`"none"`）、`capabilities`
- `ctx`：`{ auth, userId, nickname, quality, pluginId }`；`auth` 是 `login()`/`checkQrCode()` 返回并经宿主加密保存的凭据
- 方法：`login` `getQrCode` `checkQrCode` `getCollections` `search` `getMediaSource` `getLyric` `getRecentPlays` `setFavorite` `getDailySongs` `getDailyPlaylists` `getRadio` `getComments` `getCommentFloor` `likeComment` `postComment` `getMvUrl` `getMvCover` `getSongDetail`
- `item`（musicItem）按 `id` 持久化并原样回传——把解析需要的字段（hash、rid、albumId…）都塞进去

沙箱提供：`axios`/`request`（`data` 自动 JSON 解析；`followRedirects:false` 可读 3xx `Location`）、`CryptoJS`、`Buffer`、`btoa`/`atob`、`TextEncoder`/`TextDecoder`、`URL`/`URLSearchParams`/`FormData`、`fetch`、`XMLHttpRequest`、`qs`、`he`、`cheerio`、`dayjs`、`bigInt`、`localStorage`（按插件 id 持久化）、`AsyncStorage`、定时器、`require`。
多值 `Set-Cookie` 会扁平化为 `a=1; b=2` 形式的 `set-cookie` 响应头，供扫码登录轮询使用。

完整契约注释见 `plugin-template.js`；宿主侧定义见 Halcyon 仓库
`app/src/main/java/com/ella/music/data/sourceplugin/SourcePluginModels.kt`。

### 本地联调

```bash
node test-harness.js <kuwo|kugou|qq|migu|qishui> [关键词]   # 全方法真实网络联调
node test-mv.js qq <mvId>                                  # MV 解析单测
```

### 免责声明

示例插件调用各平台未公开的网页接口，仅用于演示插件契约与联调。第三方平台接口可能随时失效、限流或受其服务条款约束；插件脚本由使用者自备并自行承担合规责任，与应用作者无关。

---

## English

User-supplied **account-backed online music-source plugins** for
[Halcyon](https://github.com/Kifranei/Halcyon). Each plugin is a standalone `.js`
file imported inside the app and executed in a QuickJS sandbox — the app ships no
platform-specific resolution logic at all.

### Usage

1. In-app: **Settings → Library & Scanning → Source plugins → Import** (local file or URL).
2. Plugins appear on the account panel per their declared login methods: cookie / QR-code / anonymous.
3. Once signed in (or anonymous), a plugin shows up in the library-source menu and behaves like the NetEase Cloud integration: playlists, search, playback, lyrics, comments.

### Plugins

See the table above (Chinese section). `plugin-template.js` is the documented
contract template; `kuwo.js`, `kugou.js`, `qq.js`, `migu.js` run anonymously;
`qishui.js` supports QR-code, cookie and anonymous modes.

### Contract (API v1)

`module.exports` exposes the plugin object; the host calls
`plugin.<method>(ctx, ...args)` on demand. `ctx` carries the persisted credential
(`auth`), normalized `quality` and `pluginId`. Items are persisted by `id` and
handed back verbatim — stash every resolver field you need. See
`plugin-template.js` for the fully commented contract and
`SourcePluginModels.kt` in the Halcyon repo for the authoritative definition.

Sandbox extras used by these plugins: `followRedirects: false` on HTTP requests
(read 3xx `Location` yourself — used by Migu), and repeated `Set-Cookie` headers
flattened into `a=1; b=2` (used by Soda Music QR login).

### Disclaimer

These sample plugins call undocumented web endpoints for contract demonstration
and debugging only. Third-party endpoints may break, throttle, or be governed by
their own terms of service; plugin scripts are supplied by users at their own
compliance risk and are unrelated to the app author.
