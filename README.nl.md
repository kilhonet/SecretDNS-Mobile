# SecretDNS

**Gratis Android-app die HTTPS-sites die door een SNI-blokkade niet opengaan met één tik opent. Zonder VPN-server in het buitenland, met versleutelde DNS (DNS over HTTPS) en een eigen browser.**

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
<picture><img src="assets/languages/nl-active.svg" width="66" height="20" alt="Nederlands"></picture>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=nl)

> Dit document is een vertaling. Bij verschillen geldt de [Koreaanse versie](README.ko.md).

![Het eerste scherm van SecretDNS met het slot aan, de eigen browser met een groen schild en de instellingen met DNS over HTTPS gekozen](images/secretdns-nl.webp)

## Overzicht

Een site die gisteren nog prima openging, eindigt vandaag in "De verbinding is opnieuw ingesteld" of stuurt je naar een waarschuwingspagina waar je nooit om hebt gevraagd. Zelfs via HTTPS worden de **DNS-aanvraag** die het adres van de site opzoekt en de **naam van de site (SNI)** aan het begin van de verbinding leesbaar verstuurd. Filterapparatuur leest mee en verbreekt de verbinding.

SecretDNS omzeilt deze blokkade met **één slot**. Zolang het aan staat, deblokkeert het verbindingen, niet alleen in browsers zoals Chrome maar ook in je andere apps. Je verkeer maakt geen omweg via een server in het buitenland. Alles wordt **op je telefoon afgehandeld**, dus je snelheid en IP-adres blijven hetzelfde. Het werkt op LTE, 5G en wifi.

Laat je de verbinding van je telefoon liever met rust, zet dan **Alleen browser** aan. De blokkade wordt dan alleen omzeild voor de sites die je in de eigen browser van de app opent.

## Belangrijkste functies

- **Eén tik** — tik op het slot om het aan te zetten en nog een keer om het uit te zetten. Je hebt geen account nodig.
- **SNI-blokkades omzeilen** — de app grijpt alleen in bij geblokkeerde verbindingen, de rest gaat gewoon zoals altijd. Een site die eenmaal is opengegaan, maakt de volgende keer meteen verbinding.
- **Sites die met rust worden gelaten** — meer dan 160 domeinen van banken, betaaldiensten, portals, berichtenapps, winkels, scholen en overheden worden nooit aangeraakt.
- **DNS wijzigen en versleutelen** — gebruik Cloudflare (1.1.1.1), Google (8.8.8.8) of een DNS-server die je zelf invoert. Kies **DNS over HTTPS** en je DNS-aanvragen worden versleuteld.
- **Alleen browser** — surf in de eigen browser van de app, zonder VPN-verbinding. Met tabbladen, favorieten en zoeken vanuit de adresbalk.
- **Proxy** — alleen de domeinen op je lijst gaan via een server in een ander land. Handig voor sites die bezoekers per land blokkeren.
- **Tegel in Snelle instellingen** — veeg omlaag en zet het aan of uit zonder de app te openen.
- **22 talen**

## Downloaden / Installeren

[Downloaden via Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=nl)

Op een computer gebruik je [SecretDNS voor Windows en macOS](https://github.com/kilhonet/SecretDNS). De pagina erover is <https://kilho.net/secretdns>.

## Gebruik

### Aan de slag

![1 tik op het slot en 2 tik op OK in het verbindingsverzoek, en het slot wordt goud](images/start-nl.webp)

1. Open SecretDNS en tik op het **slot** (1 in de afbeelding).
2. Alleen de eerste keer vraagt Android of je een VPN-verbinding wilt toestaan. Tik op **OK** (2). De toestemming wordt gebruikt om verbindingen op je telefoon af te handelen, niet om verbinding te maken met een externe VPN-server.
3. Als het slot helder goud wordt en je **HTTPS-bescherming aan** ziet, ben je klaar. Bovenaan het scherm verschijnt een sleuteltje.
4. Ga terug naar je startscherm en gebruik je browser en apps zoals altijd. De bescherming gaat door nadat je de app hebt gesloten.

Uitzetten doe je door nog een keer op het slot te tikken.

### Eerste scherm

![Het eerste scherm met nummers: 1 instellingen 2 slot 3 status 4 Alleen browser](images/main-nl.webp)

| Nr. | Onderdeel | Beschrijving |
|---|---|---|
| 1 | Instellingen | Wijzig de DNS-server, SNI-instellingen, proxy en taal. Er verschijnt een stip als je antwoord hebt gekregen bij Hulp |
| 2 | Slot | Zet de bescherming aan en uit. Goud als ze aan staat, vaag als ze uit staat |
| 3 | Status | **HTTPS-bescherming aan** of **HTTPS-bescherming uit** |
| 4 | Alleen browser | Gebruik de eigen browser van de app in plaats van het slot. Vanaf dan opent de app meteen in de browser |

### Aan- en uitzetten zonder de app te openen

![1 tik op Bewerken in Snelle instellingen, 2 sleep de tegel van SecretDNS omhoog en 3 tik op de tegel om het aan te zetten](images/tile-nl.webp)

1. Veeg twee keer omlaag vanaf de bovenkant van het scherm om Snelle instellingen te openen en tik op **Bewerken** (het potlood, 1 in de afbeelding). Op sommige telefoons zit dit in een menu.
2. Zoek **SecretDNS** en sleep het omhoog (2).
3. Vanaf nu zet elke tik op de tegel het aan of uit (3).

De tegel werkt zelfstandig zodra je het slot één keer in de app hebt aangezet. Wijzig je de instellingen, zet het slot in de app dan één keer uit en weer aan. Daarna gebruikt de tegel ook de nieuwe instellingen.

### Alleen browser

![1 zet Alleen browser aan, 2 voer een adres in of 3 tik op een favoriet, en de site opent met 4 een groen schild](images/browser-nl.webp)

Hiermee omzeil je blokkades alleen in de eigen browser van de app, zonder VPN-verbinding.

1. Zet **Alleen browser** aan op het eerste scherm (1 in de afbeelding).
2. Voer onderaan een adres of zoekwoorden in (2), of tik op een favoriet (3).
3. De pagina gaat open. Is het schild voor het adres **groen**, dan is de site langs de blokkade of via de proxy geopend (4). Is het grijs, dan is de site gewoon geopend.

Wil je terug naar het slot, zet dan **Alleen browser** uit op de startpagina van de browser.

![De startpagina van de browser en een pagina met nummers: 1 instellingen 2 favorieten 3 Alleen browser 4 adresvak 5 tabbladenlijst 6 terug 7 schild 8 adres 9 opnieuw laden 10 tabbladenlijst](images/browser-home-nl.webp)

| Nr. | Onderdeel | Beschrijving |
|---|---|---|
| 1 | Instellingen | Opent het instellingenscherm |
| 2 | Favorieten | Tik om te openen. **Houd ingedrukt** om te wijzigen of te verwijderen |
| 3 | Alleen browser | Zet dit uit om terug te gaan naar het slot |
| 4 | Adresvak | Voer een adres in om het te openen, of woorden om met Google te zoeken |
| 5 | Tabbladenlijst | Toont al je open tabbladen |
| 6 | Terug | Gaat naar de vorige pagina. Op de eerste pagina ga je terug naar de startpagina van de browser. Kun je ook vooruit, dan verschijnt **›** ernaast |
| 7 | Schild | Toont de status van deze site en het menu |
| 8 | Adres | Tik om het adres te wijzigen of opnieuw te zoeken |
| 9 | Opnieuw laden | Verandert tijdens het laden in **×**, om het laden te stoppen |
| 10 | Tabbladenlijst | Toont al je open tabbladen |

Scrol je omlaag op een pagina, dan klapt de balk klein in. Scrol omhoog of tik erop om hem terug te halen.

![Het schildmenu en de tabbladenlijst met nummers: 1 status 2 Voeg toe aan favorieten 3 Deel 4 Instellingen 5 tabblad 6 tabblad sluiten 7 Sluit alle tabbladen 8 nieuw tabblad 9 gereed](images/browser-menu-nl.webp)

| Nr. | Onderdeel | Beschrijving |
|---|---|---|
| 1 | Status | De kleur van het schild en de naam van deze site |
| 2 | Voeg toe aan favorieten | Zet deze pagina op de startpagina. Staat ze er al, dan wordt dit **Verwijder uit favorieten** |
| 3 | Deel | Opent het deelmenu van je telefoon |
| 4 | Instellingen | Opent het instellingenscherm |
| 5 | Tabblad | Tik om naar dat tabblad te gaan. Het tabblad waar je was, heeft een blauwe rand |
| 6 | × | Sluit dat tabblad |
| 7 | ⋯ | **Sluit alle tabbladen** |
| 8 | ＋ | Opent een nieuw tabblad |
| 9 | ✓ | Gaat terug naar de pagina waar je was |

Je open tabbladen staan er nog nadat je de app hebt gesloten. Er wordt geen browsegeschiedenis bewaard.

### Favorieten wijzigen

![1 houd een favoriet ingedrukt, 2 kies Wijzig, pas de naam en het adres aan en 3 tik op OK](images/favorites-nl.webp)

- **Toevoegen** — open een pagina en tik op het schild → **Voeg toe aan favorieten**.
- **Aanpassen** — houd op de startpagina een favoriet ingedrukt en kies **Wijzig**. Handig om een lange titel in te korten.
- **Weghalen** — houd de favoriet ingedrukt en kies **Verwijderen**.

### De DNS-server wijzigen

![1 kies DNS over HTTPS, 2 tik op DoH-server toevoegen, 3 voer een naam en adres in en 4 tik op OK, en 5 de aangevinkte server staat in de lijst](images/dns-nl.webp)

Kies de methode bij **Instellingen → DNS-server**.

| Methode | Betekenis | Aangevinkt bij de start |
|---|---|---|
| Servers | Vraagt het aan de DNS-servers die jij kiest (standaard) | Cloudflare (1.1.1.1) |
| DNS over HTTPS | Vraagt het met versleutelde DNS-aanvragen | Cloudflare, cloudflare-dns.com |

Google staat ook al in de lijst, dus je hoeft het alleen aan te vinken. Elke andere server kun je zelf invoeren.

1. Kies **Servers** of **DNS over HTTPS** (1 in de afbeelding) en tik op de regel eronder om er een **toe te voegen** (2).
2. Vul **Naam** en **Adres 1** in (3). **Adres 2** is een reserve en mag leeg blijven.
3. Tik op **OK** (4) en de server staat in de lijst, al aangevinkt (5).

| Methode | Voorbeelden van adressen |
|---|---|
| Servers | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Vink je er meerdere aan, dan worden ze van boven naar beneden gebruikt. Tik in de lijst op een naam om hem te wijzigen of te verwijderen.

### SNI-instellingen

![1 met Fragment alles behalve 2 de sites op je lijst; 3 met Fragmentⓜ 4 alleen de sites op je lijst](images/sni-nl.webp)

Hiermee bepaal je voor welke sites de blokkade wordt omzeild als je het slot gebruikt. Zet één domein op elke regel.

| Methode | De domeinen op je lijst |
|---|---|
| Fragment (standaard) | Worden **overgeslagen** bij het omzeilen. Laat het leeg om op alle sites te letten en alleen geblokkeerde verbindingen te omzeilen |
| Fragmentⓜ | Zijn **de enige** waarvoor de blokkade wordt omzeild. Al het andere gaat ongewijzigd door |

Vul je `example.com` in, dan gelden `www.example.com` en `m.example.com` ook. Alles na `#` telt als notitie.

### Proxy

![1 voer een domein in en 2 tik op OK, 3 het komt in de lijst, en alleen die site opent via de proxy](images/proxy-nl.webp)

Soms blokkeert de site zelf bezoekers per land. Zet zo'n site bij **Instellingen → Proxy → Voeg domein toe**. Alleen dat domein gaat via een server in een ander land, en al het andere maakt zoals altijd rechtstreeks verbinding. Subdomeinen tellen mee, en plak je een heel adres, dan blijft alleen het domein over.

Het slot en Alleen browser gebruiken dezelfde lijst.

### Handige situaties

**Als je "De verbinding is opnieuw ingesteld" ziet**
Zet het slot aan en laad de pagina opnieuw. Heeft een SNI-blokkade de verbinding verbroken, dan gaat de site meteen open.

**Als een site in een waarschuwingspagina verandert**
Zet het slot aan en probeer het opnieuw. Krijg je nog steeds dezelfde pagina, zet **DNS-server** dan op **DNS over HTTPS** en zet het slot uit en weer aan.

**Als een site thuis op wifi opengaat, maar niet met mobiele data**
Elke provider blokkeert op zijn eigen manier. Zet het slot aan terwijl je mobiele data gebruikt. LTE en 5G werken allebei.

**Op de wifi van een café of hotel**
Kies **DNS over HTTPS** en zet het aan. De DNS-aanvragen die naar elke site vragen, worden versleuteld.

**Als een VPN via het buitenland tergend traag is**
SecretDNS maakt geen omweg via een server in het buitenland. Video's spelen op je normale snelheid.

**Als je bankapp door een VPN denkt dat je in het buitenland zit**
Je IP-adres verandert niet, dus je maakt nog steeds verbinding vanuit huis. Domeinen van banken en betaaldiensten worden vanaf het begin overgeslagen.

**Als je steeds vergeet het aan of uit te zetten**
Laat het gewoon aan. Het doet alleen iets bij geblokkeerde verbindingen en houdt zich verder stil.

**Als het snel aan moet, met één duim**
Zet de tegel in Snelle instellingen. Zodra een site niet opengaat, veeg je omlaag en tik je één keer.

**Als je het op de telefoon van je ouders instelt**
Zet het slot één keer voor ze aan en voeg de tegel toe. "Gaat iets niet open, tik dan hierop" is alle training die ze nodig hebben. Natuurlijk leg je het met de feestdagen gewoon nog een keer uit.

**Als je niets aan de instellingen van je telefoon wilt veranderen**
Zet **Alleen browser** aan. Er komt geen venster voor VPN-toestemming en geen sleuteltje.

**Als je al een andere VPN-app gebruikt**
Laat die VPN aan staan en gebruik **Alleen browser**. Wil je toch het slot gebruiken, tik dan op **VPN-instellingen openen** en zet eerst de andere VPN uit.

**Als games en andere apps moeten blijven zoals ze zijn**
Met **Alleen browser** geldt het alleen voor de sites die je in de browser van de app opent.

**Als er maar één site niet opengaat**
Kies **Fragmentⓜ** en zet alleen dat domein erin. De rest van je internet blijft met rust.

**Als een site raar doet nadat je het hebt aangezet**
Zet dat domein in het vak van **Fragment** en zet het slot uit en weer aan. Die site gaat dan ongewijzigd door.

**Als een pagina zegt dat ze niet beschikbaar is in jouw land (fout 451)**
De site blokkeert per land. Zet het domein bij **Proxy**, en alleen die site wordt vanuit een ander land bereikt.

**Als je op zakenreis tegen een landblokkade aanloopt**
Doe hetzelfde en zet alleen de geblokkeerde site bij **Proxy**. Kaarten en berichten houden hun normale snelheid.

**Als je je afvraagt of het omzeilen echt werkt**
Kijk in Alleen browser naar het schild voor het adres. Groen betekent dat de site langs de blokkade of via de proxy ging.

**Als je 1.1.1.1 wilt in plaats van de DNS van je provider**
Het staat al op 1.1.1.1. Zet het aan en het geldt voor zowel wifi als mobiele data.

**Als je naar 8.8.8.8 wilt overstappen**
Vink bij **Servers** Google aan en Cloudflare uit.

**Als je thuis je eigen DNS-server draait**
Voer het IPv4-adres in via **Server toevoegen** en vink alleen die aan.

**Als je het zat bent om DNS voor elk wifi-netwerk in te stellen**
In de instellingen van je telefoon vul je het per wifi-netwerk in. In SecretDNS kies je één keer en geldt het voor elke verbinding.

**Als je het artikel van vanavond morgen wilt uitlezen**
Sluit gewoon de app. Je tabbladen staan er nog. Worden het er dertig, dan oordeelt SecretDNS niet.

**Als je veel te veel tabbladen hebt**
Tik in de tabbladenlijst op **⋯** en kies **Sluit alle tabbladen**. Je ging ze toch nooit lezen.

**Als je een favoriete site als een app wilt openen**
Zet hem bij je favorieten en maak de naam korter. Hij staat op de startpagina zodra je de app opent.

**Als je van de eerste pagina naar de startpagina wilt**
Tik linksonder op **Terug**. Is er geen vorige pagina, dan verschijnt de startpagina van de browser.

**Als je een lang adres wilt aanpassen**
Tik onderaan op het adres en het wordt helemaal geselecteerd. Typ om het te vervangen, of tik nog een keer om het aan te passen.

**Als je een instelling hebt gewijzigd en er niets gebeurt**
Staat er in het instellingenscherm **Wordt toegepast wanneer je HTTPS-bescherming opnieuw aanzet.**, zet het slot dan uit en weer aan. In Alleen browser gelden wijzigingen meteen.

**Als dezelfde site ook op je computer geblokkeerd is**
Gebruik [SecretDNS voor Windows en macOS](https://github.com/kilhonet/SecretDNS). De termen en instellingen zijn grotendeels hetzelfde.

**Als je ons wilt laten weten welke site niet opengaat**
Stuur het adres en je provider via **Instellingen → Hulp**. Er verschijnt een stip op de instellingenknop als er antwoord is.

### Veelgestelde vragen

#### Hoe omzeil ik een SNI-blokkade op mijn telefoon?

Download SecretDNS via Google Play en tik op het slot. Tik de eerste keer op OK in het verbindingsverzoek, en geblokkeerde HTTPS-sites gaan open.

#### Hoe open ik op Android een website die door mijn provider is geblokkeerd?

Zet het slot aan en probeer het opnieuw. Blijft er een waarschuwingspagina verschijnen, kies dan **DNS over HTTPS** bij **Instellingen → DNS-server** en zet het slot uit en weer aan.

#### Hoe kan ik DNS wijzigen op Android?

Vink in SecretDNS Cloudflare of Google aan bij **Instellingen → DNS-server** en zet het slot aan. Het geldt meteen voor wifi en mobiele data.

#### Hoe gebruik ik DNS over HTTPS op Android?

Kies **DNS over HTTPS** bij **Instellingen → DNS-server** en zet het slot aan. Cloudflare is al geselecteerd.

#### Hoe kan ik geblokkeerde websites deblokkeren zonder VPN?

Zet **Alleen browser** aan op het eerste scherm en voer een adres in. De site opent in de eigen browser van de app, zonder VPN-verbinding.

#### Maakt SecretDNS mijn internet trager?

Je verkeer gaat niet via een externe server, dus de snelheid blijft hetzelfde. Alleen de sites die je bij Proxy zet, gaan via een server in een ander land.

#### Verandert SecretDNS mijn IP-adres?

Dat blijft hetzelfde. Alleen de sites die je bij Proxy zet, worden bereikt vanaf een adres in een ander land.

#### Is SecretDNS gratis?

Ja. Je downloadt het gratis via Google Play, zonder account.

## Instellingen

![Het instellingenscherm met nummers](images/settings-nl.webp)

Open het met de knop rechtsboven op het eerste scherm. Wijzigingen worden meteen opgeslagen.

| Nr. | Onderdeel | Beschrijving | Standaard |
|---|---|---|---|
| 1 | Melding | Verschijnt als je iets wijzigt terwijl de bescherming aan staat. Zet het slot uit en weer aan om het toe te passen | — |
| 2 | DNS-server | **Servers** of **DNS over HTTPS** | Servers |
| 3 | Selectievakje | Aangevinkte servers worden gebruikt | Cloudflare |
| 4 | Servernaam | Tik om de naam en het adres te wijzigen, of om de server te verwijderen | — |
| 5 | Server toevoegen | Voegt een nieuwe DNS-server toe | — |
| 6 | SNI-instellingen | **Fragment** of **Fragmentⓜ**. Voor gebruik met het slot | Fragment |
| 7 | Domeinvak | Eén domein per regel | Leeg |
| 8 | Proxy | Domeinen die via een server in een ander land gaan | Leeg |
| 9 | Hulp | Stuur een vraag of een wens en krijg antwoord | — |
| 10 | Taal | Systeem, 22 talen | Systeem |
| 11 | version | De versie die je gebruikt | — |

## Vereisten

- Android 7.0 of nieuwer
- Internetverbinding

## Updates

Nieuwe versies komen via Google Play. Staan automatische updates daar aan, dan heb je altijd de nieuwste versie.

## Licentie

SecretDNS is **freeware**. Je kunt het gratis downloaden en gebruiken.

## Links

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS voor pc (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Website: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
