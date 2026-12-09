---
title: "开发日记 | 用cloudflare worker实现C2C价格监控与低价提醒"
published: 2026-12-09
description: "记录利用 Cloudflare Worker 监控欧易与币安 C2C 支付宝买 U 报价的开发过程：包括公开接口调用、按价位统计最低起买金额、买家资格条件过滤、对比实时离岸人民币（USD/CNH）汇率，以及结合 WxPusher、Cloudflare 邮件发送服务与 KV 去重实现低价提醒。"
tags: ["网络", "指南"]
category: "开发日记"
slug: cloudflare-worker-c2c-monitor
---

## 前言

最近经常需要看欧易（OKX）和币安（Binance）C2C 区买 USDT 的价格，每次手动打开网页、筛选支付宝支付、再挨个看商家的最低起买金额挺麻烦的。而且 C2C 价格有时会短暂低于国际汇率，靠手动刷新很难及时碰上。

因为手里没有一直开机的服务器，于是想到用 **Cloudflare Worker** 来实现：通过 Cron 定时触发器定期查询报价，日常价格用 **WxPusher** 推送到微信；当检测到最低价比实时离岸汇率低超过 `0.5%` 时，再通过 **Cloudflare 邮件发送服务**发邮件提醒。

原本以为只是调两个接口发消息的小脚本，实际写下来在**按价位统计起买金额、买家资格条件过滤、Cloudflare 出口 IP 限制、实时汇率接口选择以及 Worker 无状态去重**上遇到了不少问题，这里记录一下整个实现过程（完整单文件代码在文章末尾）。

![](./1.png)

## 接口分析：无需登录即可查询

一开始我先在浏览器开发者工具里抓包了欧易的 C2C 页面，把请求头里的 `Authorization`、`Cookie`、`Devid` 和 `X-Client-Signature` 全复制了下来，准备在脚本里带上这些请求头来模拟登录状态。

实际测试后发现并不需要——欧易的 C2C 委托单接口 `/v3/c2c/tradingOrders/books` 本身就是**免登录的公开接口**，只带常规的 `User-Agent` 和查询参数就能直接返回前 190 条左右的广告数据：

```js
const params = new URLSearchParams({
  t: Date.now().toString(),
  quoteCurrency: "CNY",
  baseCurrency: "USDT",
  side: "sell",          // 用户“买”U，对应查询商家的卖单(sell)
  paymentMethod: "aliPay",
  userType: "all",
  showTrade: "false",
  showFollow: "false",
  showAlreadyTraded: "false",
  isAbleFilter: "false",
  receivingAds: "false",
  urlId: "0",
});
```

这里需要注意一点：**接口里的 `side` 参数表示的是商家挂单的方向**。我们要“买” USDT，查的是商家的卖单，所以参数要传 `side=sell`；反过来如果要卖 U，才传 `side=buy`。既然不登录就能拿到数据，也就不用在脚本里放账号的 Token 和 Cookie 了，省去了凭证过期的麻烦，也不会有账号凭证泄露的风险。

## 筛选逻辑：按价位分组找最低起买量

拿到数据之后，第一版脚本我直接取了按价格排序的第 1 单和第 2 单，结果推过来的两条全都是 `5000 CNY` 起买的大额订单，参考意义不大。

看了一下完整的返回列表，原因是**同一个单价下面往往有十几家商户，不同商户设置的单笔最低买入金额差别很大**。比如最低价 `6.65` 可能全都要 `5000` 起买，但次低价 `6.66` 的二十多单里，既有要求 `30000` 起买的，也有 `500` 甚至 `200` 就能买的小额单。

所以更合理的统计方式不是取前两单，而是**按价位分组**：

1. 把所有支持支付宝的广告按单价 `price` 分组，取出**最低价**和**次低价**两个价位；
2. 在每个价位的所有商家里面逐个比较，找出**单笔最低买入金额（`quoteMinAmountPerOrder`）最小**的那一单；
3. 如果同一个价位有多个商家的最低买入金额相同，就选其中**单笔最高购入限额（`quoteMaxAmountPerOrder`）更大**的商家，可买金额范围更宽，同时在通知里把这个商家的最高购入金额也标出来。

![](./2.png)

分组与筛选代码如下：

```js
function priceLevels(ads, count = 2) {
  const groups = new Map();
  for (const a of ads) {
    if (!groups.has(a.price)) groups.set(a.price, []);
    groups.get(a.price).push(a);
  }
  const prices = [...groups.keys()].sort((x, y) => x - y).slice(0, count);
  return prices.map((price) => {
    const list = groups.get(price);
    const best = list.reduce((m, a) =>
      a.min !== m.min ? (a.min < m.min ? a : m) : (a.max > m.max ? a : m)
    );
    return { price, min: best.min, max: best.max, merchant: best.merchant, adCount: list.length };
  });
}
```

微信通知接的是 **WxPusher 的极简推送（SPT）**。相比标准模式要先创建应用、维护 `appToken` 和用户 `UID`，极简模式只需要一个 `SPT_` 开头的参数，往 `/api/send/message/simple-push` 发一个 POST 请求就能发送多行文本，还可以传入 `summary` 字段在手机通知栏直接显示价格摘要。

## 问题一：搜得到商家，但点进去没有委托单

脚本跑通之后，微信正常收到了推送。但当我用自己的欧易账号去搜索推送里的低价商家时，发现了一个问题：**商家能搜到，点进他的主页下面却没有任何委托单**。

一开始以为是单子刚卖完下架了，连着试了几个商家都是这样才发觉不对。把接口返回的单条广告 JSON 打印出来核对字段后，找到了原因：

```json
{
  "price": "6.64",
  "nickName": "某商行",
  "minKycLevel": 1,
  "minCompletedOrderQuantity": 20,
  "minCompletionRate": "0.65",
  "maxUserCreatedDate": 1788968357000
}
```

原来**大部分低价商家都给委托单设置了买家资格条件**：

- 脚本是**未登录**请求的，接口会返回**全部广告**；
- 而在客户端登录账号后，平台会自动按你的账号情况过滤不符合条件的委托单。比如上面这一单，`maxUserCreatedDate` 要求买家注册时间必须早于指定日期（很多商家要求注册满 60～90 天以上），同时还要求完成订单数 `≥ 20`、完成率 `≥ 65%`。只要有一项不满足，你在该商家页面下就看不到这张单子。

解决办法是在配置区填上自己账号的注册日期、完成订单数、完成率和 KYC 等级，拿到广告列表后先用 `okxEligible()` 把不符合条件的广告剔除掉：

```js
function okxEligible(a) {
  if (MY_REGISTER_DATE && a.maxUserCreatedDate > 0) {
    const reg = Date.parse(`${MY_REGISTER_DATE}T00:00:00+08:00`);
    if (reg > a.maxUserCreatedDate) return false; // 要求注册早于某日
  }
  if (MY_COMPLETED_ORDERS != null) {
    if (MY_COMPLETED_ORDERS < (a.minCompletedOrderQuantity || 0)) return false;
    if (a.maxCompletedOrderQuantity > 0 && MY_COMPLETED_ORDERS > a.maxCompletedOrderQuantity) return false;
  }
  if (MY_COMPLETION_RATE != null && MY_COMPLETED_ORDERS !== 0 &&
      MY_COMPLETION_RATE < parseFloat(a.minCompletionRate || 0)) return false;
  if (MY_KYC_LEVEL != null && MY_KYC_LEVEL < (a.minKycLevel || 0)) return false;
  return true;
}
```

实测 190 条支付宝广告按较新的注册日期过滤完后只剩 50 多条，之后推送出来的商家在自己账号里就都能正常看到并下单了。

## 接入币安：查询买家限制与 Cloudflare IP 403

欧易调通后，我又加上了币安 P2P 的查询逻辑，把两个平台的结果合并成一条消息发送。币安的公开搜索接口是 `POST https://p2p.binance.com/bapi/c2c/v2/friendly/c2c/adv/search`，每页返回 20 条。需要注意币安返回的 `maxSingleTransAmount` 往往是商家填的固定上限（比如 150 万），受当前剩余库存限制的实际最高可买金额要取 `dynamicMaxSingleTransAmount` 字段。

接入币安时主要遇到了两个问题：

### 1. 列表接口不返回买家限制字段

查看币安 `adv/search` 列表接口返回的数据时，里面的 `buyerRegDaysLimit`、`userAllTradeCountMin`、`buyerBtcPositionLimit` 等限制字段全都是 `null`。

后来用列表里的广告编号 `advNo` 测试了几个接口路径，找到了免登录的广告详情接口：

```
GET https://p2p.binance.com/bapi/c2c/v2/public/c2c/adv/selected-adv/{advNo}
```

这个详情接口会返回完整的买家限制条件，包括 `buyerRegDaysLimit`（注册满 N 天）、`userAllTradeCountMin`（最低总成单数）、`userSellTradeCountMin`（最低卖单数）、`buyerBtcPositionLimit`（最低 BTC 持仓）以及达到指定单数后才检查的 `userTradeCompleteRateMin`（完成率）。实测查了前 120 条币安支付宝广告，其中有 **96 条都要求账号注册满 90 天**。

由于 **Cloudflare Worker 免费版单次执行最多只能发起 50 个子请求（Subrequests）**，不能一次性去查上百条广告的详情，否则会超出请求次数限制报错。因此代码里按价位从低到高逐档查询详情，配合 30 分钟缓存和 `BINANCE_DETAIL_LIMIT = 40` 的请求次数上限，只要凑够 2 个符合条件的价位就停止继续请求。

### 2. Worker 定时机制与币安 403 拦截

部署测试时还遇到了两个运行环境上的限制：

一是 Worker 是按次触发、执行完即结束的 Serverless 环境，有单次运行时长限制，**不能像本地脚本那样在代码里写 `while (true)` 循环常驻运行**，定时执行只能在后台配置 Cron 触发器（如 `*/5 * * * *`）。

二是在 Cloudflare 上手动访问 `/run` 测试时，欧易可以正常拿到数据，但**币安返回了 `HTTP 403`**：

```json
{
  "results": [
    { "name": "欧易", "short": "OKX", "levels": [...] },
    { "name": "币安", "short": "BN", "error": "HTTP 403" }
  ]
}
```

原因是币安拦截了来自 Cloudflare 机房 IP 的请求。所以代码里保留了币安的完整逻辑并设置了 `ENABLE_OKX` 和 `ENABLE_BINANCE` 两个开关：在 Cloudflare Worker 上运行时将 `ENABLE_BINANCE` 设为 `false` 只查欧易；如果需要同时监控欧易和币安，把这套代码放到本地 Node.js 或普通服务器上运行即可。

![](./3.png)

## 汇率对比与低价邮件提醒：只使用实时离岸 CNH

每 5 分钟一次的微信推送主要用于查看日常价格，另外我还加了一个低价提醒功能：**当买 U 最低价比国际汇率低超过 `0.5%` 时，发邮件提醒**。因为 USDT 与美元基本保持 1:1，直接拿 C2C 最低买价和美元兑人民币汇率对比即可。

在选择汇率接口时也遇到了一点问题：最开始接的是 `frankfurter`（欧洲央行汇率）和 `open.er-api`，测试后发现这两个接口提供的都是**每天只更新一次的在岸 CNY 参考汇率**。一方面白天的实时汇率变化反映不出来，另一方面**在岸人民币（CNY）和离岸人民币（CNH）本身就经常相差 `0.2%` 左右**，用日更的在岸汇率去判断 `0.5%` 的差价很容易产生偏差。

因此最后去掉了所有在岸 CNY 和日更备用汇率的代码，只取 Yahoo Finance 的**实时离岸人民币汇率（`CNH=X`）**：

```js
async function fetchCnhRate() {
  if (fxCache && Date.now() - fxCache.ts < 60000) return fxCache.rate; // 缓存 60 秒，避免请求过频返回 429
  const r = await fetch("https://query1.finance.yahoo.com/v8/finance/chart/CNH=X?interval=1m&range=1d", {
    headers: { "User-Agent": UA },
    signal: AbortSignal.timeout(10000),
  });
  if (!r.ok) throw new Error(`Yahoo CNH HTTP ${r.status}`);
  const m = (await r.json()).chart.result[0].meta;
  // 行情超过 15 分钟没更新(如周末休市)就视为不可用，不使用过期汇率判断
  if (Date.now() / 1000 - m.regularMarketTime > 900) throw new Error("CNH 行情过期");
  const rate = parseFloat(m.regularMarketPrice);
  if (!(rate > 0)) throw new Error("CNH 汇率无效");
  fxCache = { rate, ts: Date.now() };
  return rate;
}
```

这里没有设置日更备用接口：如果遇到周末休市（行情超过 15 分钟未更新）或接口限流，当次执行只推送微信消息，不做低价判断和邮件发送，避免用不准确的汇率误发提醒。

## 问题二：Worker 无状态导致重复发信与接入原生邮件服务

第一版邮件提醒本来设了 30 分钟的冷却间隔，但部署后发现并没有起作用——只要价格低于阈值，还是会每 5 分钟发一封内容相同的邮件。

原因和之前写 Telegram Bot 时遇到的一样：**Cloudflare Worker 是无状态的**。把上次发信时间或上次价格存在代码的全局 `Map` 变量里，只要 Worker 空闲几分钟实例被回收，内存里的记录就会清空，下次 Cron 触发新实例时又会当成第一次触发重新发信。

针对这个问题，最后对去重逻辑和发信方式做了两项修改：

1. **使用 KV 记录上次发信价格去重**：把固定时间冷却关掉（否则刚发完 `6.64` 的提醒，下一轮降到 `6.61` 时反而会被冷却时间拦住），改为通过 **Cloudflare KV（绑定变量名为 `STATE`）** 记录该平台上一次发邮件时的最低价 `lastmail:OKX`。发邮件前先读取 KV，**如果上一次已经发过邮件且价格与当前最低价相同，就暂停发送**；只有价格发生变化且仍低于实时 CNH `0.5%` 以上时才发信并更新记录。
2. **改用 Cloudflare 原生邮件发送服务（`send_email` 绑定）**：去掉了外部邮箱服务的 HTTP 接口调用，直接通过 Worker 的 `send_email` 绑定（`env.EMAIL.send(...)`）发信。为了保持单文件直接粘贴可用、不安装 `mimetext` 等外部依赖，代码里优先调用新版 Email Service 的结构化发信接口，如果当前绑定要求传入 `EmailMessage` 对象，则自动回退为纯 JS 拼接的 RFC 5322 Base64 MIME 格式发送：

```js
async function sendMail(env, subject, text) {
  const mailer = env?.[MAIL_BINDING];
  if (!mailer || typeof mailer.send !== "function") {
    throw new Error(`未绑定 Cloudflare 邮件服务 env.${MAIL_BINDING}`);
  }
  const recipients = Array.isArray(MAIL_TO) ? MAIL_TO : [MAIL_TO];
  const html = `<div style="font-family:sans-serif;white-space:pre-wrap">${text
    .replace(/&/g, "&amp;").replace(/</g, "&lt;")}</div>`;

  try {
    const res = await mailer.send({
      from: MAIL_FROM_NAME ? { email: MAIL_FROM, name: MAIL_FROM_NAME } : MAIL_FROM,
      to: recipients,
      subject,
      text,
      html,
    });
    return { mode: "structured", to: recipients, result: res ?? "ok" };
  } catch (e) {
    const msg = String(e?.message || e);
    if (!/EmailMessage|instance|parameter 1|raw/i.test(msg)) throw e;
    const { EmailMessage } = await import("cloudflare:email");
    for (const to of recipients) {
      const raw = buildRawMime(MAIL_FROM, MAIL_FROM_NAME, to, subject, text);
      await mailer.send(new EmailMessage(MAIL_FROM, to, raw));
    }
    return { mode: "mime", to: recipients };
  }
}
```

## 部署配置与小结

![](./4.png)

最后整个脚本整理成了一个无外部依赖的单文件 `worker.js`，直接粘贴到 Cloudflare 控制台即可，后台需要配置四处：

1. **验证收件邮箱**：在 Cloudflare 域名下的 `电子邮件 → 电子邮件路由 → 目标地址`（或 Email Service）中添加自己的收件邮箱并完成邮件验证（免费计划只能发给已验证的目标地址）。
2. **绑定邮件服务**：在 `Worker → 设置 → 绑定 → 添加 → 发送电子邮件`，变量名填 **`EMAIL`**。
3. **绑定 KV 命名空间**：创建一个 KV 命名空间，在 Worker 绑定中添加，变量名填 **`STATE`**，用于持久化保存上次发送提醒时的价格。
4. **添加 Cron 触发器**：在 `Worker → 设置 → 触发器 → Cron 触发器` 中添加 `*/5 * * * *`（每 5 分钟执行一次）。部署后可以先访问 `/test-mail` 和 `/run` 测试发信和抓取是否正常。

写这类价格监控脚本时，如果直接取未登录列表的第一条报价，不按自己账号的注册时间和成单数过滤，再加上使用非实时的日更汇率以及没处理好 Worker 无状态导致的重复发信，收到的提醒基本没法直接用。把这几个细节处理好之后，用 Cloudflare Worker 来做定时监控还是挺省心的。

## 完整代码（worker.js）

```javascript
// P2P 监控 - Cloudflare Worker 单文件版 (欧易 OKX + 币安 Binance，合并推送到 WxPusher)
// 每个平台取最低价位、次低价位，各自在该价位所有广告中找最低买入量的商家 (并显示其最高购入量)。
//
// 直接粘贴到 Cloudflare 控制台 Worker 编辑器即可。
// 定时: Worker -> 设置 -> 触发器 -> Cron 触发器 -> 添加 "*/5 * * * *"
// 邮件绑定: Worker -> 设置 -> 绑定 -> 添加 "发送电子邮件 (Send Email)"，变量名填 EMAIL
// 状态绑定(推荐): Worker -> 设置 -> 绑定 -> 添加 "KV 命名空间"，变量名填 STATE (用于跨实例记住上次提醒价格)
// 手动测试: 访问 https://<你的worker>.workers.dev/run 或 /test-mail

// ======================= 配置区 =======================
const WXPUSHER_SPT = "";         // WxPusher 极简推送 SPT_xxxx (留空则只打日志)
const RUN_KEY      = "";         // 可选，填了之后手动触发需 /run?key=xxx

const FIAT   = "CNY";
const CRYPTO = "USDT";

const ENABLE_OKX     = true;
const ENABLE_BINANCE = false;    // Cloudflare 机房 IP 访问币安会 403，Worker 上建议关闭

const OKX_PAY     = "aliPay";    // 欧易支付方式: aliPay / wxPay / bank
const BINANCE_PAY = "ALIPAY";    // 币安支付方式: ALIPAY / WECHAT / BANK
const BINANCE_MAX_PAGES = 5;     // 币安每页 20 条，最多翻几页
const BINANCE_DETAIL_LIMIT = 40; // Worker 免费版每次执行最多 50 个子请求，别调太大

// 币安账号条件 (通过广告详情接口拿到买家门槛后过滤；全部为 null 时不查详情、不过滤)
const BN_REGISTER_DATE    = null;  // 币安注册日期，如 "2026-11-01"
const BN_COMPLETED_ORDERS = null;  // 币安 P2P 完成订单数，如 0
const BN_BUY_ORDERS       = null;  // 买单数 (null 不检查)
const BN_SELL_ORDERS      = null;  // 卖单数 (null 不检查；只买不卖的填 0)
const BN_COMPLETION_RATE  = null;  // 完成率 %，如 100
const BN_BTC_HOLDING      = null;  // 持有 BTC 数量，如 0

// 欧易账号条件 (不满足广告门槛的会被剔除；填 null 表示不按该项过滤)
const MY_REGISTER_DATE    = "2026-11-01"; // 自己的账号注册日期
const MY_COMPLETED_ORDERS = null;         // P2P 完成订单数，如 0
const MY_COMPLETION_RATE  = null;         // 完成率，如 1.0 表示 100%
const MY_KYC_LEVEL        = 2;            // KYC 等级
// =====================================================

// ---- 低价邮件提醒 (Cloudflare 邮件发送服务) ----
// 任一平台的最低价，比实时 CNH(离岸) 低超过阈值时，发邮件提醒
const ALERT_THRESHOLD    = 0.005;               // 0.5%
const ALERT_COOLDOWN_MIN = 0;                   // 时间冷却(分钟)，0=关闭；按“价格是否和上次邮件相同”去重
const MAIL_BINDING   = "EMAIL";                 // Worker 里“发送电子邮件”绑定的变量名 (env.EMAIL)
const MAIL_FROM      = "alert@example.com";     // 发件人 (必须属于已在 Cloudflare 启用邮件服务的域名)
const MAIL_FROM_NAME = "P2P监控";               // 发件人显示名称
const MAIL_TO        = ["your_email@qq.com"];   // 收件人 (免费计划需先在 Cloudflare 验证该目标邮箱)

const UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:162.0) Gecko/20100101 Firefox/162.0";

// ---------------- 欧易 ----------------
function okxEligible(a) {
  if (MY_REGISTER_DATE && a.maxUserCreatedDate > 0) {
    const reg = Date.parse(`${MY_REGISTER_DATE}T00:00:00+08:00`);
    if (reg > a.maxUserCreatedDate) return false;
  }
  if (MY_COMPLETED_ORDERS != null) {
    if (MY_COMPLETED_ORDERS < (a.minCompletedOrderQuantity || 0)) return false;
    if (a.maxCompletedOrderQuantity > 0 && MY_COMPLETED_ORDERS > a.maxCompletedOrderQuantity) return false;
  }
  if (MY_COMPLETION_RATE != null && MY_COMPLETED_ORDERS !== 0 &&
      MY_COMPLETION_RATE < parseFloat(a.minCompletionRate || 0)) return false;
  if (MY_KYC_LEVEL != null && MY_KYC_LEVEL < (a.minKycLevel || 0)) return false;
  return true;
}

async function fetchOkx() {
  const params = new URLSearchParams({
    t: Date.now().toString(),
    quoteCurrency: FIAT,
    baseCurrency: CRYPTO,
    side: "sell",
    paymentMethod: OKX_PAY,
    userType: "all",
    showTrade: "false",
    showFollow: "false",
    showAlreadyTraded: "false",
    isAbleFilter: "false",
    receivingAds: "false",
    urlId: "0",
  });
  const resp = await fetch(`https://www.okx.com/v3/c2c/tradingOrders/books?${params}`, {
    headers: {
      Accept: "application/json",
      "Accept-Language": "zh-CN,zh;q=0.9",
      "User-Agent": UA,
      Referer: "https://www.okx.com/zh-hans/p2p-markets/cny/buy-usdt",
      "X-Locale": "zh_CN",
      Platform: "web",
    },
    signal: AbortSignal.timeout(15000),
  });
  if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
  const body = await resp.json();
  if (body.code !== 0) throw new Error(`code ${body.code}: ${body.msg}`);
  return (body.data?.sell || [])
    .filter((a) => (a.paymentMethods || []).includes(OKX_PAY) && okxEligible(a))
    .map((a) => ({
      price: parseFloat(a.price),
      min: parseFloat(a.quoteMinAmountPerOrder),
      max: parseFloat(a.quoteMaxAmountPerOrder),
      merchant: a.nickName,
    }));
}

// ---------------- 币安 ----------------
const BN_HEADERS = {
  "Content-Type": "application/json",
  "User-Agent": UA,
  clienttype: "web",
  lang: "zh-CN",
};
const bnDetailCache = new Map();          // advNo -> { adv, ts }
const BN_DETAIL_TTL = 30 * 60 * 1000;     // 缓存 30 分钟

function bnFilterEnabled() {
  return [BN_REGISTER_DATE, BN_COMPLETED_ORDERS, BN_BUY_ORDERS, BN_SELL_ORDERS,
          BN_COMPLETION_RATE, BN_BTC_HOLDING].some((v) => v != null);
}

async function fetchBinancePage(page) {
  const resp = await fetch("https://p2p.binance.com/bapi/c2c/v2/friendly/c2c/adv/search", {
    method: "POST",
    headers: BN_HEADERS,
    body: JSON.stringify({
      fiat: FIAT,
      asset: CRYPTO,
      tradeType: "BUY",
      page,
      rows: 20,
      payTypes: [BINANCE_PAY],
      publisherType: null,
      merchantCheck: false,
      countries: [],
      proMerchantAds: false,
      shieldMerchantAds: false,
    }),
    signal: AbortSignal.timeout(15000),
  });
  if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
  const body = await resp.json();
  if (body.code !== "000000") throw new Error(`code ${body.code}: ${body.message}`);
  const raw = body.data || [];
  const ads = raw
    .filter((d) => d.adv.isTradable !== false &&
                   (d.adv.tradeMethods || []).some((m) => m.identifier === BINANCE_PAY))
    .map((d) => ({
      advNo: d.adv.advNo,
      price: parseFloat(d.adv.price),
      min: parseFloat(d.adv.minSingleTransAmount),
      max: parseFloat(d.adv.dynamicMaxSingleTransAmount || d.adv.maxSingleTransAmount),
      merchant: d.advertiser?.nickName,
    }));
  return { ads, last: raw.length < 20 };
}

function bnCached(advNo) {
  const c = bnDetailCache.get(advNo);
  return c && Date.now() - c.ts < BN_DETAIL_TTL ? c.adv : null;
}

async function bnDetail(advNo) {
  const cached = bnCached(advNo);
  if (cached) return cached;
  const resp = await fetch(
    `https://p2p.binance.com/bapi/c2c/v2/public/c2c/adv/selected-adv/${advNo}`,
    { headers: BN_HEADERS, signal: AbortSignal.timeout(15000) }
  );
  if (!resp.ok) throw new Error(`详情 HTTP ${resp.status}`);
  const body = await resp.json();
  const adv = body.data?.adv;
  if (!adv) throw new Error(`详情 code ${body.code}`);
  bnDetailCache.set(advNo, { adv, ts: Date.now() });
  return adv;
}

const lim = (v) => (v == null ? null : parseFloat(v) > 0 ? parseFloat(v) : null);

function bnEligible(a) {
  const regDays = lim(a.buyerRegDaysLimit);
  if (BN_REGISTER_DATE && regDays) {
    const days = (Date.now() - Date.parse(`${BN_REGISTER_DATE}T00:00:00+08:00`)) / 86400000;
    if (days < regDays) return false;
  }
  const btc = lim(a.buyerBtcPositionLimit);
  if (BN_BTC_HOLDING != null && btc && BN_BTC_HOLDING < btc) return false;

  const inRange = (mine, min, max) => {
    if (mine == null) return true;
    const mn = lim(min), mx = lim(max);
    return !(mn && mine < mn) && !(mx && mine > mx);
  };
  if (!inRange(BN_COMPLETED_ORDERS, a.userAllTradeCountMin, a.userAllTradeCountMax)) return false;
  if (!inRange(BN_BUY_ORDERS, a.userBuyTradeCountMin, a.userBuyTradeCountMax)) return false;
  if (!inRange(BN_SELL_ORDERS, a.userSellTradeCountMin, a.userSellTradeCountMax)) return false;

  const rateMin = lim(a.userTradeCompleteRateMin);
  if (BN_COMPLETION_RATE != null && rateMin) {
    const need = lim(a.userTradeCompleteCountMin) || 0;
    if ((BN_COMPLETED_ORDERS ?? Infinity) >= need && BN_COMPLETION_RATE < rateMin) return false;
  }
  return true;
}

async function mapLimit(items, n, fn) {
  const out = new Array(items.length);
  let i = 0;
  await Promise.all(
    Array.from({ length: Math.min(n, items.length) }, async () => {
      while (i < items.length) {
        const k = i++;
        out[k] = await fn(items[k]);
      }
    })
  );
  return out;
}

async function fetchBinance() {
  const filter = bnFilterEnabled();
  const all = [];
  const checked = new Set();
  const result = [];
  const okLevels = new Set();
  let detailCalls = 0;

  outer:
  for (let page = 1; page <= BINANCE_MAX_PAGES; page++) {
    const { ads, last } = await fetchBinancePage(page);
    all.push(...ads);
    const prices = [...new Set(all.map((a) => a.price))].sort((x, y) => x - y);
    const complete = last || page === BINANCE_MAX_PAGES ? prices : prices.slice(0, -1);

    for (const p of complete) {
      if (checked.has(p)) continue;
      checked.add(p);
      let group = all.filter((a) => a.price === p);
      if (filter) {
        const need = group.filter((a) => !bnCached(a.advNo)).length;
        if (detailCalls + need > BINANCE_DETAIL_LIMIT) {
          console.warn(`币安详情请求达到上限 ${BINANCE_DETAIL_LIMIT}，停止检查更高价位`);
          break outer;
        }
        detailCalls += need;
        const details = await mapLimit(group, 5, (a) => bnDetail(a.advNo).catch(() => null));
        group = group.filter((a, i) => details[i] && bnEligible(details[i]));
      }
      if (group.length) {
        result.push(...group);
        okLevels.add(p);
      }
      if (okLevels.size >= 2) break outer;
    }
    if (last) break;
  }
  return result;
}

// ---------------- 通用处理 ----------------
function priceLevels(ads, count = 2) {
  const groups = new Map();
  for (const a of ads) {
    if (!groups.has(a.price)) groups.set(a.price, []);
    groups.get(a.price).push(a);
  }
  const prices = [...groups.keys()].sort((x, y) => x - y).slice(0, count);
  return prices.map((price) => {
    const list = groups.get(price);
    const best = list.reduce((m, a) =>
      a.min !== m.min ? (a.min < m.min ? a : m) : (a.max > m.max ? a : m)
    );
    return { price, min: best.min, max: best.max, merchant: best.merchant, adCount: list.length };
  });
}

function fmtLines(levels) {
  const labels = ["最低价", "次低价"];
  if (!levels.length) return ["无数据"];
  return levels.map(
    (x, i) =>
      `${labels[i]} ${x.price}: 最低买入 ${x.min} ${FIAT} (≈${(x.min / x.price).toFixed(2)} ${CRYPTO})  ` +
      `最高购入 ${x.max} ${FIAT}  ${x.merchant}  [该价共${x.adCount}单]`
  );
}

async function collect() {
  const sources = [];
  if (ENABLE_OKX) sources.push({ name: "欧易", short: "OKX", fn: fetchOkx });
  if (ENABLE_BINANCE) sources.push({ name: "币安", short: "BN", fn: fetchBinance });

  const results = await Promise.all(
    sources.map(async (s) => {
      try {
        return { name: s.name, short: s.short, levels: priceLevels(await s.fn()) };
      } catch (e) {
        return { name: s.name, short: s.short, error: e.message || String(e) };
      }
    })
  );

  const time = new Date().toLocaleString("zh-CN", { timeZone: "Asia/Shanghai", hour12: false });
  const parts = [`P2P 买${CRYPTO} (支付宝) ${time}`];
  const summaryParts = [];
  for (const r of results) {
    parts.push("", `【${r.name}】`);
    if (r.error) {
      parts.push(`查询失败: ${r.error}`);
      summaryParts.push(`${r.short} 失败`);
    } else {
      parts.push(...fmtLines(r.levels));
      summaryParts.push(`${r.short} ` + r.levels.map((x) => `${x.price}/${x.min}`).join(" "));
    }
  }
  return {
    time,
    results,
    text: parts.join("\n"),
    summary: summaryParts.join(" | ").slice(0, 100),
    allFailed: results.every((r) => r.error),
  };
}

// ---------------- 国际汇率 (仅离岸 CNH) ----------------
let fxCache = null; // { rate, ts }

async function fetchCnhRate() {
  if (fxCache && Date.now() - fxCache.ts < 60000) return fxCache.rate;
  const r = await fetch("https://query1.finance.yahoo.com/v8/finance/chart/CNH=X?interval=1m&range=1d", {
    headers: { "User-Agent": UA },
    signal: AbortSignal.timeout(10000),
  });
  if (!r.ok) throw new Error(`Yahoo CNH HTTP ${r.status}`);
  const m = (await r.json()).chart.result[0].meta;
  if (Date.now() / 1000 - m.regularMarketTime > 900) throw new Error("CNH 行情过期");
  const rate = parseFloat(m.regularMarketPrice);
  if (!(rate > 0)) throw new Error("CNH 汇率无效");
  fxCache = { rate, ts: Date.now() };
  return rate;
}

// ---------------- 邮件 (Cloudflare 邮件发送服务 send_email 绑定) ----------------
function toBase64Utf8(str) {
  const bytes = new TextEncoder().encode(str);
  let bin = "";
  for (let i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]);
  return btoa(bin);
}

function buildRawMime(from, fromName, to, subject, text) {
  const domain = from.split("@")[1] || "worker.local";
  const bodyB64 = toBase64Utf8(text).replace(/.{1,76}/g, "$&\r\n").trimEnd();
  const fromHdr = fromName ? `=?UTF-8?B?${toBase64Utf8(fromName)}?= <${from}>` : `<${from}>`;
  return [
    `From: ${fromHdr}`,
    `To: <${to}>`,
    `Subject: =?UTF-8?B?${toBase64Utf8(subject)}?=`,
    `Message-ID: <${crypto.randomUUID()}@${domain}>`,
    `Date: ${new Date().toUTCString()}`,
    "MIME-Version: 1.0",
    "Content-Type: text/plain; charset=UTF-8",
    "Content-Transfer-Encoding: base64",
    "",
    bodyB64,
    "",
  ].join("\r\n");
}

async function sendMail(env, subject, text) {
  const mailer = env?.[MAIL_BINDING];
  if (!mailer || typeof mailer.send !== "function") {
    throw new Error(
      `未绑定 Cloudflare 邮件服务 env.${MAIL_BINDING}（请在 Worker -> 设置 -> 绑定 -> 添加“发送电子邮件”，变量名填 ${MAIL_BINDING}）`
    );
  }
  const recipients = Array.isArray(MAIL_TO) ? MAIL_TO : [MAIL_TO];
  const html = `<div style="font-family:sans-serif;white-space:pre-wrap">${text
    .replace(/&/g, "&amp;").replace(/</g, "&lt;")}</div>`;

  try {
    const res = await mailer.send({
      from: MAIL_FROM_NAME ? { email: MAIL_FROM, name: MAIL_FROM_NAME } : MAIL_FROM,
      to: recipients,
      subject,
      text,
      html,
    });
    return { mode: "structured", to: recipients, result: res ?? "ok" };
  } catch (e) {
    const msg = String(e?.message || e);
    if (!/EmailMessage|instance|parameter 1|raw/i.test(msg)) throw e;
    const { EmailMessage } = await import("cloudflare:email");
    for (const to of recipients) {
      const raw = buildRawMime(MAIL_FROM, MAIL_FROM_NAME, to, subject, text);
      await mailer.send(new EmailMessage(MAIL_FROM, to, raw));
    }
    return { mode: "mime", to: recipients };
  }
}

// ---------------- 低价提醒 ----------------
const alertMem = new Map();

async function cooledDown(env, key) {
  const last = env?.STATE ? parseInt((await env.STATE.get(key)) || "0", 10) : alertMem.get(key) || 0;
  return Date.now() - last < ALERT_COOLDOWN_MIN * 60000;
}
async function markAlerted(env, key) {
  const now = Date.now();
  alertMem.set(key, now);
  if (env?.STATE) await env.STATE.put(key, String(now), { expirationTtl: 86400 });
}

const lastPriceMem = new Map();
async function getLastMailPrice(env, short) {
  const k = `lastmail:${short}`;
  const v = env?.STATE ? await env.STATE.get(k) : lastPriceMem.get(k);
  return v == null || v === "" ? null : parseFloat(v);
}
async function setLastMailPrice(env, short, price) {
  const k = `lastmail:${short}`;
  lastPriceMem.set(k, String(price));
  if (env?.STATE) await env.STATE.put(k, String(price));
}

async function checkAlerts(env, msg, rate) {
  const pct = (x) => (x * 100).toFixed(2) + "%";
  const hits = [];
  for (const r of msg.results) {
    const low = r.levels?.[0];
    if (!low) continue;
    const discount = (rate - low.price) / rate;
    if (discount >= ALERT_THRESHOLD) hits.push({ r, low, discount });
  }
  const out = { cnh: rate, threshold: ALERT_THRESHOLD, hits: hits.length, mailed: false, skipped: [] };
  const fresh = [];
  for (const h of hits) {
    if (await cooledDown(env, `alert:${h.r.short}`)) { out.skipped.push(`${h.r.short}:冷却中`); continue; }
    const last = await getLastMailPrice(env, h.r.short);
    if (last !== null && last === h.low.price) { out.skipped.push(`${h.r.short}:价格${last}已提醒过`); continue; }
    fresh.push(h);
  }
  if (!fresh.length) return out;

  const lines = fresh.map(({ r, low, discount }) =>
    `【${r.name}】最低价 ${low.price}，比实时CNH ${rate} 低 ${pct(discount)}\n` +
    `  最低买入 ${low.min} ${FIAT} (≈${(low.min / low.price).toFixed(2)} ${CRYPTO})，最高购入 ${low.max} ${FIAT}，商家 ${low.merchant}`);
  const best = fresh.reduce((a, b) => (b.discount > a.discount ? b : a));
  const subject = `[P2P低价] ${best.r.name} ${best.low.price} 低于CNH ${pct(best.discount)}`;
  const body = [
    `提醒条件: 低于实时 CNH(离岸) ${pct(ALERT_THRESHOLD)} 以上`,
    `国际汇率 USD/CNH: ${rate}`,
    "", ...lines, "", msg.time,
  ].join("\n");
  await sendMail(env, subject, body);
  for (const h of fresh) {
    await markAlerted(env, `alert:${h.r.short}`);
    await setLastMailPrice(env, h.r.short, h.low.price);
  }
  out.mailed = true;
  return out;
}

// 推送到 WxPusher (极简推送 simple-push)
async function sendMessage(msg) {
  if (!WXPUSHER_SPT) {
    console.log("未配置 WXPUSHER_SPT，跳过推送");
    return { skipped: true };
  }
  const resp = await fetch("https://wxpusher.zjiecode.com/api/send/message/simple-push", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ spt: WXPUSHER_SPT, summary: msg.summary, content: msg.text, contentType: 1 }),
    signal: AbortSignal.timeout(15000),
  });
  const result = await resp.json().catch(() => ({}));
  if (!resp.ok || result.code !== 1000)
    throw new Error(`WxPusher 推送失败 HTTP ${resp.status}: ${JSON.stringify(result).slice(0, 300)}`);
  return result;
}

async function run(env) {
  const msg = await collect();
  if (msg.allFailed) {
    console.log(msg.text);
    console.log("全部平台查询失败，本轮不推送");
    return { msg, sent: { skipped: true, reason: "all failed" } };
  }

  let alert;
  try {
    const rate = await fetchCnhRate();
    msg.fx = rate;
    msg.text += `\n\n国际汇率 USD/CNH(离岸实时): ${rate}`;
    for (const r of msg.results) {
      const low = r.levels?.[0];
      if (low) msg.text += `\n${r.name}最低价相对CNH: ${(((low.price - rate) / rate) * 100).toFixed(2)}%`;
    }
    alert = await checkAlerts(env, msg, rate);
  } catch (e) {
    console.error("汇率/邮件提醒失败:", e.message || e);
    alert = { error: e.message || String(e) };
  }

  console.log(msg.text);
  const sent = await sendMessage(msg);
  return { msg, sent, alert };
}

export default {
  async scheduled(event, env, ctx) {
    ctx.waitUntil(run(env).catch((e) => console.error("执行失败:", e.stack || e)));
  },

  async fetch(request, env) {
    const url = new URL(request.url);
    if (url.pathname !== "/run" && url.pathname !== "/test-mail")
      return new Response("OK. /run 手动触发一次；/test-mail 发一封测试邮件\n");
    if (RUN_KEY && url.searchParams.get("key") !== RUN_KEY)
      return new Response("forbidden", { status: 403 });
    try {
      if (url.pathname === "/test-mail") {
        const rate = await fetchCnhRate();
        return Response.json(await sendMail(env, "[P2P监控] 测试邮件", `邮件通道正常。\n国际汇率 USD/CNH(离岸实时): ${rate}`));
      }
      return Response.json(await run(env));
    } catch (e) {
      return Response.json({ error: String(e) }, { status: 500 });
    }
  },
};
```
