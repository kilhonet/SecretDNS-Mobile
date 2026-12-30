# SecretDNS

**App grátis para Android que desbloqueia com um toque os sites HTTPS cortados pelo bloqueio de SNI. Sem servidor VPN no exterior, com DNS criptografado (DNS over HTTPS) e navegador integrado.**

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
<picture><img src="assets/languages/pt-BR-active.svg" width="66" height="20" alt="Português (Brasil)"></picture>
<a href="README.it.md"><img src="assets/languages/it.svg" width="66" height="20" alt="Italiano"></a>
<a href="README.nl.md"><img src="assets/languages/nl.svg" width="66" height="20" alt="Nederlands"></a>
<a href="README.sv.md"><img src="assets/languages/sv.svg" width="66" height="20" alt="Svenska"></a>
<a href="README.nb.md"><img src="assets/languages/nb.svg" width="66" height="20" alt="Norsk"></a>
<a href="README.da.md"><img src="assets/languages/da.svg" width="66" height="20" alt="Dansk"></a>
</p>
<!-- /languages -->

![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Google Play](https://img.shields.io/badge/Google%20Play-download-34A853)](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=pt_BR)

> Este documento é uma tradução. Em caso de diferença, vale a [versão em coreano](README.ko.md).

![A primeira tela do SecretDNS com o cadeado ativado, o navegador integrado com um escudo verde e as configurações com DNS over HTTPS escolhido](images/secretdns-pt-BR.webp)

## Visão geral

Um site que ontem abria normalmente hoje termina em "A conexão foi redefinida" ou leva você para uma página de aviso que ninguém pediu. Mesmo com HTTPS, a **consulta DNS** que procura o endereço do site e o **nome do site (SNI)** no início da conexão vão às claras, e equipamentos de filtragem leem esses dados para cortar a conexão.

O SecretDNS passa por esse bloqueio com **um único cadeado**. Enquanto está ativado, ele desbloqueia conexões não só em navegadores como o Chrome, mas também nos seus outros apps. Seu tráfego não dá a volta por um servidor no exterior. Tudo é **processado no seu celular**, então a velocidade e o endereço IP continuam os mesmos. Funciona no LTE, no 5G e no Wi-Fi.

Se você prefere não mexer na conexão do celular, ative **Somente navegador**. Aí o desbloqueio vale só para os sites que você abre no navegador do próprio app.

## Principais recursos

- **Um toque** — toque no cadeado para ativar e toque de novo para desativar. Não precisa de conta.
- **Passa pelo bloqueio de SNI** — o desbloqueio só é aplicado às conexões bloqueadas, e o resto segue como sempre. Depois que um site abre uma vez, na próxima ele conecta na hora.
- **Sites que ficam como estão** — mais de 160 domínios de bancos, pagamentos, portais, mensagens, compras, escolas e serviços públicos nunca são tocados.
- **Mudar e criptografar o DNS** — use Cloudflare (1.1.1.1), Google (8.8.8.8) ou um servidor DNS que você mesmo digita. Escolha **DNS over HTTPS** e suas consultas DNS são criptografadas.
- **Somente navegador** — navegue no navegador do próprio app, sem conexão VPN. Ele tem abas, favoritos e busca pela barra de endereço.
- **Proxy** — só os domínios que você lista passam por um servidor em outro país. Use com sites que bloqueiam visitantes por país.
- **Bloco nas Configurações rápidas** — deslize para baixo e ative ou desative sem abrir o app.
- **22 idiomas**

## Download / Instalação

[Baixar no Google Play](https://play.google.com/store/apps/details?id=net.kilho.secretdns&hl=pt_BR)

No computador, use o [SecretDNS para Windows e macOS](https://github.com/kilhonet/SecretDNS/blob/main/README.pt-BR.md). A página dele é <https://kilho.net/secretdns>.

## Como usar

### Primeiros passos

![1 toque no cadeado e 2 toque em OK na solicitação de conexão, e o cadeado fica dourado](images/start-pt-BR.webp)

1. Abra o SecretDNS e toque no **cadeado** (1 na imagem).
2. Só na primeira vez, o Android pergunta se você permite uma conexão VPN. Toque em **OK** (2). A permissão serve para tratar as conexões no seu celular, não para conectar a um servidor VPN externo.
3. Quando o cadeado ficar dourado e brilhante e aparecer **Proteção HTTPS ativada**, está pronto. O símbolo de uma chave aparece no alto da tela.
4. Volte para a tela inicial e use seu navegador e seus apps como sempre. A proteção continua depois que você fecha o app.

Para desativar, toque no cadeado de novo.

### Primeira tela

![A primeira tela com números: 1 configurações 2 cadeado 3 status 4 Somente navegador](images/main-pt-BR.webp)

| Nº | Item | Descrição |
|---|---|---|
| 1 | Configurações | Mude o servidor DNS, a configuração de SNI, o proxy e o idioma. Aparece um ponto quando o Atendimento responde |
| 2 | Cadeado | Ativa e desativa a proteção. Dourado quando ativado, apagado quando desativado |
| 3 | Status | **Proteção HTTPS ativada** ou **Proteção HTTPS desativada** |
| 4 | Somente navegador | Use o navegador do próprio app no lugar do cadeado. A partir daí, o app já abre direto no navegador |

### Ativar e desativar sem abrir o app

![1 toque em Editar nas Configurações rápidas, 2 arraste o bloco do SecretDNS para cima e 3 toque no bloco para ativar](images/tile-pt-BR.webp)

1. Deslize duas vezes para baixo a partir do alto da tela para abrir as Configurações rápidas e toque em **Editar** (o lápis, 1 na imagem). Em alguns celulares, ele fica dentro de um menu.
2. Encontre **SecretDNS** e arraste para cima (2).
3. A partir de agora, cada toque no bloco ativa ou desativa (3).

O bloco funciona sozinho depois que você ativa o cadeado no app uma vez. Se mudar as configurações, desative e ative o cadeado uma vez no app. Assim o bloco também usa as novas configurações.

### Somente navegador

![1 ative Somente navegador, 2 digite um endereço ou 3 toque em um favorito, e o site abre com 4 um escudo verde](images/browser-pt-BR.webp)

Passa pelo bloqueio só no navegador do próprio app, sem conexão VPN.

1. Ative **Somente navegador** na primeira tela (1 na imagem).
2. Digite embaixo um endereço ou o que quer buscar (2), ou toque em um favorito (3).
3. A página abre. Se o escudo antes do endereço estiver **verde**, o site foi aberto com o desbloqueio ou pelo proxy (4). Se estiver cinza, o site abriu como sempre.

Para voltar à tela do cadeado, desative **Somente navegador** no início do navegador.

![O início do navegador e uma página com números: 1 configurações 2 favoritos 3 Somente navegador 4 campo de endereço 5 lista de abas 6 voltar 7 escudo 8 endereço 9 recarregar 10 lista de abas](images/browser-home-pt-BR.webp)

| Nº | Item | Descrição |
|---|---|---|
| 1 | Configurações | Abre a tela de configurações |
| 2 | Favoritos | Toque para abrir. **Toque e segure** para editar ou excluir |
| 3 | Somente navegador | Desative para voltar ao cadeado |
| 4 | Campo de endereço | Digite um endereço para abrir ou palavras para buscar no Google |
| 5 | Lista de abas | Mostra todas as suas abas abertas |
| 6 | Voltar | Vai para a página anterior. Na primeira página, volta ao início do navegador. Quando há uma página para avançar, **›** aparece ao lado |
| 7 | Escudo | Mostra o status deste site e o menu |
| 8 | Endereço | Toque para mudar o endereço ou fazer uma nova busca |
| 9 | Recarregar | Vira **×** enquanto a página carrega, para interromper |
| 10 | Lista de abas | Mostra todas as suas abas abertas |

Role a página para baixo e a barra encolhe. Role para cima ou toque nela para trazê-la de volta.

![O menu do escudo e a lista de abas com números: 1 status 2 Adicionar aos Favoritos 3 Compartilhar 4 Ajustes 5 aba 6 fechar aba 7 Fechar todas as abas 8 nova aba 9 concluir](images/browser-menu-pt-BR.webp)

| Nº | Item | Descrição |
|---|---|---|
| 1 | Status | A cor do escudo e o nome deste site |
| 2 | Adicionar aos Favoritos | Coloca esta página no início. Se ela já estiver lá, o item vira **Remover dos Favoritos** |
| 3 | Compartilhar | Abre o menu de compartilhamento do celular |
| 4 | Ajustes | Abre a tela de configurações |
| 5 | Aba | Toque para ir para essa aba. A que você estava vendo tem uma borda azul |
| 6 | × | Fecha essa aba |
| 7 | ⋯ | **Fechar todas as abas** |
| 8 | ＋ | Abre uma nova aba |
| 9 | ✓ | Volta para a página que você estava vendo |

Suas abas abertas continuam lá depois que você fecha o app. Nenhum histórico de navegação é guardado.

### Editar favoritos

![1 toque e segure um favorito, 2 escolha Editar, mude o nome e o endereço e 3 toque em OK](images/favorites-pt-BR.webp)

- **Adicionar** — abra uma página e toque no escudo → **Adicionar aos Favoritos**.
- **Mudar** — no início, toque e segure um favorito e escolha **Editar**. Ótimo para encurtar um título comprido.
- **Remover** — toque e segure e escolha **Excluir**.

### Mudar o servidor DNS

![1 escolha DNS over HTTPS, 2 toque em Adicionar DoH, 3 digite um nome e um endereço e 4 toque em OK, e 5 o servidor marcado aparece na lista](images/dns-pt-BR.webp)

Escolha o método em **Configurações → Servidor DNS**.

| Método | O que faz | Marcado no início |
|---|---|---|
| Servidores | Pergunta aos servidores DNS que você escolher (padrão) | Cloudflare (1.1.1.1) |
| DNS over HTTPS | Pergunta com consultas DNS criptografadas | Cloudflare, cloudflare-dns.com |

O Google também está na lista, então basta marcar. Qualquer outro servidor você mesmo pode digitar.

1. Escolha **Servidores** ou **DNS over HTTPS** (1 na imagem) e toque na linha de **adicionar** logo abaixo (2).
2. Preencha **Nome** e **Endereço 1** (3). **Endereço 2** é reserva e pode ficar vazio.
3. Toque em **OK** (4) e o servidor entra na lista, já marcado (5).

| Método | Exemplos de endereço |
|---|---|
| Servidores | `8.8.8.8` |
| DNS over HTTPS | `https://1.1.1.1/dns-query` · `https://dns.google/dns-query` |

Se você marcar vários, eles são usados em ordem, de cima para baixo. Toque em um nome da lista para mudar ou excluir.

### Config. SNI

![1 com Fragmentar, tudo menos 2 os sites que você lista; 3 com Fragmentarⓜ, 4 só os sites que você lista](images/sni-pt-BR.webp)

Aqui você decide em quais sites o desbloqueio é aplicado quando usa o cadeado. Digite um domínio por linha.

| Método | Os domínios que você lista |
|---|---|
| Fragmentar (padrão) | **Ficam de fora** do desbloqueio. Deixe vazio para observar todos os sites e desbloquear só as conexões bloqueadas |
| Fragmentarⓜ | São **os únicos** que recebem o desbloqueio. Todo o resto segue como está |

Digitar `example.com` também inclui `www.example.com` e `m.example.com`. O que vier depois de `#` é tratado como anotação.

### Proxy

![1 digite um domínio e 2 toque em OK, 3 ele entra na lista, e só esse site abre pelo proxy](images/proxy-pt-BR.webp)

Às vezes é o próprio site que bloqueia visitantes por país. Adicione esse site em **Configurações → Proxy → Adicionar domínio**. Só esse domínio passa por um servidor em outro país, e todo o resto conecta direto, como sempre. Os subdomínios estão incluídos e, se você colar um endereço inteiro, só o domínio é mantido.

O cadeado e o Somente navegador usam a mesma lista.

### Situações do dia a dia

**Quando aparece "A conexão foi redefinida"**
Ative o cadeado e recarregue a página. Se foi o bloqueio de SNI que cortou a conexão, ela abre na hora.

**Quando um site vira uma página de aviso**
Ative o cadeado e tente de novo. Se continuar aparecendo a mesma página, mude **Servidor DNS** para **DNS over HTTPS** e desative e ative o cadeado.

**Quando um site abre no Wi-Fi de casa, mas não nos dados móveis**
Cada operadora bloqueia do seu jeito. Ative o cadeado enquanto estiver nos dados móveis. Funciona tanto no LTE quanto no 5G.

**No Wi-Fi de um café ou hotel**
Escolha **DNS over HTTPS** e ative. As consultas DNS que perguntam por cada site são criptografadas.

**Quando uma VPN no exterior é lenta de doer**
O SecretDNS não dá a volta por um servidor no exterior. Os vídeos rodam na sua velocidade normal.

**Quando o app do banco acha que você está no exterior por causa de uma VPN**
Seu endereço IP não muda, então você continua conectando do seu país. Domínios de bancos e pagamentos ficam de fora do desbloqueio desde o início.

**Quando você sempre esquece de ativar ou desativar**
É só deixar ativado. Ele age apenas nas conexões bloqueadas e fica quietinho o resto do tempo.

**Quando você quer ativar rápido, com um polegar só**
Coloque o bloco nas Configurações rápidas. Na hora em que um site não abrir, deslize para baixo e toque uma vez.

**Quando você instala no celular dos seus pais**
Ative o cadeado uma vez para eles e adicione o bloco. "Se não abrir, toque aqui" é todo o treinamento de que eles precisam. Claro que você vai explicar tudo de novo no próximo almoço de família.

**Quando você não quer mexer nas configurações do celular**
Ative **Somente navegador**. Não aparece a janela de permissão de VPN nem o símbolo da chave.

**Quando você já usa outro app de VPN**
Deixe essa VPN ativada e use **Somente navegador**. Para usar o cadeado, toque em **Abrir configurações de VPN** e desative antes a outra VPN.

**Quando jogos e outros apps devem ficar como estão**
Com **Somente navegador**, só os sites que você abre no navegador do app são afetados.

**Quando só um site não abre**
Escolha **Fragmentarⓜ** e liste apenas esse domínio. O resto da sua internet fica como está.

**Quando um site fica estranho depois de ativar**
Digite esse domínio no campo de **Fragmentar** e desative e ative o cadeado. Esse site passa a seguir como está.

**Quando uma página diz que não está disponível no seu país (erro 451)**
O site está bloqueando por país. Adicione o domínio dele em **Proxy**, e só esse site é acessado a partir de outro país.

**Quando você esbarra em um limite de país numa viagem a trabalho**
Faça o mesmo e adicione só o site bloqueado em **Proxy**. Mapas e mensagens mantêm a velocidade normal.

**Quando você se pergunta se o desbloqueio está mesmo funcionando**
No Somente navegador, olhe o escudo antes do endereço. Verde significa que o site usou o desbloqueio ou o proxy.

**Quando você quer 1.1.1.1 no lugar do DNS da operadora**
Já vem em 1.1.1.1. Ative, e ele vale tanto para o Wi-Fi quanto para os dados móveis.

**Quando você quer mudar para 8.8.8.8**
Em **Servidores**, marque Google e desmarque Cloudflare.

**Quando você tem seu próprio servidor DNS em casa**
Digite o endereço IPv4 dele em **Adicionar servidor** e marque só esse.

**Quando você cansou de configurar o DNS em cada rede Wi-Fi**
Nas configurações do celular, você digita em cada rede Wi-Fi. No SecretDNS, você escolhe uma vez e vale para todas as conexões.

**Quando você quer terminar amanhã o artigo de hoje à noite**
É só fechar o app. Suas abas vão estar lá. Se chegarem a trinta, o SecretDNS não vai julgar você.

**Quando você tem abas demais**
Toque em **⋯** na lista de abas e escolha **Fechar todas as abas**. Você nunca ia ler mesmo.

**Quando você quer abrir um site favorito como se fosse um app**
Adicione aos favoritos e encurte o nome. Ele está no início assim que você abre o app.

**Quando você quer ir da primeira página para o início**
Toque em **Voltar** embaixo, à esquerda. Se não houver página anterior, aparece o início do navegador.

**Quando você quer mudar um endereço comprido**
Toque no endereço embaixo e ele fica todo selecionado. Digite para substituir ou toque mais uma vez para editar.

**Quando você mudou uma configuração e nada aconteceu**
Se a tela de configurações mostrar **Será aplicado quando você ativar a proteção HTTPS novamente.**, desative e ative o cadeado. No Somente navegador, as mudanças valem na hora.

**Quando o mesmo site está bloqueado no computador**
Use o [SecretDNS para Windows e macOS](https://github.com/kilhonet/SecretDNS/blob/main/README.pt-BR.md). Os termos e as configurações são quase os mesmos.

**Quando você quer nos avisar de um site que não abre**
Envie o endereço e a sua operadora em **Configurações → Atendimento**. Aparece um ponto no botão de configurações quando há resposta.

### Perguntas frequentes

#### Como contornar o bloqueio de SNI no celular?

Baixe o SecretDNS no Google Play e toque no cadeado. Toque em OK na solicitação de conexão na primeira vez, e os sites HTTPS bloqueados abrem.

#### Como acessar um site bloqueado pela operadora no Android?

Ative o cadeado e tente de novo. Se uma página de aviso continuar aparecendo, escolha **DNS over HTTPS** em **Configurações → Servidor DNS** e desative e ative o cadeado.

#### Como mudar o DNS no Android?

No SecretDNS, marque Cloudflare ou Google em **Configurações → Servidor DNS** e ative o cadeado. Vale para o Wi-Fi e os dados móveis de uma vez.

#### Como usar DNS over HTTPS (DNS criptografado) no Android?

Escolha **DNS over HTTPS** em **Configurações → Servidor DNS** e ative o cadeado. O Cloudflare já vem selecionado.

#### Como acessar sites bloqueados sem VPN?

Ative **Somente navegador** na primeira tela e digite um endereço. O site abre no navegador do próprio app, sem conexão VPN.

#### O SecretDNS deixa minha internet mais lenta?

Seu tráfego não passa por um servidor externo, então a velocidade continua a mesma. Só os sites que você lista em Proxy passam por um servidor em outro país.

#### O SecretDNS muda meu endereço IP?

Ele continua o mesmo. Só os sites que você lista em Proxy são acessados por um endereço de outro país.

#### O SecretDNS é grátis?

Sim. Você pode baixar de graça no Google Play, sem conta.

## Configurações

![A tela de configurações com números](images/settings-pt-BR.webp)

Abra com o botão no alto à direita da primeira tela. As mudanças são salvas na hora.

| Nº | Item | Descrição | Padrão |
|---|---|---|---|
| 1 | Aviso | Aparece quando você muda algo com a proteção ativada. Desative e ative o cadeado para aplicar | — |
| 2 | Servidor DNS | **Servidores** ou **DNS over HTTPS** | Servidores |
| 3 | Caixa de seleção | Os servidores marcados são usados | Cloudflare |
| 4 | Nome do servidor | Toque para mudar o nome e o endereço ou para excluir | — |
| 5 | Adicionar servidor | Adiciona um novo servidor DNS | — |
| 6 | Config. SNI | **Fragmentar** ou **Fragmentarⓜ**. Usado com o cadeado | Fragmentar |
| 7 | Campo de domínios | Um domínio por linha | Vazio |
| 8 | Proxy | Domínios que passam por um servidor em outro país | Vazio |
| 9 | Atendimento | Envie uma pergunta ou sugestão e receba uma resposta | — |
| 10 | Idioma | Sistema, 22 idiomas | Sistema |
| 11 | version | A versão que você está usando | — |

## Requisitos

- Android 7.0 ou posterior
- Conexão com a internet

## Atualizações

As novas versões chegam pelo Google Play. Com as atualizações automáticas ativadas na loja, você sempre tem a versão mais recente.

## Licença

O SecretDNS é **freeware**. Você pode baixar e usar de graça.

## Links

- Google Play: <https://play.google.com/store/apps/details?id=net.kilho.secretdns>
- SecretDNS para PC (Windows · macOS): <https://github.com/kilhonet/SecretDNS> · <https://kilho.net/secretdns>
- Site: <https://kilho.net>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
