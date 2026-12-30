# SecretDNS

**App gratis para Android que desbloquea con un toque las páginas HTTPS cortadas por el bloqueo SNI. Sin servidor VPN en el extranjero, con DNS cifrado (DNS over HTTPS) y navegador integrado.**

<!-- languages -->
<p>
<a href="README.md"><img src="assets/languages/en.svg" width="66" height="20" alt="English"></a>
<a href="README.ko.md"><img src="assets/languages/ko.svg" width="66" height="20" alt="한국어"></a>
<a href="README.zh-CN.md"><img src="assets/languages/zh-CN.svg" width="66" height="20" alt="简体中文"></a>
<a href="README.zh-TW.md"><img src="assets/languages/zh-TW.svg" width="66" height="20" alt="繁體中文"></a>
<a href="README.ja.md"><img src="assets/languages/ja.svg" width="66" height="20" alt="日本語"></a>
<a href="README.de.md"><img src="assets/languages/de.svg" width="66" height="20" alt="Deutsch"></a>
<a href="README.fr.md"><img src="assets/languages/fr.svg" width="66" height="20" alt="Français"></a>
<picture><img src="assets/languages/es-active.svg" width="66" height="20" alt="Español"></picture>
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
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=es)

> Este documento es una traducción. Si hay diferencias, prevalece la [versión coreana](README.ko.md).

![La primera pantalla de SecretDNS con el candado activado, el navegador integrado con un escudo verde y los ajustes con DNS sobre HTTPS elegido](images/secretdns-es.webp)

## Descripción general

Una página que ayer se abría sin problemas hoy acaba en «Se ha restablecido la conexión», o te manda a una página de aviso que nunca pediste. Incluso con HTTPS, la **consulta DNS** que busca la dirección del sitio y el **nombre del sitio (SNI)** al principio de la conexión viajan a la vista, y los equipos de filtrado los leen para cortar la conexión.

SecretDNS salta este bloqueo con **un solo candado**. Mientras está activado, desbloquea conexiones no solo en navegadores como Chrome, sino también en tus otras apps. Tu tráfico no da un rodeo por un servidor en el extranjero. Todo se **procesa en tu teléfono**, así que tu velocidad y tu dirección IP siguen igual. Funciona con LTE, 5G y wifi.

Si prefieres no tocar la conexión del teléfono, activa **Solo navegador**. El desbloqueo se aplica entonces solo a las páginas que abras en el navegador de la propia app.

## Funciones principales

- **Un toque** — toca el candado para activarlo y vuelve a tocarlo para desactivarlo. No hace falta cuenta.
- **Salta el bloqueo SNI** — el desbloqueo se aplica solo a las conexiones bloqueadas y el resto sale como siempre. Cuando un sitio ya se ha abierto una vez, la próxima conecta al momento.
- **Sitios que no se tocan** — más de 160 dominios de bancos, pagos, portales, mensajería, compras, centros educativos y administración pública se dejan siempre como están.
- **Cambiar y cifrar el DNS** — usa Cloudflare (1.1.1.1), Google (8.8.8.8) o un servidor DNS que introduzcas tú. Elige **DNS sobre HTTPS** y tus consultas DNS irán cifradas.
- **Solo navegador** — navega en el navegador de la propia app, sin conexión VPN. Tiene pestañas, favoritos y búsqueda desde la barra de direcciones.
- **Proxy** — solo los dominios que indiques pasan por un servidor de otro país. Úsalo con sitios que bloquean a los visitantes según el país.
- **Recuadro de Ajustes rápidos** — desliza hacia abajo y actívalo o desactívalo sin abrir la app.
- **22 idiomas**

## Descarga / Instalación

[Descargar en Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=es)

En el ordenador, usa [SecretDNS para Windows y macOS](https://github.com/kilhonet/SecretDNS/blob/main/README.es.md). Su página es <https://kilho.net/secretdns>.

## Uso

### Primeros pasos

![1 toca el candado y 2 toca Aceptar en la solicitud de conexión, y el candado se vuelve dorado](images/start-es.webp)

1. Abre SecretDNS y toca el **candado** (1 en la imagen).
2. Solo la primera vez, Android pregunta si quieres permitir una conexión VPN. Toca **Aceptar** (2). El permiso sirve para gestionar las conexiones en tu teléfono, no para conectarse a un servidor VPN externo.
3. Cuando el candado se ilumine en dorado y veas **Protección HTTPS activada**, ya está. Aparece el símbolo de una llave en la parte superior de la pantalla.
4. Vuelve a la pantalla de inicio y usa tu navegador y tus apps como siempre. La protección continúa después de cerrar la app.

Para desactivarla, vuelve a tocar el candado.

### Primera pantalla

![La primera pantalla con números: 1 ajustes 2 candado 3 estado 4 Solo navegador](images/main-es.webp)

| N.º | Elemento | Descripción |
|---|---|---|
| 1 | Ajustes | Cambia el servidor DNS, la configuración SNI, el proxy y el idioma. Aparece un punto cuando te hemos respondido en Ayuda |
| 2 | Candado | Activa y desactiva la protección. Dorado si está activada, apagado si no |
| 3 | Estado | **Protección HTTPS activada** o **Protección HTTPS desactivada** |
| 4 | Solo navegador | Usa el navegador de la propia app en lugar del candado. A partir de entonces, la app se abre directamente en el navegador |

### Activar y desactivar sin abrir la app

![1 toca Editar en Ajustes rápidos, 2 arrastra el recuadro de SecretDNS hacia arriba y 3 toca el recuadro para activarlo](images/tile-es.webp)

1. Desliza dos veces hacia abajo desde la parte superior de la pantalla para abrir Ajustes rápidos y toca **Editar** (el lápiz, 1 en la imagen). En algunos teléfonos está dentro de un menú.
2. Busca **SecretDNS** y arrástralo hacia arriba (2).
3. Desde ahora, cada toque en el recuadro lo activa o lo desactiva (3).

El recuadro funciona por sí solo una vez que has activado el candado en la app. Si cambias los ajustes, desactiva y activa una vez el candado en la app. Así el recuadro también usa los ajustes nuevos.

### Solo navegador

![1 activa Solo navegador, 2 introduce una dirección o 3 toca un favorito, y la página se abre con 4 un escudo verde](images/browser-es.webp)

Salta el bloqueo solo en el navegador de la propia app, sin conexión VPN.

1. Activa **Solo navegador** en la primera pantalla (1 en la imagen).
2. Escribe abajo una dirección o lo que quieras buscar (2), o toca un favorito (3).
3. La página se abre. Si el escudo que hay delante de la dirección es **verde**, el sitio se ha abierto con el desbloqueo o a través del proxy (4). Si es gris, se ha abierto como siempre.

Para volver a la pantalla del candado, desactiva **Solo navegador** en el inicio del navegador.

![El inicio del navegador y una página con números: 1 ajustes 2 favoritos 3 Solo navegador 4 cuadro de dirección 5 lista de pestañas 6 atrás 7 escudo 8 dirección 9 recargar 10 lista de pestañas](images/browser-home-es.webp)

| N.º | Elemento | Descripción |
|---|---|---|
| 1 | Ajustes | Abre la pantalla de ajustes |
| 2 | Favoritos | Toca para abrir. **Mantén pulsado** para editar o eliminar |
| 3 | Solo navegador | Desactívalo para volver al candado |
| 4 | Cuadro de dirección | Escribe una dirección para abrirla, o palabras para buscar en Google |
| 5 | Lista de pestañas | Muestra todas tus pestañas abiertas |
| 6 | Atrás | Va a la página anterior. En la primera página vuelve al inicio del navegador. Cuando hay una página siguiente, aparece **›** al lado |
| 7 | Escudo | Muestra el estado de este sitio y el menú |
| 8 | Dirección | Toca para cambiar la dirección o hacer otra búsqueda |
| 9 | Recargar | Se convierte en **×** mientras carga la página, para detenerla |
| 10 | Lista de pestañas | Muestra todas tus pestañas abiertas |

Baja por la página y la barra se encoge. Sube o tócala para que vuelva.

![El menú del escudo y la lista de pestañas con números: 1 estado 2 Añadir a Favoritos 3 Compartir 4 Ajustes 5 pestaña 6 cerrar pestaña 7 Cerrar todas las pestañas 8 nueva pestaña 9 listo](images/browser-menu-es.webp)

| N.º | Elemento | Descripción |
|---|---|---|
| 1 | Estado | El color del escudo y el nombre de este sitio |
| 2 | Añadir a Favoritos | Pone esta página en el inicio. Si ya está, el elemento cambia a **Eliminar de Favoritos** |
| 3 | Compartir | Abre el menú para compartir del teléfono |
| 4 | Ajustes | Abre la pantalla de ajustes |
| 5 | Pestaña | Toca para ir a esa pestaña. La que estabas viendo tiene un borde azul |
| 6 | × | Cierra esa pestaña |
| 7 | ⋯ | **Cerrar todas las pestañas** |
| 8 | ＋ | Abre una pestaña nueva |
| 9 | ✓ | Vuelve a la página que estabas viendo |

Tus pestañas abiertas siguen ahí después de cerrar la app. No se guarda ningún historial de navegación.

### Editar favoritos

![1 mantén pulsado un favorito, 2 elige Editar, cambia el nombre y la dirección y 3 toca Aceptar](images/favorites-es.webp)

- **Añadir** — abre una página y toca el escudo → **Añadir a Favoritos**.
- **Cambiar** — en el inicio, mantén pulsado un favorito y elige **Editar**. Viene bien para acortar un título larguísimo.
- **Quitar** — mantenlo pulsado y elige **Eliminar**.

### Cambiar el servidor DNS

![1 elige DNS sobre HTTPS, 2 toca Agregar servidor DoH, 3 introduce un nombre y una dirección y 4 toca Aceptar, y 5 el servidor marcado aparece en la lista](images/dns-es.webp)

Elige el método en **Ajustes → Servidor DNS**.

| Método | Qué hace | Marcado al principio |
|---|---|---|
| Servidores | Pregunta a los servidores DNS que elijas (predeterminado) | Cloudflare (1.1.1.1) |
| DNS sobre HTTPS | Pregunta con consultas DNS cifradas | Cloudflare, cloudflare-dns.com |

Google también está en la lista, así que solo tienes que marcarlo. Cualquier otro servidor puedes introducirlo tú.

1. Elige **Servidores** o **DNS sobre HTTPS** (1 en la imagen) y toca la fila de **agregar** que hay debajo (2).
2. Rellena **Nombre** y **Dirección 1** (3). **Dirección 2** es de reserva y puede quedar vacía.
3. Toca **Aceptar** (4) y el servidor se añade a la lista, ya marcado (5).

| Método | Ejemplos de dirección |
|---|---|
| Servidores | `8.8.8.8` |
| DNS sobre HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Si marcas varios, se usan en orden empezando por arriba. Toca un nombre de la lista para cambiarlo o eliminarlo.

### Configuración SNI

![1 con Fragmento, todo menos 2 los sitios que indiques; 3 con Fragmentoⓜ, 4 solo los sitios que indiques](images/sni-es.webp)

Aquí se decide a qué sitios se aplica el desbloqueo cuando usas el candado. Escribe un dominio por línea.

| Método | Los dominios que indiques |
|---|---|
| Fragmento (predeterminado) | **Quedan fuera** del desbloqueo. Déjalo vacío para vigilar todos los sitios y desbloquear solo las conexiones bloqueadas |
| Fragmentoⓜ | Son **los únicos** a los que se aplica el desbloqueo. Todo lo demás sale tal cual |

Si escribes `example.com`, también se incluyen `www.example.com` y `m.example.com`. Lo que vaya después de `#` se trata como una nota.

### Proxy

![1 introduce un dominio y 2 toca Aceptar, 3 se añade a la lista y solo ese sitio se abre a través del proxy](images/proxy-es.webp)

A veces es el propio sitio el que bloquea a los visitantes según el país. Añádelo en **Ajustes → Proxy → Añadir dominio**. Solo ese dominio pasa por un servidor de otro país, y todo lo demás se conecta directamente como siempre. Los subdominios están incluidos, y si pegas una dirección entera, se queda solo con el dominio.

El candado y Solo navegador comparten la misma lista.

### Situaciones prácticas

**Cuando aparece «Se ha restablecido la conexión»**
Activa el candado y recarga la página. Si fue el bloqueo SNI el que cortó la conexión, se abre al momento.

**Cuando una página se convierte en un aviso**
Activa el candado y vuelve a intentarlo. Si sigue saliendo la misma página, cambia **Servidor DNS** a **DNS sobre HTTPS** y desactiva y activa el candado.

**Cuando una página se abre con el wifi de casa pero no con datos móviles**
Cada operadora bloquea a su manera. Activa el candado mientras usas los datos móviles. Funciona tanto con LTE como con 5G.

**En el wifi de una cafetería o un hotel**
Elige **DNS sobre HTTPS** y actívalo. Las consultas DNS que preguntan por cada sitio van cifradas.

**Cuando una VPN en el extranjero es desesperadamente lenta**
SecretDNS no da un rodeo por un servidor en el extranjero. Los vídeos se ven a tu velocidad de siempre.

**Cuando la app del banco cree que estás en el extranjero por culpa de una VPN**
Tu dirección IP no cambia, así que sigues conectándote desde tu país. Los dominios de bancos y pagos quedan fuera del desbloqueo desde el principio.

**Cuando siempre se te olvida activarlo o desactivarlo**
Déjalo activado y ya está. Solo actúa en las conexiones bloqueadas y el resto del tiempo ni se nota.

**Cuando lo quieres activar rápido y con un solo pulgar**
Pon el recuadro en Ajustes rápidos. En cuanto una página no se abra, desliza hacia abajo y toca una vez.

**Cuando lo instalas en el teléfono de tus padres**
Actívales el candado una vez y añade el recuadro. «Si no se abre, toca aquí» es toda la formación que necesitan. Por supuesto, volverás a explicarlo en la próxima comida familiar.

**Cuando no quieres tocar los ajustes del teléfono**
Activa **Solo navegador**. No sale la ventana de permiso de VPN ni el símbolo de la llave.

**Cuando ya usas otra app de VPN**
Deja esa VPN activada y usa **Solo navegador**. Si prefieres el candado, toca **Abrir ajustes de VPN** y desactiva antes la otra VPN.

**Cuando los juegos y las demás apps deben seguir como están**
Con **Solo navegador**, solo afecta a las páginas que abras en el navegador de la app.

**Cuando solo hay una página que no se abre**
Elige **Fragmentoⓜ** e indica solo ese dominio. El resto de tu internet no se toca.

**Cuando un sitio se comporta raro después de activarlo**
Escribe ese dominio en el cuadro de **Fragmento** y desactiva y activa el candado. Ese sitio saldrá entonces tal cual.

**Cuando una página dice que no está disponible en tu país (error 451)**
El sitio bloquea según el país. Añade su dominio a **Proxy** y solo a ese sitio se entrará desde otro país.

**Cuando te topas con un límite por país en un viaje de trabajo**
Haz lo mismo y añade solo el sitio bloqueado a **Proxy**. Los mapas y la mensajería mantienen su velocidad normal.

**Cuando te preguntas si el desbloqueo funciona de verdad**
En Solo navegador, mira el escudo que hay delante de la dirección. Verde significa que el sitio usó el desbloqueo o el proxy.

**Cuando quieres 1.1.1.1 en lugar del DNS de tu operadora**
Ya viene puesto 1.1.1.1. Actívalo y se aplica tanto al wifi como a los datos móviles.

**Cuando quieres cambiar a 8.8.8.8**
En **Servidores**, marca Google y desmarca Cloudflare.

**Cuando tienes tu propio servidor DNS en casa**
Introduce su dirección IPv4 con **Agregar servidor** y marca solo ese.

**Cuando te cansas de poner el DNS en cada red wifi**
En los ajustes del teléfono hay que introducirlo en cada red wifi. En SecretDNS lo eliges una vez y se aplica a todas las conexiones.

**Cuando quieres terminar mañana el artículo de esta noche**
Cierra la app sin más. Tus pestañas seguirán ahí. Si llegan a treinta, SecretDNS no te juzgará.

**Cuando tienes demasiadas pestañas**
Toca **⋯** en la lista de pestañas y elige **Cerrar todas las pestañas**. Total, no las ibas a leer nunca.

**Cuando quieres que tu página favorita se abra como una app**
Añádela a tus favoritos y acorta su nombre. Estará en el inicio en cuanto abras la app.

**Cuando quieres volver de la primera página al inicio**
Toca **Atrás** abajo a la izquierda. Si no hay página anterior, aparece el inicio del navegador.

**Cuando quieres cambiar una dirección larga**
Toca la dirección de abajo y se selecciona entera. Escribe para reemplazarla, o toca otra vez para editarla.

**Cuando cambias un ajuste y no pasa nada**
Si la pantalla de ajustes dice **Se aplicará la próxima vez que actives la protección HTTPS.**, desactiva y activa el candado. En Solo navegador, los cambios se aplican al momento.

**Cuando la misma página está bloqueada en tu ordenador**
Usa [SecretDNS para Windows y macOS](https://github.com/kilhonet/SecretDNS/blob/main/README.es.md). Los términos y los ajustes son casi los mismos.

**Cuando quieres avisarnos de una página que no se abre**
Envía su dirección y tu operadora en **Ajustes → Ayuda**. Aparece un punto en el botón de ajustes cuando hay respuesta.

### Preguntas frecuentes

#### ¿Cómo saltar el bloqueo SNI en el móvil?

Descarga SecretDNS en Google Play y toca el candado. Toca Aceptar en la solicitud de conexión la primera vez y las páginas HTTPS bloqueadas se abren.

#### ¿Cómo entrar a páginas bloqueadas por mi operadora en Android?

Activa el candado y vuelve a intentarlo. Si sigue saliendo una página de aviso, elige **DNS sobre HTTPS** en **Ajustes → Servidor DNS** y desactiva y activa el candado.

#### ¿Cómo cambiar el DNS en Android?

En SecretDNS, marca Cloudflare o Google en **Ajustes → Servidor DNS** y activa el candado. Se aplica al wifi y a los datos móviles a la vez.

#### ¿Cómo usar DNS over HTTPS (DNS cifrado) en Android?

Elige **DNS sobre HTTPS** en **Ajustes → Servidor DNS** y activa el candado. Cloudflare ya está seleccionado.

#### ¿Cómo desbloquear páginas web sin VPN?

Activa **Solo navegador** en la primera pantalla y escribe una dirección. La página se abre en el navegador de la propia app sin conexión VPN.

#### ¿SecretDNS hace más lento mi internet?

Tu tráfico no pasa por un servidor externo, así que la velocidad sigue igual. Solo los sitios que indiques en Proxy pasan por un servidor de otro país.

#### ¿SecretDNS cambia mi dirección IP?

Sigue siendo la misma. Solo a los sitios que indiques en Proxy se entra desde una dirección de otro país.

#### ¿SecretDNS es gratis?

Sí. Puedes descargarlo gratis en Google Play, sin cuenta.

## Ajustes

![La pantalla de ajustes con números](images/settings-es.webp)

Ábrela con el botón de arriba a la derecha de la primera pantalla. Los cambios se guardan al momento.

| N.º | Elemento | Descripción | Predeterminado |
|---|---|---|---|
| 1 | Aviso | Aparece cuando cambias algo con la protección activada. Desactiva y activa el candado para aplicarlo | — |
| 2 | Servidor DNS | **Servidores** o **DNS sobre HTTPS** | Servidores |
| 3 | Casilla | Se usan los servidores marcados | Cloudflare |
| 4 | Nombre del servidor | Toca para cambiar el nombre y la dirección, o para eliminarlo | — |
| 5 | Agregar servidor | Añade un servidor DNS nuevo | — |
| 6 | Configuración SNI | **Fragmento** o **Fragmentoⓜ**. Se usa con el candado | Fragmento |
| 7 | Cuadro de dominios | Un dominio por línea | Vacío |
| 8 | Proxy | Dominios que pasan por un servidor de otro país | Vacío |
| 9 | Ayuda | Envía una pregunta o una sugerencia y recibe respuesta | — |
| 10 | Idioma | Sistema, 22 idiomas | Sistema |
| 11 | version | La versión que estás usando | — |

## Requisitos

- Android 7.0 o posterior
- Conexión a internet

## Actualizaciones

Las versiones nuevas llegan por Google Play. Si tienes activadas las actualizaciones automáticas en la tienda, siempre tendrás la última versión.

## Licencia

SecretDNS es **freeware**. Puedes descargarlo y usarlo gratis.

## Enlaces

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS para PC (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Sitio web: <https://kilho.net>
- Foro: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
