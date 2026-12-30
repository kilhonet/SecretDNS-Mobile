# SecretDNS

**免費的 Android App：因 SNI 封鎖而打不開的 HTTPS 網站，點一下就能開。不必繞到國外的 VPN 伺服器，還內建 DNS 加密（DNS over HTTPS）和專用瀏覽器。**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<picture><img src="assets/languages/zh-TW-active.svg" width="66" height="20" alt="繁體中文"></picture>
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
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=zh_TW)

> 本文件為譯文。如有出入，以[韓文版](README.ko.md)為準。

![已開啟保護的 SecretDNS 起始畫面、顯示綠色盾牌的內建瀏覽器，以及選了 DNS over HTTPS 的設定畫面](images/secretdns-zh-TW.webp)

## 簡介

昨天還開得好好的網站，今天卻只剩一句「連線已重設」，不然就是莫名其妙跳到警告頁面。就算是 HTTPS 連線，查詢網站位址的 **DNS 查詢**和連線一開始的**網站名稱（SNI）** 還是會直接曝露在外，過濾設備看到之後就把連線切斷。

SecretDNS 只靠**一個鎖頭按鈕**就能繞過這種封鎖。開啟之後，不只 Chrome 這類瀏覽器，其他 App 裡被擋掉的連線也會自動打通。你的流量不會繞到國外的伺服器，全部**在手機裡處理**，所以網速和 IP 位址都不變。4G、5G 和 Wi-Fi 都能用。

如果不想動到手機本身的連線，就開啟**僅瀏覽器**。這樣只有在 App 內建瀏覽器裡開啟的網站才會繞過封鎖。

## 主要功能

- **一點就開** — 點鎖頭開啟，再點一次關閉。不用註冊帳號。
- **繞過 SNI 封鎖** — 只對被封鎖的連線進行繞過，其他照常送出。成功開過一次的網站，下次就直接連線。
- **完全不碰的網站** — 銀行、支付、入口網站、通訊軟體、購物、學校、政府機關等 160 多個網域，從一開始就不處理。
- **更改 DNS 與 DNS 加密** — 可以用 Cloudflare（1.1.1.1）、Google（8.8.8.8）或自己輸入的 DNS 伺服器。選擇 **DNS over HTTPS**，DNS 查詢就會加密。
- **僅瀏覽器** — 不建立 VPN 連線，只用 App 內建的瀏覽器上網。有標籤頁、個人收藏，也能在網址列搜尋。
- **代理伺服器** — 只有你列出的網域會經過其他國家的伺服器。適合用來開啟會依國家擋人的網站。
- **快捷設定方塊** — 從螢幕頂端往下滑，不開 App 就能開啟或關閉。
- **22 種語言**

## 下載 / 安裝

[在 Google Play 下載](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=zh_TW)

在電腦上請使用 [Windows 與 macOS 版 SecretDNS](https://github.com/kilhonet/SecretDNS)。介紹頁面是 <https://kilho.net/secretdns>。

## 使用方法

### 第一次使用

![1 點鎖頭，2 在連線要求中點確定，鎖頭就會變成金色](images/start-zh-TW.webp)

1. 開啟 SecretDNS，點一下**鎖頭**（圖中的 1）。
2. 只有第一次，Android 會詢問是否允許 VPN 連線。點**確定**（2）。這項權限是用來在手機裡處理連線，並不是要連到外部的 VPN 伺服器。
3. 鎖頭變成亮金色，並顯示 **HTTPS 保護已開啟**，就完成了。螢幕頂端會出現鑰匙圖示。
4. 回到手機主畫面，照常使用瀏覽器和其他 App。關閉 App 之後，保護仍會持續。

要關閉時，再點一次鎖頭。

### 起始畫面

![標上編號的起始畫面：1 設定 2 鎖頭 3 狀態 4 僅瀏覽器](images/main-zh-TW.webp)

| 編號 | 項目 | 說明 |
|---|---|---|
| 1 | 設定 | 更改 DNS 伺服器、SNI 設定、代理伺服器和語言。客服回覆時會出現小圓點 |
| 2 | 鎖頭 | 開啟或關閉保護。開啟時是金色，關閉時變暗 |
| 3 | 狀態 | **HTTPS 保護已開啟**或 **HTTPS 保護已關閉** |
| 4 | 僅瀏覽器 | 不用鎖頭，改用 App 內建的瀏覽器。之後開啟 App 會直接進入瀏覽器 |

### 不開 App 也能開啟和關閉

![1 在快捷設定點編輯，2 把 SecretDNS 方塊往上拖，3 點方塊就能開啟](images/tile-zh-TW.webp)

1. 從螢幕頂端往下滑兩次，展開快捷設定，再點**編輯**（鉛筆圖示，圖中的 1）。有些手機是放在選單裡。
2. 找到 **SecretDNS**，把它往上拖（2）。
3. 之後每點一次方塊，就會開啟或關閉（3）。

只要在 App 裡用鎖頭開啟過一次，之後光靠方塊就能使用。如果改了設定，請在 App 裡把保護關掉再開一次，方塊也會跟著用新設定。

### 僅瀏覽器

![1 開啟僅瀏覽器，2 輸入位址或 3 點個人收藏，網站就會開啟並顯示 4 綠色盾牌](images/browser-zh-TW.webp)

不使用 VPN 連線，只在 App 內建的瀏覽器裡繞過封鎖。

1. 在起始畫面開啟**僅瀏覽器**（圖中的 1）。
2. 在下方輸入網址或搜尋字詞（2），或點一下個人收藏（3）。
3. 網頁就會開啟。網址前面的盾牌如果是**綠色**，代表這個網站是繞過封鎖或經由代理伺服器開啟的（4）。灰色則代表照常開啟。

要回到鎖頭畫面，在瀏覽器首頁關閉**僅瀏覽器**就行了。

![標上編號的瀏覽器首頁和網頁：1 設定 2 個人收藏 3 僅瀏覽器 4 網址列 5 標籤頁清單 6 上一頁 7 盾牌 8 位址 9 重新載入 10 標籤頁清單](images/browser-home-zh-TW.webp)

| 編號 | 項目 | 說明 |
|---|---|---|
| 1 | 設定 | 開啟設定畫面 |
| 2 | 個人收藏 | 點一下就開啟。**長按**可以編輯或刪除 |
| 3 | 僅瀏覽器 | 關閉後回到鎖頭畫面 |
| 4 | 網址列 | 輸入網址就直接開啟，輸入字詞則用 Google 搜尋 |
| 5 | 標籤頁清單 | 顯示所有開啟的標籤頁 |
| 6 | 上一頁 | 回到前一個網頁。在第一頁時會回到瀏覽器首頁。如果有下一頁可以前進，旁邊會出現 **›** |
| 7 | 盾牌 | 顯示目前網站的狀態和選單 |
| 8 | 位址 | 點一下可以修改網址或重新搜尋 |
| 9 | 重新載入 | 網頁載入時會變成 **×** ，點一下就停止 |
| 10 | 標籤頁清單 | 顯示所有開啟的標籤頁 |

網頁往下捲時，下方的列會縮成小小一條。往上捲或點它一下，就會再展開。

![標上編號的盾牌選單和標籤頁清單：1 狀態 2 加入個人收藏 3 分享 4 設定 5 標籤頁 6 關閉標籤頁 7 關閉所有標籤頁 8 新增標籤頁 9 完成](images/browser-menu-zh-TW.webp)

| 編號 | 項目 | 說明 |
|---|---|---|
| 1 | 狀態 | 盾牌顏色和目前網站的名稱 |
| 2 | 加入個人收藏 | 把目前的網頁放到首頁。如果已經加過，這一項會變成**從個人收藏中移除** |
| 3 | 分享 | 開啟手機的分享選單 |
| 4 | 設定 | 開啟設定畫面 |
| 5 | 標籤頁 | 點一下就切換到那一頁。剛才在看的標籤頁會有藍色外框 |
| 6 | × | 關閉該標籤頁 |
| 7 | ⋯ | **關閉所有標籤頁** |
| 8 | ＋ | 開啟新的標籤頁 |
| 9 | ✓ | 回到剛才在看的網頁 |

關閉 App 之後，開著的標籤頁還是會留著。不會保留瀏覽紀錄。

### 編輯個人收藏

![1 長按個人收藏，2 選擇編輯，修改名稱和位址後 3 點確定](images/favorites-zh-TW.webp)

- **加入** — 開啟網頁，點盾牌 → **加入個人收藏**。
- **修改** — 在首頁長按個人收藏，選擇**編輯**。標題太長時，改短一點很方便。
- **移除** — 長按後選擇**刪除**。

### 更改 DNS 伺服器

![1 選擇 DNS over HTTPS，2 點新增 DoH 伺服器，3 輸入名稱和位址，4 點確定，5 已勾選的伺服器就出現在清單裡](images/dns-zh-TW.webp)

在**設定 → DNS 伺服器**選擇方式。

| 方式 | 意思 | 一開始勾選的伺服器 |
|---|---|---|
| 指定伺服器 | 向你選的 DNS 伺服器查詢（預設） | Cloudflare (1.1.1.1) |
| DNS over HTTPS | 把 DNS 查詢加密後再送出 | Cloudflare, cloudflare-dns.com |

Google 也在清單裡，勾選就能用。其他伺服器可以自己輸入。

1. 選擇**指定伺服器**或 **DNS over HTTPS**（圖中的 1），再點下方的**新增**那一列（2）。
2. 輸入**名稱**和**位址 1**（3）。**位址 2** 是備用的，可以留白。
3. 點**確定**（4），伺服器就會以勾選狀態加入清單（5）。

| 方式 | 位址範例 |
|---|---|
| 指定伺服器 | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

勾選多個時，會由上往下依序使用。點清單裡的名稱，就能修改或刪除。

### SNI 設定

![1 選擇分段時，2 除了列出的網站以外全部套用；3 選擇分段ⓜ時，4 只套用到列出的網站](images/sni-zh-TW.webp)

用鎖頭開啟保護時，在這裡決定哪些網站要繞過封鎖。一行輸入一個網域。

| 方式 | 你列出的網域 |
|---|---|
| 分段（預設） | **不會**繞過。留白的話，會留意所有網站，只繞過被封鎖的連線 |
| 分段ⓜ | **只有這些**會繞過。其他一律原樣送出 |

輸入 `example.com`，也會包含 `www.example.com` 和 `m.example.com`。`#` 後面的文字會當成備註。

### 代理伺服器

![1 輸入網域，2 點確定，3 網域加入清單，只有那個網站會經由代理伺服器開啟](images/proxy-zh-TW.webp)

有時候是網站自己依國家擋人。這種網站請到**設定 → 代理伺服器 → 新增網域**加入。只有那個網域會經過其他國家的伺服器，其他照常直接連線。子網域也包含在內；就算貼上整串網址，也只會留下網域。

鎖頭和「僅瀏覽器」共用同一份清單。

### 這種時候這樣用

**出現「連線已重設」時**
開啟保護，再重新載入網頁。如果是 SNI 封鎖切斷了連線，馬上就能打開。

**網站變成警告頁面時**
開啟保護後再試一次。如果還是同一個頁面，把 **DNS 伺服器**改成 **DNS over HTTPS**，再把保護關掉重開。

**家裡 Wi-Fi 打得開，用行動網路卻打不開時**
每家電信業者的封鎖方式都不一樣。在使用行動數據的狀態下開啟保護就行，4G 和 5G 都可以。

**在咖啡廳或飯店用 Wi-Fi 時**
選擇 **DNS over HTTPS** 並開啟保護。查詢各網站的 DNS 查詢就會加密。

**國外 VPN 慢到讓人崩潰時**
SecretDNS 不會繞到國外的伺服器。看影片也是原本的速度。

**開了 VPN，銀行 App 以為你人在國外時**
IP 位址不會變，所以還是從國內連線。銀行和支付的網域一開始就排除在外，不會繞過。

**老是忘記開或關時**
一直開著就好。它只處理被封鎖的連線，其他時候安安靜靜。

**想用一根大拇指快速開啟時**
把方塊放進快捷設定。網站打不開的瞬間，往下滑、點一下就好。

**幫爸媽的手機裝好時**
先幫他們開啟一次，再把方塊放進快捷設定。教學只要一句：「打不開就按這個。」當然，下次過年回家你還是得再教一遍。

**不想動手機設定時**
開啟**僅瀏覽器**。不會跳出 VPN 授權視窗，也不會有鑰匙圖示。

**已經在用其他 VPN App 時**
讓那個 VPN 繼續開著，使用**僅瀏覽器**就行。如果想用鎖頭，請點**開啟 VPN 設定**，先把另一個 VPN 關掉。

**不想影響遊戲和其他 App 時**
使用**僅瀏覽器**，就只有在 App 內建瀏覽器裡開啟的網站會受影響。

**只有一個網站打不開時**
選擇 **分段ⓜ** ，只列出那個網域。其他上網完全不受影響。

**開啟之後某個網站怪怪的時**
在**分段**的欄位裡輸入那個網域，再把保護關掉重開。那個網站就會原樣送出。

**網頁說「你所在的國家/地區無法瀏覽」（錯誤 451）時**
這是網站依國家擋人。把網域加到**代理伺服器**，就只有那個網站會從其他國家連過去。

**到國外出差碰到地區限制時**
做法一樣，只把被擋的網站加到**代理伺服器**。地圖和通訊軟體維持原本的速度。

**想知道到底有沒有繞過時**
在「僅瀏覽器」裡看網址前面的盾牌。綠色代表這個網站繞過了封鎖，或是經過了代理伺服器。

**想用 1.1.1.1 取代電信業者的 DNS 時**
預設就是 1.1.1.1。開啟保護後，Wi-Fi 和行動數據都會套用。

**手機 DNS 想改成 8.8.8.8 時**
在**指定伺服器**勾選 Google，並取消勾選 Cloudflare。

**家裡自己架了 DNS 伺服器時**
用**新增伺服器**輸入它的 IPv4 位址，然後只勾選那一個。

**懶得每個 Wi-Fi 都重設一次 DNS 時**
手機的設定要每個 Wi-Fi 各填一次。在 SecretDNS 只要選一次，所有連線都會套用。

**今晚沒看完的文章想明天再看時**
直接關掉 App 就好，標籤頁都會留著。就算累積到三十個，SecretDNS 也不會唸你。

**標籤頁多到爆時**
在標籤頁清單點 **⋯** ，選擇**關閉所有標籤頁**。反正那些文章你本來就不會看。

**想讓常去的網站像 App 一樣打開時**
加入個人收藏，再把名稱改短。一打開 App 就在首頁等你。

**想從第一頁回到首頁時**
點左下角的**上一頁**。如果前面沒有網頁了，就會出現瀏覽器首頁。

**想修改一長串網址時**
點下方的網址，就會全部選取。直接輸入就是新網址，再點一次則可以修改原本的網址。

**改了設定卻沒反應時**
如果設定畫面顯示**再次開啟 HTTPS 保護後生效。**，請把保護關掉重開。在「僅瀏覽器」裡，更改會馬上套用。

**電腦上同一個網站也被封鎖時**
請使用 [Windows 與 macOS 版 SecretDNS](https://github.com/kilhonet/SecretDNS)。用語和設定都差不多。

**想告訴我們哪個網站打不開時**
到**設定 → 聯絡客服**，寫下網址和你的電信業者傳給我們。有回覆時，設定按鈕上會出現小圓點。

### 常見問題

#### 手機上要怎麼繞過 SNI 封鎖？

從 Google Play 下載 SecretDNS，點一下鎖頭。第一次在連線要求中點「確定」，被封鎖的 HTTPS 網站就打得開了。

#### Android 手機上網站被封鎖，如何解除？

開啟保護後再試一次。如果警告頁面還是一直出現，到**設定 → DNS 伺服器**選擇 **DNS over HTTPS**，再把保護關掉重開。

#### Android 手機的 DNS 設定要怎麼更改？

在 SecretDNS 的**設定 → DNS 伺服器**勾選 Cloudflare 或 Google，再開啟保護。Wi-Fi 和行動數據會一次套用。

#### Android 要怎麼用 DNS 加密（DNS over HTTPS）？

到**設定 → DNS 伺服器**選擇 **DNS over HTTPS**，再開啟保護。Cloudflare 已經預先選好了。

#### 不用 VPN，要怎麼打開被封鎖的網站？

在起始畫面開啟**僅瀏覽器**，輸入網址。網站會在 App 內建的瀏覽器裡開啟，不會建立 VPN 連線。

#### 用 SecretDNS 網速會變慢嗎？

流量不會經過外部伺服器，所以速度不變。只有列在「代理伺服器」的網站會經過其他國家的伺服器。

#### 用 SecretDNS 會改變 IP 位址嗎？

不會變。只有列在「代理伺服器」的網站，會以其他國家的位址連線。

#### SecretDNS 是免費的嗎？

是的。可以從 Google Play 免費下載，也不用註冊帳號。

## 設定

![標上編號的設定畫面](images/settings-zh-TW.webp)

用起始畫面右上角的按鈕開啟。更改後會立即儲存。

| 編號 | 項目 | 說明 | 預設值 |
|---|---|---|---|
| 1 | 提示 | 在保護開啟時更改設定就會出現。把保護關掉重開後生效 | — |
| 2 | DNS 伺服器 | **指定伺服器**或 **DNS over HTTPS** | 指定伺服器 |
| 3 | 核取方塊 | 使用已勾選的伺服器 | Cloudflare |
| 4 | 伺服器名稱 | 點一下可以修改名稱和位址，或是刪除 | — |
| 5 | 新增伺服器 | 加入新的 DNS 伺服器 | — |
| 6 | SNI 設定 | **分段**或 **分段ⓜ** 。用鎖頭開啟時使用 | 分段 |
| 7 | 網域欄位 | 一行一個網域 | 空白 |
| 8 | 代理伺服器 | 要經過其他國家伺服器的網域 | 空白 |
| 9 | 聯絡客服 | 傳送問題或建議，並收到回覆 | — |
| 10 | 語言 | 系統、22 種語言 | 系統 |
| 11 | version | 目前使用的版本 | — |

## 系統需求

- Android 7.0 以上
- 網路連線

## 更新

新版本透過 Google Play 發布。在商店開啟自動更新，就能一直使用最新版本。

## 授權

SecretDNS 是**免費軟體**，可以免費下載和使用。

## 連結

- Google Play：<https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- 電腦版 SecretDNS（Windows · macOS）：<https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- 網站：<https://kilho.net>
- 論壇：<https://kilho.top/forum/qna>
- X (Twitter)：<https://www.twitter.com/kilhonet>

© KILHO.NET
