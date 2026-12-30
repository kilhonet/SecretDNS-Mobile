# SecretDNS

**L'application Android gratuite qui débloque d'un geste les sites HTTPS coupés par le blocage SNI. Sans serveur VPN à l'étranger, avec DNS chiffré (DNS over HTTPS) et navigateur intégré.**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<picture><img src="assets/languages/fr-active.svg" width="66" height="20" alt="Français"></picture>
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
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=fr)

> Ce document est une traduction. En cas de différence, la [version coréenne](README.ko.md) fait foi.

![Le premier écran de SecretDNS avec le cadenas activé, le navigateur intégré avec un bouclier vert, et les réglages avec DNS sur HTTPS sélectionné](images/secretdns-fr.webp)

## Présentation

Un site qui s'ouvrait très bien hier se termine aujourd'hui par « La connexion a été réinitialisée », ou vous envoie vers une page d'avertissement que vous n'avez jamais demandée. Même en HTTPS, la **requête DNS** qui cherche l'adresse du site et le **nom du site (SNI)** au début de la connexion circulent en clair, et des équipements de filtrage les lisent pour couper la connexion.

SecretDNS contourne ce blocage avec **un simple cadenas**. Tant qu'il est activé, il débloque les connexions dans les navigateurs comme Chrome, mais aussi dans vos autres applications. Votre trafic ne fait pas de détour par un serveur à l'étranger. Tout est **traité sur votre téléphone** : votre débit et votre adresse IP restent les mêmes. Il fonctionne en LTE, en 5G et en Wi-Fi.

Si vous préférez ne pas toucher à la connexion du téléphone, activez **Navigateur uniquement**. Le contournement ne s'applique alors qu'aux sites que vous ouvrez dans le navigateur de l'application.

## Fonctionnalités

- **Un seul geste** — Touchez le cadenas pour l'activer, touchez-le encore pour le désactiver. Aucun compte à créer.
- **Contourner le blocage SNI** — Le contournement ne s'applique qu'aux connexions bloquées, le reste passe comme d'habitude. Une fois qu'un site s'est ouvert, la connexion suivante est immédiate.
- **Des sites laissés tranquilles** — Plus de 160 domaines de banques, paiement, portails, messageries, boutiques, écoles et services publics ne sont jamais touchés.
- **Changer et chiffrer le DNS** — Utilisez Cloudflare (1.1.1.1), Google (8.8.8.8) ou un serveur DNS que vous saisissez vous-même. Choisissez **DNS sur HTTPS** et vos requêtes DNS sont chiffrées.
- **Navigateur uniquement** — Naviguez dans le navigateur de l'application, sans connexion VPN. Il a des onglets, des favoris et la recherche depuis la barre d'adresse.
- **Proxy** — Seuls les domaines que vous indiquez passent par un serveur dans un autre pays. Pratique pour les sites qui bloquent les visiteurs selon leur pays.
- **Bloc Réglages rapides** — Balayez vers le bas et activez ou désactivez sans ouvrir l'application.
- **22 langues**

## Téléchargement / Installation

[Télécharger sur Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=fr)

Sur ordinateur, utilisez [SecretDNS pour Windows et macOS](https://github.com/kilhonet/SecretDNS/blob/main/README.fr.md). Sa page est <https://kilho.net/secretdns>.

## Utilisation

### Premiers pas

![1 toucher le cadenas et 2 toucher OK dans la demande de connexion : le cadenas devient doré](images/start-fr.webp)

1. Ouvrez SecretDNS et touchez le **cadenas** (1 sur l'image).
2. La première fois seulement, Android demande s'il faut autoriser une connexion VPN. Touchez **OK** (2). Cette autorisation sert à traiter les connexions sur votre téléphone, pas à vous connecter à un serveur VPN externe.
3. Quand le cadenas prend une couleur dorée bien vive et que **Protection HTTPS activée** s'affiche, c'est prêt. Une clé apparaît en haut de l'écran.
4. Revenez à l'écran d'accueil et utilisez votre navigateur et vos applications comme d'habitude. La protection continue après la fermeture de l'application.

Pour la désactiver, touchez de nouveau le cadenas.

### Premier écran

![Le premier écran, numéroté : 1 réglages 2 cadenas 3 état 4 Navigateur uniquement](images/main-fr.webp)

| N° | Élément | Description |
|---|---|---|
| 1 | Réglages | Changez le serveur DNS, la configuration SNI, le proxy et la langue. Un point apparaît quand l'assistance vous a répondu |
| 2 | Cadenas | Active et désactive la protection. Doré quand elle est activée, pâle quand elle est désactivée |
| 3 | État | **Protection HTTPS activée** ou **Protection HTTPS désactivée** |
| 4 | Navigateur uniquement | Utilisez le navigateur de l'application à la place du cadenas. Ensuite, l'application s'ouvre directement sur le navigateur |

### Activer et désactiver sans ouvrir l'application

![1 toucher Modifier dans les Réglages rapides, 2 faire glisser le bloc SecretDNS vers le haut et 3 toucher le bloc pour l'activer](images/tile-fr.webp)

1. Balayez deux fois vers le bas depuis le haut de l'écran pour ouvrir les Réglages rapides, puis touchez **Modifier** (le crayon, 1 sur l'image). Sur certains téléphones, il se trouve dans un menu.
2. Cherchez **SecretDNS** et faites-le glisser vers le haut (2).
3. Désormais, chaque appui sur le bloc active ou désactive la protection (3).

Le bloc fonctionne tout seul une fois que vous avez activé le cadenas dans l'application. Si vous changez les réglages, désactivez puis réactivez une fois le cadenas dans l'application. Le bloc utilise alors aussi les nouveaux réglages.

### Navigateur uniquement

![1 activer Navigateur uniquement, 2 saisir une adresse ou 3 toucher un favori, et le site s'ouvre avec 4 un bouclier vert](images/browser-fr.webp)

Ce mode contourne le blocage uniquement dans le navigateur de l'application, sans connexion VPN.

1. Activez **Navigateur uniquement** sur le premier écran (1 sur l'image).
2. Saisissez une adresse ou des mots à rechercher en bas (2), ou touchez un favori (3).
3. La page s'ouvre. Si le bouclier devant l'adresse est **vert**, le site a été ouvert grâce au contournement ou par le proxy (4). S'il est gris, le site s'est ouvert comme d'habitude.

Pour revenir à l'écran du cadenas, désactivez **Navigateur uniquement** sur l'accueil du navigateur.

![L'accueil du navigateur et une page, numérotés : 1 réglages 2 favoris 3 Navigateur uniquement 4 champ d'adresse 5 liste des onglets 6 retour 7 bouclier 8 adresse 9 actualiser 10 liste des onglets](images/browser-home-fr.webp)

| N° | Élément | Description |
|---|---|---|
| 1 | Réglages | Ouvre l'écran des réglages |
| 2 | Favoris | Touchez pour ouvrir. **Appuyez longuement** pour modifier ou supprimer |
| 3 | Navigateur uniquement | Désactivez-le pour revenir au cadenas |
| 4 | Champ d'adresse | Saisissez une adresse pour l'ouvrir, ou des mots pour chercher sur Google |
| 5 | Liste des onglets | Affiche tous vos onglets ouverts |
| 6 | Retour | Revient à la page précédente. Sur la première page, il ramène à l'accueil du navigateur. Quand il y a une page suivante, **›** apparaît à côté |
| 7 | Bouclier | Affiche l'état de ce site et le menu |
| 8 | Adresse | Touchez pour modifier l'adresse ou lancer une nouvelle recherche |
| 9 | Actualiser | Devient **×** pendant le chargement de la page, pour l'arrêter |
| 10 | Liste des onglets | Affiche tous vos onglets ouverts |

Faites défiler une page vers le bas et la barre se replie. Remontez ou touchez-la pour la faire revenir.

![Le menu du bouclier et la liste des onglets, numérotés : 1 état 2 Ajouter aux favoris 3 Partager 4 Réglages 5 onglet 6 fermer l'onglet 7 Fermer tous les onglets 8 nouvel onglet 9 terminé](images/browser-menu-fr.webp)

| N° | Élément | Description |
|---|---|---|
| 1 | État | La couleur du bouclier et le nom de ce site |
| 2 | Ajouter aux favoris | Place cette page sur l'accueil. Si elle y est déjà, l'élément devient **Retirer des favoris** |
| 3 | Partager | Ouvre le menu de partage du téléphone |
| 4 | Réglages | Ouvre l'écran des réglages |
| 5 | Onglet | Touchez pour aller à cet onglet. Celui que vous regardiez a un contour bleu |
| 6 | × | Ferme cet onglet |
| 7 | ⋯ | **Fermer tous les onglets** |
| 8 | ＋ | Ouvre un nouvel onglet |
| 9 | ✓ | Revient à la page que vous regardiez |

Vos onglets ouverts sont toujours là après la fermeture de l'application. Aucun historique de navigation n'est conservé.

### Modifier les favoris

![1 appuyer longuement sur un favori, 2 choisir Modifier, changer le nom et l'adresse et 3 toucher OK](images/favorites-fr.webp)

- **Ajouter** — Ouvrez une page et touchez le bouclier → **Ajouter aux favoris**.
- **Changer** — Sur l'accueil, appuyez longuement sur un favori et choisissez **Modifier**. Pratique pour raccourcir un titre à rallonge.
- **Retirer** — Appuyez longuement dessus et choisissez **Supprimer**.

### Changer de serveur DNS

![1 choisir DNS sur HTTPS, 2 toucher Ajouter un serveur DoH, 3 saisir un nom et une adresse et 4 toucher OK, et 5 le serveur coché est dans la liste](images/dns-fr.webp)

Choisissez la méthode dans **Réglages → Serveur DNS**.

| Méthode | Signification | Coché au départ |
|---|---|---|
| Serveurs | Interroge les serveurs DNS de votre choix (par défaut) | Cloudflare (1.1.1.1) |
| DNS sur HTTPS | Interroge avec des requêtes DNS chiffrées | Cloudflare, cloudflare-dns.com |

Google est aussi dans la liste, il suffit de le cocher. Vous pouvez saisir vous-même tout autre serveur.

1. Choisissez **Serveurs** ou **DNS sur HTTPS** (1 sur l'image) et touchez la ligne d'**ajout** en dessous (2).
2. Saisissez **Nom** et **Adresse 1** (3). **Adresse 2** est une adresse de secours et peut rester vide.
3. Touchez **OK** (4) et le serveur s'ajoute à la liste, déjà coché (5).

| Méthode | Exemples d'adresse |
|---|---|
| Serveurs | `8.8.8.8` |
| DNS sur HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Si vous en cochez plusieurs, ils sont utilisés dans l'ordre, en partant du haut. Touchez un nom dans la liste pour le modifier ou le supprimer.

### Configuration SNI

![1 avec Fragment, tout sauf 2 les sites que vous indiquez ; 3 avec Fragmentⓜ, 4 uniquement les sites que vous indiquez](images/sni-fr.webp)

Ce réglage décide à quels sites s'applique le contournement quand vous utilisez le cadenas. Saisissez un domaine par ligne.

| Méthode | Les domaines que vous indiquez |
|---|---|
| Fragment (par défaut) | Sont **exclus** du contournement. Laissez vide pour surveiller tous les sites et ne contourner que les connexions bloquées |
| Fragmentⓜ | Sont **les seuls** à profiter du contournement. Tout le reste passe tel quel |

Saisir `example.com` couvre aussi `www.example.com` et `m.example.com`. Tout ce qui suit `#` est considéré comme une note.

### Proxy

![1 saisir un domaine et 2 toucher OK, 3 il s'ajoute à la liste, et seul ce site s'ouvre par le proxy](images/proxy-fr.webp)

Parfois, c'est le site lui-même qui bloque les visiteurs selon leur pays. Ajoutez un tel site dans **Réglages → Proxy → Ajouter un domaine**. Seul ce domaine passe par un serveur dans un autre pays, tout le reste se connecte directement comme d'habitude. Les sous-domaines sont inclus, et si vous collez une adresse entière, seul le domaine est gardé.

Le cadenas et Navigateur uniquement partagent la même liste.

### Situations pratiques

**Quand « La connexion a été réinitialisée » s'affiche**
Activez le cadenas et actualisez la page. Si c'est le blocage SNI qui a coupé la connexion, la page s'ouvre aussitôt.

**Quand un site se transforme en page d'avertissement**
Activez le cadenas et réessayez. Si la même page revient, réglez **Serveur DNS** sur **DNS sur HTTPS**, puis désactivez et réactivez le cadenas.

**Quand un site s'ouvre sur le Wi-Fi de la maison mais pas en données mobiles**
Chaque opérateur bloque à sa manière. Activez le cadenas pendant que vous êtes en données mobiles. La LTE et la 5G fonctionnent toutes les deux.

**Sur le Wi-Fi d'un café ou d'un hôtel**
Choisissez **DNS sur HTTPS** et activez. Les requêtes DNS qui demandent chaque site sont chiffrées.

**Quand un VPN à l'étranger est d'une lenteur désespérante**
SecretDNS ne fait pas de détour par un serveur à l'étranger. Les vidéos se lisent à votre vitesse normale.

**Quand votre appli bancaire vous croit à l'étranger à cause d'un VPN**
Votre adresse IP ne change pas, vous vous connectez donc toujours depuis chez vous. Les domaines de banque et de paiement sont exclus du contournement dès le départ.

**Quand vous oubliez sans cesse de l'activer ou de le désactiver**
Laissez-le activé, tout simplement. Il n'agit que sur les connexions bloquées et reste discret le reste du temps.

**Quand il faut l'activer vite, d'un seul pouce**
Placez le bloc dans les Réglages rapides. Dès qu'un site ne s'ouvre pas, balayez vers le bas et touchez une fois.

**Quand vous l'installez sur le téléphone de vos parents**
Activez une fois le cadenas pour eux et ajoutez le bloc. « Si ça ne s'ouvre pas, touche ça » : la formation est terminée. Bien sûr, vous réexpliquerez tout au prochain repas de famille.

**Quand vous ne voulez pas toucher aux réglages du téléphone**
Activez **Navigateur uniquement**. Pas de fenêtre d'autorisation VPN, pas de clé en haut de l'écran.

**Quand vous utilisez déjà une autre application VPN**
Laissez ce VPN activé et utilisez **Navigateur uniquement**. Pour utiliser plutôt le cadenas, touchez **Ouvrir les réglages VPN** et désactivez d'abord l'autre VPN.

**Quand les jeux et les autres applications doivent rester comme ils sont**
Avec **Navigateur uniquement**, seuls les sites que vous ouvrez dans le navigateur de l'application sont concernés.

**Quand un seul site refuse de s'ouvrir**
Choisissez **Fragmentⓜ** et n'indiquez que ce domaine. Le reste de votre Internet n'est pas touché.

**Quand un site se comporte bizarrement après l'activation**
Saisissez ce domaine dans le champ **Fragment**, puis désactivez et réactivez le cadenas. Ce site passe alors tel quel.

**Quand une page dit qu'elle n'est pas disponible dans votre pays (erreur 451)**
Le site bloque selon le pays. Ajoutez son domaine à **Proxy**, et seul ce site est joint depuis un autre pays.

**Quand vous tombez sur une restriction de pays en déplacement**
Faites de même et n'ajoutez que le site bloqué à **Proxy**. Les cartes et la messagerie gardent leur vitesse normale.

**Quand vous vous demandez si le contournement marche vraiment**
Avec Navigateur uniquement, regardez le bouclier devant l'adresse. Vert, le site est passé par le contournement ou le proxy.

**Quand vous voulez 1.1.1.1 plutôt que le DNS de votre opérateur**
C'est déjà réglé sur 1.1.1.1. Activez, et cela s'applique au Wi-Fi comme aux données mobiles.

**Quand vous voulez passer à 8.8.8.8**
Sous **Serveurs**, cochez Google et décochez Cloudflare.

**Quand vous avez votre propre serveur DNS à la maison**
Saisissez son adresse IPv4 avec **Ajouter un serveur** et ne cochez que celui-là.

**Quand vous en avez assez de régler le DNS pour chaque réseau Wi-Fi**
Dans les réglages du téléphone, il faut le saisir pour chaque réseau Wi-Fi. Dans SecretDNS, vous choisissez une fois et cela s'applique à toutes les connexions.

**Quand vous voulez finir demain l'article de ce soir**
Fermez simplement l'application. Vos onglets seront là. S'ils arrivent à trente, SecretDNS ne vous jugera pas.

**Quand vous avez beaucoup trop d'onglets**
Touchez **⋯** dans la liste des onglets et choisissez **Fermer tous les onglets**. De toute façon, vous n'alliez jamais les lire.

**Quand vous voulez ouvrir un site préféré comme une application**
Ajoutez-le à vos favoris et raccourcissez son nom. Il est sur l'accueil dès que vous ouvrez l'application.

**Quand vous voulez revenir de la première page à l'accueil**
Touchez **Retour** en bas à gauche. S'il n'y a pas de page précédente, l'accueil du navigateur s'affiche.

**Quand vous voulez modifier une longue adresse**
Touchez l'adresse en bas : elle est sélectionnée en entier. Tapez pour la remplacer, ou touchez encore une fois pour la modifier.

**Quand vous avez changé un réglage et que rien ne se passe**
Si l'écran des réglages affiche **S’applique à la prochaine activation de la protection HTTPS.**, désactivez puis réactivez le cadenas. Avec Navigateur uniquement, les changements s'appliquent aussitôt.

**Quand le même site est bloqué sur votre ordinateur**
Utilisez [SecretDNS pour Windows et macOS](https://github.com/kilhonet/SecretDNS/blob/main/README.fr.md). Les termes et les réglages sont à peu près les mêmes.

**Quand vous voulez nous signaler un site qui ne s'ouvre pas**
Envoyez son adresse et le nom de votre opérateur dans **Réglages → Assistance**. Un point apparaît sur le bouton des réglages quand il y a une réponse.

### Questions fréquentes

#### Comment contourner le blocage SNI sur mon téléphone ?

Téléchargez SecretDNS sur Google Play et touchez le cadenas. Touchez OK dans la demande de connexion la première fois, et les sites HTTPS bloqués s'ouvrent.

#### Comment accéder à un site bloqué par mon FAI sur Android ?

Activez le cadenas et réessayez. Si une page d'avertissement continue de s'afficher, choisissez **DNS sur HTTPS** dans **Réglages → Serveur DNS**, puis désactivez et réactivez le cadenas.

#### Comment changer de DNS sur Android ?

Dans SecretDNS, cochez Cloudflare ou Google dans **Réglages → Serveur DNS** et activez le cadenas. Cela s'applique d'un coup au Wi-Fi et aux données mobiles.

#### Comment utiliser DNS over HTTPS (DNS chiffré) sur Android ?

Choisissez **DNS sur HTTPS** dans **Réglages → Serveur DNS** et activez le cadenas. Cloudflare est déjà sélectionné.

#### Comment débloquer un site sans VPN ?

Activez **Navigateur uniquement** sur le premier écran et saisissez une adresse. Le site s'ouvre dans le navigateur de l'application, sans connexion VPN.

#### SecretDNS ralentit-il ma connexion Internet ?

Votre trafic ne passe pas par un serveur externe, la vitesse reste donc la même. Seuls les sites que vous indiquez sous Proxy passent par un serveur dans un autre pays.

#### SecretDNS change-t-il mon adresse IP ?

Elle reste la même. Seuls les sites que vous indiquez sous Proxy sont joints depuis une adresse d'un autre pays.

#### SecretDNS est-il gratuit ?

Oui. Vous pouvez le télécharger gratuitement sur Google Play, sans compte à créer.

## Réglages

![L'écran des réglages, numéroté](images/settings-fr.webp)

Ouvrez-le avec le bouton en haut à droite du premier écran. Les changements sont enregistrés aussitôt.

| N° | Élément | Description | Par défaut |
|---|---|---|---|
| 1 | Message | S'affiche quand vous changez quelque chose pendant que la protection est activée. Désactivez puis réactivez le cadenas pour l'appliquer | — |
| 2 | Serveur DNS | **Serveurs** ou **DNS sur HTTPS** | Serveurs |
| 3 | Case à cocher | Les serveurs cochés sont utilisés | Cloudflare |
| 4 | Nom du serveur | Touchez pour changer le nom et l'adresse, ou pour le supprimer | — |
| 5 | Ajouter un serveur | Ajoute un nouveau serveur DNS | — |
| 6 | Configuration SNI | **Fragment** ou **Fragmentⓜ**. Utilisé avec le cadenas | Fragment |
| 7 | Champ des domaines | Un domaine par ligne | Vide |
| 8 | Proxy | Domaines qui passent par un serveur dans un autre pays | Vide |
| 9 | Assistance | Envoyez une question ou un souhait et recevez une réponse | — |
| 10 | Langue | Système, 22 langues | Système |
| 11 | version | La version que vous utilisez | — |

## Configuration requise

- Android 7.0 ou version ultérieure
- Connexion Internet

## Mises à jour

Les nouvelles versions arrivent par Google Play. Avec les mises à jour automatiques activées dans la boutique, vous avez toujours la dernière version.

## Licence

SecretDNS est un **freeware** (gratuiciel). Vous pouvez le télécharger et l'utiliser gratuitement.

## Liens

- Google Play : <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS pour PC (Windows · macOS) : <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Site web : <https://kilho.net>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
