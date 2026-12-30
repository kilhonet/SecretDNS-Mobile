# SecretDNS

**Gratis Android-app som med ett trykk åpner blokkerte nettsider med HTTPS som har satt seg fast i SNI-blokkering. Ingen VPN-server i utlandet, og kryptert DNS (DNS over HTTPS) og en innebygd nettleser følger med.**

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
<picture><img src="assets/languages/nb-active.svg" width="66" height="20" alt="Norsk"></picture>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=no)

> Dette dokumentet er en oversettelse. Ved avvik gjelder den [koreanske versjonen](README.ko.md).

![Startskjermen i SecretDNS med låsen på, den innebygde nettleseren med et grønt skjold og innstillingene med DNS over HTTPS valgt](images/secretdns-nb.webp)

## Oversikt

Et nettsted som åpnet seg helt fint i går, ender i dag med «Tilkoblingen ble tilbakestilt», eller sender deg til en advarselsside du aldri ba om. Selv med HTTPS sendes **DNS-spørringen** som finner adressen til nettstedet, og **navnet på nettstedet (SNI)** i starten av tilkoblingen helt åpent, og filtreringsutstyr leser dem for å bryte tilkoblingen.

SecretDNS kommer forbi denne blokkeringen med **én enkelt lås**. Når den er på, åpnes blokkerte tilkoblinger ikke bare i nettlesere som Chrome, men også i de andre appene dine. Trafikken din sendes ikke rundt via en server i utlandet. Alt **håndteres på telefonen**, så hastigheten og IP-adressen forblir de samme. Det fungerer på LTE, 5G og Wi-Fi.

Vil du heller la telefonens tilkobling være i fred, slår du på **Kun nettleser**. Da omgås blokkeringen bare for nettstedene du åpner i appens egen nettleser.

## Funksjoner

- **Ett trykk** — trykk på låsen for å slå på, trykk igjen for å slå av. Ingen konto nødvendig.
- **Forbi SNI-blokkering** — omgåelsen brukes bare på blokkerte tilkoblinger, og resten sendes som vanlig. Når et nettsted først har åpnet seg, kobles det rett til neste gang.
- **Nettsteder som får være i fred** — mer enn 160 domener for bank, betaling, portaler, meldinger, shopping, skoler og offentlige tjenester blir aldri rørt.
- **Endre DNS og krypter den** — bruk Cloudflare (1.1.1.1), Google (8.8.8.8) eller en DNS-server du skriver inn selv. Velg **DNS over HTTPS**, så krypteres DNS-spørringene dine.
- **Kun nettleser** — surf i appens egen nettleser, uten VPN-tilkobling. Den har faner, favoritter og søk fra adressefeltet.
- **Proxy** — bare domenene du fører opp, går via en server i et annet land. Bruk det til nettsteder som blokkerer besøkende etter land.
- **Brikke i Hurtiginnstillinger** — sveip ned og slå på eller av uten å åpne appen.
- **22 språk**

## Nedlasting / Installasjon

[Last ned på Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=no)

På datamaskinen bruker du [SecretDNS for Windows og macOS](https://github.com/kilhonet/SecretDNS). Siden for den er <https://kilho.net/secretdns>.

## Bruk

### Kom i gang

![1 trykk på låsen og 2 trykk på OK i tilkoblingsforespørselen, så lyser låsen i gull](images/start-nb.webp)

1. Åpne SecretDNS og trykk på **låsen** (1 på bildet).
2. Bare første gang spør Android om en VPN-tilkobling skal tillates. Trykk på **OK** (2). Tillatelsen brukes til å håndtere tilkoblinger på telefonen, ikke til å koble til en ekstern VPN-server.
3. Når låsen lyser i gull og du ser **HTTPS-beskyttelse på**, er du ferdig. Et nøkkelsymbol vises øverst på skjermen.
4. Gå tilbake til startskjermen på telefonen og bruk nettleseren og appene som vanlig. Beskyttelsen fortsetter etter at du har lukket appen.

Trykk på låsen igjen for å slå av.

### Startskjermen

![Startskjermen med tall: 1 innstillinger 2 lås 3 status 4 Kun nettleser](images/main-nb.webp)

| Nr. | Element | Beskrivelse |
|---|---|---|
| 1 | Innstillinger | Endre DNS-server, SNI-oppsett, proxy og språk. En prikk vises når Brukerstøtte har svart deg |
| 2 | Lås | Slår beskyttelsen på og av. Gull når den er på, blek når den er av |
| 3 | Status | **HTTPS-beskyttelse på** eller **HTTPS-beskyttelse av** |
| 4 | Kun nettleser | Bruk appens egen nettleser i stedet for låsen. Fra da av åpnes appen rett i nettleseren |

### Slå på og av uten å åpne appen

![1 trykk på Rediger i Hurtiginnstillinger, 2 dra SecretDNS-brikken opp og 3 trykk på brikken for å slå på](images/tile-nb.webp)

1. Sveip ned to ganger fra toppen av skjermen for å åpne Hurtiginnstillinger, og trykk på **Rediger** (blyanten, 1 på bildet). På noen telefoner ligger det i en meny.
2. Finn **SecretDNS** og dra den opp (2).
3. Fra nå av slår hvert trykk på brikken på eller av (3).

Brikken fungerer på egen hånd når du har slått på låsen i appen én gang. Hvis du endrer innstillingene, slår du låsen av og på i appen én gang. Da bruker også brikken de nye innstillingene.

### Kun nettleser

![1 slå på Kun nettleser, 2 skriv inn en adresse eller 3 trykk på en favoritt, så åpnes nettstedet med 4 et grønt skjold](images/browser-nb.webp)

Dette kommer forbi blokkeringen bare i appens egen nettleser, uten VPN-tilkobling.

1. Slå på **Kun nettleser** på startskjermen (1 på bildet).
2. Skriv inn en adresse eller søkeord nederst (2), eller trykk på en favoritt (3).
3. Siden åpnes. Hvis skjoldet foran adressen er **grønt**, ble nettstedet åpnet med omgåelsen eller via proxyen (4). Er det grått, ble nettstedet åpnet som vanlig.

For å gå tilbake til låsen slår du av **Kun nettleser** på nettleserens startside.

![Nettleserens startside og en nettside med tall: 1 innstillinger 2 favoritter 3 Kun nettleser 4 adressefelt 5 faneliste 6 tilbake 7 skjold 8 adresse 9 last inn på nytt 10 faneliste](images/browser-home-nb.webp)

| Nr. | Element | Beskrivelse |
|---|---|---|
| 1 | Innstillinger | Åpner innstillingene |
| 2 | Favoritter | Trykk for å åpne. **Hold inne** for å redigere eller slette |
| 3 | Kun nettleser | Slå av for å gå tilbake til låsen |
| 4 | Adressefelt | Skriv inn en adresse for å åpne den, eller ord for å søke på Google |
| 5 | Faneliste | Viser alle åpne faner |
| 6 | Tilbake | Går til forrige side. På den første siden kommer du til nettleserens startside. Når det finnes en side å gå fremover til, vises **›** ved siden av |
| 7 | Skjold | Viser nettstedets status og menyen |
| 8 | Adresse | Trykk for å endre adressen eller starte et nytt søk |
| 9 | Last inn på nytt | Blir til **×** mens siden lastes inn, så du kan stoppe |
| 10 | Faneliste | Viser alle åpne faner |

Når du blar nedover en side, folder linjen seg sammen. Bla oppover eller trykk på den for å få den tilbake.

![Skjoldmenyen og fanelisten med tall: 1 status 2 Legg til i favoritter 3 Del 4 Innstillinger 5 fane 6 lukk fane 7 Lukk alle faner 8 ny fane 9 ferdig](images/browser-menu-nb.webp)

| Nr. | Element | Beskrivelse |
|---|---|---|
| 1 | Status | Fargen på skjoldet og navnet på nettstedet |
| 2 | Legg til i favoritter | Legger siden på startsiden. Er den der allerede, blir valget **Fjern fra favoritter** |
| 3 | Del | Åpner telefonens delemeny |
| 4 | Innstillinger | Åpner innstillingene |
| 5 | Fane | Trykk for å gå til fanen. Fanen du var på, har en blå ramme |
| 6 | × | Lukker den fanen |
| 7 | ⋯ | **Lukk alle faner** |
| 8 | ＋ | Åpner en ny fane |
| 9 | ✓ | Går tilbake til siden du var på |

De åpne fanene er der fortsatt etter at du har lukket appen. Ingen nettleserlogg lagres.

### Redigere favoritter

![1 hold inne en favoritt, 2 velg Rediger, endre navn og adresse og 3 trykk på OK](images/favorites-nb.webp)

- **Legge til** — åpne en side og trykk på skjoldet → **Legg til i favoritter**.
- **Endre** — hold inne en favoritt på startsiden og velg **Rediger**. Praktisk for å korte ned en lang tittel.
- **Fjerne** — hold den inne og velg **Slett**.

### Bytte DNS-server

![1 velg DNS over HTTPS, 2 trykk på Legg til DoH-server, 3 skriv inn navn og adresse og 4 trykk på OK, så er 5 den avkryssede serveren i listen](images/dns-nb.webp)

Velg metode under **Innstillinger → DNS-server**.

| Metode | Betydning | Avkrysset fra start |
|---|---|---|
| Servere | Spør DNS-serverne du velger (standard) | Cloudflare (1.1.1.1) |
| DNS over HTTPS | Spør med krypterte DNS-spørringer | Cloudflare, cloudflare-dns.com |

Google er også i listen, så den trenger du bare å krysse av. Andre servere kan du skrive inn selv.

1. Velg **Servere** eller **DNS over HTTPS** (1 på bildet) og trykk på raden **Legg til** nedenfor (2).
2. Skriv inn **Navn** og **Adresse 1** (3). **Adresse 2** er en reserve og kan stå tom.
3. Trykk på **OK** (4), så legges serveren til i listen, allerede avkrysset (5).

| Metode | Eksempler på adresser |
|---|---|
| Servere | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Krysser du av flere, brukes de i rekkefølge ovenfra. Trykk på et navn i listen for å endre eller slette det.

### SNI-oppsett

![1 med Fragment alle unntatt 2 nettstedene du fører opp; 3 med Fragmentⓜ 4 bare nettstedene du fører opp](images/sni-nb.webp)

Her bestemmer du hvilke nettsteder som får omgåelsen når du bruker låsen. Skriv inn ett domene per linje.

| Metode | Domenene du fører opp |
|---|---|
| Fragment (standard) | **Holdes utenfor** omgåelsen. La feltet stå tomt for å følge med på alle nettsteder og bare omgå blokkerte tilkoblinger |
| Fragmentⓜ | Er **de eneste** som får omgåelsen. Alt annet sendes som det er |

Skriver du `example.com`, dekkes også `www.example.com` og `m.example.com`. Alt etter `#` regnes som et notat.

### Proxy

![1 skriv inn et domene og 2 trykk på OK, 3 det legges til i listen, og bare det nettstedet åpnes via proxyen](images/proxy-nb.webp)

Noen ganger er det nettstedet selv som blokkerer besøkende etter land. Legg til et slikt nettsted under **Innstillinger → Proxy → Legg til domene**. Bare det domenet går via en server i et annet land, og alt annet kobles direkte til som vanlig. Underdomener er med, og limer du inn en hel adresse, beholdes bare domenet.

Låsen og Kun nettleser bruker den samme listen.

### Nyttig i ulike situasjoner

**Når du ser «Tilkoblingen ble tilbakestilt»**
Slå på låsen og last inn siden på nytt. Var det SNI-blokkering som brøt tilkoblingen, åpnes den med en gang.

**Når et nettsted blir til en advarselsside**
Slå på låsen og prøv igjen. Får du fortsatt den samme siden, endrer du **DNS-server** til **DNS over HTTPS** og slår låsen av og på.

**Når et nettsted åpnes på Wi-Fi hjemme, men ikke med mobildata**
Hver operatør blokkerer på sin egen måte. Slå på låsen mens du bruker mobildata. Både LTE og 5G fungerer.

**På Wi-Fi på kafé eller hotell**
Velg **DNS over HTTPS** og slå på. DNS-spørringene om hvilke nettsteder du skal til, krypteres.

**Når et VPN i utlandet er ulidelig tregt**
SecretDNS tar ingen omvei via en server i utlandet. Videoer spilles av i din vanlige hastighet.

**Når bankappen tror du er i utlandet på grunn av et VPN**
IP-adressen din endres ikke, så du kobler fortsatt til hjemmefra. Domener for bank og betaling er holdt utenfor omgåelsen fra starten av.

**Når du stadig glemmer å slå på eller av**
Bare la den stå på. Den griper bare inn ved blokkerte tilkoblinger og holder seg i ro resten av tiden.

**Når det skal gå fort, med én tommel**
Legg brikken i Hurtiginnstillinger. Med en gang et nettsted ikke vil åpne seg, sveiper du ned og trykker én gang.

**Når du setter det opp på telefonen til foreldrene dine**
Slå på låsen én gang for dem og legg til brikken. «Trykk her hvis det ikke åpner seg» er all opplæringen de trenger. Du må selvsagt forklare det igjen neste høytid.

**Når du ikke vil røre telefonens innstillinger**
Slå på **Kun nettleser**. Da kommer det verken noe vindu om VPN-tillatelse eller noe nøkkelsymbol.

**Når du allerede bruker en annen VPN-app**
La det VPN-et stå på og bruk **Kun nettleser**. Vil du heller bruke låsen, trykker du på **Åpne VPN-innstillinger** og slår av det andre VPN-et først.

**Når spill og andre apper skal få være som de er**
Med **Kun nettleser** påvirkes bare nettstedene du åpner i appens nettleser.

**Når bare ett nettsted ikke vil åpne seg**
Velg **Fragmentⓜ** og før opp bare det domenet. Resten av internett får være i fred.

**Når et nettsted oppfører seg rart etter at du har slått på**
Skriv inn domenet i feltet for **Fragment** og slå låsen av og på. Da sendes trafikken til det nettstedet som den er.

**Når en side sier at den ikke er tilgjengelig i landet ditt (feil 451)**
Nettstedet blokkerer etter land. Legg domenet til i **Proxy**, så nås bare det nettstedet fra et annet land.

**Når du møter en landsperre på forretningsreise**
Gjør det samme og legg bare det blokkerte nettstedet til i **Proxy**. Kart og meldinger beholder sin vanlige hastighet.

**Når du lurer på om blokkeringen virkelig omgås**
Se på skjoldet foran adressen i Kun nettleser. Grønt betyr at nettstedet brukte omgåelsen eller proxyen.

**Når du vil ha 1.1.1.1 i stedet for operatørens DNS**
Den er allerede satt til 1.1.1.1. Slå på, så gjelder det for både Wi-Fi og mobildata.

**Når du vil bytte til 8.8.8.8**
Kryss av for Google under **Servere** og fjern krysset for Cloudflare.

**Når du kjører din egen DNS-server hjemme**
Skriv inn IPv4-adressen med **Legg til server** og kryss av bare for den.

**Når du er lei av å stille inn DNS for hvert Wi-Fi-nettverk**
I telefonens innstillinger skriver du det inn for hvert Wi-Fi-nettverk. I SecretDNS velger du én gang, og det gjelder for alle tilkoblinger.

**Når du vil lese ferdig kveldens artikkel i morgen**
Bare lukk appen. Fanene er der fortsatt. Om de blir tretti, dømmer ikke SecretDNS deg.

**Når du har altfor mange faner**
Trykk på **⋯** i fanelisten og velg **Lukk alle faner**. Du kom aldri til å lese dem uansett.

**Når du vil åpne et favorittnettsted som en app**
Legg det til i favorittene og kort ned navnet. Det ligger på startsiden så snart du åpner appen.

**Når du vil fra den første siden til startsiden**
Trykk på **Tilbake** nederst til venstre. Finnes det ingen tidligere side, vises nettleserens startside.

**Når du vil endre en lang adresse**
Trykk på adressen nederst, så merkes hele. Skriv for å erstatte den, eller trykk én gang til for å redigere den.

**Når du endret en innstilling og ingenting skjedde**
Står det **Gjelder neste gang du slår på HTTPS-beskyttelse.** i innstillingene, slår du låsen av og på. I Kun nettleser gjelder endringer med en gang.

**Når det samme nettstedet er blokkert på datamaskinen**
Bruk [SecretDNS for Windows og macOS](https://github.com/kilhonet/SecretDNS). Ordene og innstillingene er stort sett de samme.

**Når du vil si fra til oss om et nettsted som ikke åpner seg**
Send adressen og operatøren din under **Innstillinger → Brukerstøtte**. En prikk vises på innstillingsknappen når det har kommet svar.

### Vanlige spørsmål

#### Hvordan omgår jeg SNI-blokkering på telefonen?

Last ned SecretDNS på Google Play og trykk på låsen. Trykk på OK i tilkoblingsforespørselen første gang, så åpnes blokkerte HTTPS-nettsteder.

#### Hvordan åpner jeg en blokkert nettside på Android når internettleverandøren blokkerer?

Slå på låsen og prøv igjen. Hvis det stadig dukker opp en advarselsside, velger du **DNS over HTTPS** under **Innstillinger → DNS-server** og slår låsen av og på.

#### Hvordan endrer jeg DNS på Android?

Kryss av for Cloudflare eller Google under **Innstillinger → DNS-server** i SecretDNS og slå på låsen. Det gjelder for Wi-Fi og mobildata på én gang.

#### Hvordan bruker jeg DNS over HTTPS på Android?

Velg **DNS over HTTPS** under **Innstillinger → DNS-server** og slå på låsen. Cloudflare er allerede valgt.

#### Hvordan åpner jeg blokkerte nettsider uten VPN?

Slå på **Kun nettleser** på startskjermen og skriv inn en adresse. Nettstedet åpnes i appens egen nettleser uten VPN-tilkobling.

#### Gjør SecretDNS internett tregere?

Trafikken din går ikke gjennom noen ekstern server, så hastigheten er den samme. Bare nettstedene du fører opp under Proxy, går via en server i et annet land.

#### Endrer SecretDNS IP-adressen min?

Den forblir den samme. Bare nettstedene du fører opp under Proxy, nås fra en adresse i et annet land.

#### Er SecretDNS gratis?

Ja. Du laster den ned gratis på Google Play, uten konto.

## Innstillinger

![Innstillingene med tall](images/settings-nb.webp)

Åpne dem med knappen øverst til høyre på startskjermen. Endringer lagres med en gang.

| Nr. | Element | Beskrivelse | Standard |
|---|---|---|---|
| 1 | Melding | Vises når du endrer noe mens beskyttelsen er på. Slå låsen av og på for at det skal gjelde | — |
| 2 | DNS-server | **Servere** eller **DNS over HTTPS** | Servere |
| 3 | Avkryssingsboks | Avkryssede servere brukes | Cloudflare |
| 4 | Servernavn | Trykk for å endre navn og adresse, eller for å slette | — |
| 5 | Legg til server | Legger til en ny DNS-server | — |
| 6 | SNI-oppsett | **Fragment** eller **Fragmentⓜ**. Brukes med låsen | Fragment |
| 7 | Domenefelt | Ett domene per linje | Tomt |
| 8 | Proxy | Domener som går via en server i et annet land | Tomt |
| 9 | Brukerstøtte | Send et spørsmål eller et ønske og få svar | — |
| 10 | Språk | System, 22 språk | System |
| 11 | version | Versjonen du bruker | — |

## Systemkrav

- Android 7.0 eller nyere
- Internettilkobling

## Oppdateringer

Nye versjoner kommer via Google Play. Med automatiske oppdateringer slått på i butikken har du alltid den nyeste versjonen.

## Lisens

SecretDNS er **freeware**. Du kan laste den ned og bruke den gratis.

## Lenker

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS for PC (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Nettsted: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
