# SecretDNS

**App Android gratuita per aprire con un tocco i siti HTTPS bloccati tramite SNI. Senza server VPN all'estero, con DNS criptato (DNS over HTTPS) e un browser integrato.**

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
<picture><img src="assets/languages/it-active.svg" width="66" height="20" alt="Italiano"></picture>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=it)

> Questo documento è una traduzione. In caso di differenze fa fede la [versione coreana](README.ko.md).

![La prima schermata di SecretDNS con il lucchetto attivo, il browser integrato con lo scudo verde e le impostazioni con DNS su HTTPS selezionato](images/secretdns-it.webp)

## Panoramica

Un sito che ieri si apriva benissimo oggi finisce in "La connessione è stata reimpostata", oppure ti manda a una pagina di avviso che non hai mai chiesto. Anche con HTTPS, la **richiesta DNS** che cerca l'indirizzo del sito e il **nome del sito (SNI)** all'inizio della connessione viaggiano in chiaro, e gli apparati di filtraggio li leggono per interrompere la connessione.

SecretDNS aggira questo blocco con **un solo lucchetto**. Finché è attivo, sblocca le connessioni non solo nei browser come Chrome, ma anche nelle altre app. Il tuo traffico non fa il giro di un server all'estero. Tutto viene **gestito sul tuo telefono**, quindi velocità e indirizzo IP restano gli stessi. Funziona con LTE, 5G e Wi-Fi.

Se preferisci non toccare la connessione del telefono, attiva **Solo browser**. Il blocco viene aggirato soltanto per i siti che apri nel browser dell'app.

## Funzioni principali

- **Un tocco** — tocca il lucchetto per attivarlo, toccalo di nuovo per disattivarlo. Non serve un account.
- **Oltre il blocco SNI** — l'app interviene solo sulle connessioni bloccate, le altre passano come sempre. Un sito che si è aperto una volta, la volta dopo si collega subito.
- **Siti lasciati in pace** — più di 160 domini di banche, pagamenti, portali, messaggistica, negozi, scuole ed enti pubblici non vengono mai toccati.
- **Cambiare e criptare il DNS** — usa Cloudflare (1.1.1.1), Google (8.8.8.8) o un server DNS inserito da te. Scegli **DNS su HTTPS** e le tue richieste DNS vengono criptate.
- **Solo browser** — naviga nel browser dell'app, senza connessione VPN. Ci sono pannelli (le schede), preferiti e ricerca dalla barra degli indirizzi.
- **Proxy** — solo i domini che elenchi passano da un server in un altro paese. Serve per i siti che bloccano i visitatori in base al paese.
- **Riquadro nelle Impostazioni rapide** — scorri verso il basso e attivalo o disattivalo senza aprire l'app.
- **22 lingue**

## Download / Installazione

[Scarica da Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=it)

Sul computer usa [SecretDNS per Windows e macOS](https://github.com/kilhonet/SecretDNS). La sua pagina è <https://kilho.net/secretdns>.

## Come si usa

### Per iniziare

![1 tocca il lucchetto e 2 tocca OK nella richiesta di connessione, e il lucchetto diventa dorato](images/start-it.webp)

1. Apri SecretDNS e tocca il **lucchetto** (1 nell'immagine).
2. Solo la prima volta, Android chiede se consentire una connessione VPN. Tocca **OK** (2). L'autorizzazione serve a gestire le connessioni sul tuo telefono, non a collegarsi a un server VPN esterno.
3. Quando il lucchetto diventa di un oro brillante e vedi **Protezione HTTPS attivata**, hai finito. In alto sullo schermo compare il simbolo di una chiave.
4. Torna alla schermata Home e usa browser e app come sempre. La protezione continua anche dopo aver chiuso l'app.

Per disattivarla, tocca di nuovo il lucchetto.

### Prima schermata

![La prima schermata con i numeri: 1 impostazioni 2 lucchetto 3 stato 4 Solo browser](images/main-it.webp)

| N. | Voce | Descrizione |
|---|---|---|
| 1 | Impostazioni | Cambia server DNS, configurazione SNI, proxy e lingua. Compare un puntino quando l'Assistenza ti ha risposto |
| 2 | Lucchetto | Attiva e disattiva la protezione. Dorato quando è attiva, sbiadito quando non lo è |
| 3 | Stato | **Protezione HTTPS attivata** o **Protezione HTTPS disattivata** |
| 4 | Solo browser | Usa il browser dell'app al posto del lucchetto. Da quel momento l'app si apre direttamente nel browser |

### Attivare e disattivare senza aprire l'app

![1 tocca Modifica nelle Impostazioni rapide, 2 trascina in alto il riquadro di SecretDNS e 3 tocca il riquadro per attivarlo](images/tile-it.webp)

1. Scorri due volte verso il basso dal bordo superiore dello schermo per aprire le Impostazioni rapide, poi tocca **Modifica** (la matita, 1 nell'immagine). Su alcuni telefoni è dentro un menu.
2. Trova **SecretDNS** e trascinalo in alto (2).
3. Da ora in poi, ogni tocco sul riquadro attiva o disattiva (3).

Il riquadro funziona da solo dopo che hai attivato una volta il lucchetto nell'app. Se cambi le impostazioni, disattiva e riattiva una volta il lucchetto nell'app. Così anche il riquadro usa le nuove impostazioni.

### Solo browser

![1 attiva Solo browser, 2 inserisci un indirizzo o 3 tocca un preferito, e il sito si apre con 4 uno scudo verde](images/browser-it.webp)

Aggira i blocchi soltanto nel browser dell'app, senza connessione VPN.

1. Attiva **Solo browser** nella prima schermata (1 nell'immagine).
2. Inserisci in basso un indirizzo o le parole da cercare (2), oppure tocca un preferito (3).
3. La pagina si apre. Se lo scudo davanti all'indirizzo è **verde**, il sito è stato aperto aggirando il blocco o tramite il proxy (4). Se è grigio, si è aperto normalmente.

Per tornare alla schermata del lucchetto, disattiva **Solo browser** nella pagina iniziale del browser.

![La pagina iniziale del browser e una pagina con i numeri: 1 impostazioni 2 preferiti 3 Solo browser 4 casella dell'indirizzo 5 elenco dei pannelli 6 indietro 7 scudo 8 indirizzo 9 ricarica 10 elenco dei pannelli](images/browser-home-it.webp)

| N. | Voce | Descrizione |
|---|---|---|
| 1 | Impostazioni | Apre la schermata delle impostazioni |
| 2 | Preferiti | Tocca per aprire. **Tieni premuto** per modificare o eliminare |
| 3 | Solo browser | Disattivalo per tornare al lucchetto |
| 4 | Casella dell'indirizzo | Inserisci un indirizzo per aprirlo, o delle parole per cercare su Google |
| 5 | Elenco dei pannelli | Mostra tutti i pannelli aperti |
| 6 | Indietro | Va alla pagina precedente. Dalla prima pagina torna alla pagina iniziale del browser. Quando c'è una pagina successiva, accanto compare **›** |
| 7 | Scudo | Mostra lo stato di questo sito e il menu |
| 8 | Indirizzo | Tocca per cambiare l'indirizzo o fare una nuova ricerca |
| 9 | Ricarica | Durante il caricamento diventa **×**, per interromperlo |
| 10 | Elenco dei pannelli | Mostra tutti i pannelli aperti |

Se scorri la pagina verso il basso, la barra si riduce. Scorri verso l'alto o toccala per farla tornare.

![Il menu dello scudo e l'elenco dei pannelli con i numeri: 1 stato 2 Aggiungi a Preferiti 3 Condividi 4 Impostazioni 5 pannello 6 chiudi pannello 7 Chiudi tutti i pannelli 8 nuovo pannello 9 fine](images/browser-menu-it.webp)

| N. | Voce | Descrizione |
|---|---|---|
| 1 | Stato | Il colore dello scudo e il nome di questo sito |
| 2 | Aggiungi a Preferiti | Mette questa pagina nella pagina iniziale. Se c'è già, la voce diventa **Rimuovi dai Preferiti** |
| 3 | Condividi | Apre il menu di condivisione del telefono |
| 4 | Impostazioni | Apre la schermata delle impostazioni |
| 5 | Pannello | Tocca per passare a quel pannello. Quello in cui eri ha il bordo blu |
| 6 | × | Chiude quel pannello |
| 7 | ⋯ | **Chiudi tutti i pannelli** |
| 8 | ＋ | Apre un nuovo pannello |
| 9 | ✓ | Torna alla pagina in cui eri |

I pannelli aperti restano lì anche dopo aver chiuso l'app. La cronologia di navigazione non viene conservata.

### Modificare i preferiti

![1 tieni premuto un preferito, 2 scegli Modifica, cambia nome e indirizzo e 3 tocca OK](images/favorites-it.webp)

- **Aggiungere** — apri una pagina e tocca lo scudo → **Aggiungi a Preferiti**.
- **Cambiare** — nella pagina iniziale, tieni premuto un preferito e scegli **Modifica**. Comodo per accorciare un titolo lungo.
- **Togliere** — tieni premuto e scegli **Elimina**.

### Cambiare il server DNS

![1 scegli DNS su HTTPS, 2 tocca Aggiungi server DoH, 3 inserisci nome e indirizzo e 4 tocca OK, e 5 il server selezionato è nell'elenco](images/dns-it.webp)

Scegli il metodo in **Impostazioni → Server DNS**.

| Metodo | Significato | Selezionato all'inizio |
|---|---|---|
| Server | Chiede ai server DNS che scegli tu (predefinito) | Cloudflare (1.1.1.1) |
| DNS su HTTPS | Chiede con richieste DNS criptate | Cloudflare, cloudflare-dns.com |

Nell'elenco c'è anche Google: basta mettere la spunta. Qualsiasi altro server puoi inserirlo tu.

1. Scegli **Server** o **DNS su HTTPS** (1 nell'immagine) e tocca sotto la riga per **aggiungere** un server (2).
2. Inserisci **Nome** e **Indirizzo 1** (3). **Indirizzo 2** è di riserva e può restare vuoto.
3. Tocca **OK** (4) e il server entra nell'elenco, già selezionato (5).

| Metodo | Esempi di indirizzo |
|---|---|
| Server | `8.8.8.8` |
| DNS su HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Se ne selezioni più di uno, vengono usati in ordine dall'alto. Tocca un nome nell'elenco per modificarlo o eliminarlo.

### Configurazione SNI

![1 con Frammento, tutti tranne 2 i siti che elenchi; 3 con Frammentoⓜ, 4 solo i siti che elenchi](images/sni-it.webp)

Qui decidi per quali siti aggirare il blocco quando usi il lucchetto. Scrivi un dominio per riga.

| Metodo | I domini che elenchi |
|---|---|
| Frammento (predefinito) | Restano **esclusi**. Lascia vuoto per tenere d'occhio tutti i siti e intervenire solo sulle connessioni bloccate |
| Frammentoⓜ | Sono **gli unici** su cui l'app interviene. Tutto il resto passa così com'è |

Se scrivi `example.com`, valgono anche `www.example.com` e `m.example.com`. Tutto ciò che segue `#` è considerato una nota.

### Proxy

![1 inserisci un dominio e 2 tocca OK, 3 entra nell'elenco, e solo quel sito si apre tramite il proxy](images/proxy-it.webp)

A volte è il sito stesso a bloccare i visitatori in base al paese. Aggiungi un sito così in **Impostazioni → Proxy → Aggiungi dominio**. Solo quel dominio passa da un server in un altro paese, tutto il resto si collega direttamente come sempre. I sottodomini sono compresi e, se incolli un indirizzo intero, resta solo il dominio.

Il lucchetto e Solo browser usano lo stesso elenco.

### Situazioni utili

**Quando appare "La connessione è stata reimpostata"**
Attiva il lucchetto e ricarica la pagina. Se a interrompere la connessione era un blocco SNI, si apre subito.

**Quando al posto del sito esce una pagina di avviso**
Attiva il lucchetto e riprova. Se esce ancora la stessa pagina, passa in **Server DNS** a **DNS su HTTPS**, poi disattiva e riattiva il lucchetto.

**Quando un sito si apre con il Wi-Fi di casa ma non con i dati mobili**
Ogni operatore blocca a modo suo. Attiva il lucchetto mentre sei sulla rete mobile. Vanno bene sia LTE sia 5G.

**Sul Wi-Fi di un bar o di un hotel**
Scegli **DNS su HTTPS** e attiva la protezione. Le richieste DNS che chiedono di ogni sito vengono criptate.

**Quando una VPN con server all'estero è lenta da morire**
SecretDNS non fa il giro di un server all'estero. I video vanno alla tua velocità normale.

**Quando l'app della banca ti crede all'estero per colpa di una VPN**
Il tuo indirizzo IP non cambia, quindi continui a collegarti da casa. I domini di banche e pagamenti sono esclusi fin dall'inizio.

**Quando ti dimentichi sempre di attivarlo o disattivarlo**
Lascialo attivo e basta. Interviene solo sulle connessioni bloccate e per il resto se ne sta buono.

**Quando lo vuoi attivare in fretta, con un pollice solo**
Metti il riquadro nelle Impostazioni rapide. Appena un sito non si apre, scorri verso il basso e tocca una volta.

**Quando lo installi sul telefono dei tuoi**
Attiva tu il lucchetto una volta e aggiungi il riquadro. "Se non si apre, tocca qui" è tutto il corso di cui hanno bisogno. Naturalmente glielo rispiegherai alle prossime feste.

**Quando non vuoi toccare le impostazioni del telefono**
Attiva **Solo browser**. Niente finestra di autorizzazione VPN e niente simbolo della chiave.

**Quando usi già un'altra app VPN**
Lascia attiva quella VPN e usa **Solo browser**. Se invece vuoi usare il lucchetto, tocca **Apri impostazioni VPN** e disattiva prima l'altra VPN.

**Quando giochi e altre app devono restare come sono**
Con **Solo browser** cambia qualcosa solo per i siti che apri nel browser dell'app.

**Quando non si apre un sito soltanto**
Scegli **Frammentoⓜ** ed elenca solo quel dominio. Il resto di Internet non viene toccato.

**Quando un sito si comporta in modo strano dopo l'attivazione**
Scrivi quel dominio nella casella di **Frammento**, poi disattiva e riattiva il lucchetto. Da lì in poi quel sito passa così com'è.

**Quando una pagina dice di non essere disponibile nel tuo paese (errore 451)**
Il sito blocca in base al paese. Aggiungi il suo dominio in **Proxy**, e solo quel sito viene raggiunto da un altro paese.

**Quando in viaggio di lavoro trovi un blocco per paese**
Fai lo stesso e aggiungi in **Proxy** solo il sito bloccato. Mappe e messaggi mantengono la velocità normale.

**Quando ti chiedi se il blocco viene davvero aggirato**
In Solo browser, guarda lo scudo davanti all'indirizzo. Verde vuol dire che il blocco è stato aggirato o che il sito è passato dal proxy.

**Quando vuoi 1.1.1.1 al posto del DNS del tuo operatore**
È già impostato su 1.1.1.1. Attiva la protezione e vale sia per il Wi-Fi sia per i dati mobili.

**Quando vuoi passare a 8.8.8.8**
In **Server**, seleziona Google e togli la spunta a Cloudflare.

**Quando hai un tuo server DNS in casa**
Inserisci il suo indirizzo IPv4 con **Aggiungi server** e seleziona solo quello.

**Quando sei stufo di impostare il DNS per ogni rete Wi-Fi**
Nelle impostazioni del telefono lo inserisci rete per rete. In SecretDNS scegli una volta e vale per ogni connessione.

**Quando vuoi finire domani l'articolo di stasera**
Chiudi pure l'app. I pannelli saranno ancora lì. Se diventano trenta, SecretDNS non ti giudica.

**Quando hai decisamente troppi pannelli**
Tocca **⋯** nell'elenco dei pannelli e scegli **Chiudi tutti i pannelli**. Tanto non li avresti mai letti.

**Quando vuoi aprire un sito del cuore come fosse un'app**
Aggiungilo ai preferiti e accorcia il nome. Lo trovi nella pagina iniziale appena apri l'app.

**Quando dalla prima pagina vuoi tornare alla pagina iniziale**
Tocca **Indietro** in basso a sinistra. Se non c'è una pagina precedente, appare la pagina iniziale del browser.

**Quando vuoi cambiare un indirizzo lungo**
Tocca l'indirizzo in basso e viene selezionato tutto. Scrivi per sostituirlo, o tocca ancora una volta per modificarlo.

**Quando hai cambiato un'impostazione e non succede nulla**
Se nelle impostazioni leggi **Verrà applicato alla prossima attivazione della protezione HTTPS.**, disattiva e riattiva il lucchetto. In Solo browser le modifiche valgono subito.

**Quando lo stesso sito è bloccato anche sul computer**
Usa [SecretDNS per Windows e macOS](https://github.com/kilhonet/SecretDNS). Termini e impostazioni sono più o meno gli stessi.

**Quando vuoi segnalarci un sito che non si apre**
Mandaci l'indirizzo e il tuo operatore da **Impostazioni → Assistenza**. Quando c'è una risposta, sul pulsante delle impostazioni compare un puntino.

### Domande frequenti

#### Come aggirare il blocco SNI sul telefono?

Scarica SecretDNS da Google Play e tocca il lucchetto. La prima volta tocca OK nella richiesta di connessione, e i siti HTTPS bloccati si aprono.

#### Come aprire siti bloccati dal provider su Android?

Attiva il lucchetto e riprova. Se continua ad apparire una pagina di avviso, scegli **DNS su HTTPS** in **Impostazioni → Server DNS**, poi disattiva e riattiva il lucchetto.

#### Come cambiare DNS su Android?

In SecretDNS, seleziona Cloudflare o Google in **Impostazioni → Server DNS** e attiva il lucchetto. Vale insieme per Wi-Fi e dati mobili.

#### Come usare DNS over HTTPS su Android?

Scegli **DNS su HTTPS** in **Impostazioni → Server DNS** e attiva il lucchetto. Cloudflare è già selezionato.

#### Come sbloccare siti bloccati senza VPN?

Attiva **Solo browser** nella prima schermata e inserisci un indirizzo. Il sito si apre nel browser dell'app, senza connessione VPN.

#### SecretDNS rallenta Internet?

Il tuo traffico non passa da un server esterno, quindi la velocità resta la stessa. Solo i siti che elenchi in Proxy passano da un server in un altro paese.

#### SecretDNS cambia il mio indirizzo IP?

Resta lo stesso. Solo i siti che elenchi in Proxy vengono raggiunti da un indirizzo di un altro paese.

#### SecretDNS è gratis?

Sì. Lo scarichi gratis da Google Play, senza account.

## Impostazioni

![La schermata delle impostazioni con i numeri](images/settings-it.webp)

Si apre con il pulsante in alto a destra nella prima schermata. Le modifiche vengono salvate subito.

| N. | Voce | Descrizione | Predefinito |
|---|---|---|---|
| 1 | Avviso | Compare quando cambi qualcosa mentre la protezione è attiva. Disattiva e riattiva il lucchetto per applicarlo | — |
| 2 | Server DNS | **Server** o **DNS su HTTPS** | Server |
| 3 | Casella di selezione | Vengono usati i server selezionati | Cloudflare |
| 4 | Nome del server | Tocca per cambiare nome e indirizzo, o per eliminarlo | — |
| 5 | Aggiungi server | Aggiunge un nuovo server DNS | — |
| 6 | Configurazione SNI | **Frammento** o **Frammentoⓜ**. Si usa con il lucchetto | Frammento |
| 7 | Casella dei domini | Un dominio per riga | Vuoto |
| 8 | Proxy | Domini che passano da un server in un altro paese | Vuoto |
| 9 | Assistenza | Manda una domanda o un desiderio e ricevi una risposta | — |
| 10 | Lingua | Sistema, 22 lingue | Sistema |
| 11 | version | La versione che stai usando | — |

## Requisiti

- Android 7.0 o versioni successive
- Connessione a Internet

## Aggiornamenti

Le nuove versioni arrivano da Google Play. Con gli aggiornamenti automatici attivi nello store, hai sempre l'ultima versione.

## Licenza

SecretDNS è **freeware**. Puoi scaricarlo e usarlo gratis.

## Link

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS per PC (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Sito web: <https://kilho.net>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
