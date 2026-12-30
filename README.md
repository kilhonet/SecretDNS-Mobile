# SecretDNS

**A free Android app that opens HTTPS sites stuck behind SNI blocking with one tap. No overseas VPN server, with encrypted DNS (DNS over HTTPS) and a built-in browser included.**

<!-- languages -->
<p>
<picture><img src="assets/languages/en-active.svg" width="66" height="20" alt="English"></picture>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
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
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns)

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

![The SecretDNS first screen with the lock on, the built-in browser with a green shield, and the settings with DNS over HTTPS chosen](images/secretdns-en.webp)

## Overview

A site that opened fine yesterday ends in "The connection was reset" today, or sends you to a warning page you never asked for. Even over HTTPS, the **DNS query** that looks up the site's address and the **site name (SNI)** at the start of the connection are sent in the open, and filtering equipment reads them to cut the connection.

SecretDNS gets past this blocking with **a single lock**. While it is on, it unblocks connections not only in browsers such as Chrome but in your other apps too. Your traffic is not sent around through a server abroad. Everything is **handled on your phone**, so your speed and IP address stay the same. It works on LTE, 5G and Wi-Fi.

If you would rather leave your phone's connection alone, turn on **Browser only**. The bypass then applies only to the sites you open in the app's own browser.

## Features

- **One tap** — tap the lock to turn it on, tap again to turn it off. No account needed.
- **Past SNI blocking** — the bypass is applied only to blocked connections, and the rest go out as usual. Once a site has opened, it connects straight away next time.
- **Sites left alone** — more than 160 domains for banking, payment, portals, messaging, shopping, schools and government are never touched.
- **Change and encrypt DNS** — use Cloudflare (1.1.1.1), Google (8.8.8.8) or a DNS server you enter yourself. Choose **DNS over HTTPS** and your DNS queries are encrypted.
- **Browser only** — browse in the app's own browser, without a VPN connection. It has tabs, favorites and search from the address bar.
- **Proxy** — only the domains you list go through a server in another country. Use it for sites that block visitors by country.
- **Quick Settings tile** — swipe down and switch it on or off without opening the app.
- **22 languages**

## Download / Installation

[Get it on Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns)

On a computer, use [SecretDNS for Windows and macOS](https://github.com/kilhonet/SecretDNS). Its page is <https://kilho.net/secretdns>.

## Usage

### Getting started

![1 tap the lock and 2 tap OK in the connection request, and the lock turns gold](images/start-en.webp)

1. Open SecretDNS and tap the **lock** (1 in the picture).
2. The first time only, Android asks whether to allow a VPN connection. Tap **OK** (2). The permission is used to handle connections on your phone, not to connect to an outside VPN server.
3. When the lock turns bright gold and you see **HTTPS protection on**, you are done. A key symbol appears at the top of the screen.
4. Go back to your home screen and use your browser and apps as usual. Protection continues after you close the app.

To turn it off, tap the lock again.

### First screen

![The first screen with numbers: 1 settings 2 lock 3 status 4 Browser only](images/main-en.webp)

| No. | Item | Description |
|---|---|---|
| 1 | Settings | Change the DNS server, SNI settings, proxy and language. A dot appears when Support has answered you |
| 2 | Lock | Turns protection on and off. Gold when on, faded when off |
| 3 | Status | **HTTPS protection on** or **HTTPS protection off** |
| 4 | Browser only | Use the app's own browser instead of the lock. From then on, the app opens straight into the browser |

### Turn it on and off without opening the app

![1 tap Edit in Quick Settings, 2 drag the SecretDNS tile up and 3 tap the tile to turn it on](images/tile-en.webp)

1. Swipe down twice from the top of the screen to open Quick Settings, then tap **Edit** (the pencil, 1 in the picture). On some phones it is inside a menu.
2. Find **SecretDNS** and drag it up (2).
3. From now on, each tap on the tile turns it on or off (3).

The tile works on its own once you have turned on the lock in the app. If you change the settings, turn the lock off and on in the app once. The tile then uses the new settings too.

### Browser only

![1 turn on Browser only, 2 enter an address or 3 tap a favorite, and the site opens with 4 a green shield](images/browser-en.webp)

This gets past blocking only in the app's own browser, without a VPN connection.

1. Turn on **Browser only** on the first screen (1 in the picture).
2. Enter an address or search words at the bottom (2), or tap a favorite (3).
3. The page opens. If the shield before the address is **green**, the site was opened with the bypass or through the proxy (4). If it is gray, the site opened as usual.

To go back to the lock screen, turn off **Browser only** on the browser's home.

![The browser's home and a page with numbers: 1 settings 2 favorites 3 Browser only 4 address box 5 tab list 6 back 7 shield 8 address 9 reload 10 tab list](images/browser-home-en.webp)

| No. | Item | Description |
|---|---|---|
| 1 | Settings | Opens the settings screen |
| 2 | Favorites | Tap to open. **Hold** to edit or delete |
| 3 | Browser only | Turn it off to go back to the lock |
| 4 | Address box | Enter an address to open it, or words to search Google |
| 5 | Tab list | Shows all your open tabs |
| 6 | Back | Goes to the previous page. On the first page it returns to the browser's home. When there is a page to go forward to, **›** appears beside it |
| 7 | Shield | Shows this site's status and the menu |
| 8 | Address | Tap to change the address or start a new search |
| 9 | Reload | Turns into **×** while the page loads, to stop it |
| 10 | Tab list | Shows all your open tabs |

Scroll down a page and the bar folds away small. Scroll up or tap it to bring it back.

![The shield menu and the tab list with numbers: 1 status 2 Add to Favorites 3 Share 4 Settings 5 tab 6 close tab 7 Close All Tabs 8 new tab 9 done](images/browser-menu-en.webp)

| No. | Item | Description |
|---|---|---|
| 1 | Status | The shield color and the name of this site |
| 2 | Add to Favorites | Puts this page on the home. If it is already there, the item becomes **Remove from Favorites** |
| 3 | Share | Opens your phone's share menu |
| 4 | Settings | Opens the settings screen |
| 5 | Tab | Tap to go to that tab. The tab you were on has a blue border |
| 6 | × | Closes that tab |
| 7 | ⋯ | **Close All Tabs** |
| 8 | ＋ | Opens a new tab |
| 9 | ✓ | Returns to the page you were on |

Your open tabs are still there after you close the app. No browsing history is kept.

### Editing favorites

![1 hold a favorite, 2 choose Edit, change the name and address and 3 tap OK](images/favorites-en.webp)

- **Add** — open a page and tap the shield → **Add to Favorites**.
- **Change** — on the home, hold a favorite and choose **Edit**. Handy for shortening a long title.
- **Remove** — hold it and choose **Delete**.

### Changing the DNS server

![1 choose DNS over HTTPS, 2 tap Add DoH server, 3 enter a name and address and 4 tap OK, and 5 the checked server is in the list](images/dns-en.webp)

Choose the method under **Settings → DNS server**.

| Method | Meaning | Checked at first |
|---|---|---|
| Servers | Asks the DNS servers you choose (default) | Cloudflare (1.1.1.1) |
| DNS over HTTPS | Asks with encrypted DNS queries | Cloudflare, cloudflare-dns.com |

Google is in the list too, so you only need to check it. You can enter any other server yourself.

1. Choose **Servers** or **DNS over HTTPS** (1 in the picture) and tap the **add** row below (2).
2. Enter **Name** and **Address 1** (3). **Address 2** is a spare and can stay empty.
3. Tap **OK** (4) and the server is added to the list, already checked (5).

| Method | Address examples |
|---|---|
| Servers | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

If you check several, they are used in order from the top. Tap a name in the list to change or delete it.

### SNI Config

![1 with Fragment, everything except 2 the sites you list; 3 with Fragmentⓜ, 4 only the sites you list](images/sni-en.webp)

This decides which sites get the bypass when you use the lock. Enter one domain per line.

| Method | The domains you list |
|---|---|
| Fragment (default) | Are **left out** of the bypass. Leave it empty to watch every site and bypass only blocked connections |
| Fragmentⓜ | Are **the only ones** that get the bypass. Everything else goes out as it is |

Entering `example.com` also covers `www.example.com` and `m.example.com`. Anything after `#` is treated as a note.

### Proxy

![1 enter a domain and 2 tap OK, 3 it is added to the list, and only that site opens through the proxy](images/proxy-en.webp)

Sometimes the site itself blocks visitors by country. Add such a site under **Settings → Proxy → Add domain**. Only that domain goes through a server in another country, and everything else connects directly as usual. Subdomains are included, and if you paste a whole address, only the domain is kept.

The lock and Browser only share the same list.

### Handy situations

**When you see "The connection was reset"**
Turn on the lock and reload the page. If SNI blocking cut the connection, it opens right away.

**When a site turns into a warning page**
Turn on the lock and try again. If you still get the same page, change **DNS server** to **DNS over HTTPS** and turn the lock off and on.

**When a site opens on home Wi-Fi but not on mobile data**
Every carrier blocks in its own way. Turn on the lock while you are on mobile data. Both LTE and 5G work.

**On Wi-Fi in a café or hotel**
Choose **DNS over HTTPS** and turn it on. The DNS queries that ask for each site are encrypted.

**When an overseas VPN is painfully slow**
SecretDNS does not take a detour through a server abroad. Videos play at your normal speed.

**When your banking app thinks you are abroad because of a VPN**
Your IP address does not change, so you still connect from home. Banking and payment domains are left out of the bypass from the start.

**When you keep forgetting to turn it on or off**
Just leave it on. It acts only on blocked connections and stays quiet the rest of the time.

**When you want it on fast, with one thumb**
Put the tile in Quick Settings. The moment a site won't open, swipe down and tap once.

**When you set it up on your parents' phone**
Turn on the lock once for them and add the tile. "If it won't open, tap this" is all the training they need. You will, of course, explain it again next holiday.

**When you don't want to touch your phone's settings**
Turn on **Browser only**. There is no VPN permission window and no key symbol.

**When you already use another VPN app**
Leave that VPN on and use **Browser only**. To use the lock instead, tap **Open VPN settings** and turn off the other VPN first.

**When games and other apps should stay as they are**
With **Browser only**, only the sites you open in the app's browser are affected.

**When just one site won't open**
Choose **Fragmentⓜ** and list only that domain. The rest of your internet is left alone.

**When a site acts strangely after you turn it on**
Enter that domain in the **Fragment** box and turn the lock off and on. That site is then sent as it is.

**When a page says it is not available in your country (error 451)**
The site is blocking by country. Add its domain to **Proxy**, and only that site is reached from another country.

**When you hit a country limit on a business trip**
Do the same and add only the blocked site to **Proxy**. Maps and messaging keep their normal speed.

**When you wonder whether the bypass is really working**
In Browser only, look at the shield before the address. Green means the site used the bypass or the proxy.

**When you want 1.1.1.1 instead of your carrier's DNS**
It is already set to 1.1.1.1. Turn it on and it applies to both Wi-Fi and mobile data.

**When you want to change to 8.8.8.8**
Under **Servers**, check Google and uncheck Cloudflare.

**When you run your own DNS server at home**
Enter its IPv4 address with **Add server** and check only that one.

**When you are tired of setting DNS for every Wi-Fi network**
In your phone's settings you enter it for each Wi-Fi network. In SecretDNS you choose once and it applies to every connection.

**When you want to finish tonight's article tomorrow**
Just close the app. Your tabs will be there. If they grow to thirty, SecretDNS won't judge you.

**When you have far too many tabs**
Tap **⋯** in the tab list and choose **Close All Tabs**. You were never going to read them anyway.

**When you want a favorite site to open like an app**
Add it to your favorites and shorten its name. It is on the home as soon as you open the app.

**When you want to get from the first page to the home**
Tap **Back** at the bottom left. If there is no earlier page, the browser's home appears.

**When you want to change a long address**
Tap the address at the bottom and all of it is selected. Type to replace it, or tap once more to edit it.

**When you changed a setting and nothing happened**
If the settings screen says **Applies the next time you turn on HTTPS protection.**, turn the lock off and on. In Browser only, changes apply at once.

**When the same site is blocked on your computer**
Use [SecretDNS for Windows and macOS](https://github.com/kilhonet/SecretDNS). The words and settings are much the same.

**When you want to tell us about a site that won't open**
Send its address and your carrier under **Settings → Support**. A dot appears on the settings button when there is an answer.

### Frequently asked questions

#### How do I get past SNI blocking on my phone?

Get SecretDNS from Google Play and tap the lock. Tap OK in the connection request the first time, and blocked HTTPS sites open.

#### How do I open a website blocked by my ISP on Android?

Turn on the lock and try again. If a warning page keeps appearing, choose **DNS over HTTPS** under **Settings → DNS server** and turn the lock off and on.

#### How do I change DNS on Android?

In SecretDNS, check Cloudflare or Google under **Settings → DNS server** and turn on the lock. It applies to Wi-Fi and mobile data at once.

#### How do I use DNS over HTTPS on Android?

Choose **DNS over HTTPS** under **Settings → DNS server** and turn on the lock. Cloudflare is already selected.

#### How do I unblock sites without a VPN?

Turn on **Browser only** on the first screen and enter an address. The site opens in the app's own browser without a VPN connection.

#### Does SecretDNS slow down my internet?

Your traffic does not pass through an outside server, so the speed stays the same. Only the sites you list under Proxy go through a server in another country.

#### Does SecretDNS change my IP address?

It stays the same. Only the sites you list under Proxy are reached from an address in another country.

#### Is SecretDNS free?

Yes. You can get it from Google Play for free, with no account.

## Settings

![The settings screen with numbers](images/settings-en.webp)

Open it with the button at the top right of the first screen. Changes are saved at once.

| No. | Item | Description | Default |
|---|---|---|---|
| 1 | Notice | Appears when you change something while protection is on. Turn the lock off and on to apply it | — |
| 2 | DNS server | **Servers** or **DNS over HTTPS** | Servers |
| 3 | Check box | Checked servers are used | Cloudflare |
| 4 | Server name | Tap to change the name and address, or to delete it | — |
| 5 | Add server | Adds a new DNS server | — |
| 6 | SNI Config | **Fragment** or **Fragmentⓜ**. Used with the lock | Fragment |
| 7 | Domain box | One domain per line | Empty |
| 8 | Proxy | Domains that go through a server in another country | Empty |
| 9 | Support | Send a question or a wish and get an answer | — |
| 10 | Language | System, 22 languages | System |
| 11 | version | The version you are using | — |

## Requirements

- Android 7.0 or later
- Internet connection

## Updates

New versions come through Google Play. With automatic updates turned on in the store, you always have the latest version.

## License

SecretDNS is **freeware**. You can download and use it for free.

## Links

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS for PC (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Website: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
