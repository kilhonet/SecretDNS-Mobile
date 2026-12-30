# SecretDNS

**Kostenlose Android-App, die per SNI-Sperre blockierte HTTPS-Seiten mit einem Tipp öffnet. Ohne VPN-Server im Ausland, dafür mit verschlüsseltem DNS (DNS over HTTPS) und eigenem Browser.**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<picture><img src="assets/languages/de-active.svg" width="66" height="20" alt="Deutsch"></picture>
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
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=de)

> Dieses Dokument ist eine Übersetzung. Bei Abweichungen gilt die [koreanische Fassung](README.ko.md).

![Der Startbildschirm von SecretDNS mit eingeschaltetem Schloss, der eigene Browser mit grünem Schild und die Einstellungen mit ausgewähltem DNS over HTTPS](images/secretdns-de.webp)

## Überblick

Eine Website, die gestern noch problemlos aufging, endet heute mit „Die Verbindung wurde zurückgesetzt“ oder schickt dich auf eine Warnseite, nach der du nie gefragt hast. Denn auch bei HTTPS gehen die **DNS-Anfrage**, die die Adresse der Seite nachschlägt, und der **Name der Website (SNI)** am Anfang der Verbindung offen lesbar durchs Netz. Filtergeräte lesen mit und trennen die Verbindung.

SecretDNS umgeht diese Sperre mit **einem einzigen Schloss**. Solange es an ist, öffnet es blockierte Verbindungen nicht nur in Browsern wie Chrome, sondern auch in deinen anderen Apps. Dein Datenverkehr macht dabei keinen Umweg über einen Server im Ausland. Alles wird **auf deinem Handy erledigt**, deshalb bleiben Geschwindigkeit und IP-Adresse gleich. Das funktioniert mit LTE, 5G und WLAN.

Wenn du die Verbindung deines Handys lieber in Ruhe lassen willst, schalte **Nur Browser** ein. Dann gilt die Umgehung nur für die Seiten, die du im eigenen Browser der App öffnest.

## Funktionen

- **Ein Tipp genügt** — tippe auf das Schloss, um es einzuschalten, und noch einmal, um es auszuschalten. Ein Konto brauchst du nicht.
- **SNI-Sperren umgehen** — die Umgehung greift nur bei blockierten Verbindungen, alle anderen laufen wie gewohnt. Eine Seite, die einmal aufging, wird beim nächsten Mal sofort verbunden.
- **Seiten, die unberührt bleiben** — mehr als 160 Domains von Banken, Zahlungsdiensten, Portalen, Messengern, Shops, Schulen und Behörden werden nie angefasst.
- **DNS ändern und verschlüsseln** — nimm Cloudflare (1.1.1.1), Google (8.8.8.8) oder einen DNS-Server, den du selbst einträgst. Mit **DNS over HTTPS** werden deine DNS-Anfragen verschlüsselt.
- **Nur Browser** — surfe im eigenen Browser der App, ohne VPN-Verbindung. Mit Tabs, Favoriten und Suche über die Adressleiste.
- **Proxy** — nur die Domains auf deiner Liste laufen über einen Server in einem anderen Land. Gedacht für Seiten, die Besucher nach Land aussperren.
- **Kachel in den Schnelleinstellungen** — nach unten wischen und ein- oder ausschalten, ohne die App zu öffnen.
- **22 Sprachen**

## Download / Installation

[Bei Google Play laden](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=de)

Am Computer nimmst du [SecretDNS für Windows und macOS](https://github.com/kilhonet/SecretDNS). Die Seite dazu ist <https://kilho.net/secretdns>.

## Verwendung

### Erste Schritte

![1 auf das Schloss tippen und 2 in der Verbindungsanfrage auf OK tippen, dann wird das Schloss golden](images/start-de.webp)

1. Öffne SecretDNS und tippe auf das **Schloss** (1 im Bild).
2. Nur beim ersten Mal fragt Android, ob du eine VPN-Verbindung zulassen willst. Tippe auf **OK** (2). Die Berechtigung dient dazu, Verbindungen auf deinem Handy zu verarbeiten, nicht dazu, dich mit einem externen VPN-Server zu verbinden.
3. Wenn das Schloss hell golden leuchtet und **HTTPS-Schutz an** erscheint, bist du fertig. Oben auf dem Bildschirm taucht ein Schlüsselsymbol auf.
4. Geh zurück zum Startbildschirm und benutze Browser und Apps wie gewohnt. Der Schutz läuft weiter, auch wenn du die App schließt.

Zum Ausschalten tippst du noch einmal auf das Schloss.

### Startbildschirm der App

![Der Startbildschirm der App mit Nummern: 1 Einstellungen 2 Schloss 3 Status 4 Nur Browser](images/main-de.webp)

| Nr. | Element | Beschreibung |
|---|---|---|
| 1 | Einstellungen | DNS-Server, SNI-Einstellung, Proxy und Sprache ändern. Ein Punkt erscheint, wenn dir der Support geantwortet hat |
| 2 | Schloss | Schaltet den Schutz ein und aus. Golden, wenn er an ist, blass, wenn er aus ist |
| 3 | Status | **HTTPS-Schutz an** oder **HTTPS-Schutz aus** |
| 4 | Nur Browser | Statt des Schlosses den eigenen Browser der App benutzen. Ab dann startet die App direkt im Browser |

### Ein- und ausschalten, ohne die App zu öffnen

![1 in den Schnelleinstellungen auf Bearbeiten tippen, 2 die Kachel SecretDNS nach oben ziehen und 3 zum Einschalten auf die Kachel tippen](images/tile-de.webp)

1. Wische zweimal vom oberen Bildschirmrand nach unten, um die Schnelleinstellungen zu öffnen, und tippe auf **Bearbeiten** (der Stift, 1 im Bild). Bei manchen Handys steckt das in einem Menü.
2. Such **SecretDNS** und zieh es nach oben (2).
3. Ab jetzt schaltet jeder Tipp auf die Kachel ein oder aus (3).

Die Kachel funktioniert allein, sobald du das Schloss einmal in der App eingeschaltet hast. Wenn du Einstellungen änderst, schalte das Schloss in der App einmal aus und wieder ein. Dann benutzt auch die Kachel die neuen Einstellungen.

### Nur Browser

![1 Nur Browser einschalten, 2 eine Adresse eingeben oder 3 auf einen Favoriten tippen, und die Seite öffnet sich mit 4 einem grünen Schild](images/browser-de.webp)

Damit umgehst du Sperren nur im eigenen Browser der App, ohne VPN-Verbindung.

1. Schalte auf dem Startbildschirm der App **Nur Browser** ein (1 im Bild).
2. Gib unten eine Adresse oder Suchbegriffe ein (2) oder tippe auf einen Favoriten (3).
3. Die Seite öffnet sich. Ist der Schild vor der Adresse **grün**, wurde sie mit der Umgehung oder über den Proxy geöffnet (4). Ist er grau, wurde sie ganz normal geöffnet.

Um zum Schloss zurückzukehren, schalte **Nur Browser** auf der Startseite des Browsers aus.

![Die Startseite des Browsers und eine Seite mit Nummern: 1 Einstellungen 2 Favoriten 3 Nur Browser 4 Adressfeld 5 Tab-Liste 6 Zurück 7 Schild 8 Adresse 9 Neu laden 10 Tab-Liste](images/browser-home-de.webp)

| Nr. | Element | Beschreibung |
|---|---|---|
| 1 | Einstellungen | Öffnet die Einstellungen |
| 2 | Favoriten | Antippen zum Öffnen. **Gedrückt halten** zum Bearbeiten oder Löschen |
| 3 | Nur Browser | Ausschalten, um zum Schloss zurückzukehren |
| 4 | Adressfeld | Eine Adresse eingeben, um sie zu öffnen, oder Wörter, um mit Google zu suchen |
| 5 | Tab-Liste | Zeigt alle offenen Tabs |
| 6 | Zurück | Geht zur vorigen Seite. Auf der ersten Seite geht es zurück zur Startseite des Browsers. Gibt es eine Seite zum Vorwärtsgehen, erscheint daneben **›** |
| 7 | Schild | Zeigt den Status dieser Website und das Menü |
| 8 | Adresse | Antippen, um die Adresse zu ändern oder neu zu suchen |
| 9 | Neu laden | Wird beim Laden der Seite zu **×**, um es abzubrechen |
| 10 | Tab-Liste | Zeigt alle offenen Tabs |

Wenn du auf einer Seite nach unten scrollst, klappt die Leiste klein zusammen. Scroll nach oben oder tippe sie an, und sie ist wieder da.

![Das Schild-Menü und die Tab-Liste mit Nummern: 1 Status 2 Zu Favoriten hinzufügen 3 Teilen 4 Einstellungen 5 Tab 6 Tab schließen 7 Alle Tabs schließen 8 neuer Tab 9 fertig](images/browser-menu-de.webp)

| Nr. | Element | Beschreibung |
|---|---|---|
| 1 | Status | Die Farbe des Schilds und der Name dieser Website |
| 2 | Zu Favoriten hinzufügen | Legt diese Seite auf die Startseite. Ist sie schon dort, steht hier **Aus Favoriten entfernen** |
| 3 | Teilen | Öffnet das Teilen-Menü deines Handys |
| 4 | Einstellungen | Öffnet die Einstellungen |
| 5 | Tab | Antippen, um zu diesem Tab zu wechseln. Der Tab, in dem du gerade warst, hat einen blauen Rahmen |
| 6 | × | Schließt diesen Tab |
| 7 | ⋯ | **Alle Tabs schließen** |
| 8 | ＋ | Öffnet einen neuen Tab |
| 9 | ✓ | Zurück zu der Seite, auf der du warst |

Deine offenen Tabs sind auch nach dem Schließen der App noch da. Ein Browserverlauf wird nicht gespeichert.

### Favoriten bearbeiten

![1 einen Favoriten gedrückt halten, 2 Bearbeiten wählen, Name und Adresse ändern und 3 auf OK tippen](images/favorites-de.webp)

- **Hinzufügen** — öffne eine Seite und tippe auf den Schild → **Zu Favoriten hinzufügen**.
- **Ändern** — halte auf der Startseite einen Favoriten gedrückt und wähle **Bearbeiten**. Praktisch, um einen langen Titel zu kürzen.
- **Entfernen** — gedrückt halten und **Löschen** wählen.

### DNS-Server ändern

![1 DNS over HTTPS wählen, 2 auf DoH-Server hinzufügen tippen, 3 Name und Adresse eingeben und 4 auf OK tippen, und 5 der angehakte Server steht in der Liste](images/dns-de.webp)

Wähle die Methode unter **Einstellungen → DNS-Server**.

| Methode | Bedeutung | Anfangs angehakt |
|---|---|---|
| Server | Fragt die DNS-Server, die du auswählst (Standard) | Cloudflare (1.1.1.1) |
| DNS over HTTPS | Fragt mit verschlüsselten DNS-Anfragen | Cloudflare, cloudflare-dns.com |

Google steht auch schon in der Liste, du musst es nur anhaken. Jeden anderen Server kannst du selbst eintragen.

1. Wähle **Server** oder **DNS over HTTPS** (1 im Bild) und tippe auf die Zeile zum **Hinzufügen** darunter (2).
2. Gib **Name** und **Adresse 1** ein (3). **Adresse 2** ist eine Reserve und kann leer bleiben.
3. Tippe auf **OK** (4), und der Server steht in der Liste, schon angehakt (5).

| Methode | Beispiele für Adressen |
|---|---|
| Server | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Hakst du mehrere an, werden sie der Reihe nach von oben benutzt. Tippe in der Liste auf einen Namen, um ihn zu ändern oder zu löschen.

### SNI-Einstellung

![1 bei Fragment alle Seiten außer 2 denen auf deiner Liste; 3 bei Fragmentⓜ 4 nur die Seiten auf deiner Liste](images/sni-de.webp)

Hier legst du fest, für welche Seiten die Umgehung gilt, wenn du das Schloss benutzt. Schreib eine Domain pro Zeile.

| Methode | Die Domains auf deiner Liste |
|---|---|
| Fragment (Standard) | Sind von der Umgehung **ausgenommen**. Lass das Feld leer, um alle Seiten im Blick zu behalten und nur blockierte Verbindungen zu umgehen |
| Fragmentⓜ | Sind **die einzigen**, für die die Umgehung gilt. Alles andere geht unverändert hinaus |

`example.com` gilt auch für `www.example.com` und `m.example.com`. Alles nach `#` zählt als Notiz.

### Proxy

![1 eine Domain eingeben und 2 auf OK tippen, 3 sie steht in der Liste, und nur diese Seite öffnet sich über den Proxy](images/proxy-de.webp)

Manchmal sperrt die Website selbst Besucher nach Land aus. Trag so eine Seite unter **Einstellungen → Proxy → Domain hinzufügen** ein. Nur diese Domain läuft über einen Server in einem anderen Land, alles andere wird wie gewohnt direkt verbunden. Subdomains sind eingeschlossen, und wenn du eine ganze Adresse einfügst, bleibt nur die Domain übrig.

Das Schloss und Nur Browser benutzen dieselbe Liste.

### Praktische Situationen

**Wenn „Die Verbindung wurde zurückgesetzt“ erscheint**
Schalte das Schloss ein und lade die Seite neu. Hat eine SNI-Sperre die Verbindung getrennt, geht sie sofort auf.

**Wenn statt der Website eine Warnseite kommt**
Schalte das Schloss ein und versuch es noch einmal. Kommt wieder dieselbe Seite, stell **DNS-Server** auf **DNS over HTTPS** um und schalte das Schloss aus und wieder ein.

**Wenn eine Seite im WLAN zu Hause aufgeht, aber nicht mit mobilen Daten**
Jeder Anbieter sperrt auf seine Weise. Schalte das Schloss ein, während du mit mobilen Daten verbunden bist. LTE und 5G funktionieren beide.

**Im WLAN im Café oder Hotel**
Wähle **DNS over HTTPS** und schalte ein. Die DNS-Anfragen, die nach den einzelnen Seiten fragen, werden dann verschlüsselt.

**Wenn ein VPN übers Ausland quälend langsam ist**
SecretDNS macht keinen Umweg über einen Server im Ausland. Videos laufen in deiner normalen Geschwindigkeit.

**Wenn deine Banking-App dich wegen eines VPN im Ausland vermutet**
Deine IP-Adresse ändert sich nicht, du bist also weiterhin von zu Hause aus verbunden. Domains von Banken und Zahlungsdiensten sind von Anfang an von der Umgehung ausgenommen.

**Wenn du das Ein- und Ausschalten ständig vergisst**
Lass es einfach an. Es greift nur bei blockierten Verbindungen ein und hält sich sonst still.

**Wenn es schnell gehen soll, mit nur einem Daumen**
Leg die Kachel in die Schnelleinstellungen. Sobald eine Seite nicht aufgeht, wischst du nach unten und tippst einmal.

**Wenn du es auf dem Handy deiner Eltern einrichtest**
Schalte das Schloss einmal für sie ein und füg die Kachel hinzu. „Wenn was nicht aufgeht, hier tippen“ reicht als Schulung. Natürlich erklärst du es an den nächsten Feiertagen noch einmal.

**Wenn du an den Einstellungen deines Handys nichts ändern willst**
Schalte **Nur Browser** ein. Es kommt kein Fenster für die VPN-Berechtigung und kein Schlüsselsymbol.

**Wenn du schon eine andere VPN-App benutzt**
Lass dieses VPN an und nimm **Nur Browser**. Willst du lieber das Schloss benutzen, tippe auf **VPN-Einstellungen öffnen** und schalte zuerst das andere VPN aus.

**Wenn Spiele und andere Apps bleiben sollen, wie sie sind**
Mit **Nur Browser** betrifft es nur die Seiten, die du im Browser der App öffnest.

**Wenn nur eine einzige Seite nicht aufgeht**
Wähle **Fragmentⓜ** und trag nur diese Domain ein. Der Rest deines Internets bleibt unberührt.

**Wenn sich eine Seite nach dem Einschalten seltsam verhält**
Trag die Domain im Feld von **Fragment** ein und schalte das Schloss aus und wieder ein. Diese Seite wird dann unverändert verbunden.

**Wenn es heißt, die Seite sei in deinem Land nicht verfügbar (Fehler 451)**
Die Website sperrt nach Land. Füg ihre Domain bei **Proxy** hinzu, und nur diese Seite wird aus einem anderen Land aufgerufen.

**Wenn du auf Geschäftsreise an eine Ländersperre gerätst**
Mach es genauso und trag nur die gesperrte Seite bei **Proxy** ein. Karten und Messenger behalten ihre normale Geschwindigkeit.

**Wenn du dich fragst, ob die Umgehung wirklich läuft**
Schau bei Nur Browser auf den Schild vor der Adresse. Grün heißt, dass die Seite über die Umgehung oder den Proxy lief.

**Wenn du 1.1.1.1 statt des DNS deines Anbieters willst**
1.1.1.1 ist schon eingestellt. Schalte ein, und es gilt für WLAN und mobile Daten.

**Wenn du zu 8.8.8.8 wechseln willst**
Hake unter **Server** Google an und entferne das Häkchen bei Cloudflare.

**Wenn du zu Hause einen eigenen DNS-Server betreibst**
Trag seine IPv4-Adresse über **Server hinzufügen** ein und hake nur diesen an.

**Wenn du es leid bist, DNS für jedes WLAN einzeln einzustellen**
In den Einstellungen deines Handys trägst du ihn für jedes WLAN ein. In SecretDNS wählst du einmal, und es gilt für jede Verbindung.

**Wenn du den Artikel von heute Abend morgen zu Ende lesen willst**
Schließ einfach die App. Deine Tabs sind noch da. Und wenn es dreißig werden: SecretDNS verurteilt dich nicht.

**Wenn du viel zu viele Tabs hast**
Tippe in der Tab-Liste auf **⋯** und wähle **Alle Tabs schließen**. Gelesen hättest du sie sowieso nie.

**Wenn sich deine Lieblingsseite wie eine App öffnen soll**
Füg sie zu den Favoriten hinzu und kürze den Namen. Sie steht auf der Startseite, sobald du die App öffnest.

**Wenn du von der ersten Seite zur Startseite willst**
Tippe unten links auf **Zurück**. Gibt es keine vorige Seite, erscheint die Startseite des Browsers.

**Wenn du eine lange Adresse ändern willst**
Tippe unten auf die Adresse, und sie wird ganz markiert. Tippe los, um sie zu ersetzen, oder tippe sie noch einmal an, um sie zu bearbeiten.

**Wenn du eine Einstellung geändert hast und nichts passiert**
Steht in den Einstellungen **Wird beim nächsten Einschalten des HTTPS-Schutzes übernommen.**, schalte das Schloss aus und wieder ein. Bei Nur Browser gelten Änderungen sofort.

**Wenn dieselbe Seite auch am Computer gesperrt ist**
Nimm [SecretDNS für Windows und macOS](https://github.com/kilhonet/SecretDNS). Begriffe und Einstellungen sind weitgehend dieselben.

**Wenn du uns eine Seite melden willst, die nicht aufgeht**
Schick uns ihre Adresse und deinen Anbieter unter **Einstellungen → Support**. Sobald eine Antwort da ist, erscheint ein Punkt an der Einstellungen-Taste.

### Häufige Fragen

#### Wie kann ich eine SNI-Sperre auf dem Handy umgehen?

Lade SecretDNS bei Google Play und tippe auf das Schloss. Tippe beim ersten Mal in der Verbindungsanfrage auf OK, und gesperrte HTTPS-Seiten gehen auf.

#### Wie kann ich auf Android gesperrte Seiten öffnen, die mein Internetanbieter blockiert?

Schalte das Schloss ein und versuch es noch einmal. Erscheint weiterhin eine Warnseite, wähle **DNS over HTTPS** unter **Einstellungen → DNS-Server** und schalte das Schloss aus und wieder ein.

#### Wie kann ich auf Android den DNS-Server ändern?

Hake in SecretDNS unter **Einstellungen → DNS-Server** Cloudflare oder Google an und schalte das Schloss ein. Das gilt für WLAN und mobile Daten zugleich.

#### Wie nutze ich DNS over HTTPS auf Android?

Wähle **DNS over HTTPS** unter **Einstellungen → DNS-Server** und schalte das Schloss ein. Cloudflare ist schon ausgewählt.

#### Wie kann ich gesperrte Websites ohne VPN öffnen?

Schalte auf dem Startbildschirm der App **Nur Browser** ein und gib eine Adresse ein. Die Seite öffnet sich im eigenen Browser der App, ohne VPN-Verbindung.

#### Macht SecretDNS mein Internet langsamer?

Dein Datenverkehr läuft nicht über einen externen Server, die Geschwindigkeit bleibt also gleich. Nur die Seiten, die du unter Proxy einträgst, laufen über einen Server in einem anderen Land.

#### Ändert SecretDNS meine IP-Adresse?

Sie bleibt gleich. Nur die Seiten, die du unter Proxy einträgst, werden mit einer Adresse aus einem anderen Land aufgerufen.

#### Ist SecretDNS kostenlos?

Ja. Du bekommst es kostenlos bei Google Play, ganz ohne Konto.

## Einstellungen

![Die Einstellungen mit Nummern](images/settings-de.webp)

Du öffnest sie über die Taste oben rechts auf dem Startbildschirm der App. Änderungen werden sofort gespeichert.

| Nr. | Element | Beschreibung | Standard |
|---|---|---|---|
| 1 | Hinweis | Erscheint, wenn du bei eingeschaltetem Schutz etwas änderst. Schalte das Schloss aus und wieder ein, damit es gilt | — |
| 2 | DNS-Server | **Server** oder **DNS over HTTPS** | Server |
| 3 | Kontrollkästchen | Angehakte Server werden benutzt | Cloudflare |
| 4 | Servername | Antippen, um Name und Adresse zu ändern oder ihn zu löschen | — |
| 5 | Server hinzufügen | Fügt einen neuen DNS-Server hinzu | — |
| 6 | SNI-Einstellung | **Fragment** oder **Fragmentⓜ**. Gilt für das Schloss | Fragment |
| 7 | Domain-Feld | Eine Domain pro Zeile | Leer |
| 8 | Proxy | Domains, die über einen Server in einem anderen Land laufen | Leer |
| 9 | Support | Schick eine Frage oder einen Wunsch und bekomm eine Antwort | — |
| 10 | Sprache | System, 22 Sprachen | System |
| 11 | version | Die Version, die du benutzt | — |

## Voraussetzungen

- Android 7.0 oder neuer
- Internetverbindung

## Updates

Neue Versionen kommen über Google Play. Sind dort automatische Updates eingeschaltet, hast du immer die neueste Version.

## Lizenz

SecretDNS ist **Freeware**. Du kannst es kostenlos herunterladen und benutzen.

## Links

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS für PC (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Website: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
