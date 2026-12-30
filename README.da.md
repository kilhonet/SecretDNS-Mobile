# SecretDNS

**Gratis Android-app, der med ét tryk åbner blokerede hjemmesider med HTTPS, som sidder fast i SNI-blokering. Ingen VPN-server i udlandet, og krypteret DNS (DNS over HTTPS) og en indbygget browser følger med.**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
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
<picture><img src="assets/languages/da-active.svg" width="66" height="20" alt="Dansk"></picture>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=da)

> Dette dokument er en oversættelse. Ved forskelle gælder den [koreanske version](README.ko.md).

![Startskærmen i SecretDNS med låsen slået til, den indbyggede browser med et grønt skjold og indstillingerne med DNS over HTTPS valgt](images/secretdns-da.webp)

## Overblik

En hjemmeside, der åbnede fint i går, ender i dag med "Forbindelsen blev nulstillet" eller sender dig til en advarselsside, du aldrig har bedt om. Selv med HTTPS sendes **DNS-forespørgslen**, der slår sidens adresse op, og **webstedets navn (SNI)** i starten af forbindelsen helt åbent, og filtreringsudstyr læser dem for at afbryde forbindelsen.

SecretDNS kommer forbi den blokering med **én enkelt lås**. Når den er slået til, åbnes blokerede forbindelser ikke kun i browsere som Chrome, men også i dine andre apps. Din trafik sendes ikke rundt via en server i udlandet. Alt **håndteres på telefonen**, så hastigheden og IP-adressen forbliver de samme. Det virker på LTE, 5G og wi-fi.

Vil du hellere lade telefonens forbindelse være i fred, så slå **Kun browser** til. Så omgås blokeringen kun for de sider, du åbner i appens egen browser.

## Funktioner

- **Ét tryk** — tryk på låsen for at slå til, tryk igen for at slå fra. Ingen konto nødvendig.
- **Forbi SNI-blokering** — omgåelsen bruges kun på blokerede forbindelser, og resten sendes som normalt. Når en side først har åbnet sig, oprettes forbindelsen direkte næste gang.
- **Sider, der får lov at være i fred** — mere end 160 domæner til bank, betaling, portaler, beskeder, shopping, skoler og det offentlige bliver aldrig rørt.
- **Skift DNS, og krypter den** — brug Cloudflare (1.1.1.1), Google (8.8.8.8) eller en DNS-server, du selv angiver. Vælg **DNS over HTTPS**, så krypteres dine DNS-forespørgsler.
- **Kun browser** — surf i appens egen browser, uden VPN-forbindelse. Den har faner, favoritter og søgning fra adressefeltet.
- **Proxy** — kun de domæner, du angiver, går via en server i et andet land. Brug det til sider, der blokerer besøgende efter land.
- **Felt i Kvikmenuen** — stryg ned, og slå til eller fra uden at åbne appen.
- **22 sprog**

## Download / Installation

[Hent på Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=da)

På computeren bruger du [SecretDNS til Windows og macOS](https://github.com/kilhonet/SecretDNS). Dens side er <https://kilho.net/secretdns>.

## Brug

### Kom i gang

![1 tryk på låsen, og 2 tryk på OK i anmodningen om forbindelse, så lyser låsen i guld](images/start-da.webp)

1. Åbn SecretDNS, og tryk på **låsen** (1 på billedet).
2. Kun første gang spørger Android, om en VPN-forbindelse skal tillades. Tryk på **OK** (2). Tilladelsen bruges til at håndtere forbindelser på telefonen, ikke til at oprette forbindelse til en ekstern VPN-server.
3. Når låsen lyser i guld, og du ser **HTTPS-beskyttelse til**, er du færdig. Et nøglesymbol vises øverst på skærmen.
4. Gå tilbage til telefonens startskærm, og brug din browser og dine apps som normalt. Beskyttelsen fortsætter, når du har lukket appen.

Tryk på låsen igen for at slå fra.

### Startskærmen

![Startskærmen med tal: 1 indstillinger 2 lås 3 status 4 Kun browser](images/main-da.webp)

| Nr. | Element | Beskrivelse |
|---|---|---|
| 1 | Indstillinger | Skift DNS-server, SNI-indstillinger, proxy og sprog. En prik vises, når Support har svaret dig |
| 2 | Lås | Slår beskyttelsen til og fra. Guld, når den er slået til, bleg, når den er slået fra |
| 3 | Status | **HTTPS-beskyttelse til** eller **HTTPS-beskyttelse fra** |
| 4 | Kun browser | Brug appens egen browser i stedet for låsen. Fra da af åbner appen direkte i browseren |

### Slå til og fra uden at åbne appen

![1 tryk på Rediger i Kvikmenuen, 2 træk feltet SecretDNS op, og 3 tryk på feltet for at slå til](images/tile-da.webp)

1. Stryg ned to gange fra toppen af skærmen for at åbne Kvikmenuen, og tryk på **Rediger** (blyanten, 1 på billedet). På nogle telefoner ligger det i en menu.
2. Find **SecretDNS**, og træk det op (2).
3. Fra nu af slår hvert tryk på feltet til eller fra (3).

Feltet virker på egen hånd, når du har slået låsen til i appen én gang. Hvis du ændrer indstillingerne, så slå låsen fra og til i appen én gang. Så bruger feltet også de nye indstillinger.

### Kun browser

![1 slå Kun browser til, 2 indtast en adresse, eller 3 tryk på en favorit, så åbner siden med 4 et grønt skjold](images/browser-da.webp)

Det her kommer kun forbi blokeringen i appens egen browser, uden VPN-forbindelse.

1. Slå **Kun browser** til på startskærmen (1 på billedet).
2. Indtast en adresse eller søgeord nederst (2), eller tryk på en favorit (3).
3. Siden åbner. Hvis skjoldet foran adressen er **grønt**, blev siden åbnet med omgåelsen eller via proxyen (4). Er det gråt, åbnede siden som normalt.

Du kommer tilbage til låsen ved at slå **Kun browser** fra på browserens startside.

![Browserens startside og en webside med tal: 1 indstillinger 2 favoritter 3 Kun browser 4 adressefelt 5 faneliste 6 tilbage 7 skjold 8 adresse 9 genindlæs 10 faneliste](images/browser-home-da.webp)

| Nr. | Element | Beskrivelse |
|---|---|---|
| 1 | Indstillinger | Åbner indstillingerne |
| 2 | Favoritter | Tryk for at åbne. **Hold fingeren nede** for at redigere eller slette |
| 3 | Kun browser | Slå fra for at gå tilbage til låsen |
| 4 | Adressefelt | Indtast en adresse for at åbne den, eller ord for at søge på Google |
| 5 | Faneliste | Viser alle dine åbne faner |
| 6 | Tilbage | Går til forrige side. På den første side kommer du til browserens startside. Når der er en side at gå frem til, vises **›** ved siden af |
| 7 | Skjold | Viser sidens status og menuen |
| 8 | Adresse | Tryk for at ændre adressen eller starte en ny søgning |
| 9 | Genindlæs | Bliver til **×**, mens siden indlæses, så du kan stoppe |
| 10 | Faneliste | Viser alle dine åbne faner |

Når du ruller ned på en side, folder linjen sig sammen. Rul op, eller tryk på den for at få den tilbage.

![Skjoldmenuen og fanelisten med tal: 1 status 2 Føj til favoritter 3 Del 4 Indstillinger 5 fane 6 luk fane 7 Luk alle faner 8 ny fane 9 færdig](images/browser-menu-da.webp)

| Nr. | Element | Beskrivelse |
|---|---|---|
| 1 | Status | Skjoldets farve og webstedets navn |
| 2 | Føj til favoritter | Lægger siden på startsiden. Er den der allerede, bliver punktet til **Fjern fra favoritter** |
| 3 | Del | Åbner telefonens delingsmenu |
| 4 | Indstillinger | Åbner indstillingerne |
| 5 | Fane | Tryk for at gå til fanen. Den fane, du var på, har en blå ramme |
| 6 | × | Lukker den fane |
| 7 | ⋯ | **Luk alle faner** |
| 8 | ＋ | Åbner en ny fane |
| 9 | ✓ | Går tilbage til den side, du var på |

Dine åbne faner er der stadig, når du har lukket appen. Der gemmes ingen browserhistorik.

### Rediger favoritter

![1 hold fingeren på en favorit, 2 vælg Rediger, ret navn og adresse, og 3 tryk på OK](images/favorites-da.webp)

- **Tilføj** — åbn en side, og tryk på skjoldet → **Føj til favoritter**.
- **Ret** — hold fingeren på en favorit på startsiden, og vælg **Rediger**. Praktisk til at forkorte en lang titel.
- **Fjern** — hold fingeren på den, og vælg **Slet**.

### Skift DNS-server

![1 vælg DNS over HTTPS, 2 tryk på Tilføj DoH-server, 3 indtast navn og adresse, og 4 tryk på OK, så er 5 den markerede server på listen](images/dns-da.webp)

Vælg metode under **Indstillinger → DNS-server**.

| Metode | Betydning | Markeret fra start |
|---|---|---|
| Servere | Spørger de DNS-servere, du vælger (standard) | Cloudflare (1.1.1.1) |
| DNS over HTTPS | Spørger med krypterede DNS-forespørgsler | Cloudflare, cloudflare-dns.com |

Google er også på listen, så den skal du bare markere. Andre servere kan du selv indtaste.

1. Vælg **Servere** eller **DNS over HTTPS** (1 på billedet), og tryk på rækken **Tilføj** nedenunder (2).
2. Indtast **Navn** og **Adresse 1** (3). **Adresse 2** er en reserve og kan være tom.
3. Tryk på **OK** (4), så føjes serveren til listen, allerede markeret (5).

| Metode | Eksempler på adresser |
|---|---|
| Servere | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Markerer du flere, bruges de i rækkefølge oppefra. Tryk på et navn på listen for at ændre eller slette det.

### SNI-indstillinger

![1 med Fragment alle undtagen 2 de sider, du angiver; 3 med Fragmentⓜ 4 kun de sider, du angiver](images/sni-da.webp)

Her bestemmer du, hvilke sider der får omgåelsen, når du bruger låsen. Indtast ét domæne pr. linje.

| Metode | De domæner, du angiver |
|---|---|
| Fragment (standard) | **Holdes uden for** omgåelsen. Lad feltet være tomt for at holde øje med alle sider og kun omgå blokerede forbindelser |
| Fragmentⓜ | Er **de eneste**, der får omgåelsen. Alt andet sendes, som det er |

Skriver du `example.com`, dækker det også `www.example.com` og `m.example.com`. Alt efter `#` regnes som en note.

### Proxy

![1 indtast et domæne, og 2 tryk på OK, 3 det føjes til listen, og kun den side åbner via proxyen](images/proxy-da.webp)

Nogle gange er det webstedet selv, der blokerer besøgende efter land. Tilføj sådan en side under **Indstillinger → Proxy → Tilføj domæne**. Kun det domæne går via en server i et andet land, og alt andet forbinder direkte som normalt. Underdomæner er med, og indsætter du en hel adresse, beholdes kun domænet.

Låsen og Kun browser bruger den samme liste.

### Nyttigt i forskellige situationer

**Når du ser "Forbindelsen blev nulstillet"**
Slå låsen til, og genindlæs siden. Hvis det var SNI-blokering, der afbrød forbindelsen, åbner den med det samme.

**Når en hjemmeside bliver til en advarselsside**
Slå låsen til, og prøv igen. Får du stadig den samme side, så skift **DNS-server** til **DNS over HTTPS**, og slå låsen fra og til.

**Når en side åbner på wi-fi derhjemme, men ikke på mobildata**
Hvert teleselskab blokerer på sin egen måde. Slå låsen til, mens du er på mobildata. Både LTE og 5G virker.

**På wi-fi på café eller hotel**
Vælg **DNS over HTTPS**, og slå til. DNS-forespørgslerne om, hvilke sider du skal hen til, krypteres.

**Når et VPN i udlandet er ulideligt langsomt**
SecretDNS tager ingen omvej via en server i udlandet. Videoer afspilles ved din normale hastighed.

**Når bankappen tror, du er i udlandet på grund af et VPN**
Din IP-adresse ændres ikke, så du opretter stadig forbindelse hjemmefra. Domæner til bank og betaling er holdt uden for omgåelsen fra starten.

**Når du hele tiden glemmer at slå til eller fra**
Lad den bare være slået til. Den griber kun ind ved blokerede forbindelser og holder sig i ro resten af tiden.

**Når det skal gå hurtigt, med én tommelfinger**
Læg feltet i Kvikmenuen. I samme øjeblik en side ikke vil åbne, stryger du ned og trykker én gang.

**Når du sætter den op på dine forældres telefon**
Slå låsen til én gang for dem, og tilføj feltet. "Tryk her, hvis den ikke vil åbne" er al den oplæring, de behøver. Du kommer selvfølgelig til at forklare det igen til næste højtid.

**Når du ikke vil røre telefonens indstillinger**
Slå **Kun browser** til. Så kommer der hverken et vindue om VPN-tilladelse eller et nøglesymbol.

**Når du allerede bruger en anden VPN-app**
Lad det VPN være slået til, og brug **Kun browser**. Vil du bruge låsen i stedet, så tryk på **Åbn VPN-indstillinger**, og slå det andet VPN fra først.

**Når spil og andre apps skal have lov at være, som de er**
Med **Kun browser** påvirkes kun de sider, du åbner i appens browser.

**Når kun én side ikke vil åbne**
Vælg **Fragmentⓜ**, og angiv kun det domæne. Resten af dit internet får lov at være i fred.

**Når en side opfører sig mærkeligt, efter du har slået til**
Indtast domænet i feltet til **Fragment**, og slå låsen fra og til. Så sendes trafikken til den side, som den er.

**Når en side siger, at den ikke er tilgængelig i dit land (fejl 451)**
Webstedet blokerer efter land. Føj domænet til **Proxy**, så nås kun den side fra et andet land.

**Når du støder på en landespærring på forretningsrejsen**
Gør det samme, og føj kun den blokerede side til **Proxy**. Kort og beskeder beholder deres normale hastighed.

**Når du er i tvivl om, hvorvidt blokeringen virkelig omgås**
Se på skjoldet foran adressen i Kun browser. Grønt betyder, at siden brugte omgåelsen eller proxyen.

**Når du vil have 1.1.1.1 i stedet for teleselskabets DNS**
Den er allerede sat til 1.1.1.1. Slå til, så gælder det for både wi-fi og mobildata.

**Når du vil skifte til 8.8.8.8**
Marker Google under **Servere**, og fjern markeringen af Cloudflare.

**Når du kører din egen DNS-server derhjemme**
Indtast dens IPv4-adresse med **Tilføj server**, og marker kun den.

**Når du er træt af at indstille DNS for hvert wi-fi-netværk**
I telefonens indstillinger indtaster du det for hvert wi-fi-netværk. I SecretDNS vælger du én gang, og det gælder for alle forbindelser.

**Når du vil læse aftenens artikel færdig i morgen**
Luk bare appen. Dine faner er der stadig. Hvis de bliver til tredive, dømmer SecretDNS dig ikke.

**Når du har alt for mange faner**
Tryk på **⋯** i fanelisten, og vælg **Luk alle faner**. Du ville alligevel aldrig have læst dem.

**Når du vil åbne en yndlingsside som en app**
Føj den til favoritterne, og forkort navnet. Den er på startsiden, så snart du åbner appen.

**Når du vil fra den første side til startsiden**
Tryk på **Tilbage** nederst til venstre. Er der ingen tidligere side, vises browserens startside.

**Når du vil ændre en lang adresse**
Tryk på adressen nederst, så markeres det hele. Skriv for at erstatte den, eller tryk én gang til for at redigere den.

**Når du har ændret en indstilling, og der ikke skete noget**
Står der **Træder i kraft, næste gang du slår HTTPS-beskyttelse til.** i indstillingerne, så slå låsen fra og til. I Kun browser gælder ændringer med det samme.

**Når den samme side er blokeret på computeren**
Brug [SecretDNS til Windows og macOS](https://github.com/kilhonet/SecretDNS). Ordene og indstillingerne er stort set de samme.

**Når du vil fortælle os om en side, der ikke vil åbne**
Send adressen og dit teleselskab under **Indstillinger → Support**. En prik vises på indstillingsknappen, når der er svar.

### Ofte stillede spørgsmål

#### Hvordan kommer jeg forbi SNI-blokering på telefonen?

Hent SecretDNS på Google Play, og tryk på låsen. Tryk på OK i anmodningen om forbindelse første gang, så åbner blokerede HTTPS-sider.

#### Hvordan åbner jeg en blokeret hjemmeside på Android, når internetudbyderen blokerer?

Slå låsen til, og prøv igen. Hvis der bliver ved med at komme en advarselsside, så vælg **DNS over HTTPS** under **Indstillinger → DNS-server**, og slå låsen fra og til.

#### Hvordan skifter jeg DNS på Android?

Marker Cloudflare eller Google under **Indstillinger → DNS-server** i SecretDNS, og slå låsen til. Det gælder for wi-fi og mobildata på én gang.

#### Hvordan bruger jeg DNS over HTTPS på Android?

Vælg **DNS over HTTPS** under **Indstillinger → DNS-server**, og slå låsen til. Cloudflare er allerede valgt.

#### Hvordan åbner jeg blokerede sider uden VPN?

Slå **Kun browser** til på startskærmen, og indtast en adresse. Siden åbner i appens egen browser uden VPN-forbindelse.

#### Gør SecretDNS mit internet langsommere?

Din trafik går ikke gennem en ekstern server, så hastigheden er den samme. Kun de sider, du angiver under Proxy, går via en server i et andet land.

#### Ændrer SecretDNS min IP-adresse?

Den forbliver den samme. Kun de sider, du angiver under Proxy, nås fra en adresse i et andet land.

#### Er SecretDNS gratis?

Ja. Du henter den gratis på Google Play, uden konto.

## Indstillinger

![Indstillingerne med tal](images/settings-da.webp)

Åbn dem med knappen øverst til højre på startskærmen. Ændringer gemmes med det samme.

| Nr. | Element | Beskrivelse | Standard |
|---|---|---|---|
| 1 | Meddelelse | Vises, når du ændrer noget, mens beskyttelsen er slået til. Slå låsen fra og til, for at det gælder | — |
| 2 | DNS-server | **Servere** eller **DNS over HTTPS** | Servere |
| 3 | Afkrydsningsfelt | Markerede servere bruges | Cloudflare |
| 4 | Servernavn | Tryk for at ændre navn og adresse eller for at slette | — |
| 5 | Tilføj server | Tilføjer en ny DNS-server | — |
| 6 | SNI-indstillinger | **Fragment** eller **Fragmentⓜ**. Bruges med låsen | Fragment |
| 7 | Domænefelt | Ét domæne pr. linje | Tomt |
| 8 | Proxy | Domæner, der går via en server i et andet land | Tomt |
| 9 | Support | Send et spørgsmål eller et ønske, og få svar | — |
| 10 | Sprog | System, 22 sprog | System |
| 11 | version | Den version, du bruger | — |

## Systemkrav

- Android 7.0 eller nyere
- Internetforbindelse

## Opdateringer

Nye versioner kommer via Google Play. Med automatiske opdateringer slået til i butikken har du altid den nyeste version.

## Licens

SecretDNS er **freeware**. Du kan hente og bruge den gratis.

## Links

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS til pc (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Websted: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
