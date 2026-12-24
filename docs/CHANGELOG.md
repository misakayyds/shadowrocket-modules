# 更新日志

## 星星充电小程序去广告

### 1.0.0（2026-12-24）

- 新增 Surge iOS 原生模块 `modules/StarCharge-AdBlock-Surge.sgmodule`。
- 基于真机抓包（星星充电小程序 8.13.3.2），对 `gateway.sccncdn.com` 开启 MITM，并用 `[Map Local]` 精准匹配自家广告列表接口 `/apph5/[v2/]xcxApiV2/wechat/advertisement/marke/list/query`（兼容域名与 HTTPDNS 直连 IPv4），直接返回结构一致的空列表 JSON，零副作用屏蔽全屏弹窗与推广横幅。

## YouTube 增强

### 2.0.1（2026-11-02）

- “屏蔽Shorts按钮”默认改为 true。
- 真机日志确认：点进视频到开始下载视频流从约 6 秒降到约 1 秒。

### 2.0.0（2026-11-02，测试中）

- 拒绝 `initplayback`（onesie 开播请求），让 App 直接回退到 `v1/player`，修复详情页加载慢。
- 去掉 `log_event` 请求脚本和 `log_event` / `config` 响应处理（只用于维护 Worker 密钥）。
- 拒绝 `player/ad_break`，屏蔽新版中插广告。
- 响应脚本固定在 Maasea 提交 65075cd。

## 百度网盘去广告

### 1.3.0-surge（2026-12-16）

- 新增 Surge iOS 原生模块 `modules/BaiduNetdisk-AdBlock-Surge.sgmodule`（保留原 Shadowrocket 模块不动）。
- 将 17 条 `reject-dict` 规则转换为 Surge 原生 `[Map Local]`（`data-type=text data="{}" status-code=200 header="Content-Type: application/json"`），3 条静态资源拦截使用 `_ reject`，复用现有 `baidunetdisk-feed.js` / `baidunetdisk-kingkong.js` 与全部 31 条广告 SDK 域名屏蔽规则。

### 1.3.0（2026-11-02）

- 新增 `baidunetdisk-feed.js`：首页信息流 `feed/cardinfos` 只保留“最近”和产品功能卡片。
- 屏蔽 `membership/advertise` 会员广告接口。

### 1.2.0（2026-11-01）

- 根据真机日志，屏蔽聚合广告平台域名：穿山甲、快手联盟，以及瑞狮、倍孜、章鱼移动、旺脉、Menta 等十余家国内 ADX。
- 广点通扩大为 `e.qq.com`，补充 `afdconf.baidu.com`、`als.baidu.com` 和 `buy/ad/get`。

### 1.1.0（2026-11-01）

- 按 Kelee 2026-10 的接口集重写：`getsyscfg`、`getconfig`、`plugin/get`、`activityentry`、`pcs/adv` 等改用 `reject-dict`。
- 屏蔽百度 MobAds、腾讯广点通 SDK 域名；金刚区改用响应脚本过滤。

## 哔哩哔哩增强

### V13（2026-12-23）

- **修复退出 B 站再进入后 MITM 失效问题**：
  - `[Rule]` 补齐上游 `ca156dc` 遗漏的 `DOMAIN,dns.google,REJECT,pre-matching,extended-matching`，新增 `DOMAIN,httpdns.bilivideo.com,REJECT,pre-matching,extended-matching` 及 B 站 16 个硬编码 HTTPDNS `/32` IP 阻断，防止首次运行后将真实 IP 写入本地缓存绕过 Fake-IP。
  - `[General]` 新增 `block-quic = all`（覆盖小火箭默认不拦直连流量的 `all-proxy`），防止 Cronet 持久化缓存二次启动直走 UDP/443 QUIC 绕过 MITM。
  - `[Body Rewrite]` 放宽 `/resolve?host=` 正则以兼容 `host=` 非首参场景，并同步上游 `28c47d9` 对 `ogv/page/v2/(bangumi|cinema)` 与 `TIP_V2` 的过滤。
- **降低冷启动 NE 内存压力与并发抖动**：
  - `bilibili.splash`、`bilibili.peak`、`bilibili.playpause`、`bilibili.vp.capture` 四个纯 JS 轻量脚本显式指定 `engine=jsc`（规避小火箭 `engine=auto` 默认拉起 WebView）。
  - 移除请求阶段易触发 `$httpClient` gRPC 失败的 `bilibili.protobuf.request`（`View/View` 与 `Reply/MainList` 统一由 `bilibili.protobuf.response` 净化），并停用 9.17+ 每次切弹幕分片空跑 WebView 的 `bilibili.airborne.dm`。
- **锁定上游 `kokoryh/Sparkle` 提交防止漂移断链**：
  - `bilibili.protobuf.response.js` 锁定至 `28c47d9`（保留 `fixResponseHeaders` trailers 兜底，兼容 Shadowrocket `< 2.2.94` 与 `>= 2.2.94`，不受上游 `6d8f4eb` 移除兜底影响）。
  - `bilibili.json.js` 与 `webpage.bilibili.js` 锁定至 `5fa1f4c`（同步最新 iPad 布局与网页净化优化）。

### V12（2026-12-07）

- 同步上游 `kokoryh/Sparkle` 至 `bc123ed`：
  - 空降助手默认后端由已停服的 `bsbsb.top` 切换至 `bsb.prts.cc`，支持通过 `bsbHost` 参数自定义空降服务器（兼容纯域名或带协议/路径的自定义地址），`[Rule]` 同步更新为 `DOMAIN,bsb.prts.cc,DIRECT`。
  - 空降请求补充 `accept-encoding: gzip, deflate, br`，避免服务端返回 `zstd` 字节流导致 `JSON.parse` 失败（Sparkle #13）；同时在 `cid` 为空或 `0` 时省略 `cid` 查询参数，规避 `bsb.prts.cc` 对空 `cid=` 返回 HTTP 400。
  - 合入上游分段合并死循环修复（`d513a2e`）、`videoDuration` 校验（`87f35d6`）、`chronosMd5Map` 更新（`c51dc2a`）、HTTPDNS 回落普通 DNS 规则（`ca156dc`）及 `webpage` 正则收紧（`946f86c`）。
  - 同步上游破坏性参数变更：`bilibili.protobuf.response` 与空降脚本的 `sponsorBlock` 统一改为 `bsb`；`optimizeCdn` 默认保持关闭。
  - 空降脚本 URL 追加 `?v=12` 强制小火箭刷新远程脚本缓存；保留全部 V9–V11 的 Shadowrocket 适配补丁。

### V11（2026-11-01）

- 正式版：移除调试通知，日志等级恢复为上游默认值 4（ERROR）。
- 空降脚本改名为 `bilibili-airborne-sr.js`（换网址，强制小火箭重新下载脚本）。
- 补充 README、GPL-3.0 许可。

### V10.3

- int64 编码容忍带小数的字符串（先截掉小数部分），修复「Failed to parse String to BigInt」。

### V10.2

- 修复空降章节写回时报错：视频时长是小数，章节时间统一取整。
- 恢复暂停广告屏蔽：`PlayPause` / `TFInfo` / `ViewEndPage` 在响应阶段替换为空 gRPC 消息，覆盖 grpc 和 app 两个主机。

### V10 / V10.1

- 新增请求阶段的 aid/cid 记录脚本；响应阶段读取后查询 SponsorBlock。
- 调试版：每个步骤弹出系统通知，用于在没有脚本日志的小火箭上定位问题。
- `bsbsb.top` 从 MITM 中移除。

### V9 及更早

见 `docs/history/`。
