# Clash Verge 链式代理配置静态住宅 IP 教程（扩展脚本）

2026年12月22日 · @Selen

## 原理与准备

链式代理让流量先经过机场节点，再从静态住宅 IP 出去，目标网站看到的是住宅 IP。机场节点负责连得通，住宅 IP 负责出口固定。

```
你的电脑 → 机场节点（前置） → 静态住宅 IP（出口） → 目标网站
```

本教程用 Clash Verge Rev 的**全局扩展脚本**实现：节点名自动读取，不用手抄；订阅更新后依然有效；机场原有的分组和分流规则保留。

需要准备：

- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev/releases) 最新版
- 一个能正常使用的机场订阅
- 一个静态住宅代理（SOCKS5 或 HTTP），记下地址、端口、用户名、密码

请遵守所在地法律，以及代理商和目标网站的服务条款。住宅 IP 不保证账号不被风控。

## 配置步骤

1. 打开 Clash Verge Rev 的「订阅」页，导入机场订阅并启用，先确认能正常上网。
2. 如果你照旧教程改过「全局扩展覆写配置」，先把那些内容删掉，避免冲突。
3. 在同一页右键「全局扩展脚本」，选择编辑文件。
4. 把原内容整个替换为下面的脚本，只改开头的参数。
5. 保存后重新启用订阅（或点刷新）。

```javascript
// ===== 只需要改这一段 =====
const HOME = {
  name: "住宅IP",
  type: "socks5",          // 或 "http"
  server: "1.2.3.4",
  port: 443,
  username: "你的用户名",
  password: "你的密码",
};
const MODE = "all";        // "all"：国外流量都走住宅；"sites"：只有下面的网站走住宅
const SITES = ["ipinfo.io", "ping0.cc", "example.com"];
const UDP = false;         // 确认代理商支持 SOCKS5 UDP 后再改成 true
// ===== 下面不用改 =====

function main(config) {
  const nodes = (config.proxies || [])
    .map((p) => p.name)
    .filter((n) => n !== HOME.name && !/剩余|到期|过期|官网|流量|套餐/.test(n));
  const providers = Object.keys(config["proxy-providers"] || {});
  if (!nodes.length && !providers.length) return config;

  const front = {
    name: "前置节点",
    type: "url-test",
    proxies: nodes,
    use: providers,
    url: "https://www.gstatic.com/generate_204",
    interval: 300,
    tolerance: 50,
  };
  const exit = { name: "住宅出口", type: "select", proxies: [HOME.name] };

  config.proxies = [
    ...(config.proxies || []),
    { ...HOME, udp: UDP, "dialer-proxy": front.name },
  ];
  config["proxy-groups"] = [exit, front, ...(config["proxy-groups"] || [])];

  if (MODE === "all") {
    config.rules = [
      "GEOSITE,private,DIRECT",
      "GEOIP,private,DIRECT,no-resolve",
      "GEOSITE,cn,DIRECT",
      "GEOIP,CN,DIRECT",
      ...(UDP ? [] : ["NETWORK,UDP,REJECT"]),
      "MATCH,住宅出口",
    ];
  } else {
    const mine = SITES.flatMap((d) => [
      ...(UDP ? [] : [`AND,((NETWORK,UDP),(DOMAIN-SUFFIX,${d})),REJECT`]),
      `DOMAIN-SUFFIX,${d},住宅出口`,
    ]);
    config.rules = [...mine, ...(config.rules || [])];
  }
  return config;
}
```

两种模式的区别：

| 模式 | 走住宅 IP 的流量 | 机场原规则 | 适合 |
| --- | --- | --- | --- |
| all | 除国内和局域网外的全部流量 | 被替换 | 要求出口始终一致 |
| sites | 仅 SITES 列出的域名 | 保留 | 节省住宅流量，视频走机场 |

`UDP = false` 时脚本会拒绝相应的 UDP 流量，让浏览器从 QUIC 退回 TCP。游戏和语音通话可能因此受影响。

## 验证与防泄漏

先在「代理」页确认出现了「住宅出口」和「前置节点」两个组。然后使用「规则」模式，打开系统代理。

1. 查出口 IP。在终端运行下面的命令（端口以设置页为准，Windows 用 `curl.exe`），结果应是你的住宅 IP。

```bash
curl -x http://127.0.0.1:7897 https://ipinfo.io
```

2. 在浏览器打开 [ping0.cc](https://ping0.cc)，核对 IP、归属地和类型。
3. 在「连接」页查看链路，目标网站应经过「住宅出口」。

防泄漏设置：

- [ ] 有不走系统代理的程序时，开启「虚拟网卡模式（TUN）」。
- [ ] 开启 TUN 后启用 DNS 覆写，再到 [browserleaks.com/dns](https://browserleaks.com/dns) 检查。
- [ ] 住宅代理不支持 IPv6 时，在设置里关闭 IPv6。
- [ ] 到 [browserleaks.com/webrtc](https://browserleaks.com/webrtc) 确认没有暴露真实 IP。
- [ ] 分享截图或脚本前，删掉代理地址、用户名和密码。

## 常见问题排查

| 现象 | 可能原因 | 处理办法 |
| --- | --- | --- |
| 住宅节点测速超时 | 当前前置节点连不上住宅代理 | 把脚本里 `url-test` 改为 `select`，手动换地区测试 |
| 所有前置节点都超时 | 账号密码、端口或协议填错，或代理商限制来源 IP | 核对后台信息，换 `http` 类型试试，检查白名单 |
| 出口仍是机场 IP | 流量命中了其他规则 | 看「连接」页的命中规则，确认 MODE 和 SITES |
| 没有出现新分组 | 脚本报错或订阅没刷新 | 查看脚本日志，保存后重新启用订阅 |
| 速度慢 | 绕路太远 | 前置节点选离住宅 IP 近的地区 |

「前置节点」的自动测速只衡量到机场节点的延迟，不代表它到住宅代理一定通畅。

验证范围：脚本已用示例数据在 Node 中测试。生成的配置（all/sites、UDP 开/关、SOCKS5/HTTP 共 8 种组合）均通过 mihomo v1.19.30 的 `-t` 校验。尚未在 Clash Verge Rev 客户端或真实住宅代理上测试连通性。

参考：[原教程 imqixia/howtoisp](https://github.com/imqixia/howtoisp) · [mihomo dialer-proxy 文档](https://wiki.metacubex.one/en/config/proxies/dialer-proxy/) · [Clash Verge Rev 脚本文档](https://www.clashverge.dev/guide/script.html)


---

# 🚀 AIR Kxsw

### NETWORK & AI SOLUTIONS

**让网络连接更简单，让 AI 应用触手可及。**

提供代理客户端、稳定机场订阅、纯净 ISP 住宅 IP，以及 Claude、ChatGPT、Sora、Grok 等 AI 应用一站式安装配置服务。

\<p align="center">   \<a href="[https://t.me/Air_Kxsw](https://t.me/Air_Kxsw)">     \<img src="[https://img.shields.io/badge/Telegram-频道公告-26A5E4?style=for-the-badge&logo=telegram&logoColor=white](https://img.shields.io/badge/Telegram-频道公告-26A5E4?style=for-the-badge\&logo=telegram\&logoColor=white)">   \</a>   \<img src="[https://img.shields.io/badge/Proxy-免费客户端-6366F1?style=for-the-badge](https://img.shields.io/badge/Proxy-免费客户端-6366F1?style=for-the-badge)">   \<img src="[https://img.shields.io/badge/ISP-Residential%20IP-16A085?style=for-the-badge](https://img.shields.io/badge/ISP-Residential%20IP-16A085?style=for-the-badge)">   \<img src="[https://img.shields.io/badge/AI-One%20Stop%20Service-8B5CF6?style=for-the-badge](https://img.shields.io/badge/AI-One%20Stop%20Service-8B5CF6?style=for-the-badge)"> \</p>

---

## 🌐 OUR SERVICES · 服务项目

\<table>
\<tr>
\<td width="50%" valign="top">

### 🌐 网络代理服务

提供常用网络代理工具及相关服务。

- 🆓 免费代理客户端
- ⚡ 稳定机场订阅
- 🌍 多地区网络线路
- 🔧 客户端安装与配置
- 🛠️ 节点调试与故障排查

\</td>
\<td width="50%" valign="top">

### 🏠 ISP 住宅 IP

提供纯净 ISP 静态住宅 IP 相关服务。

- 🏡 原生 ISP 住宅 IP
- 📍 日本静态住宅 IP
- 🔒 固定 IP 接入
- 🔗 代理链路搭建
- 🔍 IP 质量与网络检测

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

### 🤖 AI 应用服务

主流 AI 应用安装、配置及使用指导。

- Claude
- ChatGPT
- Sora
- Grok
- 更多 AI 应用持续更新

\</td>
\<td width="50%" valign="top">

### ⚙️ 技术支持服务

从入门安装到进阶环境搭建。

- 💻 代理客户端安装
- 🔧 机场订阅配置
- 🌐 网络环境搭建
- 🔗 代理链路优化
- 🤝 一对一技术支持

\</td>
\</tr>
\</table>

---

## 📢 CONTACT US · 联系我们

\<p align="center">
&#x20; \<b>需要服务或技术支持？欢迎联系 AIR Kxsw。\</b>
\</p>

\<table align="center">
\<tr>
\<td align="center" width="50%">

### 💬 微信联系

\<img src="./assets/wechat-qr.webp" width="180" alt="AIR Kxsw 微信二维码">

扫码添加微信

一对一咨询 · 技术支持

\</td>
\<td align="center" width="50%">

### ✈️ Telegram 频道

\<a href="[https://t.me/Air_Kxsw](https://t.me/Air_Kxsw)">   \<img src="[https://img.shields.io/badge/Join%20Telegram-立即加入-26A5E4?style=for-the-badge&logo=telegram&logoColor=white](https://img.shields.io/badge/Join%20Telegram-立即加入-26A5E4?style=for-the-badge\&logo=telegram\&logoColor=white)"> \</a>

服务公告 · 产品动态

技术分享 · 最新资讯

\<a href="[https://t.me/Air_Kxsw](https://t.me/Air_Kxsw)">进入 AIR Kxsw 频道\</a>

\</td>
\</tr>
\</table>

---

\<p align="center">   \<b>AIR Kxsw\</b>   \<br>   NETWORK · RESIDENTIAL IP · AI SOLUTIONS   \<br>\<br>   \<sub>网络代理 · ISP 住宅 IP · AI 应用一站式服务\</sub>   \<br>   \<sub>请遵守所在地法律法规及相关平台服务条款。\</sub> \</p>

---
