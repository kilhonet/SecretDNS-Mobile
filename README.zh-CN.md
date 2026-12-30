# SecretDNS

**免费安卓 App：因 SNI 阻断而打不开的 HTTPS 网站，点一下就能打开。不绕道境外 VPN 服务器，还自带 DNS 加密（DNS over HTTPS）和内置浏览器。**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<picture><img src="assets/languages/zh-CN-active.svg" width="66" height="20" alt="简体中文"></picture>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<a href="README.fr.md"><img src="assets/languages/fr.svg" width="66" height="20" alt="Français"></a>
<a href="README.es.md"><img src="assets/languages/es.svg" width="66" height="20" alt="Español"></a>
<a href="README.pt-BR.md"><img src="assets/languages/pt-BR.svg" width="66" height="20" alt="Português (Brasil)"></a>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=zh_CN)

> 本文档为译文。如有出入，以[韩文版](README.ko.md)为准。

![已开启保护的 SecretDNS 主界面、显示绿色盾牌的内置浏览器，以及选择了 DNS over HTTPS 的设置页面](images/secretdns-zh-CN.webp)

## 简介

昨天还好好的网站，今天却只剩一句“连接被重置”，或者莫名其妙跳到一个警告页面。即使用的是 HTTPS，查询网站地址的 **DNS 请求**和连接开头的**网站名称（SNI）** 仍然是明文发送的，过滤设备看到后就会切断连接。

SecretDNS 只用**一个锁形按钮**就能绕过这种阻断。开启后，不只是 Chrome 等浏览器，其他 App 里被阻断的连接也会自动打通。你的流量不会绕到境外服务器，一切都**在手机里处理**，所以网速和 IP 地址都不变。4G、5G 和 Wi-Fi 下都能用。

如果不想动手机本身的网络连接，就开启**仅浏览器**。这样只有在 App 内置浏览器里打开的网站才会绕过阻断。

## 主要功能

- **一键开关** — 点按锁形按钮开启，再点一次关闭。无需注册账号。
- **绕过 SNI 阻断** — 只对被阻断的连接进行绕过，其余照常发送。打开过一次的网站，下次直接连接。
- **不去碰的网站** — 银行、支付、门户、即时通讯、购物、学校、政府等 160 多个域名，从一开始就不做任何处理。
- **修改 DNS 与 DNS 加密** — 可以使用 Cloudflare（1.1.1.1）、Google（8.8.8.8）或自己填写的 DNS 服务器。选择 **DNS over HTTPS**，DNS 请求就会加密。
- **仅浏览器** — 不建立 VPN 连接，只用 App 内置的浏览器上网。支持标签页、个人收藏和地址栏搜索。
- **代理** — 只有你填写的域名会经过其他国家的服务器。适合打开按国家限制访问的网站。
- **快捷设置开关** — 从屏幕顶部下滑，不打开 App 也能开启和关闭。
- **22 种语言**

## 下载 / 安装

[在 Google Play 下载](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=zh_CN)

在电脑上请使用 [Windows 和 macOS 版 SecretDNS](https://github.com/kilhonet/SecretDNS/blob/main/README.zh-CN.md)。介绍页面是 <https://kilho.net/secretdns>。

## 使用方法

### 第一次使用

![1 点按锁形按钮，2 在连接请求中点按确定，锁就会变成金色](images/start-zh-CN.webp)

1. 打开 SecretDNS，点按**锁形按钮**（图中的 1）。
2. 仅在第一次，安卓会询问是否允许建立 VPN 连接。点按**确定**（2）。这项权限用来在手机里处理连接，并不是连接到外部的 VPN 服务器。
3. 锁变成明亮的金色，并显示 **HTTPS 保护已开启**，就完成了。屏幕顶部会出现一个钥匙图标。
4. 回到手机桌面，照常使用浏览器和其他 App。关闭 App 后保护仍会继续。

要关闭时，再点按一次锁形按钮。

### 主界面

![标有编号的主界面：1 设置 2 锁形按钮 3 状态 4 仅浏览器](images/main-zh-CN.webp)

| 编号 | 项目 | 说明 |
|---|---|---|
| 1 | 设置 | 更改 DNS 服务器、SNI 设置、代理和语言。客服回复后会出现一个小圆点 |
| 2 | 锁形按钮 | 开启或关闭保护。开启时为金色，关闭时变暗 |
| 3 | 状态 | **HTTPS 保护已开启**或 **HTTPS 保护已关闭** |
| 4 | 仅浏览器 | 不用锁形按钮，改用 App 内置的浏览器。之后打开 App 会直接进入浏览器 |

### 不打开 App 也能开关

![1 在快捷设置中点按编辑，2 把 SecretDNS 开关拖到上方，3 点按开关即可开启](images/tile-zh-CN.webp)

1. 从屏幕顶部下滑两次，展开快捷设置，点按**编辑**（铅笔图标，图中的 1）。有些手机把它放在菜单里。
2. 找到 **SecretDNS**，把它拖到上方（2）。
3. 以后每点按一次这个开关，就会开启或关闭（3）。

在 App 里用锁形按钮开启过一次之后，单靠这个开关就能使用。如果更改了设置，请在 App 里把保护关闭再开启一次，快捷设置开关也会使用新设置。

### 仅浏览器

![1 开启仅浏览器，2 输入地址或 3 点按个人收藏，网站就会打开并显示 4 绿色盾牌](images/browser-zh-CN.webp)

不使用 VPN 连接，只在 App 内置的浏览器里绕过阻断。

1. 在主界面开启**仅浏览器**（图中的 1）。
2. 在底部输入地址或搜索词（2），或者点按个人收藏（3）。
3. 页面随即打开。地址前面的盾牌如果是**绿色**，说明这个网站是绕过阻断或经由代理打开的（4）。如果是灰色，说明是照常打开的。

要回到锁形按钮的界面，在浏览器首页关闭**仅浏览器**即可。

![标有编号的浏览器首页和网页：1 设置 2 个人收藏 3 仅浏览器 4 地址栏 5 标签页列表 6 后退 7 盾牌 8 地址 9 重新加载 10 标签页列表](images/browser-home-zh-CN.webp)

| 编号 | 项目 | 说明 |
|---|---|---|
| 1 | 设置 | 打开设置页面 |
| 2 | 个人收藏 | 点按即可打开。**长按**可以编辑或删除 |
| 3 | 仅浏览器 | 关闭后回到锁形按钮的界面 |
| 4 | 地址栏 | 输入地址直接打开，输入文字则用 Google 搜索 |
| 5 | 标签页列表 | 显示所有打开的标签页 |
| 6 | 后退 | 回到上一页。在第一页时会回到浏览器首页。如果有可以前进的页面，旁边会出现 **›** |
| 7 | 盾牌 | 显示当前网站的状态和菜单 |
| 8 | 地址 | 点按可以修改地址或重新搜索 |
| 9 | 重新加载 | 页面加载时会变成 **×** ，点按可停止加载 |
| 10 | 标签页列表 | 显示所有打开的标签页 |

向下滚动页面时，底栏会收成小小一条。向上滚动或点按它，就会重新展开。

![标有编号的盾牌菜单和标签页列表：1 状态 2 添加到个人收藏 3 共享 4 设置 5 标签页 6 关闭标签页 7 关闭所有标签页 8 新建标签页 9 完成](images/browser-menu-zh-CN.webp)

| 编号 | 项目 | 说明 |
|---|---|---|
| 1 | 状态 | 盾牌颜色和当前网站的名称 |
| 2 | 添加到个人收藏 | 把当前页面放到首页。如果已经添加过，这一项会变成**从个人收藏中移除** |
| 3 | 共享 | 打开手机的分享菜单 |
| 4 | 设置 | 打开设置页面 |
| 5 | 标签页 | 点按切换到该标签页。刚才在看的标签页带有蓝色边框 |
| 6 | × | 关闭该标签页 |
| 7 | ⋯ | **关闭所有标签页** |
| 8 | ＋ | 打开新标签页 |
| 9 | ✓ | 回到刚才在看的页面 |

关闭 App 后，打开的标签页仍会保留。不会保存浏览记录。

### 编辑个人收藏

![1 长按个人收藏，2 选择编辑，修改名称和地址后 3 点按确定](images/favorites-zh-CN.webp)

- **添加** — 打开网页，点按盾牌 → **添加到个人收藏**。
- **修改** — 在首页长按个人收藏，选择**编辑**。标题太长时，正好可以改短。
- **移除** — 长按后选择**删除**。

### 更改 DNS 服务器

![1 选择 DNS over HTTPS，2 点按添加 DoH 服务器，3 输入名称和地址，4 点按确定，5 已勾选的服务器出现在列表中](images/dns-zh-CN.webp)

在**设置 → DNS 服务器**中选择方式。

| 方式 | 含义 | 初始勾选的服务器 |
|---|---|---|
| 指定服务器 | 向你选择的 DNS 服务器查询（默认） | Cloudflare (1.1.1.1) |
| DNS over HTTPS | 加密 DNS 请求后再查询 | Cloudflare, cloudflare-dns.com |

Google 也在列表里，勾选就能用。其他服务器可以自己填写。

1. 选择**指定服务器**或 **DNS over HTTPS**（图中的 1），然后点按下方的**添加**一行（2）。
2. 输入**名称**和**地址1**（3）。**地址2** 是备用地址，可以留空。
3. 点按**确定**（4），服务器就会以勾选状态加入列表（5）。

| 方式 | 地址示例 |
|---|---|
| 指定服务器 | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

勾选多个时，会从上到下依次使用。点按列表中的名称，可以修改或删除。

### SNI设置

![1 选择分片时，2 除填写的网站外全部适用；3 选择分片ⓜ时，4 只对填写的网站适用](images/sni-zh-CN.webp)

用锁形按钮开启保护时，在这里决定对哪些网站进行绕过。每行填写一个域名。

| 方式 | 填写的域名 |
|---|---|
| 分片（默认） | **不进行**绕过。留空时会留意所有网站，只绕过被阻断的连接 |
| 分片ⓜ | **只有这些**才进行绕过。其余的原样发送 |

填写 `example.com`，也会包括 `www.example.com` 和 `m.example.com`。`#` 后面的内容会被当作备注。

### 代理

![1 输入域名，2 点按确定，3 域名加入列表，只有该网站经由代理打开](images/proxy-zh-CN.webp)

有时是网站自己按国家限制访问。这类网站请在**设置 → 代理 → 添加域名**中添加。只有该域名会经过其他国家的服务器，其余的照常直接连接。子域名也包括在内；如果粘贴了完整网址，只会保留域名。

锁形按钮和“仅浏览器”共用同一份列表。

### 这种时候这样用

**看到“连接被重置”时**
开启保护，然后重新加载页面。如果是 SNI 阻断切断了连接，马上就能打开。

**网站跳转到警告页面时**
开启保护后再试一次。如果还是同样的页面，把 **DNS 服务器**改成 **DNS over HTTPS**，再把保护关闭后重新开启。

**家里 Wi-Fi 能打开、手机流量却打不开时**
各家运营商的阻断方式不一样。在使用移动数据的状态下开启保护即可，4G 和 5G 都行。

**在咖啡馆或酒店连 Wi-Fi 时**
选择 **DNS over HTTPS** 并开启保护。查询网站地址的 DNS 请求就会加密。

**境外 VPN 慢得让人抓狂时**
SecretDNS 不会绕道境外服务器。看视频也是原来的速度。

**开了 VPN，银行 App 以为你在境外时**
IP 地址不会变，所以仍然是从本地连接。银行和支付类域名从一开始就不会绕过。

**总是忘记开或关时**
一直开着就好。它只处理被阻断的连接，平时安安静静。

**想用一根拇指快速开启时**
把开关放进快捷设置。网站打不开的那一刻，下滑、点一下就行。

**给爸妈的手机装上时**
帮他们先开启一次，再把开关放进快捷设置。教学只要一句话：“打不开就点这个。”当然，下次过年回家你还得再讲一遍。

**不想动手机设置时**
开启**仅浏览器**。不会弹出 VPN 授权窗口，也没有钥匙图标。

**已经在用其他 VPN App 时**
让那个 VPN 继续开着，使用**仅浏览器**即可。如果想用锁形按钮，请点按**打开 VPN 设置**，先关闭另一个 VPN。

**不想影响游戏和其他 App 时**
使用**仅浏览器**，只有在 App 内置浏览器里打开的网站会受影响。

**只有一个网站打不开时**
选择 **分片ⓜ** ，只填写那个域名。其余的上网不受任何影响。

**开启后某个网站不正常时**
在**分片**的输入框里填写该域名，再把保护关闭后重新开启。这个网站就会原样发送。

**提示“您所在的国家/地区无法访问”（错误 451）时**
这是网站按国家限制访问。把域名加入**代理**，只有这个网站会从其他国家访问。

**在国外出差遇到地区限制时**
方法一样，只把打不开的网站加入**代理**。地图和聊天软件仍是原来的速度。

**想知道到底有没有绕过时**
在“仅浏览器”中看地址前面的盾牌。绿色表示这个网站绕过了阻断或经过了代理。

**想用 1.1.1.1 代替运营商 DNS 时**
默认就是 1.1.1.1。开启保护后，Wi-Fi 和移动数据都会生效。

**想把 DNS 改成 8.8.8.8 时**
在**指定服务器**中勾选 Google，并取消勾选 Cloudflare。

**家里自己搭了 DNS 服务器时**
用**添加服务器**填写它的 IPv4 地址，然后只勾选这一个。

**懒得给每个 Wi-Fi 都设置一遍 DNS 时**
在手机设置里，每个 Wi-Fi 都要单独填写。在 SecretDNS 里只需选一次，所有连接都会生效。

**今晚没看完的文章想明天接着看时**
直接关闭 App 就好，标签页都还在。就算攒到三十个，SecretDNS 也不会说你什么。

**标签页实在太多时**
在标签页列表中点按 **⋯** ，选择**关闭所有标签页**。反正那些文章你本来也不会看。

**想让常去的网站像 App 一样打开时**
添加到个人收藏，再把名称改短。打开 App 就能在首页看到它。

**想从第一页回到首页时**
点按左下角的**后退**。如果前面没有页面了，就会显示浏览器首页。

**想修改一长串网址时**
点按底部的地址，会全部选中。直接输入就是新地址，再点按一次则可以修改原地址。

**改了设置却没有变化时**
如果设置页面显示**再次开启 HTTPS 保护后生效。**，请把保护关闭后重新开启。在“仅浏览器”中，更改会立即生效。

**电脑上同一个网站也打不开时**
请使用 [Windows 和 macOS 版 SecretDNS](https://github.com/kilhonet/SecretDNS/blob/main/README.zh-CN.md)。用语和设置都差不多。

**想告诉我们哪个网站打不开时**
在**设置 → 联系客服**中写下网址和运营商发给我们。有回复时，设置按钮上会出现小圆点。

### 常见问题

#### 手机上怎么绕过 SNI 阻断？

从 Google Play 下载 SecretDNS，点按锁形按钮。第一次在连接请求中点按“确定”，被阻断的 HTTPS 网站就能打开了。

#### 安卓手机上网站打不开、被运营商阻断怎么办？

开启保护后再试一次。如果警告页面仍然出现，在**设置 → DNS 服务器**中选择 **DNS over HTTPS**，再把保护关闭后重新开启。

#### 安卓手机怎么设置、修改 DNS？

在 SecretDNS 的**设置 → DNS 服务器**中勾选 Cloudflare 或 Google，然后开启保护。Wi-Fi 和移动数据会同时生效。

#### 安卓怎么使用 DNS 加密（DNS over HTTPS）？

在**设置 → DNS 服务器**中选择 **DNS over HTTPS**，然后开启保护。Cloudflare 已经预先选好。

#### 不用 VPN 怎么打开被阻断的网站？

在主界面开启**仅浏览器**，输入地址。网站会在 App 内置的浏览器里打开，不建立 VPN 连接。

#### 用 SecretDNS 会让网速变慢吗？

流量不经过外部服务器，所以速度不变。只有填写在“代理”中的网站会经过其他国家的服务器。

#### 用 SecretDNS 会改变 IP 地址吗？

不会改变。只有填写在“代理”中的网站，会以其他国家的地址访问。

#### SecretDNS 免费吗？

免费。可以从 Google Play 免费下载，也不需要注册账号。

## 设置

![标有编号的设置页面](images/settings-zh-CN.webp)

点按主界面右上角的按钮打开。更改后立即保存。

| 编号 | 项目 | 说明 | 默认值 |
|---|---|---|---|
| 1 | 提示 | 在保护开启时更改设置就会出现。把保护关闭再开启后生效 | — |
| 2 | DNS 服务器 | **指定服务器**或 **DNS over HTTPS** | 指定服务器 |
| 3 | 勾选框 | 使用已勾选的服务器 | Cloudflare |
| 4 | 服务器名称 | 点按可以修改名称和地址，或者删除 | — |
| 5 | 添加服务器 | 添加新的 DNS 服务器 | — |
| 6 | SNI设置 | **分片**或 **分片ⓜ** 。用锁形按钮开启时使用 | 分片 |
| 7 | 域名输入框 | 每行一个域名 | 空 |
| 8 | 代理 | 要经过其他国家服务器的域名 | 空 |
| 9 | 联系客服 | 发送问题或建议，并收到回复 | — |
| 10 | 语言 | 系统、22 种语言 | 系统 |
| 11 | version | 当前使用的版本 | — |

## 系统要求

- Android 7.0 或更高版本
- 互联网连接

## 更新

新版本通过 Google Play 发布。在商店中打开自动更新，就能一直使用最新版本。

## 许可

SecretDNS 是**免费软件**，可以免费下载和使用。

## 链接

- Google Play：<https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- 电脑版 SecretDNS（Windows · macOS）：<https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- 网站：<https://kilho.net>
- 论坛：<https://kilho.top/forum/qna>
- X (Twitter)：<https://www.twitter.com/kilhonet>

© KILHO.NET
