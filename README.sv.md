# SecretDNS

**Gratis Android-app som med ett tryck öppnar blockerade sidor med HTTPS som fastnat i SNI-blockering. Ingen VPN-server utomlands, och krypterad DNS (DNS over HTTPS) och en inbyggd webbläsare ingår.**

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
<picture><img src="assets/languages/sv-active.svg" width="66" height="20" alt="Svenska"></picture>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=sv)

> Detta dokument är en översättning. Vid skillnader gäller den [koreanska versionen](README.ko.md).

![Startskärmen i SecretDNS med låset på, den inbyggda webbläsaren med en grön sköld och inställningarna med DNS över HTTPS valt](images/secretdns-sv.webp)

## Översikt

En sida som öppnades utan problem i går slutar i dag med "Anslutningen återställdes", eller skickar dig till en varningssida du aldrig bett om. Även med HTTPS skickas **DNS-frågan** som tar reda på sidans adress och **webbplatsens namn (SNI)** i början av anslutningen helt öppet, och filtreringsutrustning läser dem för att bryta anslutningen.

SecretDNS tar sig förbi den blockeringen med **ett enda lås**. När det är på öppnas blockerade anslutningar inte bara i webbläsare som Chrome utan även i dina andra appar. Din trafik skickas inte runt via en server utomlands. Allt **hanteras i telefonen**, så hastigheten och IP-adressen förblir desamma. Det fungerar på LTE, 5G och wifi.

Vill du hellre låta telefonens anslutning vara i fred slår du på **Endast webbläsare**. Då kringgås blockeringen bara för de sidor du öppnar i appens egen webbläsare.

## Funktioner

- **Ett tryck** — tryck på låset för att slå på, tryck igen för att slå av. Inget konto behövs.
- **Förbi SNI-blockering** — bara blockerade anslutningar får kringgåendet, resten skickas som vanligt. När en sida väl har öppnats ansluter den direkt nästa gång.
- **Sidor som lämnas i fred** — fler än 160 domäner för banker, betalningar, portaler, meddelanden, shopping, skolor och myndigheter rörs aldrig.
- **Byt DNS och kryptera den** — använd Cloudflare (1.1.1.1), Google (8.8.8.8) eller en DNS-server du anger själv. Välj **DNS över HTTPS**, så krypteras dina DNS-frågor.
- **Endast webbläsare** — surfa i appens egen webbläsare, utan VPN-anslutning. Den har flikar, favoriter och sökning från adressfältet.
- **Proxy** — bara de domäner du anger går via en server i ett annat land. Använd det för sidor som blockerar besökare efter land.
- **Ruta i Snabbinställningar** — svep nedåt och slå på eller av utan att öppna appen.
- **22 språk**

## Ladda ner / Installera

[Hämta på Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=sv)

På datorn använder du [SecretDNS för Windows och macOS](https://github.com/kilhonet/SecretDNS). Dess sida är <https://kilho.net/secretdns>.

## Användning

### Kom igång

![1 tryck på låset och 2 tryck på OK i anslutningsförfrågan, så lyser låset i guld](images/start-sv.webp)

1. Öppna SecretDNS och tryck på **låset** (1 på bilden).
2. Bara första gången frågar Android om en VPN-anslutning ska tillåtas. Tryck på **OK** (2). Behörigheten används för att hantera anslutningar i telefonen, inte för att ansluta till en extern VPN-server.
3. När låset lyser i guld och du ser **HTTPS-skydd på** är du klar. En nyckelsymbol visas högst upp på skärmen.
4. Gå tillbaka till hemskärmen och använd webbläsaren och apparna som vanligt. Skyddet fortsätter när du har stängt appen.

Tryck på låset igen för att slå av.

### Startskärmen

![Startskärmen med siffror: 1 inställningar 2 lås 3 status 4 Endast webbläsare](images/main-sv.webp)

| Nr | Objekt | Beskrivning |
|---|---|---|
| 1 | Inställningar | Ändra DNS-server, SNI-inställning, proxy och språk. En prick visas när du har fått svar från Support |
| 2 | Lås | Slår på och av skyddet. Guld när det är på, blekt när det är av |
| 3 | Status | **HTTPS-skydd på** eller **HTTPS-skydd av** |
| 4 | Endast webbläsare | Använd appens egen webbläsare i stället för låset. Därefter öppnas appen direkt i webbläsaren |

### Slå på och av utan att öppna appen

![1 tryck på Redigera i Snabbinställningar, 2 dra upp rutan SecretDNS och 3 tryck på rutan för att slå på](images/tile-sv.webp)

1. Svep nedåt två gånger från skärmens överkant för att öppna Snabbinställningar och tryck på **Redigera** (pennan, 1 på bilden). På vissa telefoner ligger det i en meny.
2. Leta upp **SecretDNS** och dra upp den (2).
3. Från och med nu slår varje tryck på rutan på eller av (3).

Rutan fungerar på egen hand när du har slagit på låset i appen en gång. Om du ändrar inställningarna slår du av och på låset i appen en gång. Då använder även rutan de nya inställningarna.

### Endast webbläsare

![1 slå på Endast webbläsare, 2 ange en adress eller 3 tryck på en favorit, så öppnas sidan med 4 en grön sköld](images/browser-sv.webp)

Det här tar sig förbi blockeringen bara i appens egen webbläsare, utan VPN-anslutning.

1. Slå på **Endast webbläsare** på startskärmen (1 på bilden).
2. Ange en adress eller sökord längst ned (2), eller tryck på en favorit (3).
3. Sidan öppnas. Om skölden framför adressen är **grön** öppnades sidan med kringgåendet eller via proxyn (4). Är den grå öppnades sidan som vanligt.

För att gå tillbaka till låset slår du av **Endast webbläsare** på webbläsarens startsida.

![Webbläsarens startsida och en webbsida med siffror: 1 inställningar 2 favoriter 3 Endast webbläsare 4 adressfält 5 fliklista 6 tillbaka 7 sköld 8 adress 9 läs in igen 10 fliklista](images/browser-home-sv.webp)

| Nr | Objekt | Beskrivning |
|---|---|---|
| 1 | Inställningar | Öppnar inställningarna |
| 2 | Favoriter | Tryck för att öppna. **Håll fingret kvar** för att redigera eller ta bort |
| 3 | Endast webbläsare | Slå av för att gå tillbaka till låset |
| 4 | Adressfält | Ange en adress för att öppna den, eller ord för att söka på Google |
| 5 | Fliklista | Visar alla öppna flikar |
| 6 | Tillbaka | Går till föregående sida. På den första sidan kommer du till webbläsarens startsida. När det finns en sida att gå framåt till visas **›** bredvid |
| 7 | Sköld | Visar sidans status och menyn |
| 8 | Adress | Tryck för att ändra adressen eller göra en ny sökning |
| 9 | Läs in igen | Blir **×** medan sidan läses in, så att du kan stoppa |
| 10 | Fliklista | Visar alla öppna flikar |

När du bläddrar nedåt på en sida fälls fältet ihop. Bläddra uppåt eller tryck på det för att få tillbaka det.

![Sköldmenyn och fliklistan med siffror: 1 status 2 Lägg till i favoriter 3 Dela 4 Inställningar 5 flik 6 stäng flik 7 Stäng alla flikar 8 ny flik 9 klar](images/browser-menu-sv.webp)

| Nr | Objekt | Beskrivning |
|---|---|---|
| 1 | Status | Sköldens färg och webbplatsens namn |
| 2 | Lägg till i favoriter | Lägger sidan på startsidan. Finns den redan där blir valet **Ta bort från favoriter** |
| 3 | Dela | Öppnar telefonens delningsmeny |
| 4 | Inställningar | Öppnar inställningarna |
| 5 | Flik | Tryck för att gå till fliken. Fliken du var på har en blå ram |
| 6 | × | Stänger den fliken |
| 7 | ⋯ | **Stäng alla flikar** |
| 8 | ＋ | Öppnar en ny flik |
| 9 | ✓ | Går tillbaka till sidan du var på |

Dina öppna flikar finns kvar när du har stängt appen. Ingen webbhistorik sparas.

### Redigera favoriter

![1 håll fingret på en favorit, 2 välj Redigera, ändra namn och adress och 3 tryck på OK](images/favorites-sv.webp)

- **Lägga till** — öppna en sida och tryck på skölden → **Lägg till i favoriter**.
- **Ändra** — håll fingret på en favorit på startsidan och välj **Redigera**. Praktiskt för att korta ned en lång titel.
- **Ta bort** — håll fingret på den och välj **Ta bort**.

### Byta DNS-server

![1 välj DNS över HTTPS, 2 tryck på Lägg till DoH-server, 3 ange namn och adress och 4 tryck på OK, så finns 5 den markerade servern i listan](images/dns-sv.webp)

Välj metod under **Inställningar → DNS-server**.

| Metod | Betydelse | Markerad från början |
|---|---|---|
| Servrar | Frågar de DNS-servrar du väljer (standard) | Cloudflare (1.1.1.1) |
| DNS över HTTPS | Frågar med krypterade DNS-frågor | Cloudflare, cloudflare-dns.com |

Google finns också i listan, så där räcker det att markera. Andra servrar kan du ange själv.

1. Välj **Servrar** eller **DNS över HTTPS** (1 på bilden) och tryck på raden **Lägg till** nedanför (2).
2. Ange **Namn** och **Adress 1** (3). **Adress 2** är en reserv och kan lämnas tom.
3. Tryck på **OK** (4), så läggs servern till i listan, redan markerad (5).

| Metod | Exempel på adresser |
|---|---|
| Servrar | `8.8.8.8` |
| DNS över HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Om du markerar flera används de i ordning uppifrån. Tryck på ett namn i listan för att ändra eller ta bort det.

### SNI-inställning

![1 med Fragment alla utom 2 sidorna du anger; 3 med Fragmentⓜ 4 bara sidorna du anger](images/sni-sv.webp)

Här bestämmer du vilka sidor som får kringgåendet när du använder låset. Ange en domän per rad.

| Metod | Domänerna du anger |
|---|---|
| Fragment (standard) | **Undantas** från kringgåendet. Lämna tomt för att bevaka alla sidor och bara kringgå blockerade anslutningar |
| Fragmentⓜ | Är **de enda** som får kringgåendet. Allt annat skickas som det är |

Anger du `example.com` omfattas även `www.example.com` och `m.example.com`. Allt efter `#` räknas som en anteckning.

### Proxy

![1 ange en domän och 2 tryck på OK, 3 den läggs till i listan och bara den sidan öppnas via proxyn](images/proxy-sv.webp)

Ibland är det webbplatsen själv som blockerar besökare efter land. Lägg till en sådan sida under **Inställningar → Proxy → Lägg till domän**. Bara den domänen går via en server i ett annat land, och allt annat ansluter direkt som vanligt. Underdomäner ingår, och om du klistrar in en hel adress behålls bara domänen.

Låset och Endast webbläsare använder samma lista.

### Bra att ha i olika lägen

**När du ser "Anslutningen återställdes"**
Slå på låset och läs in sidan igen. Om det var SNI-blockering som bröt anslutningen öppnas den direkt.

**När en webbplats förvandlas till en varningssida**
Slå på låset och försök igen. Får du fortfarande samma sida byter du **DNS-server** till **DNS över HTTPS** och slår av och på låset.

**När en sida öppnas på wifi hemma men inte med mobildata**
Varje operatör blockerar på sitt eget sätt. Slå på låset medan du använder mobildata. Både LTE och 5G fungerar.

**På wifi på kafé eller hotell**
Välj **DNS över HTTPS** och slå på. DNS-frågorna om vilka sidor du vill till krypteras.

**När ett VPN utomlands är plågsamt långsamt**
SecretDNS tar ingen omväg via en server utomlands. Video spelas i din vanliga hastighet.

**När bankappen tror att du är utomlands på grund av ett VPN**
Din IP-adress ändras inte, så du ansluter fortfarande hemifrån. Domäner för banker och betalningar är undantagna från kringgåendet från början.

**När du jämt glömmer att slå på eller av**
Låt det bara vara på. Det agerar bara på blockerade anslutningar och håller tyst resten av tiden.

**När det ska gå fort, med en tumme**
Lägg rutan i Snabbinställningar. I samma stund som en sida inte öppnas sveper du nedåt och trycker en gång.

**När du installerar det på dina föräldrars telefon**
Slå på låset en gång åt dem och lägg till rutan. "Tryck här om det inte öppnas" är all utbildning som behövs. Du får förstås förklara det igen nästa högtid.

**När du inte vill röra telefonens inställningar**
Slå på **Endast webbläsare**. Då visas varken någon fråga om VPN-behörighet eller någon nyckelsymbol.

**När du redan använder en annan VPN-app**
Låt det VPN:et vara på och använd **Endast webbläsare**. Vill du använda låset i stället trycker du på **Öppna VPN-inställningar** och stänger av det andra VPN:et först.

**När spel och andra appar ska få vara som de är**
Med **Endast webbläsare** påverkas bara de sidor du öppnar i appens webbläsare.

**När bara en enda sida inte öppnas**
Välj **Fragmentⓜ** och ange bara den domänen. Resten av ditt internet lämnas i fred.

**När en sida beter sig konstigt efter att du slagit på**
Ange domänen i fältet för **Fragment** och slå av och på låset. Då skickas trafiken till den sidan som den är.

**När en sida säger att den inte är tillgänglig i ditt land (fel 451)**
Webbplatsen blockerar efter land. Lägg till domänen i **Proxy**, så nås bara den sidan från ett annat land.

**När du stöter på en landsspärr på tjänsteresan**
Gör likadant och lägg bara den blockerade sidan i **Proxy**. Kartor och meddelanden behåller sin vanliga hastighet.

**När du undrar om blockeringen verkligen kringgås**
Titta på skölden framför adressen i Endast webbläsare. Grönt betyder att sidan använde kringgåendet eller proxyn.

**När du vill ha 1.1.1.1 i stället för operatörens DNS**
Det är redan inställt på 1.1.1.1. Slå på, så gäller det för både wifi och mobildata.

**När du vill byta till 8.8.8.8**
Markera Google under **Servrar** och avmarkera Cloudflare.

**När du kör en egen DNS-server hemma**
Ange dess IPv4-adress med **Lägg till server** och markera bara den.

**När du är trött på att ställa in DNS för varje wifi-nätverk**
I telefonens inställningar anger du DNS för varje wifi-nätverk. I SecretDNS väljer du en gång, och det gäller för alla anslutningar.

**När du vill läsa klart kvällens artikel i morgon**
Stäng bara appen. Flikarna finns kvar. Om de växer till trettio dömer SecretDNS dig inte.

**När du har alldeles för många flikar**
Tryck på **⋯** i fliklistan och välj **Stäng alla flikar**. Du skulle ändå aldrig ha läst dem.

**När du vill öppna en favoritsida som en app**
Lägg till den i favoriterna och korta ned namnet. Den finns på startsidan så fort du öppnar appen.

**När du vill från den första sidan till startsidan**
Tryck på **Tillbaka** längst ned till vänster. Finns det ingen tidigare sida visas webbläsarens startsida.

**När du vill ändra en lång adress**
Tryck på adressen längst ned, så markeras hela. Skriv för att ersätta den, eller tryck en gång till för att redigera den.

**När du ändrade en inställning och inget hände**
Om det står **Gäller nästa gång du slår på HTTPS-skyddet.** i inställningarna slår du av och på låset. I Endast webbläsare gäller ändringar direkt.

**När samma sida är blockerad på datorn**
Använd [SecretDNS för Windows och macOS](https://github.com/kilhonet/SecretDNS). Orden och inställningarna är i stort sett desamma.

**När du vill berätta för oss om en sida som inte öppnas**
Skicka adressen och din operatör under **Inställningar → Support**. En prick visas på inställningsknappen när det finns ett svar.

### Vanliga frågor

#### Hur kommer jag förbi SNI-blockering i telefonen?

Hämta SecretDNS på Google Play och tryck på låset. Tryck på OK i anslutningsförfrågan första gången, så öppnas blockerade HTTPS-sidor.

#### Hur kommer jag åt blockerade sidor på Android när internetleverantören blockerar?

Slå på låset och försök igen. Om en varningssida fortsätter att visas väljer du **DNS över HTTPS** under **Inställningar → DNS-server** och slår av och på låset.

#### Hur byter jag DNS på Android?

Markera Cloudflare eller Google under **Inställningar → DNS-server** i SecretDNS och slå på låset. Det gäller för wifi och mobildata på en gång.

#### Hur använder jag DNS over HTTPS på Android?

Välj **DNS över HTTPS** under **Inställningar → DNS-server** och slå på låset. Cloudflare är redan valt.

#### Hur öppnar jag blockerade sidor utan VPN?

Slå på **Endast webbläsare** på startskärmen och ange en adress. Sidan öppnas i appens egen webbläsare utan VPN-anslutning.

#### Gör SecretDNS mitt internet långsammare?

Din trafik går inte genom någon extern server, så hastigheten är densamma. Bara de sidor du anger under Proxy går via en server i ett annat land.

#### Ändrar SecretDNS min IP-adress?

Den förblir densamma. Bara de sidor du anger under Proxy nås från en adress i ett annat land.

#### Är SecretDNS gratis?

Ja. Du hämtar appen gratis på Google Play, utan konto.

## Inställningar

![Inställningarna med siffror](images/settings-sv.webp)

Öppna dem med knappen uppe till höger på startskärmen. Ändringar sparas direkt.

| Nr | Objekt | Beskrivning | Standard |
|---|---|---|---|
| 1 | Meddelande | Visas när du ändrar något medan skyddet är på. Slå av och på låset för att det ska gälla | — |
| 2 | DNS-server | **Servrar** eller **DNS över HTTPS** | Servrar |
| 3 | Kryssruta | Markerade servrar används | Cloudflare |
| 4 | Servernamn | Tryck för att ändra namn och adress, eller för att ta bort | — |
| 5 | Lägg till server | Lägger till en ny DNS-server | — |
| 6 | SNI-inställning | **Fragment** eller **Fragmentⓜ**. Används med låset | Fragment |
| 7 | Domänfält | En domän per rad | Tomt |
| 8 | Proxy | Domäner som går via en server i ett annat land | Tomt |
| 9 | Support | Skicka en fråga eller ett önskemål och få svar | — |
| 10 | Språk | System, 22 språk | System |
| 11 | version | Versionen du använder | — |

## Systemkrav

- Android 7.0 eller senare
- Internetanslutning

## Uppdateringar

Nya versioner kommer via Google Play. Med automatiska uppdateringar påslagna i butiken har du alltid den senaste versionen.

## Licens

SecretDNS är **freeware**. Du kan ladda ner och använda appen gratis.

## Länkar

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS för PC (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Webbplats: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
